# 실시간 메시지 상태 동기화 구현
## 배경
지도 화면에서 근처 메시지 목록을 최초 로드(전체)한 뒤, 이후 DB 상태 변화에 따라 **실시간으로 메시지 상태를 동기화**해야 함.

- 동기화 대상 이벤트
  1. **created**: 다른 사용자가 메시지를 생성
  2. **deleted**: soft delete 발생 (deleted_at 채워짐)
  3. **expired**: TTL 만료 처리 (expired_at 채워짐)
  4. **stale**: 최신 메시지 조건 해제 (is_fresh = false)

> created는 지도에 바로 그릴 수 있도록 **메시지 전체 정보 + place 태그(선택)**까지 전달하고,
> deleted/expired/stale는 **메시지 id만** 전달해도 충분함.

## 전체 구조
* **DB (Postgres)**
  * 메시지 상태 변경을 정규화된 컬럼으로 표현
    * 삭제: deleted_at
    * 만료: expired_at
    * 최신 여부: is_fresh
  * 즉시 이벤트(created/deleted)는 trigger로 감지
  * 시간 기반 이벤트(expired/stale)는 cron이 주기적으로 갱신
* **Realtime (Supabase Realtime v2)**
  * DB/cron/trigger에서 발생한 이벤트를 realtime.send로 **broadcast**
  * 클라이언트는 특정 채널/이벤트(topic)를 subscribe해서 받음.
* **Client (iOS)**
  * MessageRealtimeManager가 Realtime 채널 구독을 담당
  * 수신 payload를 MessageRealtimeEvent로 파싱 후, 화면(Store)에 전달
  * created는 Message 도메인으로 변환해서 즉시 UI에 반영 가능하도록 함.

## 1) DB 컬럼 기반 상태 모델
메시지 테이블에서 상태 변경을 컬럼 업데이트로 표현하여 실시간 감지가 용이하게 되도록 하였다.
* deleted_at IS NOT NULL → 삭제됨(soft delete)
* expired_at IS NOT NULL → 만료됨
* is_fresh = false → 최신 메시지 아님
⠀
## 2) 시간 기반 상태 변화는 cron이 처리
1. **TTL 만료 처리: expired_at 채우기**
```sql
begin
  update public.messages
  set expired_at = now()
  where expired_at is null
    and expires_at <= now()
    and deleted_at is null;
end;
```

2. **최신 상태 해제: is_fresh = false**
```sql
begin
  update public.messages
  set is_fresh = false
  where is_fresh = true
    and created_at <= now() - interval '20 minutes'
    and deleted_at is null
    and expired_at is null;
end;
```

## 3) 즉각적인 이벤트는 trigger가 처리
1. **created: insert 시 broadcast (place 포함)**
   - created는 지도 UI에 바로 표시할 수 있도록 **message 오브젝트 전체**를 보낸다.
2. **deleted: deleted_at이 null → not null로 바뀔 때**
3. **expired: expired_at이 null → not null로 바뀔 때**
4. **stale: is_fresh가 true → false로 바뀔 때**
   - deleted/expired/stale는 화면에서 해당 메시지 id만 처리하면 되므로 id만 보낸다.

## 4) 클라이언트: Realtime v2 구독 + 파싱 + 도메인 변환
1. 구독 담당 객체: **MessageRealtimeManager**
   * 특정 채널(messages-nearby)에 구독
   * 특정 event(topic: messages:nearby)의 broadcastStream을 읽음
   * payload를 파싱해서 MessageRealtimeEvent로 외부에 흘려보냄
2. payload 감싸짐 처리
   - Supabase v2의 broadcast payload는 일반적으로 아래와 같이 옴.
     ```
     {
     	"type": "broadcast",
     	"event": "messages:nearby",
     	 "meta": {...},
     	"payload": {...}
     }
     ```
   - -> 클라이언트에서는 payload 키가 있으면 payload를 root로 사용, 없으면 그대로 message를 root로 사용해야 함.
     ```swift
     func extractPayloadObject(from message: JSONObject) -> JSONObject {
     	if let payload = message["payload"]?.objectValue { return payload }
     	return message
     }
     ```

## 5) created 이벤트는 DTO -> Domain으로 변환하여 사용
created의 message는 데이터 구조가 크므로 DTO로 디코딩 처리를 거침.
```swift
struct RealtimeCreatedMessageDTO: Decodable {
    let id: UUID
    let authorId: UUID
    let createdAt: Date
    let content: String
    let latitude: Double
    let longitude: Double
    let placeId: PlaceDTO?
    ...
}
```

## 6) AnyJSON -> JSONDecoder로 넘기기 위한 변환 유틸
Supabase broadcastStream이 내려주는 타입이 `JSONObject (Dictionary<String, AnyJSON>)`이기 때문에 **JSONDecoder로 바로 decode가 안됨.**

-> 다음의 확장을 통해 변환 과정을 거침
* AnyJSON을 Any로 변환 (`toAnyObject()`)
* JSONObject를 `[String: Any]`로 변환
* 이를 `JSONSerialization.data(withJSONObject:)`로 Data 만들고 decode
```swift
let data = try JSONSerialization.data(withJSONObject: messageObject.toAnyObject(), options: [])
let dto = try JSONDecoders.iso8601.decode(RealtimeCreatedMessageDTO.self, from: data)
```

## 7) 이벤트 UI 처리
* `.created(Message)`
  * -> 지도/공간 화면의 메시지 리스트에 append
* `.deleted(id)` / `.expired(id)` / `.becameStale(id)`
  * -> 이미 가지고 있던 메시지 배열에서 id로 찾기
    * 삭제/만료면 제거 혹은 숨김 처리
    * stale이면 최신 여부 인디케이터 색상 변경(주황 -> 파랑)
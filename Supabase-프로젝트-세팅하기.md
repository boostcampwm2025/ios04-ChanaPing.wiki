> 작성자 : 박하연

# 0. 프로젝트 생성

- Generate a password 버튼을 클릭해서 강력한 암호를 랜덤으로 생성 가능

- Region은 GENERAL REGIONS / SPECIPIC REGIONS 로 구분되는데, 타겟 국가가 명확하지 않다면 GENERAL REGIONS를 사용하는 편이 적절함

## 상세 설정

### 보안 옵션 (프로젝트 생성 이후 변경 가능)

- What connections do you plan to use? : DB 접근 방식
    
    > Data API : Supabase가 제공하는 자동 생성 HTTP API(=PostgREST 기반)  
    > Connection String : Postgres 접속 스트링 (`postgres://`) 허용  

    - Data API + Connection String ⇒ 혼용 구조
        - 언제 사용?
            - 앱/웹 클라이언트에서 Supabase REST API를 직접 호출
            - 서버에서는 Connection String으로 DB에 직접 붙음
        - 보안/운영 포인트
            - Data API를 열어두면 DB에 대한 HTTP attack surface 가 생김
                - 이 때문에 Supabase에서 RLS 정책을 적용한 상태로 안전하게 클라이언트 직접 접근하도록 설계
    - Only Connection String
        - 언제 사용?
            - 모든 DB 접근은 서버에서만 처리(Backend-only)
        - 보안/운영 포인트
            - 클라이언트에서 DB 접근 차단 → Supabase BaaS 편의 기능 읿부 미사용
- Data API configuration (Data API + Connection String 옵션 선택 시) : API 스키마 전략
    - Use public schema for Data API
        - Data API → `public` 스키마(기본 스키마) 테이블/뷰 대상으로 쿼리
        - `public` 에 있는 것들이 Data API 노출 후보
            - public 에 민감한 테이블을 넣어두면 취약할 수 있음
            - RLS 기본 적용 + 철저한 정책 관리로 예방
    - Use dedicated API schema for Data API
        - Data API → 별도 `api` 전용 스키마만 대상으로 쿼리하도록 분리
        - 기본적으로 API 노출 범위를 줄임으로써 보안적으로 깔끔

# 1. DataBase 구성

## Table 추가

- 테이블 추가하는 방법 : 메뉴에서 **`Table Editor`** 또는 **`SQL Editor`** 를 이용

### **`Table Editor`** : 쉽고 간단하게 UI로 테이블 추가 가능

- schema 선택 → New table 버튼 클릭

### **`SQL Editor`** : SQL문으로 테이블 생성 가능

- SQL문 작성 후 하단 `Run` 버튼 클릭

## RLS(Row Level Security) policies 세팅
> 이 테이블 행을 누가 읽고(SELECT)/쓰고(INSERT&UPDATE)/지울(DELETE) 수 있는지를 DB(Postgres) 자체가 강제하는 보안 규칙  
>  - 데이터베이스가 직접 권한을 판단  
>  - Supabase는 모든 테이블에 RLS 사용을 강력히 권장

- RLS가 비활성화 상태면, Supabase REST API로 누구나 해당 테이블에 접근 가능
    - Supabase는 테이블마다 기본적으로 REST API를 자동 생성 → URL만 알면 바로 호출 가능
    - SQL Editor에서 쿼리로 RLS 설정 없이 테이블을 추가하면 **`UNRESTRICTED`** 딱지가 붙어있다.

### 작성법

```bash
# 정책 (using, with check)
## SELECT/UPDATE/DELETE
using (조건)

## INSERT
with check (조건)

# 대상 (to)
## 인증된 사용자 (로그인 사용자)
to authenticated

## 공개 사용자 (로그인 하지 않은 사용자)
to anon

## 누구나
to public
```

### SQL 예시

```bash
// RLS 활성화
alter table public.messages enable row level security;

// RLS policy 작성
create policy "messages_select_authenticated"
on public.messages  // public 스키마에 messages 테이블은
for select          // SELECT 정책을
to authenticated    // 인증된 사용자에게
using (true);       // 허용한다
```
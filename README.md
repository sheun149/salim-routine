# 살림 루틴 · 웹앱 (단일 파일 PWA)

`index.html` **파일 하나**로 동작하는 부부 공유 살림 루틴 웹앱입니다.
기존 웹앱(`salimroutine.neocities.org`)의 데이터와 기능을 그대로 이어받아,
**1안 · 미니멀 네이티브**(Things 3 · 애플 스타일 — 쿨그레이 배경, 딥 차콜 타이포, 인디고 액센트)로 다시 만들었습니다.

- 파일: `index.html` (약 129KB, 외부 CDN·빌드 없음)
- 아이콘: `icon-512.png` (앱 아이콘은 `index.html` 안에 data URL 로 들어 있어 따로 올리지 않아도 됩니다)

## 1. 올리는 방법

`index.html` 하나만 아래 어디에든 올리면 바로 쓸 수 있습니다.

| 곳 | 방법 |
| --- | --- |
| GitHub Pages | 저장소에 `index.html` 커밋 → Settings → Pages → main / root |
| Neocities | 대시보드 → `index.html` 업로드 (기존 `salimroutine` 사이트에 덮어써도 됩니다) |
| Netlify | app.netlify.com 에 폴더째 드래그&드롭 |

휴대폰에서 주소를 연 뒤 **홈 화면에 추가**하면 앱처럼(전체 화면) 열립니다.

- iPhone(Safari): 공유 → **홈 화면에 추가**
- Android(Chrome): ⋮ → **앱 설치** / 홈 화면에 추가

## 2. 무엇이 들어 있나

| 탭 | 내용 |
| --- | --- |
| **오늘** | 원형 달성률 링 · 연속일 · 최근 7일 체크 스트립 · `오늘 / 주간 / 월간` 세그먼트 · 카테고리 필터 · **D-day 순 마감 리스트** · 밀린 살림 보기 · **매일/주말/월초 루틴 접기·펼치기** · 오른쪽 위 **＋ 루틴 추가** · 편집 모드(순서·삭제) |
| **달력 · 통계** | 월간 완료 달력(카테고리 색 점, 날짜를 누르면 그날 완료 목록) · 루틴별 달성 점 그리드(매일/주말/월초) |
| **연동 · 설정** | **가족 공유(Supabase)** — URL·anon key·방 코드만 넣으면 부부가 같은 살림을 함께 씀 · **루틴 관리**(카테고리·살림 추가/이름 변경/순서/삭제) · Base64 수동 백업 · 데이터 초기화 |

- 항목을 누르면 상세 시트: 이름 · 카테고리 · 루틴 묶음 · 주기(일) · 살림 방법 메모 · 완료 기록(날짜별 추가/삭제)
- 기본 데이터: **카테고리 5개 · 살림 18개** (기존 웹앱과 동일, id `c1~c5` / `h1~h18`)
- 로컬 저장 키: `home-routine-v1` (기존 웹앱과 같은 구조), 공유 설정 키: `home-routine-share`
- 기존 웹앱에서 쓰던 1일 주기 항목은 첫 실행 때 **매일 루틴**으로 한 번만 자동 전환됩니다.
- 기존 `localStorage` 기록과 Base64 백업을 그대로 읽으므로, 쓰던 기록이 이어집니다.

## 3. 가족(남편)과 함께 쓰기 — Supabase 설정 (3분)

1. [supabase.com](https://supabase.com) 에서 무료 프로젝트를 만듭니다.
2. 왼쪽 **SQL Editor** 에서 아래 SQL을 실행합니다. (`'우리집'` 자리에 쓸 방 코드를 넣으세요)

```sql
create table if not exists public.routines (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.routines enable row level security;

drop policy if exists "salim_family" on public.routines;
create policy "salim_family" on public.routines
  for all
  using (id = '우리집')
  with check (id = '우리집');
```

3. **Project Settings → API** 에서 **Project URL** 과 **anon public key** 를 복사합니다.
4. 앱의 **연동 · 설정 → 가족 공유**에 URL·키·방 코드를 넣고 **가족 공유 연결하기**를 누릅니다.
5. 남편 휴대폰에도 같은 페이지를 열고 **같은 URL·키·방 코드**를 넣으면 끝입니다.

### 동작 방식

- 바꾸면 **0.9초 뒤 자동 저장**(`POST /rest/v1/routines`, `Prefer: resolution=merge-duplicates`)
- **15초마다 + 앱으로 돌아올 때 + 앱을 열 때** 최신 내용을 받아옴(`GET /rest/v1/routines?id=eq.<방 코드>`)
- 충돌은 문서 안의 `updatedAt`(마지막 수정 시각)이 더 최신인 쪽을 사용
- **처음 연결할 때 방에 이미 기록이 있으면** 이 기기의 기본값으로 덮어쓰지 않고 방 기록을 불러옵니다.
  양쪽에 기록이 있으면 확인창에서 선택할 수 있습니다.
- 연결에 실패해도 데이터는 기기에 그대로 남고, 상태 줄에 이유가 표시됩니다. (`테이블 없음(404)`, `키 확인(401)` 등)

> ⚠️ **보안 안내**
> anon key는 이 페이지 소스에 그대로 담깁니다. 페이지 주소를 아는 사람은 데이터에 접근할 수 있으니
> ① 가족만 아는 주소에 두고, ② 위 SQL처럼 **방 코드 하나만** 열어 두고, ③ 집안일 외 민감한 정보는 적지 마세요.
> 방 코드를 바꾸면 SQL의 `id = '...'` 도 같이 바꿔야 합니다.

## 4. 백업 (Base64)

인터넷 연동 없이 옮길 때: **연동 · 설정 → 수동 백업 → 내보내기** 로 코드를 복사해 메신저로 보내고,
다른 기기에서 붙여넣고 **가져오기**를 누르면 됩니다. 기존 웹앱·모바일 앱의 백업 코드와 **그대로 호환**됩니다.
(`btoa(unescape(encodeURIComponent(JSON)))` 형식)

## 5. 검증한 것

Headless Chrome(390×844, iPhone 크기)에서 Playwright 로 실제 조작하며 확인했습니다.

- 세 탭 렌더, 세그먼트(오늘/주간/월간) 전환, 카테고리 필터
- 체크/해제 → `localStorage` 저장 → 새로고침 후 유지
- 상세 시트에서 주기 변경, 완료 기록 추가, 주말 루틴 체크(미래 날짜를 쓰지 않음)
- 루틴 추가, 카테고리 추가·이름 변경·순서 변경·삭제
- Base64 내보내기(유효한 데이터셋인지 디코드 확인), 옛 백업 코드 가져오기
- 기존 사용자 데이터(1일 주기 항목 포함)를 넣고 열었을 때 빈 화면 없이 이어지고 매일 루틴으로 자동 전환
- 달력 날짜 시트, 통계 종류 전환, 초기화
- **콘솔 오류 0, 가로 넘침 0** (전 탭 + 시트 열린 상태)

## 6. 파일

```
index.html      ← 올릴 파일 (단일 파일 완결)
icon-512.png    ← 앱 아이콘 원본 (인디고 링 체크)
README.md
```

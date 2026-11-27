# 살림 루틴 · 웹앱 (단일 파일 PWA)

`index.html` **파일 하나**로 동작하는 살림 루틴 웹앱입니다. 기존 웹앱(`salimroutine.neocities.org`)과
`salim-routine-app`(Expo)의 데이터·디자인을 그대로 이어받아, 피클 스타일(풀-green)로 다시 만들었습니다.

- 파일: `downloads/salim-routine-web/index.html` (약 133KB, 외부 빌드·CDN 없음)
- 아이콘: `icon-512.png` (앱 아이콘은 index.html 안에 data URL 로 들어 있어 따로 올리지 않아도 됩니다)

## 1. 올리는 방법

`index.html` 하나만 아래 어디에든 올리면 바로 쓸 수 있습니다.

| 곳 | 방법 |
| --- | --- |
| Neocities | 대시보드 → `index.html` 업로드 (기존 `salimroutine` 사이트에 덮어써도 됩니다) |
| GitHub Pages | 저장소에 `index.html` 커밋 → Settings → Pages → main / root |
| Netlify | app.netlify.com 에 폴더째 드래그&드롭 |

휴대폰에서 주소를 연 뒤 **홈 화면에 추가**하면 앱처럼(전체 화면) 열립니다.

- iPhone(Safari): 공유 → **홈 화면에 추가**
- Android(Chrome): ⋮ → **앱 설치** / 홈 화면에 추가

## 2. 무엇이 들어 있나

| 탭 | 내용 |
| --- | --- |
| **오늘** | 상단 **오늘의 달성률 카드**(큰 퍼센트·프로그레스 바·완료/남음/밀린 칩), 매일·주말·월초 루틴 묶음, 카테고리별 살림(D-day·기록 배지), 밀린 살림 보기, 편집 모드(순서·이름·삭제·카테고리 추가), 항목 상세 시트(이름·카테고리·주기·메모·루틴 묶음·완료 기록) |
| **달력 · 통계** | 월간 완료 달력(카테고리 색 점, 날짜를 누르면 그날 완료 목록), 루틴별 달성 점 그리드(매일/주말/월초) |
| **연동 · 설정** | **가족 공유(Supabase)** — URL·anon key·방 코드만 넣으면 부부가 같은 살림을 함께 씀, Base64 수동 백업, 데이터 초기화 |

- 기본 데이터: **카테고리 5개 · 살림 18개** (기존 웹앱과 동일, id `c1~c5` / `h1~h18`)
- 로컬 저장 키: `home-routine-v1` (기존 웹앱과 같은 구조)
- 기존 웹앱에서 쓰던 1일 주기 항목은 첫 실행 때 **매일 루틴**으로 한 번만 자동 전환됩니다.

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

이 폴더의 `tools/` 에 점검 스크립트가 있습니다. (실행에는 Node.js + jsdom/Playwright 필요)

| 스크립트 | 내용 | 결과 |
| --- | --- | --- |
| `tools/test_webapp.js` | jsdom 으로 실제 DOM 실행 — 렌더·체크·상세 편집·추가/이름변경/삭제·달력/통계·공유 연결(모의 Supabase)·Base64 백업·초기화·콘솔 오류 | **98개 확인 항목 통과** |
| `tools/test_share.js` | Chrome 두 대(컨텍스트 2개) + 로컬 Supabase 흉내 서버 — 방 생성, 둘째 기기 불러오기, 자동 업로드, 15초 폴링 반영, 양방향 체크 전파, 새로고침 유지, 덮어쓰기 방지, 확인창 | **19개 통과** |
| `tools/shoot.js` | 실제 Chrome(iPhone 크기)으로 화면 캡처 + 콘솔 오류 확인 | 오류 0, 캡처는 `preview/` |
| `tools/make_icon.py` | 앱 아이콘(풀빛 체크) 생성 → `icon-512.png` | 9.9KB |
| `tools/embed_assets.py` | `index.html` 의 `__ICON_DATA__` / `__MANIFEST_DATA__` 를 아이콘·manifest data URL 로 치환 | 완료 |

- HTML 안의 스크립트는 `esprima`(ES2017)로 파싱해 문법 오류가 없음을 확인했습니다.
- PWA 메타: `apple-mobile-web-app-capable`, `apple-mobile-web-app-title`, `theme-color`, `apple-touch-icon`,
  `manifest`(data URL, 512px 아이콘 포함) 이 모두 들어 있습니다.

## 6. 파일

```
downloads/salim-routine-web/
├── index.html          ← 올릴 파일 (단일 파일 완결)
├── icon-512.png        ← 앱 아이콘 원본
├── preview/            ← 화면 캡처(참고용)
└── tools/              ← 아이콘 생성·자산 삽입·자동 점검 스크립트
```

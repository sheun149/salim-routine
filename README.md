# 살림 루틴 · 웹앱 (PWA)

부부가 함께 쓰는 살림 루틴 앱입니다. 기존 웹앱(`salimroutine.neocities.org`)의 데이터를 그대로 이어받아
**F-3 v4 · 웜 크림**(우드·크림 히어로 배너, 세이지 `#5F6B45` · 클레이 `#C0703F`, 직각 배너 + 크림 그라데이션 페이드 + 배너 안 목표 달성바)로 다시 만들었습니다.

- 화면·로직: `index.html` (외부 CDN 없음)
- 아이콘: **살림루틴 2번 아이콘(크림 3D 클레이 홈)** — `icon-512.png`, `icon-192.png`, `apple-touch-icon.png`, `icon-maskable-512.png`
- 앱 정보: `manifest.json` · 오프라인 캐시: `sw.js` (버전 `salim-routine-2026-12-01-f3v4`)
- 폰트: `assets/fonts/Pretendard-*.woff2` (Regular 400 ~ ExtraBold 800)
- 배너: `assets/hero-f-wide.jpg`

## 1. 올리는 방법

폴더째 아래 어디에든 올리면 바로 쓸 수 있습니다.

| 곳 | 방법 |
| --- | --- |
| GitHub Pages | 저장소에 커밋 → Settings → Pages → main / root (현재 `https://sheun149.github.io/salim-routine/`) |
| Neocities | 대시보드 → 폴더 구조 그대로 업로드 |
| Netlify | app.netlify.com 에 폴더째 드래그&드롭 |

휴대폰에서 주소를 연 뒤 **홈 화면에 추가**하면 앱처럼(전체 화면) 열립니다.

- iPhone(Safari): 공유 → **홈 화면에 추가**
- Android(Chrome): ⋮ → **앱 설치** / 홈 화면에 추가

## 2. 무엇이 들어 있나

| 탭 | 내용 |
| --- | --- |
| **오늘** | 우드·크림 히어로 배너(날짜·제목·전체 개수) · **배너 안 목표 달성바**(오늘 n/전체, 진행 스트립, %·밀린 개수, 남은 할일) · **4탭 `전체 · 매일 · 주간 · 월간`** · 카테고리 칩 필터 · 카테고리별 접기/펼치기 + 바로 **＋ 추가** · **오늘/밀린 일 점 표시** · 상태 배지(완료 · 오늘 · D-1 · n일 지남 · 이번 달) |
| **매일** | 매일 루틴만 모아 보기 (자정에 체크 새로 시작) |
| **주간** | 주간 루틴 + 이번 주에 돌아오는 주기 살림 |
| **월간** | 월간 루틴을 **1~4주차 · 마지막주 · 매주**로 나눠서. 살림 추가·수정 때 주차를 복수 선택할 수 있음 |
| **달력 · 통계** | 월간 완료 달력(카테고리 색 점, 날짜를 누르면 그날 완료 목록) · 루틴별 달성 점 그리드(매일/주간/월간, 기간 이동) |
| **연동 · 설정** | **가족 공유(Supabase)** — URL·anon key·방 코드만 넣으면 부부가 같은 살림을 함께 씀 · **루틴 관리**(카테고리·살림 추가/이름 변경/순서/삭제) · Base64 수동 백업 · 데이터 초기화 |

**터치 드래그 앤 드롭** — `전체` 탭에서 행 오른쪽 손잡이(⠿)를 잡고 끌면 순서가 바뀌고,
다른 카테고리 영역에 놓으면 그 카테고리로 옮겨집니다. (iPhone Safari 터치·마우스 모두 동작)

**새 달 자동 초기화** — 체크는 `history`(완료 날짜)에서 계산합니다. 매일 체크는 자정에, 주간은 월요일에,
월간은 새 달이 되면 자동으로 풀리고 주차 배치는 그대로 남습니다.

- 항목을 누르면 상세 시트: 이름 · 카테고리 · 루틴 종류(매일/주간/월간) · 월간 주차 · 주기(일) · 살림 방법 메모 · 완료 기록(날짜별 추가/삭제)
- 기본 데이터: **카테고리 5개 · 살림 22개** (기존 웹앱 18개 + 월간 4개, id `c1~c5` / `h1~h22`)
- 로컬 저장 키: `home-routine-v1` (기존 웹앱과 같은 구조), 공유 설정 키: `home-routine-share`
- 기존 데이터 호환: `localStorage` 기록·Base64 백업·Supabase 공유 구조를 그대로 읽습니다.
  예전 데이터에 없는 `monthlyWeeks`·`daily/weekend/monthly` 값은 첫 실행 때 안전하게 채웁니다(1일 주기 → 매일 루틴).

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

Headless Chromium(390×844, DSF 2, iPhone UA)에서 Playwright 로 실제 조작하며 확인했습니다.

- F-3 v4 시안과 **주요 수치 일치**: 배너 184px · 제목 블록 top 52 · 목표바 top 107(높이 42) · 4탭 top 200 ·
  칩 top 234 · 카테고리 밴드 50.9px · 행 50px · 하단 내비 70px · 배경 `#FAF8F4` · 타이틀 22px/800 · 행 13.3px/600
- 4탭(전체·매일·주간·월간) 전환, 카테고리 필터, 카테고리 접기/펼치기, 항목 토글
- 살림 추가(월간 루틴 + 3주차 지정 → 월간 탭 3주차에 반영), 카테고리 시트에서 순서 변경·이름 변경
- **터치 드래그**(순서 변경·다른 카테고리로 이동) — 포인터/터치 이벤트 모두 확인
- 달력 날짜 시트, 통계 종류 전환(매일/주간/월간), 설정의 백업 내보내기·가져오기
- 예전 형식 데이터(`monthlyWeeks` 없음, 플래그 없는 1일 주기 항목)를 넣고 열었을 때 빈 화면 없이 이어지고 자동 전환
- 서비스 워커 등록·캐시(`salim-routine-2026-12-01-f3v4`)와 오프라인 재방문
- **콘솔 오류 0, 가로 넘침 0** (전 탭 + 시트 열린 상태)

## 6. 파일

```
index.html               ← 화면·로직 (단일 파일)
manifest.json            ← 앱 이름·아이콘·테마(#FAF8F4)
sw.js                    ← 오프라인 캐시 (버전 올리면 예전 캐시 자동 삭제)
icon-512.png             ← 살림루틴 2번 아이콘 (512)
icon-192.png             ← (192)
apple-touch-icon.png     ← (180)
icon-maskable-512.png    ← 마스커블용 (여백 확보)
assets/hero-f-wide.jpg   ← 히어로 배너 이미지
assets/fonts/*.woff2     ← Pretendard 5종
README.md
```

# js-todo (정석 님 할 일 & 실행 보드) — AI 인수인계 문서

> 이 문서는 똘똘이(Pickle)를 쓸 수 없는 비상 상황에서도 다른 코딩 AI(Claude Code · Codex · Cursor 등)가 **이 파일 1장만 읽고** 구조·규칙·배포·금지구역·미결 바통을 오해 없이 이어받도록 만든 인수인계서입니다.
> **1~7장만 읽으면 바로 작업할 수 있고**, 8장 이후는 기존 README와 저장소 밖 도구 정보를 보존한 부록입니다. (최초 작성 2026-12-21 · 마지막 확인일 2026-12-21)

## 1. 한눈에 보기 (Overview)

| 항목 | 내용 |
|---|---|
| 프로젝트명 | **js-todo — 정석 님 할 일 & 실행 보드** (`<title>`: "정석 님 할 일 & 실행 보드") |
| 목적 | 개인용 **PIN 잠금** 웹 To-Do·보고서 모음·업무일지 보드. 할 일(1~4단계 로드맵)을 추가·수정·완료 체크하고, 보고서 15개(6섹터)와 인수인계형 업무일지를 한 화면에서 봄 |
| 라이브 URL | **https://nowave1004.github.io/js-todo/** (2026-12-21 HTTP 200 확인) |
| 저장소 | https://github.com/nowave1004/js-todo · 로컬 `work/js-todo/` · `main` / 루트 배포 |
| 호스팅 | GitHub Pages 정적 배포. **빌드 단계 없음** — `index.html` 한 파일이 그대로 사이트 |
| 데이터 | Supabase `todo_items` 테이블 + RPC 4개(`todo_list` · `todo_upsert` · `todo_toggle` · `todo_delete`)로 읽고 씀. PIN 확인·권한 판단은 Supabase 함수(RPC) 안에서 함. PIN 원문은 페이지 코드에 없음 |
| 현재 상태 | 사용 중인 비공개 개인 보드(PIN 잠금). 2026-12-21 기준 **38개 항목 · 완료 4개**(안내 문구·업무일지 데이터 기준) · 보고서 15개·6섹터 · 업무일지 2프로젝트(`나·루터`, `시뮬레이터`, 2026-12-11~12-20) |
| 마지막 커밋 | **`8ad0d2e`** (2026-12-21, "경상남도 뉴미디어 프렌즈 지원 검토·접수 항목 추가에 맞춰 안내 문구 38개 항목으로 갱신") |
| 복원점 태그 | **`safe-20261221-readme`** (`8ad0d2e`, 이 README 개편 직전 · 이 저장소의 **첫 태그**) |
| 기준 확인일 | **2026-12-21** |

- 저장소 밖 작업공간에 이 보드를 다루는 도구·원본 문서가 있습니다: `work/js-todo-tools/`(검증 스크립트·파싱 스크립트·전후 JSON 스냅샷), `documents/업무일지-나루터.md`·`documents/업무일지-시뮬레이터.md`(업무일지 원본), `documents/수정-메모장.md`(대기 중 수정사항), `apps/js-todo-checklist/index.html`(피클 미니앱 사본).
- 이 보드는 정석 님이 음성으로 지시 → 똘똘이가 대화 중 대신 갱신하는 일이 잦습니다. 화면의 카운트·안내 문구는 데이터가 바뀌면 함께 갱신해야 합니다.

## 2. 디렉터리 및 파일 지도 (File Map)

### 2.1 저장소 안 (배포 대상 · 이게 전부)

| 경로 | 역할 (검증된 사실) |
|---|---|
| `index.html` | **앱 전체가 들어 있는 단일 파일** (약 1,384줄 · 166KB). 인라인 CSS(디자인 토큰 `--brand:#3b6ef6` 등), 잠금 화면(`#lockView` · `#pinForm` · `#pinInput` · `#pinBtn` "입장하기" · `#pinErr`), 보드(`#boardView`, 잠금 해제 전 숨김), 상태 스탬프(`#stamp`), 진행 막대·진행 힌트(`#bar` · `#progText` · `#progHint`), 탭 바(`#tabs`), 필터 힌트(`#filterHint`), 완료 숨기기(`#hideDone`), 목록(`#list`), 빈 상태(`#empty`), 토스트(`#toast`), 할 일 추가 폼(`#addForm` · `#addTitle` · `#addDetail` · `#addCat` · `#btnAddSave` · `#btnAddCancel`), 버튼 `🔄 새로고침`(`#btnRefresh`) · `🔒 잠금`(`#btnLock`) · `+ 새 할 일 추가`(`#btnAddToggle`), 보고서 모음(`#reportsRoot`), 업무일지(`#worklogRoot` · `#wlBody`) |
| `index.html` 내 데이터 블록 | `<!-- WORKLOG_DATA_START -->` ~ `<!-- WORKLOG_DATA_END -->` 사이에 `<script>window.WORKLOG_DATA = {…}</script>` — 업무일지 데이터. **이 표식 사이만** 파싱 스크립트가 갱신함 |
| `index.html` 내 설정 | Supabase 접속 설정(`SUPABASE_URL` · `SUPABASE_KEY` — 공개(publishable) 키, 권한은 RPC가 PIN으로 판단)이 페이지 코드에 포함. **값은 비밀처럼 다루지 않더라도 README·커밋·보고서에 복사하지 않음** (5장) |
| `.gitignore` | `roadmap_update.py` |
| `README.md` | 이 AI 인수인계 문서 |

### 2.2 저장소 밖 (배포되지 않음 · 참고용)

| 경로 | 역할 |
|---|---|
| `work/js-todo-tools/worklog_parse_2026-12-20.py` | 최신 업무일지 파서 — `documents/업무일지-*.md` 2개를 구조화해 웹(`work/js-todo/index.html`)·미니앱(`apps/js-todo-checklist/index.html`)의 `WORKLOG_DATA` 블록만 갱신. 같은 계열의 날짜별 이전 사본(`worklog_parse_2026-12-18.py`, `2026-12-19.py`)이 있음 |
| `work/js-todo-tools/verify_gnfriends_2026-12-21.py` | 최신 Playwright 검증 스크립트 (라이브 390×844 + 미니앱). `TODO_PIN` 환경변수로 PIN을 주입해 `#pinInput`→`#pinBtn` 로그인 후 38개 카드·신규 항목·업무일지 등을 확인 |
| `work/js-todo-tools/before-*.json` · `after-*.json` | Supabase `todo_items` 전후 스냅샷 (2026-12-17~12-21, 2026-12-21 최신 `after-gnfriends-2026-12-21.json` 38개) |
| `work/js-todo-tools/wl_verify_*` | 업무일지 표시 검증 스크립트·로그 |
| `documents/업무일지-나루터.md` · `documents/업무일지-시뮬레이터.md` | 업무일지 원본 원고 (`WORKLOG_DATA`의 `source`) |
| `documents/수정-메모장.md` | 대기 중 수정사항·미결 바통 |
| `apps/js-todo-checklist/index.html` | 피클 미니앱 사본 (같은 데이터 블록 동기화 대상, 저장소 밖) |

## 3. 실행 · 수정 · 배포 방법 (Build & Deploy)

### 3.1 로컬 미리보기
```bash
cd work/js-todo
python3 -m http.server 8777 --bind 127.0.0.1
# 브라우저: http://127.0.0.1:8777/index.html  (PC는 오른쪽 360~520px 폭이 의도된 레이아웃, 모바일은 화면 폭에 맞춤)
```
- 처음 열면 PIN 입력창이 나옵니다. **PIN은 정석 님만 알고 있으므로 AI가 추측·우회·변경하지 않습니다.** 사용자에게 요청할 일이 생기면 5장 참조.
- 데이터 읽기·쓰기는 Supabase RPC(인터넷 필요)로 동작합니다. 로컬 파일이어도 RPC는 원격 Supabase로 나갑니다.

### 3.2 수정 순서 (표준)
1. (사용자 승인 `ㄱㄱㄱㄱ` 확인 — 4.1 참조)
2. **복원점 태그 먼저**: `git tag -a safe-YYYYMMDD-N -m "복원점: <설명> (<직전 short>)"` → 작업 후 `git push origin --tags`
3. 한 주제씩 `index.html` 수정 (단일 파일이므로 CSS·JS·데이터 블록이 섞여 있음 — `WORKLOG_DATA_START`/`END` 사이와 Supabase 설정 줄은 되도록 손으로 건드리지 않음)
4. 커밋 (한국어, 주로 `docs:`/`fix:`/`feat:`, 예: `docs: 12/21 업무일지 반영 …`) → 배포:
```bash
git push origin main
git push origin --tags
```
5. GitHub Pages 반영(수십 초~1분) 후 라이브 확인: `curl -s -o /dev/null -w '%{http_code}' https://nowave1004.github.io/js-todo/` → 200.
   - 데이터 변경이면 `work/js-todo-tools/`의 최신 `before/after` 스냅샷 규칙을 참고하고, 화면 카운트·안내 문구(예: "38개 항목")를 실제 개수와 대조합니다.
   - 화면 회귀 검증은 `work/js-todo-tools/verify_*.py`(Playwright, `TODO_PIN` 환경변수 필요)를 사용합니다. 검증 결과(number PASS/FAIL)를 보고에 적습니다.

### 3.3 업무일지 데이터 갱신 절차
```bash
# 1) documents/업무일지-나루터.md · documents/업무일지-시뮬레이터.md 갱신 (사용자 승인 후)
# 2) 파싱 스크립트 실행 — work/js-todo/index.html 및 미니앱의 WORKLOG_DATA 블록만 갱신됨
python3 work/js-todo-tools/worklog_parse_2026-12-20.py
```
- 최신 파서 파일명은 날짜별 사본(`worklog_parse_YYYY-MM-DD.py`)입니다. 새 날짜용이 없으면 최신본을 복사해 날짜만 바꿔 쓰는 관례입니다.
- `WORKLOG_DATA` 메타(2026-12-21 확인): `updated: 2026-12-20`, `period: 2026-12-11 ~ 2026-12-20`, `order: ['naruteo','sim']`, 각 프로젝트 `days` 10일(최신 날짜가 위).

### 3.4 복원점 롤백 (사용자가 "롤백해!" 라고 할 때)
```bash
# 예: 이 README 개편 직전으로 되돌리기
git reset --hard safe-20261221-readme
git push --force-with-lease origin main
```
- `--force-with-lease` 푸시는 **사용자 승인(`ㄱㄱㄱㄱ`) 후에만** 실행하고, 실행 전후 커밋·태그를 보고합니다.
- 이 저장소는 과거에 태그가 없었고 `safe-20261221-readme`가 첫 태그입니다. 이후 모든 변경 전에도 `safe-YYYYMMDD-N`을 먼저 만듭니다.

## 4. 프로젝트 핵심 규칙 및 제약 (Invariants & Design Rules)

### 4.1 작업 수칙 — `[코드명: 에피타이져]` (최우선)
① 샘플·시안 확인 완료 → ② **사용자의 `ㄱㄱㄱㄱ` 실행 명령 확인** → ③ 문서·금지 구역 숙지 → ④ **복원점(`safe-YYYYMMDD-N`) 먼저** 생성 · **한 주제씩** 수정 → ⑤ 이전 단계 연결 확인 · 콘솔 에러 0건 · 전 항목 회귀 검증.
- 사용자가 말로 논의·컨펌만 한 사항은 **실행 대기**입니다. `ㄱㄱㄱㄱ` 없이 먼저 실행하지 마세요.
- 이 보드는 사용자의 **개인 운영 도구**입니다. 항목 추가·수정·삭제·완료 체크는 사용자의 지시가 있을 때만 하고, 임의로 정리·삭제하지 않습니다.

### 4.2 모바일 최우선·레이아웃 기준
- 모바일(360~390px) 화면 폭에 맞춰지고, PC(넓은 화면)에서는 보드를 **오른쪽에 붙여 폭 360~520px**(`.board` max-width 520px급)로 쓰며 왼쪽에 안내 패널이 보입니다.
- 한국어 줄바꿈 **`word-break: keep-all`**, `text-wrap: balance`(제목), 터치 타깃 44px급, `viewport-fit=cover`·`100dvh` 사용.
- 390×844 모바일 검증 기준. 가로 넘침·겹침 0, 콘솔 에러 0.
- 주 색: `--bg:#eef2f8` · `--brand:#3b6ef6` · `--ok:#10b981` · `--danger:#ef4444`. 폰트: Pretendard 계열 → Apple SD Gothic Neo → Malgun Gothic → Noto Sans KR → system-ui.

### 4.3 기능 불변식 (현재 동작 — 깨면 회귀)
- **잠금 화면**: PIN 입력(`#pinInput`) → `입장하기`(`#pinBtn`). 틀리면 `#pinErr` 안내. 성공하면 `sessionStorage` 키 **`js_todo_pin_v1`** 에 PIN을 임시 보관해 같은 탭 새로고침에도 잠금이 유지됨. `🔒 잠금`은 `sessionStorage`의 PIN을 지우고 즉시 잠금 화면으로.
- **인증 실패 처리**: RPC가 `unauthorized`를 돌려주면 저장된 PIN을 지우고 잠금 화면으로 되돌림("로그인이 풀렸어요. 잠금 후 다시 입장해 주세요." / "다시 로그인해 주세요.").
- **탭 구조**: `전체` · `📚 보고서 모음`(개수 표시) · `📒 업무일지` · 카테고리 칩들. 카테고리는 기본 4단계 `STAGE_CATEGORIES` = `1단계 뼈대·재료`, `2단계 커뮤니티·법`, `3단계 홍보·유입`, `4단계 수익화` 이고, 항목에 다른 카테고리가 있으면 `syncCategories()`가 자동으로 뒤에 붙입니다(예: `쇼츠·릴스`, `카페·당근`, `QR 스티커`, `사업·기타`). 각 칩에 항목 수 표시.
- **완료 숨기기**(`#hideDone`), **항목 펼치기**(상세 내용 줄바꿈 보존, 안의 주소는 클릭 가능), **추가·수정·삭제·완료 체크**(완료 항목은 취소선으로 아래로 정렬), **📋 문구 복사**(상세 내용 그대로 복사), **🔄 새로고침**(최신 목록 재조회).
- **보고서 모음**: `REPORTS` 15개를 `REPORT_SECTORS` 6개 섹터(`delivery 🛵 배달·수입`, `megahit 🚀 메가히트·시뮬레이터`, `junseong ⚾ 준성 군`, `home 🏠 집·서류`, `money 💰 돈·생활`, `bike 🏍 90바이크`)로 묶어 보여 줌. `↔` 버튼으로 섹터 순서를 옮기며 그 순서는 브라우저 `localStorage`의 `report_cat_*` 키에 저장. 각 보고서는 제목·한 줄 설명·날짜·`path`(작업공간 문서 경로)를 표시하며, **문서 파일 자체는 저장소에 포함되지 않음**.
- **업무일지**: `나·루터` / `시뮬레이터` 프로젝트 버튼으로 전환. 최신 날짜가 위인 아코디언 카드, 모두 펼치기. 데이터는 `window.WORKLOG_DATA` (4.4).
- **상단 로드맵 안내 문구**: "정석 님의 1~4단계 실행 로드맵 — 뼈대 → 커뮤니티·법 → 홍보·유입 → 수익화, **38개 항목**. 정석 님 / 똘똘이 역할을 항목 앞에 표시". 데이터 개수가 바뀌면 이 문구도 함께 갱신하는 관례(최근 커밋들이 그렇게 함).

### 4.4 업무일지 정합성 (`documents/업무일지-*.md`와 일치)
- `WORKLOG_DATA`는 `documents/업무일지-나루터.md`·`documents/업무일지-시뮬레이터.md`를 파서로 구조화한 결과입니다. **원본 문서와 다른 내용을 손으로 넣지 않습니다.**
- `WORKLOG_DATA` 블록은 `<!-- WORKLOG_DATA_START -->` ~ `<!-- WORKLOG_DATA_END -->` 사이에만 있고, 갱신은 파서 스크립트로 합니다. 블록을 지우거나 표식을 바꾸지 않습니다.
- 현재 메타: `updated: 2026-12-20`, `period: 2026-12-11 ~ 2026-12-20`, `order: ['naruteo', 'sim']`. 각 프로젝트의 `days`는 10일치이며 최신 날짜(2026-12-20)가 맨 위.
- 일별 일지 운영 규칙(원본 문서): 매일 23:59 그날 일지 초안(간략본)을 정석 님께 보고 → 승인 후 저장. 작업 없는 날은 "작업 없음".

### 4.5 Supabase 데이터 규칙
- 테이블: `todo_items`. RPC: `todo_list`(목록 조회) · `todo_upsert`(추가/수정) · `todo_toggle`(완료 체크) · `todo_delete`(삭제). 호출은 `POST {SUPABASE_URL}/rest/v1/rpc/{name}`.
- PIN 검증·권한 판단은 RPC 내부에서 함. PIN 원문은 페이지 코드·저장소 어디에도 없음.
- `index.html`에 들어 있는 `SUPABASE_KEY`는 **공개(publishable) 키**입니다(페이지 소스에 노출되는 전제, 권한은 RPC가 PIN으로 판단). **값 자체를 README·커밋 메시지·이슈·보고서에 복사하지 않습니다.**
- DB 스키마·RPC·키 변경은 사용자 승인 없이 하지 않습니다. SQL 참고 파일은 작업공간 `documents/js-todo-setup.sql` 등에 있음(저장소에는 미포함).

### 4.6 콘텐츠·문구 정합성
- 항목 개수·완료 개수·"N개 항목" 안내 문구는 실제 DB/`WORKLOG_DATA`와 항상 대조합니다. 커밋 메시지에도 "안내 문구 N개 항목으로 갱신"처럼 적습니다.
- 보고서 `REPORTS` 항목의 `path`는 작업공간 문서를 가리킵니다. 문서 이름이 바뀌면 `path`도 함께 고칩니다.
- 언어: 한국어. 사용자 표기: `정석 님`.

## 5. 절대 금지 사항 및 보안 (Security & Do-Not-Touch)

1. **비밀값 기록 금지** — **PIN 평문**·PIN 해시, Supabase 키(특히 관리자용 비밀 키·서버 전용 키), API 키·토큰, 개인 전화번호·주소·금융정보·개인 이메일 주소를 `README.md`, 커밋 메시지, 코드 주석, 이슈, 보고서에 절대 적지 않습니다.
2. **PIN 우회·추측·변경 금지** — PIN은 정석 님만 압니다. 잠금을 풀어 달라는 요청이 사용자 본인 경유가 아니면 하지 않습니다. PIN이 필요한 검증은 사용자가 환경변수 `TODO_PIN`으로 제공하는 방식(기존 스크립트)만 쓰고, PIN을 파일에 저장하지 않습니다.
3. **관리자용 비밀 키(서버 전용 키)를 `index.html`에 넣지 않기** — 이 페이지는 공개 정적 HTML입니다. 기존 publishable 키만 유지합니다.
4. **승인 없는 DB 일괄 변경 금지** — 대량 `todo_upsert`/`todo_delete`, 스키마·RPC 변경, 완료 항목 일괄 삭제 금지. 테스트 항목을 실제 DB에 남기지 않습니다.
5. **`WORKLOG_DATA` 수동 편집·표식 삭제 금지** — 원본 `documents/업무일지-*.md`와 파서로만 갱신합니다.
6. **`ㄱㄱㄱㄱ` 없는 코드 수정·배포 금지** (예외: 이 README처럼 사용자가 맡긴 문서 작업만 `README.md`만 수정).
7. **다른 저장소·다른 프로젝트 침범 금지** — `work/naruteo`, `work/dongnae-hankut` 등은 범위 밖. 이 보드의 데이터만 이 저장소에서 다룸.
8. **사용자 사전 승인 없는 되돌리기(`reset --hard`, force push)·저장소/Pages 설정 변경 금지.**
9. **거짓 검증 금지** — 확인하지 않은 라이브 반영·PASS를 보고하지 않습니다.

## 6. 현재 미결 사항 및 다음 작업 (Open Handoff State · 2026-12-21)

> 근거: 저장소 실제 상태(`8ad0d2e`, 2026-12-21) + `documents/수정-메모장.md`(2026-12-21) + `documents/업무일지-나루터.md`(2026-12-20). 추측 항목 없음.

| # | 상태 | 항목 | 다음 한 걸음 |
|---|---|---|---|
| 1 | ✅ 완료(이 커밋) | AI 인수인계 `README.md` 개편 — 복원점 `safe-20261221-readme`(`8ad0d2e`) | — |
| 2 | 💬 논의 예정(12/22) | **`나루TR` 0원 핸들 선점** — `@narutr` / 대안 `@narutr_kr`, 전용 계정(이메일) 통일. **선점은 8곳 전부, 실제 업로드는 유튜브 쇼츠·인스타·네이버 블로그 3곳 집중**, **사이트맵 제출(네이버·구글)은 `narouter.kr` 잠금 해제(오픈 베타) 이후로 보류** | 사용자와 12/22 논의 |
| 3 | ⏳ 대기(업무일지 바통) | `id 46~55` 브랜드·상표·법적 방어 10개 항목 **단계별 점검** (`@narutr` 핸들 선점·`KIPRIS` 선행상표 조회 등) | 각 단계 전환 시 대조 |
| 4 | ⏳ 대기(12-17 요청 미반영) | **완료 항목 삭제·단계별 정리** | 6장 5번과 함께 처리 |
| 5 | ⚠️ 권고(미반영) | **PIN 교체 권고** (업무일지 12-16 기록: 비밀 관리 주의) | 사용자 승인 후 별도 절차 — PIN 값은 어디에도 기록하지 않음 |
| 6 | ⏳ 참고 | 12-21 최신 커밋은 "안내 문구 38개 항목으로 갱신"만 변경. `WORKLOG_DATA`의 `updated`는 2026-12-20(업무일지 원본 기준) | 12-21 업무일지 작성·승인 후 파서 재실행 |
| 7 | 📌 상태 | 2026-12-21 기준 DB **38개 항목 · 완료 4개**(스냅샷 `after-gnfriends-2026-12-21.json`·페이지 안내 문구 기준). 보고서 15개·6섹터. 업무일지 `나·루터`·`시뮬레이터` 각 10일치(12-11~12-20) | — |

- 라이브 상태: 2026-12-21 `curl https://nowave1004.github.io/js-todo/` → **HTTP 200** (166,242 bytes, 원격 `main` = `8ad0d2e`).
- 저장소 밖 후속 도구: `work/js-todo-tools/` (최신 검증 `verify_gnfriends_2026-12-21.py`, 최신 파서 `worklog_parse_2026-12-20.py`).

## 7. 타 AI 첫 지시문 예시 (Quick-Start Prompt for Any AI)

아래 3~5줄을 `Claude Code` · `Codex` · `Cursor` 등에 그대로 붙여 넣으면 됩니다.

```text
너는 이 저장소(js-todo / nowave1004/js-todo, 로컬 work/js-todo)의 새 담당 AI다. 먼저 README.md 1~7장을 끝까지 읽고 구조·규칙·금지구역·미결 바통을 요약해 나에게 보여 줘.
이 앱은 index.html 단일 파일(PIN 잠금, Supabase RPC todo_list/todo_upsert/todo_toggle/todo_delete, 업무일지 WORKLOG_DATA 블록)로 동작하며 빌드 단계는 없다.
작업 수칙 [코드명: 에피타이져]: 실행 전 복원점 태그 safe-YYYYMMDD-N 먼저 → 한 주제씩 수정 → 콘솔 0·회귀 검증 → main 푸시 후 라이브 HTTP 200과 화면 확인. 내가 "ㄱㄱㄱㄱ"이라고 하기 전에는 코드·데이터를 절대 수정하지 마.
절대 금지: PIN·Supabase 키·개인정보를 README/커밋에 쓰기, PIN 우회·변경, WORKLOG_DATA 표식·내용 수동 편집(원본 documents/업무일지-*.md와 파서로만), 승인 없는 DB 일괄 변경·완료 항목 삭제.
수정이 필요하면 변경 파일·이유·영향 범위·검증 계획을 먼저 제안하고, 내 승인("ㄱㄱㄱㄱ") 후 main에 배포하고 라이브에서 검증해 보고해.
```

---

## 부록 A. 기존 README 보존 (초기 기능 설명)

개인용 PIN 잠금 웹 To-Do 페이지입니다. `index.html` 한 파일로 동작하며, 데이터는 Supabase의 `todo_items` 테이블에 저장됩니다.

### A.1 쓰는 법

- 주소: https://nowave1004.github.io/js-todo/
- 처음 열면 비밀번호(PIN) 입력창이 나옵니다. PIN은 보드를 만든 사람만 알고 있습니다.
- PC에서는 브라우저 창을 화면 오른쪽에 붙여 폭 360~520px로 쓰면 딱 맞습니다. 휴대폰에서는 화면 폭에 맞춰집니다.

### A.2 기능 (초기 목록 · 현재는 4.3의 항목이 전체)

- 카테고리 필터(전체 · 쇼츠·릴스 · 카페·당근 · QR 스티커 · 사업·기타 — 현재는 4개 단계 카테고리 + 항목에 따라 자동 추가되는 카테고리), 완료 숨기기
- 항목 펼치면 상세 내용이 줄바꿈 그대로 보이고, 안에 있는 주소는 바로 눌러 열립니다
- 항목 추가 · 수정 · 삭제, 완료 체크(완료 항목은 취소선으로 아래로 정렬)
- `🔄 새로고침` — 다른 곳에서 항목을 추가·수정한 뒤 최신 목록을 당겨 옵니다
- `🔒 잠금` — 바로 잠급니다. 같은 탭에서 새로고침해도 잠금은 유지됩니다
- `📋 문구 복사` — 상세 내용(예시 문구·링크)을 그대로 복사합니다
- `📚 보고서 모음` — 보고서 15개를 6개 섹터로 묶어 보고, `↔` 버튼으로 섹터를 옮깁니다(브라우저 `localStorage`의 `report_cat_*` 키에 저장)
- `📒 업무일지` — `나·루터` / `시뮬레이터` 프로젝트 버튼으로 전환해 보는 인수인계형 업무일지(최신 날짜가 위, 아코디언 카드). 내용은 `documents/업무일지-나루터.md`·`documents/업무일지-시뮬레이터.md`를 `work/js-todo-tools/worklog_parse_YYYY-MM-DD.py`(최신 `worklog_parse_2026-12-20.py`)로 구조화해 `window.WORKLOG_DATA`로 탑재합니다(같은 스크립트를 다시 돌리면 웹·미니앱 HTML의 데이터 블록만 갱신됨).

### A.3 데이터 (기존 README 표)

| RPC | 용도 |
|---|---|
| `todo_list` | 목록 조회 |
| `todo_upsert` | 추가/수정 |
| `todo_toggle` | 완료 체크 |
| `todo_delete` | 삭제 |

PIN은 페이지 코드에 들어 있지 않습니다. PIN 확인과 권한 판단은 모두 Supabase 함수(RPC) 안에서 합니다.

---

*이 README는 2026-12-21 `[코드명: 에피타이져]` 수칙에 따라 복원점 `safe-20261221-readme`(`8ad0d2e`) 생성 후 기존 README 내용을 전부 보존하며 재구성했습니다. 코드 파일은 변경하지 않았습니다.*

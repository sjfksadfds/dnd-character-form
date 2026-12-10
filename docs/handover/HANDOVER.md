# 「던전&드래곤 도우미」(moheom-gaeseol) 인수인계 문서

작성 2026-10-24 (KST). 표시 ⚠️미확인 = 이번 작성 때 직접 확인하지 못한 항목.

## 1. 목적과 사용자
- D&D 2024(PHB 2024) 규칙으로 캐릭터를 만들고 세션을 진행하는 한국어 웹앱(폰 우선, PC·태블릿 대응).
- **가정용·지인용이며 판매하지 않음.** PHB 2024 전체 내용을 한국어로 의역해 넣음(SRD 5.2 범위 밖 내용 포함).
- 사용자: 대표님(소유자)과 팀원(플레이어·던전마스터). 팀 단위(기본: 테스트 팀, 잠실 TRPG 팀).
- 저장소 내부 이름은 「모험 개설」(README), 사용자에게 보이는 이름은 「던전&드래곤 도우미」(`src/domain/app-name.ts`).

## 2. 기술 스택 (package.json 확인)
- Next.js 16.3.5 (App Router, standalone 출력), React 19.2.8, TypeScript 5, Tailwind CSS 4, radix slot, lucide-react.
- DB: Node 내장 SQLite(`src/server/db.ts`), 파일 `MOHEOM_DB`(로컬 `data/moheom.sqlite`, Fly `/data/moheom.sqlite`).
- 푸시: `web-push`(VAPID). 메일: Brevo API(`src/server/mailer.ts`). 비밀번호: scrypt 해시.
- 테스트: `tsx --test --test-concurrency=1 …`(node:test). 배포: Fly.io(Dockerfile, nrt 리전).

## 3. 디렉터리 지도
| 경로 | 내용 |
|---|---|
| `src/app/` | 라우트: admin, adventures(+`[id]/dm`, `[id]/play`), inventory, login, signup, forgot-password, reset-password, rules, schedules, settings, sheet, shop, team(s), write, `api/*` |
| `src/app/api/` | ability-rolls, account, admin(game-terms, goods, lore, members, spells, weapons …), adventures, auth(login/logout/password-reset/session/signup/team), characters, homebrew, push(key/subscription/test), rules/search, schedules, teams |
| `src/domain/` | 순수 규칙 로직(+ `*.test.ts`): rules, spells, spell-slots, spell-scaling, cantrip-attacks(.ts/-rows/-edit), economy, haggle, adventure-shop, equip, rest, level-up, game-clock, day-weather, schedule, push, links, lore, transfer, stash … |
| `src/server/` | DB 접근·HTTP 처리: db.ts(스키마/마이그레이션), accounts, session, password(-reset), mailer, push, schedules, adventures, adventure-shops, shop-haggles, whispers, homebrew, *-overrides, teams/team-*, rate-limit … |
| `src/features/` | 화면 컴포넌트: admin, adventures(+play), auth, economy, homebrew, layout, library(홈), links, rules, schedules, settings, sheet, teams, terms, theme, wizard |
| `src/data/` | 클라이언트 저장/데이터: economy, adventure-shops, whispers, storage, use-drafts, theme-boot, display-preferences, `rules/`(src 원문, `generated/` 생성 TS, `srd-spells.json`) |
| `scripts/` | gen-rules.ts, gen-link-keys.ts, gen-link-seeds.ts, link-corpus.ts, rule-directives.ts (규칙 데이터 생성) |
| 루트 | Dockerfile, docker-entrypoint.sh, fly.toml(TEST), fly.prod.toml(PROD), AGENTS.md, CLAUDE.md, README.md(기능 상세 명세), verify-*.mjs |

## 4. 주요 DB 테이블 (db.ts의 CREATE TABLE)
users, teams, sessions, characters, character_wallets, character_items, character_portraits, character_full_body_images, adventures, adventure_members, adventure_shops, adventure_shop_goods, shop_haggles, shop_haggle_offers, homebrew_items, term/spell/good/weapon/lore/game_term_overrides, link_name_history, link_ignores, adventure_schedules, calendar_feed_tokens, notification_settings, push_subscriptions, push_reminder_log, password_reset_tokens, review_status, dm_whispers, adventure_stash_items/wallets, ability_score_rolls, play_logs, session_events, transfer_requests, team_dungeon_masters, team_managers, team_join_unlocks, adventure_day_weather, schema_flags.
- 원칙: 마이그레이션은 **열/표 추가만**, 기존 행 삭제 금지(`schema_flags`로 1회성 처리).

## 5. 주요 기능 (상세 동작은 README.md 참고)
- **캐릭터 생성 위저드**: 직업→기원(종족·배경·언어)→능력치(표준 배열/점수 구매/4d6)→기술·주문·장비·기원 재능→성향. 1–20레벨, 하위 직업은 3레벨 레벨업 때.
- **캐릭터 시트**(`deriveSheet`), 초상화/전신 사진, 프로필.
- **세션 시트**(`/adventures/[id]/play`): HP, 상태, 주문 칸 ◀▶, 횟수 특성(`play_resources`), 레벨업 버튼, 휴식/본거지 창고, 양도 요청, 동료.
- **세션 진행(DM 화면)** `/adventures/[id]/dm`: 접속 표시(4초 심박/20초 오프라인), 지급·일괄지급·나누기, 로그, 날씨(d20 3축), 모험 내 시각, 휴식 모드, 상점 관리, 귓속말(dm_whispers).
- **상점/흥정**: 기본상점(모험 미참여 캐릭터), 모험 상점(DM이 생성·개폐, 매입 예산), 흥정(shop_haggles/offers). 판매가는 정가 절반.
- **DM 스크린**/던전마스터 자격(team_dungeon_masters), 모험 생성·모집완료.
- **홈브루 아이템**(homebrew_items, 기본 아이템 기반, 희귀도).
- **주문 편집(관리자)**: spell_overrides. 캔트립 피해 편집기 **P-235/P-246**(`src/domain/cantrip-attacks.ts`, `cantrip-attack-edit.ts`, `features/admin/cantrip-attack-fields`).
- **레벨별 주문 칸 P-234**(`src/domain/spell-slots.ts`, `server/spell-slots-session.test.ts`).
- **일정/캘린더**(adventure_schedules, calendar_feed_tokens, schedule-calendar).
- **웹 푸시**(push_subscriptions, push_reminder_log, VAPID, 알림 설정, 종 아이콘). `MOHEOM_DISABLE_SCHEDULER`로 스케줄러 끔.
- **비밀번호 재설정 메일**(password_reset_tokens, Brevo). **개인 Gmail을 앱 메일에 쓰지 말 것.**
- **규칙 위키**(`/rules`, SRD 5.2 기반 + 용어 링크/자동 링크).
- **팀 관리자 허브**(team_managers, 가입 비밀번호, 추방, 관리자 지정, 팀 삭제).
- 설정: 단위(피트·파운드/미터), 라이트/다크 테마.

## 6. 로컬 실행·테스트
```bash
export PATH=$HOME/node22/bin:$PATH   # Node 22
cd /workspace/moheom-gaeseol   # 라이브 트리(정본)
npm ci
npm run dev        # http://localhost:47231
npm test           # 전체 테스트 (package.json의 test 목록, 직렬)
npm run build && npm start
```
- 새 테스트 파일은 package.json `test` 스크립트 목록에 직접 추가해야 실행됨.
- 환경변수: APP_BASE_URL, BREVO_API_KEY, MAIL_FROM, MAIL_FROM_NAME, MOHEOM_DB, MOHEOM_DISABLE_SCHEDULER, VAPID_PUBLIC_KEY, VAPID_PRIVATE_KEY, VAPID_SUBJECT.

## 7. 환경
| | TEST | PROD |
|---|---|---|
| URL | https://moheom-gaeseol.fly.dev | https://moheom-app.fly.dev |
| Fly 앱 | moheom-gaeseol | moheom-app |
| 설정 | fly.toml | fly.prod.toml |
| 버전 | v181 | v16 (= TEST v175 코드) |
- 둘 다 nrt, shared 1 CPU/1GB, 볼륨 `moheom_data`→`/data`, auto_stop off, min 1, strategy immediate.
- ⚠️미확인: 2026-10-24 작성 시 `flyctl status/releases`가 "Could not find App"으로 실패(이 셸의 Fly 로그인/조직 문제로 추정). 버전 번호는 이전 작업 기록 기준. 두 URL은 HTTP 200 응답 확인.

## 8. 배포 절차
1. 라이브 트리에서 `npm test` 통과, 빌드 확인.
2. **TEST 먼저**: `$HOME/.fly/bin/flyctl deploy -c fly.toml -a moheom-gaeseol --ha=false`
3. TEST에서 화면 확인 + 스크린샷: 폰 412px / PC 1280px × 라이트·다크.
4. **PROD는 대표님의 명시적 지시가 있을 때만.** 그 전에:
   - 볼륨 스냅샷: `flyctl volumes list -a moheom-app` → `flyctl volumes snapshots create <vol-id>`
   - `VACUUM INTO` 백업: 머신에서 `sqlite3`/node로 `VACUUM INTO '/data/backup-YYYYMMDD.sqlite'` 후 `/workspace/backups/`로 내려받기(`flyctl ssh sftp get`).
   - 배포 전/후 테이블별 행 수 비교(예: `/workspace/backups/prod-counts-pre-v175.json` 형식).
   - `flyctl deploy -c fly.prod.toml -a moheom-app --ha=false`
5. 규칙: `--ha=false`, **머신 1대**(SQLite 공유 불가), auto-stop off, 시크릿 6개 유지.
- 시크릿 이름(값은 절대 문서·채팅에 쓰지 말 것): `APP_BASE_URL`, `BREVO_API_KEY`, `MAIL_FROM`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`. ⚠️미확인: `flyctl secrets list` 실패로 실제 6개 이름은 코드의 환경변수에서 추정(MAIL_FROM_NAME이 시크릿인지 여부 미확인).

## 9. Origin 저장소
- https://origin.cursor.com/git/doksup/tmp-cacf539ba3d89199.git, 브랜치 `main` (TEST v181과 동기화됨).
- 정본은 박스의 라이브 트리 `/workspace/moheom-gaeseol`(이 폴더 자체는 git 저장소가 아님).
- 동기화용 tarball 규칙: `tar --exclude=./data --exclude=./node_modules --exclude=./.next --exclude='*.db' --exclude='./.env*' --exclude=./uploads -czf …`
  - **반드시 `--exclude=./data`** (루트의 DB 폴더만 제외). `--exclude=data`는 `src/data`까지 빠지므로 금지.
- Cursor 클라우드 에이전트 사용량은 대표님이 제한함 → 꼭 필요할 때만.

## 10. Linear 프로세스
- 팀 **던전크롤러**, 프로젝트 **「모험 개설」**. 이슈 키 예: P-234.
- 작업이 합의되면 즉시 이슈를 **In Progress**로 생성.
- **Done은 TEST에 배포하고 화면에서 확인한 뒤에만.** 완료 코멘트는 한국어(변경 내용, TEST 버전, 스크린샷).

## 11. 대표님 작업 방식
- 한국어, 호칭 **대표님**. 폰 스크린샷에 빨간 표시로 요청을 보냄.
- 결과 보고 = TEST 배포 + 스크린샷(폰 412 / PC 1280, 라이트·다크).
- 앱 메일에 대표님 개인 Gmail 사용 금지.

## 12. 디자인 파일
- Penpot 파일 「Dnd  앱 개발」(공백 2칸), 페이지 「주요 화면 (v180)」: 7개 화면 폰·PC 버전.
- Penpot MCP는 **한 번에 열린 파일 하나에만** 붙고 다른 봇(글쓰기 앱 등)과 공유됨. 쓰기 전 다른 봇 사용 여부 확인, 끝나면 Disconnect·탭 닫기.

## 13. 남은 일 / 백로그 (알려진 이슈)
1. PROD에 v176 이후 배포 대기(대표님 지시 필요).
2. 탄약 선택기에 「낱개」 힌트 추가.
3. 흥정·귓속말 푸시 알림.
4. DM이 플레이어 시트를 열면 `/api/characters/<id>/inventory`가 403.
5. DM이 아닌 사람의 잠긴 화면에 아직 「팀 아이템」 문구.
6. `MAIL_FROM_NAME`이 아직 「모험 개설」일 수 있음(코드 기본값은 APP_NAME) ⚠️시크릿 값 미확인.
7. TEST 잔여 데이터: 「푸시 알림 테스트」 모험, home-layout@example.com 계정, 대표님의 「상점」 상점 2개.
8. 다른 팀 모험의 푸시를 누르면 not-found 페이지.
9. 히트 다이스 휴식이 2014 규칙(2024 규칙으로 수정 필요).
10. moheom-live-origin-sync 스킬 문서에 `--exclude=data`로 적혀 있음 → `./data`로 고쳐야 함.
11. Branding Smite → Shining Smite 이름 변경(`src/domain/spells.ts`, `src/data/rules/generated/*`에 남아 있음 확인).
12. P-216 상점 이름 테스트가 간헐적으로 실패(flaky).
13. 비전 회복(Arcane Recovery)·마법의 원천(Font of Magic)이 주문 칸을 자동 조정하지 않음.
14. 멀티클래스 주문 칸 로직은 코드에만 있고 UI 미연결.
15. 상업화 메모: 판매 시 WotC 상표 때문에 이름 변경 필요, SRD 5.2 CC-BY-4.0 출처 표기, SRD 밖 내용(PHB 의역분) 제거 필요. 2026-09-29 요청 「판매 시 저작권·소송 위험 + 문제없던 유사 앱 조사」 미완료.

## 14. 백업 위치
- `/workspace/backups/` (예: prod-counts-pre-v175.json, prod-schema-pre-v175-20260930-080102.txt).

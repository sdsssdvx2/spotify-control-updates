# AGENTS.md — spotify-control-updates

이 문서는 2026-12-12 기준 코드·워크플로·설정을 읽고 적었다. 확인하지 못한 것은 '확인 못 함'으로 표시했다.

## 1. 이 저장소가 하는 일

Windows PC에 따로 설치된 "Spotify Control" Bootstrap이 읽어 가는 **공개 업데이트 메타데이터 저장소**다(`README.md`). `main` 의 `manifest.json` 이 현재 stable 버전(Spotify Control 0.6.28, Addon Manager 0.6.5-r17, Bootstrap 최소 1.0.6)과 버전 간 전진 edge, 각 파일의 크기·SHA-256, 고정된 `source_commit` 을 적고(`manifest.json`, `manifest.schema.json`), `packages/vX.Y.Z/...` 에 그 edge가 참조하는 패치 조각(gzip+Base64 청크)이 있다. `validation/` 에는 버전별 빌더·검증 스크립트(Python, PowerShell)와 합성 Windows 픽스처로 Bootstrap 전체 사이클을 도는 E2E 스크립트가, `performance/` 에는 Spotify 클라이언트(xpui) 성능 오버레이·Star Ratings 패치 스크립트가 있다. 앱 본체 소스는 이 저장소에 없다(빌더가 `git show <commit>:<path>` 로 이전 커밋에서 꺼내 씀, `validation/v0.6.28/build_v0628.py`).

## 2. 운영 브랜치와 배포 방식

- 기본 브랜치이자 운영 브랜치: `main` (GitHub 저장소 정보). 브랜치 보호 없음(API: Branch not protected). 현재 `main` HEAD는 PR #95 병합 커밋 `d38e88d`.
- **배포 = `main` 의 `manifest.json` 변경.** Bootstrap은 `https://raw.githubusercontent.com/sdsssdvx2/spotify-control-updates/main/manifest.json` 을 읽는다 — **2026-12-12 사용자 PC 설치본으로 확인**: `%LOCALAPPDATA%\SpotifyControl\bootstrap\spotify-control-self-updater.ps1` 21행 `$ManifestUrl`(22행 `$AllowedRepository`), 패치 조각은 `raw.githubusercontent.com/<저장소>/<커밋>/<경로>`로 커밋 고정(297행). PC에는 예약 작업 'SpotifyControl Resident Agent'가 상주한다. 그래서 `main` 에 `manifest.json` 을 바꾸는 커밋이 병합되는 순간 사용자 PC의 다음 업데이트 확인에 반영된다. 따로 도는 배포 워크플로는 없다.
- 릴리스 절차(워크플로 기준): `release/vX.Y.Z-...` 브랜치에 push → `prepare-vX.Y.Z-release.yml`(`contents: write`)이 패키지를 만들고 그 **release 브랜치에** 커밋·push(`prepare-v0.6.28-release.yml` 67·95·98행 `git commit`, `git push origin HEAD:release/...`) → `validate-vX.Y.Z-release.yml`, `validate-vX.Y.Z-bootstrap-e2e.yml` 이 release 브랜치에서 검증 → release 브랜치를 `main` 으로 PR·병합.
- `main` 에서 도는 워크플로:
  - `validate-stable-main.yml` — `main` 대상 push·PR에서 `manifest.json`, `manifest.schema.json`, `packages/**`, `validation/**`, 이 워크플로 파일이 바뀔 때, 또는 수동. 검증만(`contents: read`).
  - `validate-v0.6.19-release.yml`, `validate-v0.6.19-bootstrap-e2e.yml` — 아직 `main` push·PR 트리거가 남아 있음(경로 `packages/v0.6.19/**`, `validation/v0.6.19*/**` 등). 검증만.
  - 나머지 `prepare-*`, `validate-v0.6.2x-*` 는 각 release 브랜치 push 또는 수동 실행에만 반응.
- 루트 `AGENTS.md` 만 바꾸는 커밋은 위 경로 필터에 걸리지 않아 `main` 에 병합돼도 워크플로가 돌지 않고, `manifest.json` 을 바꾸지 않으므로 사용자 PC에도 영향이 없다. 단 7절의 "main SHA 고정" 문제를 보라.

## 3. 로컬에서 시험 돌리는 명령

`validate-stable-main.yml` 의 단계에서 확인한 명령(Windows PowerShell 5.1 + Python 기준, 전체 git 기록 필요: 워크플로가 `fetch-depth: 0` 으로 받고 빌더가 `git show <commit>:<path>` 를 씀):

```powershell
python -m py_compile validation/stable/validate_stable.py
python validation/stable/validate_stable.py
python validation/v0.6.28/release_transport.py --validate-published
python validation/v0.6.28/build_v0628.py --build          # validation/v0.6.28/out/ 에 후보 생성
python validation/v0.6.28/release_transport.py --build-packages
git diff --exit-code -- packages/v0.6.28 validation/v0.6.28/release-metadata.json   # 재빌드가 커밋본과 같아야 함
powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File validation/v0.6.28/out/bin/addon-manager.ps1 -Action SelfTest
```

- `release_transport.py --write-manifest` 는 `manifest.json` 을 다시 쓰는 옵션이라 시험용으로 쓰지 말 것(`validation/v0.6.28/release_transport.py` 157행).
- `--build-packages` 는 `packages/v0.6.28/` 를 다시 쓴다. 끝나면 `git diff` 로 변경이 없는지 확인할 것.
- Bootstrap E2E(`validation/v0.6.28/bootstrap_prepare_fixture.py`, `bootstrap_run_cycle.ps1`)는 워크플로 `validate-v0.6.28-bootstrap-e2e.yml` 안에서 합성 픽스처로 돈다. 로컬 실행 방법은 확인 못 함.
- `performance/overlay/tests/test-overlay.ps1`, `performance/overlay/tests/test-loader.js`, `performance/star-ratings/tests/test-star-ratings-patch.ps1` 가 있으나 이를 부르는 `main` 워크플로·실행 방법은 확인 못 함.

## 4. 건드리면 안 되는 것

- **`main` 의 `manifest.json`, `manifest.schema.json`, `packages/**`**: 바뀌면 곧바로 사용자 PC의 Bootstrap이 읽는다(2절). 손으로 고치지 말고 release 브랜치 절차로만.
- **이미 참조되는 `packages/vX.Y.Z/` 파일**: manifest가 `source_commit` 과 SHA-256으로 고정해 참조한다("immutable patch chunks", `README.md`). 기존 파일을 고치거나 지우면 업데이트 edge가 깨진다.
- **실제 PC 변경 스크립트**: `performance/star-ratings/apply-star-ratings-patch.ps1`(`-Mode Apply`/`Restore`), `performance/overlay/apply-overlay.ps1` 는 Spotify 클라이언트 파일·`%LOCALAPPDATA%` 상태를 바꾼다. 실제 PC에서 돌리지 말 것.
- **공개 저장소**: 공개(`private: false`). Spotify 계정·프로필 데이터, 쿠키, 토큰, PAT, 개인 로그, 실제 PC 진단 보고서를 커밋하면 안 된다고 `README.md` 첫머리에 적혀 있다.
- **release 브랜치 push**: `release/v0.6.2x-*` 에 push하면 `prepare-*` 워크플로가 그 브랜치에 커밋을 다시 push한다(`contents: write`).
- **HOLD 브랜치 push**: `validate/spotify-exit-immediate-maintenance-HOLD` 의 `publish-pinned-R13x-owner-candidate-HOLD.yml` 은 `contents: write` 로 GitHub API를 통해 그 HOLD 브랜치에 파일을 만든다(브랜치 이름 검사 있음). 손대기 전 각 워크플로를 읽을 것.
- 과금 API·클라우드 리소스 호출은 찾지 못함. 비밀값으로 보이는 값의 커밋은 찾지 못함.

## 5. 되돌리는 방법

- Bootstrap 쪽: 활성화 실패 시 Bootstrap이 이전 트리를 복원·검증한다(`README.md` Trust model). 사용자 PC의 Spotify Control에 `RollbackLast` 동작이 있다(`README.md`, `validation/v0.6.28/bootstrap_run_cycle.ps1` 의 `RollbackTest` 단계).
- 저장소 쪽: manifest는 "strictly forward version edges" 만 적는다(`README.md`). `main` 의 `manifest.json` 을 이전 버전으로 revert했을 때 이미 업데이트된 PC가 내려가는지는 확인 못 함(Bootstrap 본체가 이 저장소에 없음). 잘못된 릴리스를 바로잡는 정해진 절차·스크립트는 확인 못 함.
- 문서·워크플로 같은 manifest 밖 변경은 `git revert <커밋>` 후 PR 병합으로 되돌린다.

## 6. 환경 변수·시크릿 이름

| 이름 | 어디서 쓰는지 |
|---|---|
| `GITHUB_TOKEN` (`github.token`) | `validate-v0.6.19`~`v0.6.28-bootstrap-e2e.yml`(`actions: read`), HOLD 브랜치 `publish-pinned-R13x-*.yml` 의 `GH_TOKEN` |
| `STABLE_VERSION`, `STABLE_RELEASE_DIR`, `STABLE_BUILDER`, `STABLE_METADATA`, `STABLE_TRANSPORT_BUILDER`, `STABLE_PUBLISH_MODE` | `validate-stable-main.yml` 이 `GITHUB_ENV` 로 넘기는 값(비밀 아님) |
| `SOURCE_COMMIT` | `prepare-v0.6.2x-release.yml` |
| `LOCALAPPDATA`, `APPDATA`, `RUNNER_TEMP`, `GITHUB_ENV`, `GITHUB_OUTPUT` | 워크플로·`performance/*.ps1` (OS·Actions 기본 변수) |
| `PM_FIXTURE`, `BLF_FIXTURE` | `validation/` PowerShell 픽스처 |

`secrets.*`·`vars.*` 를 쓰는 워크플로는 `main` 에서 찾지 못함.

## 7. 지금 실패 중인 워크플로·눈에 띄는 문제

- `main` 의 운영 검증 `validate-stable-main.yml` 최근 실행은 성공(2026-10-27, push). 그 뒤 `main` 에 병합된 PR #95(`d38e88d`)는 경로 필터 밖이라 실행이 없었다.
- `main` 에서 마지막 실행이 실패로 끝난 워크플로: "Validate v0.6.20 Exact Main Bootstrap 1.0.6 E2E"(2026-10-26), "Validate Spotify Control v0.6.18 Spicetify backup metadata repair"(2026-10-25). 두 워크플로 파일은 지금 `main` 에 없다(은퇴한 것으로 보임).
- 등록된 워크플로는 469개, 그중 69개는 가장 최근 실행이 실패다(Actions API). 모두 `validate/*`, `debug/*` 같은 검증 브랜치의 것이며, 가장 최근 활동은 `validate/spotify-exit-immediate-maintenance-HOLD` 브랜치(2026-11-13, "HOLD R140 guarded hotfix cutover" 등 마지막 실행 성공). 이 브랜치에서 마지막 실행이 실패인 것 중 최신은 "HOLD real standard-user Spotify CLI auto-upgrade acceptance"(2026-11-12).
- **`main` SHA 고정**: HOLD 브랜치의 워크플로 225개가 `main` 의 SHA `d38e88d9...` 를 적고 있고, 그중 일부(`audit-automatic-publication-trigger-R79-HOLD.yml`, `inspect-real-guard-acl-R77-HOLD.yml`, `inspect-real-main-compatibility-R74-HOLD.yml`, `publish-pinned-R131`~`R137-owner-candidate-HOLD.yml` 등)는 `main` 이 그 SHA가 아니면 `*_PRODUCTION_BASE_DRIFT` / `*_MAIN_UNEXPECTED_DRIFT` 로 실패한다. 이 HOLD 워크플로들은 Codex 시절(10~11월)의 **일회성 검증 실행**이고(마지막 활동 2026-11-13) 지금 쓰는 사람·일정이 없다. 이 문서 병합(2026-12-12, E #E-204)으로 `main` SHA가 바뀌었으므로 다시 돌리면 일부러 실패한다 — **다시 돌리지 말 것.** 새 릴리스는 2절의 release 브랜치 절차로.
- `validate-v0.6.19-*.yml` 두 개는 아직 `main` push·PR 트리거가 있다. README의 "Version-pinned validator lifecycle"(stable 승격 뒤 버전 고정 검증기는 `main` PR에 자동으로 붙지 않아야 함)과 어긋난다.
- `performance/overlay/README.md` 는 "Validation branch scaffold. Production main remains unchanged…" 라고 적혀 있는데 파일이 `main` 에 있다.
- 원격 브랜치가 347개다. 열린 PR #236 은 `validate/spicetify-official-cli-evidence` → `validate/custom-app-protected-restore-readiness`(검증 브랜치끼리).

## 8. 사람 손이 남는 곳 (2026-12-12 E 구역 기준)

- Spotify Control은 Spicetify 지원 범위를 지키려고 Spotify 앱 자동 업데이트를 ACL로 막고 있다(E 구역 기록). Spotify가 강제 업데이트를 요구하면 Spicetify 지원판을 확인한 뒤 손으로 올려야 한다.
- Spotify **로그인**은 이 저장소가 다루지 않는다. 로그아웃됐을 때의 자동 재로그인은 PC의 DomainVPN Spotify 감시기·실행기(`D:\Utility\DomainVPN-Universal-TUN\`, E 구역 #E-202, 12-12 16:51 사람 손 없이 성공)가 맡는다.
- 사용자 PC 상태·보고서는 `%LOCALAPPDATA%\SpotifyControl\`(state.json, logs, reports) — 개인 PC 자료라 이 공개 저장소에 올리지 않는다.

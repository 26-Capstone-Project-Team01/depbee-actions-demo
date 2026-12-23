# depbee Actions 시연

[depbee](https://github.com/26-Capstone-Project-Team01/depbee)는 npm 패키지 업데이트의 악성 여부를 설치 전에 검사하는 도구입니다. 이 저장소는 depbee의 GitHub Action을 다른 저장소의 PR에서 쓰는 모습을 보여 줍니다. PR이 `package-lock.json`을 바꾸면 Action이 바뀐 버전을 검사하고 결과를 PR에 남깁니다.

열려 있는 PR은 시연 자료이므로 병합하지 않습니다. 시연 PR은 두 종류입니다.

- **실제 검사(PR #11, #12, #8):** depbee Action이 npm 패키지의 버전 변경을 검사한 결과입니다.
- **합성 시연(PR #1, #2, #3):** 성공, 경고, 실패가 PR에 어떻게 보이는지만 보여 줍니다. depbee를 실행하지 않았으므로 보안 판정이 아닙니다. [둘의 차이](#합성-시연과-실제-검사의-차이)

## 실제 검사 결과

아래 두 PR은 depbee 커밋 `c4ae609`의 Action이 검사했습니다. 모델 ID는 `D08-G2g-B27-R0-T05-S20261109`이고, 대조에 쓴 색인은 `2026-10-06T14:00:47Z`까지의 OSV npm 악성 기록입니다.

| PR | lockfile 변경 | 결과 | 이유 |
|---|---|---|---|
| [PR #11](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/pull/11) | `lodash` 4.17.20에서 4.17.21로 | [통과](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/48587025200) | 악성 기록과 일치하지 않고 ML 위험 점수가 기준 미만입니다. |
| [PR #12](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/pull/12) | `debug` 4.4.1에서 4.4.2로 | [실패](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/48587026729) | 악성 기록 [`MAL-2025-46974`](https://osv.dev/vulnerability/MAL-2025-46974)와 일치합니다. |

> `debug` 4.4.2는 실제 악성 버전입니다. PR #12의 브랜치에서 `npm install`이나 `npm ci`를 실행하지 않습니다.

- PR #12의 실패는 의도한 결과입니다. 이 PR의 lockfile 항목에는 `integrity`가 없어 코드 분석과 ML 점수 계산은 하지 않았고, 이름과 버전이 악성 기록과 일치해 실패했습니다.
- 통과는 바뀐 버전이 실패나 경고 조건에 해당하지 않았다는 뜻입니다. 패키지가 안전하다는 보증이 아닙니다.
- lockfile을 바꾸지 않은 PR은 검사할 버전이 0개라 통과합니다. [PR #13의 실행](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/48587070461)이 그 예입니다.
- PR #11과 #12의 대상은 `main`이 아니라 두 패키지의 이전 버전을 담은 `demo/final-e32667b-base` 브랜치입니다. 이름의 `e32667b`는 처음 고정했던 depbee 커밋이고, 위 결과는 `c4ae609`로 다시 실행한 것입니다.
- [PR #8](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/pull/8)은 이전 커밋 `759cc68`과 이전 모델 `D04-E00`으로 `ms` 2.1.1에서 2.1.3으로의 변경을 검사해 [통과한 기록](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/45290776914)입니다. `main`의 workflow가 지금 고정한 `c4ae609`의 결과가 아닙니다.

### 결과를 확인하는 곳

1. PR의 **Checks** 탭에서 `depbee scan (제품 실제 검사)` job을 엽니다.
2. 실행 페이지의 job summary에서 `depbee Actions 판정` 절을 봅니다. 판정, 검사한 버전, 이유, 모델 ID, 색인 기준 시점이 있습니다.
3. PR #12에서는 **Files changed** 탭의 `package-lock.json`에 붙은 오류 주석도 봅니다. 내용은 `depbee: debug@4.4.2 (node_modules/debug): 기지 악성 기록 일치(MAL-2025-46974)`입니다.
4. 전체 보고서는 실행 페이지의 artifact `depbee-report`에 있습니다. GitHub에 로그인해야 받을 수 있고, 위 두 실행의 artifact는 2027-03-10에 만료됩니다.

GitHub CLI로는 아래처럼 받습니다. 보고서 JSON만 받으며 npm 패키지는 받지 않습니다.

```sh
gh run download 48587026729 --repo 26-Capstone-Project-Team01/depbee-actions-demo --name depbee-report --dir depbee-report
```

`depbee-report/report.json`에서 볼 값은 다음과 같습니다.

- `model_id`, `detectors.known_malicious.list_as_of`: 실행에 쓰인 모델과 색인 기준 시점
- `results[].package`, `results[].after_version`, `results[].compared_version`: 검사한 패키지와 버전, 비교한 이전 버전
- `results[].status`, `results[].known_malicious`, `results[].ml.status`, `results[].score`: 판정, 악성 기록 대조 결과, ML 위험 점수

## 검사 workflow

`main`의 [`.github/workflows/depbee.yml`](.github/workflows/depbee.yml)에서 주석만 뺀 내용입니다. secret, 토큰, 저장소 변수는 필요 없습니다.

```yaml
name: depbee scan (제품 연동)

on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  scan:
    name: depbee scan (제품 실제 검사)
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: 26-Capstone-Project-Team01/depbee@c4ae6092415b2d0e52be97863e86aebaa75ae9f9
        with:
          max-changes: '1'
```

- 모델과 악성 기록 색인은 고정한 depbee 커밋에 들어 있습니다. 색인은 실행 중에 갱신되지 않으므로 기준 시점 뒤에 알려진 악성 버전은 일치로 나오지 않습니다.
- `max-changes: '1'`은 PR마다 항목 하나만 바꾸는 이 저장소의 시연용 값입니다. 내 저장소에서 쓸 때는 이 입력을 지워 기본값 20을 쓰거나 저장소에 맞게 정합니다.
- `fetch-depth: 0`은 PR의 기준 커밋에 있는 lockfile과 비교하는 데 필요합니다. 기준 커밋은 `pull_request` 이벤트에서 받으므로 수동 실행으로는 검사할 수 없습니다.

Action의 기본 판정은 다음과 같습니다.

| 상황 | job 결과 |
|---|---|
| 악성 기록과 일치 | 실패 |
| ML 위험 점수가 기준 이상 | 성공, 경고 |
| 보류(검사를 끝내지 못한 항목이며 통과가 아님) | 성공, 경고 |
| 변경 수 초과, 입력 오류, depbee 설치 실패, 보고서 없음 | 실패. 악성 판정이 아니라 검사를 끝내지 못한 것입니다. |

`fail-on` 입력으로 ML 기준 이상과 보류도 실패로 바꿀 수 있습니다. 실패한 검사가 병합을 막게 하려면 저장소 설정에서 이 job을 필수 검사로 지정합니다. 전체 입력과 판정 규칙은 고정한 커밋의 [GitHub Action 문서](https://github.com/26-Capstone-Project-Team01/depbee/blob/c4ae6092415b2d0e52be97863e86aebaa75ae9f9/docs/ci-cd.md)에 있습니다.

## 직접 따라 하기

자신의 fork에서 `ms`를 2.1.1에서 2.1.3으로 올리는 PR을 열어 depbee의 검사 결과를 봅니다. 명령은 Bash 기준이고 Git과 로그인한 GitHub CLI가 필요합니다. npm은 쓰지 않습니다.

1. 저장소를 fork하고 내려받습니다.

   ```sh
   gh repo fork 26-Capstone-Project-Team01/depbee-actions-demo --clone
   cd depbee-actions-demo
   ```

2. 브라우저에서 fork의 **Actions** 탭을 열고 workflow 실행을 켭니다. GitHub는 fork의 workflow를 기본으로 실행하지 않습니다.

3. 장면 lockfile을 루트로 복사해 fork의 `main`으로 PR을 엽니다. 단계가 하나라도 실패하면 거기서 멈춥니다.

   ```sh
   (
     set -e
     scene=pass
     repo=$(gh repo view "$(git remote get-url origin)" --json nameWithOwner --jq .nameWithOwner)
     scene_branch="scene/$scene-$(date -u +%Y%m%dT%H%M%SZ)"
     git fetch origin main
     git switch -c "$scene_branch" FETCH_HEAD
     cp "fixtures/scenarios/$scene/package-lock.json" package-lock.json
     git commit -m "$scene 장면을 재현한다" -- package-lock.json
     git push -u origin "$scene_branch"
     gh pr create --repo "$repo" --base main --head "$scene_branch" --title "$scene 장면" --body "시연용 PR입니다. 병합하지 않습니다."
   )
   ```

4. PR의 Checks에서 `depbee scan (제품 실제 검사)` job이 성공했는지 봅니다. summary의 `depbee Actions 판정`은 통과이고 검사한 버전은 `ms@2.1.3`입니다. 비교한 버전은 lockfile에 있던 2.1.1이 아니라 같은 release line의 직전 안정 버전인 2.1.2입니다.

5. 확인이 끝나면 PR을 병합하지 않고 닫습니다. 병합하면 기준 lockfile이 바뀌어 다음 장면의 결과가 달라집니다.

`scene`을 바꾸면 다른 장면을 볼 수 있습니다. PR마다 depbee의 실제 검사와 합성 시연의 검사가 함께 실행되고, 결과는 다음과 같아야 합니다.

| `scene` | lockfile 변경 | 실제 검사 | 합성 시연 |
|---|---|---|---|
| `pass` | `ms` 2.1.1에서 2.1.3으로 | 성공, 주석 없음 | 성공 |
| `hold-warning` | `ms` 2.1.1에서 사전 배포 버전 3.0.0-canary.1로 | 성공, 보류 경고 1개(`out_of_training_scope`) | 성공, 보류 경고 1개 |
| `known-match` | 가상 패키지 `DEPBEE-DEMO-SENTINEL@9.9.9` 추가 | 성공, 보류 경고 1개(`unsupported_registry_source`) | 실패, 가상 목록 일치 오류 1개 |

자신의 프로젝트에 붙이려면 [depbee README의 GitHub Actions 절](https://github.com/26-Capstone-Project-Team01/depbee#github-actions)을 따릅니다.

## 합성 시연과 실제 검사의 차이

합성 시연은 이 저장소의 스크립트 `tools/fixture_gate.py`가 lockfile의 이름과 버전을 가상 목록과 비교하는 검사입니다. 실제 악성 패키지 없이 실패 화면을 재현하려고 만들었습니다.

| 구분 | 실제 검사 | 합성 시연 |
|---|---|---|
| 실행하는 코드 | 커밋을 고정한 depbee Action | `tools/fixture_gate.py` |
| 판정 근거 | OSV npm 악성 기록 색인, ML 위험 점수 | 가상 목록 `fixtures/known-list.json` |
| 결과의 의미 | 바뀐 버전에 대한 depbee의 판정 | 화면 시연. 보안 판정이 아님 |
| PR의 job 이름 | `depbee scan (제품 실제 검사)` | `PR lockfile fixture 판정 (보안 게이트 아님)` |
| artifact | `depbee-report` | `fixture-report`. 보고서의 `depbee_executed`가 `false` |

PR #1, #2, #3은 `main`에서 depbee 검사를 켜기 전에 열어 합성 시연만 실행했습니다.

| PR | 장면 | 결과 |
|---|---|---|
| [PR #1](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/pull/1) | `pass` | [성공](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/44781822872) |
| [PR #2](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/pull/2) | `hold-warning` | [성공, 경고 1개](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/44781837654) |
| [PR #3](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/pull/3) | `known-match` | [실패, 가상 목록 일치](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/44781854537) |

- `DEPBEE-DEMO-SENTINEL`은 시연을 위해 지은 이름이며 실제 패키지가 아닙니다. depbee의 색인에 없고 npm registry 주소도 없어 실제 검사에서는 악성 일치가 아니라 보류가 됩니다.
- 합성 시연은 패키지 내용과 설치 스크립트를 보지 않습니다. 실제 저장소를 지키는 용도로 쓰지 않습니다.
- 가상 목록과 일치하면 종료 코드 1과 `시연용 가상 목록과 일치(DEMO-FIXTURE-0001)` 오류로 실패합니다. 종료 코드가 2이거나 오류 제목이 `fixture 게이트 오류 (판정 아님)`이면 판정을 끝내지 못한 것입니다.

세 장면은 PR 없이도 재현할 수 있습니다. fork의 **Actions** 탭에서 **fixture 시연 (depbee 제품 미실행)**을 고르고 **Run workflow**를 누릅니다. `all`은 테스트와 세 장면을 모두 실행하며, `known-match`의 기대 결과가 실패라서 전체 실행도 실패로 끝나는 것이 정상입니다([실행 예](https://github.com/26-Capstone-Project-Team01/depbee-actions-demo/actions/runs/44881219466)).

## 보안 설정

- 어떤 workflow도 npm 패키지를 설치하거나 실행하지 않습니다. depbee Action은 코드 분석에 필요한 tarball을 npm registry에서 받아 읽기만 합니다.
- workflow의 권한은 `contents: read`뿐입니다. secret을 쓰지 않고 checkout 뒤 토큰을 남기지 않습니다.
- 모든 Action은 40자 커밋 SHA로 고정했습니다.
- PR 검사는 `pull_request` 이벤트에서만 실행하고 `pull_request_target`과 `workflow_run`은 쓰지 않습니다.
- 합성 시연의 PR 검사는 기준 브랜치의 코드만 실행하고, PR에서는 `package-lock.json`만 데이터로 읽습니다.
- `pull_request` 이벤트는 PR에 든 workflow 파일로 실행되므로 workflow를 고친 PR은 검사 자체를 바꿀 수 있습니다. 실제 저장소에서는 `.github/workflows/` 변경이 리뷰를 거치도록 CODEOWNERS와 브랜치 보호를 설정합니다.

`tests/test_workflows.py`가 권한, 커밋 고정, 이벤트, 실행 코드에 관한 규칙을 검사합니다.

## 로컬에서 테스트하기

Python 3.12 이상이 필요하고 표준 라이브러리만 씁니다. 저장소 루트에서 실행합니다.

```sh
python -m unittest discover -s tests -v
python tools/fixture_gate.py --head fixtures/scenarios/known-match/package-lock.json
```

첫 명령은 합성 시연의 세 장면과 workflow 규칙을 테스트합니다. 이 README에 적은 depbee 커밋이 `depbee.yml`과 같은지도 확인합니다. 둘째 명령은 `known-match` 장면의 결과를 터미널에 출력하고 종료 코드 1로 끝나는 것이 정상입니다.

## 파일 구성

| 경로 | 내용 |
|---|---|
| `.github/workflows/depbee.yml` | `main` 대상 PR의 depbee 실제 검사 |
| `.github/workflows/fixture-pr-check.yml` | `main` 대상 PR의 합성 시연 |
| `.github/workflows/fixture-demo.yml` | 수동으로 실행하는 합성 시연 |
| `package.json`, `package-lock.json` | 기준 프로젝트. `ms@2.1.1` 하나를 씁니다. |
| `fixtures/scenarios/` | 장면별 lockfile |
| `fixtures/known-list.json` | 합성 시연의 가상 목록 |
| `tools/fixture_gate.py` | 합성 시연의 판정 스크립트 |
| `tests/` | 판정 스크립트와 workflow 규칙 테스트 |

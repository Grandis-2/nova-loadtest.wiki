# nova-loadtest

nova에 운영과 같은 경로로 부하를 보내고, 서비스가 기준을 지키는지 판정하는 도구다.

```mermaid
flowchart LR
  op(["담당자"]) -->|"실행, 승인"| gha["GitHub Actions"]
  gha -->|"띄운다"| ctl["컨트롤러"]
  ctl -->|"토큰 발급, 동시 시작"| k6["k6 × N<br/>(ECS Fargate)"]
  k6 -->|"부하"| nova["nova API"]
  k6 -->|"지표"| mimir[("Mimir")]
  ctl -->|"감시, 판정"| mimir
  ctl -->|"결과"| out["실행 요약, Slack, S3"]
```

1. 담당자가 시나리오의 워크플로(`loadtest-<시나리오>.yml`)를 실행하면 계획(부하, 태스크 대수, 필요한 회원 수)이 표로 나온다.
2. 승인자가 점검표를 확인하고 승인하면 컨트롤러가 뜬다.
3. 컨트롤러는 시험 회원 토큰을 만들고, k6 태스크 N대를 같은 시각에 시작시킨다.
4. 시험 내내 Mimir를 보다가 위험하면 멈춘다.
5. 끝나면 구간마다 기준(p95 0.5초, 5xx 0.1%)을 지켰는지 판정해 결과를 남긴다.

## 페이지

| 페이지 | 이런 걸 알고 싶을 때 |
|---|---|
| [전체 구조와 실행 순서](전체-구조와-실행-순서) | 무엇이 어디서 돌고, 실행 한 번이 어떤 순서로 가나 |
| [사용자 흐름](사용자-흐름) | k6가 어떤 사용자 행동을 흉내 내고 어떤 API를 부르나 |
| [시나리오](시나리오) | 어떤 시나리오를 고르고, 크기와 시간을 어디까지 줄 수 있나 |
| ↳ [smoke](시나리오-smoke), [load](시나리오-load), [spike](시나리오-spike), [rush](시나리오-rush), [queue](시나리오-queue), [stress](시나리오-stress), [soak](시나리오-soak) | 시나리오마다 흉내 내는 사용자, 부하 모양, 기본 계획, 입력을 바꾸면 달라지는 것 |
| ↳ [시나리오와 가설](시나리오와-가설) | breakscale 가설을 어느 시나리오로 확인하고, 무엇이 아직 없나 |
| [판정과 결과](판정과-결과) | 언제 멈추고, 합격은 어떻게 정하나 |
| [시험 데이터와 토큰](시험-데이터와-토큰) | 시험 회원, 시험 상품, 토큰, 정리는 어떻게 하나 |
| [안전장치와 멈추기](안전장치와-멈추기) | 운영을 어떻게 지키고, 급할 때 어떻게 멈추나 |
| [로컬 시험](로컬-시험) | 운영에 닿지 않고 어떻게 시험하나 |
| [다루지 않는 것](다루지-않는-것) | 아직 없는 흐름(럭키드로우, 주문 취소 등)과 더하는 법 |

## 저장소 문서

이 위키는 저장소 문서를 그림과 함께 정리한 안내서다. 둘이 다르면 저장소 문서가 맞다.

| 문서 | 내용 |
|---|---|
| [PLAN.md](https://github.com/Grandis-2/nova-loadtest/blob/main/PLAN.md) | 목적, 범위, 큰 결정 |
| [docs/design.md](https://github.com/Grandis-2/nova-loadtest/blob/main/docs/design.md) | 규칙과 그 근거 |
| [docs/implementation-plan.md](https://github.com/Grandis-2/nova-loadtest/blob/main/docs/implementation-plan.md) | 파일 구성, 작업 순서 |
| [docs/configuration.md](https://github.com/Grandis-2/nova-loadtest/blob/main/docs/configuration.md) | 설정 키, 비밀, 환경 변수 |
| [docs/runbook.md](https://github.com/Grandis-2/nova-loadtest/blob/main/docs/runbook.md) | 운영 실행 절차 |
| [config/scenarios.yml](https://github.com/Grandis-2/nova-loadtest/blob/main/config/scenarios.yml) | 모든 숫자(기본값, 상한, 흐름 비율) |

## 용어

| 용어 | 뜻 |
|---|---|
| 흐름 | 사용자 행동 하나를 흉내 낸 k6 함수. 상품 조회, 예약 조회, 진입과 접수, 주문과 결제, 예약 취소 |
| 흐름 시작 수 | 초당 시작하는 흐름 수. 부하의 단위다. 흐름 하나가 요청을 여러 건 보내므로 실제 요청은 더 많다 |
| 시나리오 | 부하의 모양. smoke, load, spike, rush, queue, stress, soak |
| 계획 | 입력과 `scenarios.yml`로 계산한 실행 계획. 흐름별 도착률, 태스크 대수, 회원 범위, 판정 구간이 들어 있다 |
| 시험 ID | `lt-<UTC yyyymmdd>t<hhmm>-<실행 번호>`. 태스크, S3 경로, User-Agent, 지표 라벨에 쓴다 |
| 시작 시각 | 모든 k6 태스크가 함께 시작하는 시각(`START_AT`) |
| 판정 구간 | 합격을 보는 시간 구간. 부하를 올리는 동안은 뺀다 |
| 회원 풀 A, B, C | 시험 회원을 쓰임새로 나눈 묶음. A는 진입, B는 조회와 결제, C는 취소 |
| 준비 구간 | 본 시험 앞에서 풀 B, C가 예약을 만들어 두는 구간 |
| 시험 상품 | 시험마다 담당자가 관리자 화면에서 만드는 선주문 상품 |

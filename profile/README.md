# 팀 레이타임 (team laytime)

> **D-MIN**은 항만 접안 계획 최적화부터 용선 계약 · 체선료 청구 정산까지 돕는 AI 해상 물류 플랫폼입니다.

팀 레이타임은 항만 물류 현장의 **체선료(Demurrage)** 문제를 푸는 D-MIN을 만듭니다. 팀 이름은 선박이 하역에 쓸 수 있도록 계약으로 정한 시간인 **레이타임(laytime)**에서 따왔습니다. 하역이 레이타임을 넘기면 그때부터 선주에게 체선료를 물어야 합니다.

## D-MIN이 하는 일

액체화물 부두에서는 선박 도착 시각의 변동, 강풍에 따른 하역 중단, 부두별 제원(재화중량 DWT · 흘수 · 길이), 탱크 안전재고, 설비 고장 같은 제약이 동시에 작용합니다. 접안 순서가 한 번 어긋나면 선박 대기가 길어지고, 그 대기 시간이 체선료로 청구됩니다. D-MIN은 이 문제를 두 업무 영역으로 나누어 다룹니다.

| 업무 영역 | 사용자 | D-MIN이 돕는 일 |
| --- | --- | --- |
| **① 접안 계획** | 선박 스케줄 담당, 부두 하역팀 | 최적화 엔진이 체선료 최소안(A), 리스크를 줄인 대안(B), 지연에 대비한 안(C) 세 후보를 계산하고, 리스크 모델이 후보별 위험을 평가합니다. AI는 후보별 위험을 요약하고 추천 후보와 근거를 제시합니다. 조건이 바뀌면 미리 계산(What-If)으로 비용 차이를 보여 주고, 담당자가 확정하면 부서별 통보 메일과 현장 일정이 함께 만들어집니다. |
| **② 체선료 정산** | 용선 계약팀, 해상운송 정산팀 | 용선 계약서(C/P), 계약 요약서(Recap), 매매 확인서에서 계약 조건을 근거와 함께 추출합니다. 선주가 보낸 체선료 청구서와 하역 사실 기록(SOF)을 계약 조건, 우리가 기록한 SOF와 대조해 쟁점을 찾고, AI가 청구 브리핑, 회신 메일 초안, 협상 준비, 지급 결정 메모를 돕습니다. |

계산은 엔진이, 판단 근거는 AI가 맡고, 확정은 언제나 사람이 합니다.

## 저장소

| 저장소 | 역할 | 주요 기술 |
| --- | --- | --- |
| [**D-MIN-server**](https://github.com/team-laytime/D-MIN-server) | 인증과 역할별 권한, 계산 실행 관리, 의사결정 기록, 청구 · 계약 정산을 맡는 백엔드 API 서버입니다. | Java 25, Spring Boot 4, Spring Modulith, PostgreSQL 17 (pgvector), Redis 8 |
| [**D-MIN-front**](https://github.com/team-laytime/D-MIN-front) | 접안 계획, 확정 일정, 계약 문서, 체선료 청구, 계정 관리를 역할별로 보여 주는 웹 화면입니다. | React 19, Vite, Bun, Blueprint |
| [**D-MIN-optimization**](https://github.com/team-laytime/D-MIN-optimization) | 접안 최적화 엔진(`berth_sim`), 하역 속도 전처리(`berth_prep`), 계획 리스크 평가(`berth_risk`)를 HTTP 서비스로 제공합니다. | Python, OR-Tools CP-SAT, FastAPI, Rust(PyO3) |
| [**D-MIN-agent**](https://github.com/team-laytime/D-MIN-agent) | 후보 B 전략 선택, 후보 추천, 리스크 요약, 유사 사례 임베딩과 함께 청구 브리핑, 회신 메일 초안, 협상 준비, 지급 결정 메모를 맡는 AI 에이전트입니다. | Python, OpenAI Agents SDK, FastAPI |
| [**D-MIN-claim**](https://github.com/team-laytime/D-MIN-claim) | 체선료 청구서와 SOF를 추출하고, laytime과 체선료를 다시 계산해 쟁점을 대조하는 분석 엔진과 API입니다. | Python, FastAPI, OCR, LLM |
| [**D-MIN-contract**](https://github.com/team-laytime/D-MIN-contract) | 용선 계약서(C/P), Recap, 매매 확인서에서 계약 조건을 근거와 함께 추출하고 대조하는 분석 엔진과 API입니다. | Python, FastAPI, OCR, LLM |
| [**D-MIN-dataset**](https://github.com/team-laytime/D-MIN-dataset) | 울산항 공공데이터를 수집 · 합성해 최적화용 1년 데이터 묶음을 만드는 오프라인 파이프라인입니다. | Python, pandas, OR-Tools |
| [**D-MIN-infra**](https://github.com/team-laytime/D-MIN-infra) | EKS 배포 매니페스트, 배포 워크플로, 모니터링, 로컬 통합 실행 환경을 관리합니다. | Kubernetes, GitHub Actions, Prometheus, Grafana |

## 구성

```mermaid
flowchart LR
    U["사용자"] --> FE["D-MIN-front"]
    FE -->|"/api"| SV["D-MIN-server"]
    SV --> DB[("PostgreSQL · Redis")]
    SV --> OPT["D-MIN-optimization<br/>최적화 · 전처리 · 리스크"]
    SV --> AG["D-MIN-agent<br/>AI 판단 보조"]
    SV --> CL["D-MIN-claim<br/>청구 문서"]
    SV --> CT["D-MIN-contract<br/>계약 문서"]
    AG --> CL
    DS["D-MIN-dataset"] -. "데이터 묶음 적재" .-> SV
```

배포 환경은 Amazon EKS입니다. 각 서비스 저장소의 `main`에 머지하면 테스트와 이미지 빌드를 거친 뒤 `D-MIN-infra`의 배포 워크플로가 클러스터에 반영합니다. 화면(`D-MIN-front`)은 `D-MIN-infra`가 직접 빌드하고, `D-MIN-dataset`은 배포하지 않고 오프라인에서만 실행합니다.

## 처음 보는 분께

- 전체 서비스를 내 PC에서 띄우려면 [`D-MIN-infra/local`](https://github.com/team-laytime/D-MIN-infra/tree/main/local)의 안내를 따릅니다.
- 서버의 설치, 실행, 운영 방법은 [`D-MIN-server` README의 「운영 인수인계 가이드」](https://github.com/team-laytime/D-MIN-server#운영-인수인계-가이드-설치와-실행)에 있습니다.

## 팀원

[@HuitaePark](https://github.com/HuitaePark) · [@Junyeop-Shin](https://github.com/Junyeop-Shin) · [@kochangin-ai](https://github.com/kochangin-ai) · [@minkyu-k530](https://github.com/minkyu-k530) · [@1000Pro-1997](https://github.com/1000Pro-1997) · [@largeredjade](https://github.com/largeredjade) · [@JungMK0720](https://github.com/JungMK0720) · [@yeonsukim-skax](https://github.com/yeonsukim-skax)

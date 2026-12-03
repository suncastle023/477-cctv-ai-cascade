# 477 — CCTV 안전 관제를 위한 Cost-Aware Cascade AI

> **EN summary.** AI lead for *477*, a team project for multi-camera CCTV safety monitoring.
> I designed a leakage-free reasoning benchmark, ran a controlled P0–P4 comparison of
> CV-only, decision APIs, LLM reasoning and direct vision models on cost, latency and accuracy,
> and turned the findings into a two-stage cascade that runs in an async backend and a live 9-camera demo.

수백 대의 CCTV 영상을 **모두 고비용 Vision 모델에 보내지 않고도** 쓰러짐·폭행·무단침입 같은 위험 사건을
빠르고 정확하게 관제사에게 올리는 AI 구조를 설계·실험·구현했습니다.

핵심 질문은 하나였습니다.

> **"요구 판단 품질을 만족하면서 가장 싸고 빠르게 돌릴 수 있는 구조는 무엇인가?"**
> 기준은 Accuracy 하나가 아니라 **Accuracy × Latency × Cost** 입니다.

---

## 내 역할

팀 프로젝트(2026, 해커톤 포함)에서 **AI 파트 전체**를 맡았습니다.

| 영역 | 한 일 |
|---|---|
| 벤치마크 설계 | Stage 2 추론 벤치마크 `477-reasoning-v1`, Stage 1 triage 벤치마크 `477-triage-normal-v1` 설계·구축·freeze |
| 모델 실험 | 동일 입력 조건에서 5개 파이프라인(P0–P4) 비교 실험, 비용·지연·품질 분석 |
| 아키텍처 | 실험 결과로 **Cheap CV → 저비용 Decision → 선택적 Vision escalation** cascade 설계 |
| 백엔드 연동 | Cheap CV·P1·P4 모델을 비동기 백엔드 분석 파이프라인에 연결 |
| 실시간 MVP | 9채널 실제 영상 기반 Fast Alert 런타임 + 기존 React 관제 UI 직접 연동 |

---

## 아키텍처

```mermaid
flowchart LR
    V[CCTV 영상] --> CV[Shared Cheap CV<br/>YOLO26n-pose · Sparse Tracking<br/>Motion · Interaction features]
    CV --> S[Canonical CV State<br/>관찰 사실만 담은 구조화 상태]
    S --> C[Compact Decision State]
    C --> P1[Stage 1<br/>저비용 Decision Model<br/>~1초 · 후보당 $0.0005]
    P1 -->|고위험 · 고신뢰| H[관제사 Attention Queue]
    P1 -->|불확실 · 표현 한계| P4[Stage 2<br/>Vision Reasoning Model<br/>정밀 판단]
    P4 --> H
```

1. **Cheap CV**가 영상에서 "무엇이 관찰되었는가"를 사건 라벨 없이 구조화합니다.
2. **저비용 Decision 모델**이 대부분의 후보를 1초 내외로 판단합니다.
3. **불확실하거나 CV 표현으로 부족한 사건만** 강한 Vision 모델로 escalation 합니다.

자세한 내용: [docs/01-architecture.md](docs/01-architecture.md)

---

## 주요 결과

### 1. 파이프라인별 비용·지연 (같은 입력, 같은 질문)

| 파이프라인 | 입력 | 후보당 비용 | 응답 지연 (중앙값) |
|---|---|---:|---:|
| P1 CV State → Decisions API | 텍스트 상태 | **$0.00047** | 1.1초 |
| P2 CV State → Clef-Flash | 텍스트 상태 | **$0.00044** | 0.5초 |
| P3 CV State → GPT-6.1 Sol | 텍스트 상태 | $0.0109 | 11초 |
| P4 Frames → GPT-6.1 Sol Vision | 64 프레임 | $0.41 | 약 85초 |

→ 저비용 Decision 경로는 Vision 경로보다 **후보당 약 800배 저렴하고 수십 배 빠릅니다.**
모든 CCTV를 Vision 모델에 상시 입력하는 구조가 왜 운영 불가능한지, cascade가 왜 필요한지를 수치로 확인했습니다.

### 2. 같은 모델, 다른 입력 — P3 vs P4 Ablation

모델·추론 강도·질문·어댑터를 모두 고정하고 **입력만 CV 상태 ↔ 원본 프레임**으로 바꿨습니다.

| 판단 능력 | P3 (CV State) | P4 (Vision) |
|---|---|---|
| 쓰러짐 | 2/2 | 2/2 |
| 경계 진입 / 월담 | 0/2 | **2/2** |
| 폭행·물리적 충돌 | 2/4 | **4/4** |
| 멀티카메라 동일 사건 판단 | ✗ | **✓** |
| 관제 우선순위 전체 순서 | ✗ | **✓** |

→ 쓰러짐처럼 자세 변화가 뚜렷한 사건은 CV 상태만으로 충분하고,
**경계·상호작용·다시점 판단에서만 Vision이 필요**하다는 escalation 기준을 도출했습니다.

### 3. 병목 분석과 실시간 MVP

- 기존 분석 1건 평균 **223초**를 단계별로 분해 → Vision 42%, Full CV 32%, 영상 준비 24%, Decision 2%.
  "Decision 모델만 빨라서는 해결되지 않는다"는 점을 근거로 **후보를 먼저 띄우고 AI 분석은 비동기로 갱신**하는 구조로 전환했습니다.
- 9채널 실제 영상 **8,388 프레임을 1× 실시간으로 처리, frame drop 0%**.
- CV 후보 생성 → 관제 UI 표시까지 **135~270ms**. 이후 같은 후보 ID로 P1·P4 결과가 실시간 갱신됩니다.
- 프론트 회귀 테스트 **28/28 통과**.

---

## 엔지니어링 포인트

- **공정한 비교 설계** — 모든 파이프라인이 동일한 64프레임 예산(`uniform_total64_v1`)과 바이트 단위로 동일한 입력을 사용. SHA-256 지문으로 검증.
- **데이터 누수 차단** — 모델 입력과 정답(private GT)을 물리적으로 분리, 런타임 audit hook으로 정답 경로 접근 0건 검증, scene 단위 split.
- **결과 조작 방지** — 실험 전 설정·코드·상태를 해시로 freeze하고, 실행 전후 재검증.
- **Human-in-the-loop GT** — 직접 만든 로컬 리뷰 UI로 사람 라벨링, 라벨 불변성 보장, 이중 리뷰어 지원.
- **안전한 출력** — Structured Outputs(strict JSON schema), 거부·불완전 응답 처리, 근거 프레임 참조 강제, 과잉 주장(진단·범죄 의도·신원 등) 플래그.

---

## 문서

| 문서 | 내용 |
|---|---|
| [01-architecture.md](docs/01-architecture.md) | Cascade 구조, Cheap CV 계층, 상태 설계 |
| [02-benchmark-design.md](docs/02-benchmark-design.md) | 벤치마크 2종의 설계 원칙과 누수 방지 |
| [03-experiments.md](docs/03-experiments.md) | P0–P4 실험 설정·결과·cascade 설계 결론 |
| [04-runtime.md](docs/04-runtime.md) | 실시간 Fast Alert 런타임과 병목 분석 |
| [05-backend-integration.md](docs/05-backend-integration.md) | 비동기 백엔드 분석 파이프라인 연동 |

## 기술 스택

Python · PyTorch · Ultralytics YOLO26n-pose · OpenCV · FFmpeg · FastAPI · WebSocket ·
OpenAI Responses / Decisions API · Cloudflare Workers AI · JSON Schema · React · TypeScript

## 원본 코드

팀 Organization [477-devhub](https://github.com/orgs/477-devhub/repositories)의 공개 레포에서 제가 작성한 부분입니다.

| 레포 | 커밋 |
|---|---|
| ai-dev | [벤치마크·실험 baseline freeze](https://github.com/477-devhub/ai-dev/commit/2f60576073ba) · [frozen 실험 + Fast Alert 런타임](https://github.com/477-devhub/ai-dev/commit/52fe6fe63d25) |
| backend | [Cheap CV·P1·P4를 비동기 분석 파이프라인에 연결](https://github.com/477-devhub/backend/commit/1c6b83357309) |
| frontend | [실시간 런타임 연동 및 후보 상세 화면 재설계](https://github.com/477-devhub/frontend/commit/a0b5a06e7cdb) |

> 데이터는 AI Hub 공개 데이터셋을 사용했으며, 라이선스에 따라 영상·프레임은 이 레포에 포함하지 않습니다.

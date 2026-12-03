# 01. Cascade 아키텍처

## 문제

477대 규모의 CCTV를 모두 강한 Vision 모델로 상시 분석하면 비용과 지연이 감당되지 않습니다.
실험에서 Vision 경로는 후보 1건당 약 $0.41, 약 85초가 걸렸습니다.
반면 관제 현장에서 필요한 것은 "모든 프레임의 완벽한 이해"가 아니라
**위험할 수 있는 장면을 놓치지 않고 빠르게 관제사 눈앞에 올리는 것**입니다.

## 설계 원칙

| 원칙 | 내용 |
|---|---|
| 관찰과 해석의 분리 | CV는 "무엇이 관찰되었는가"만 기록하고, 사건 의미 해석은 다음 단계가 맡음 |
| 비싼 모델은 필요할 때만 | 대부분은 저비용 Decision 경로에서 판단, 불확실한 사건만 Vision으로 escalation |
| 사람이 최종 판단 | AI 출력은 관제사 Attention Queue의 우선순위·근거로 사용 |
| 버전 고정 | 모델·질문·프롬프트·임계값을 freeze하여 재현 가능하게 운영 |

## 구조

```mermaid
flowchart TB
    subgraph CV[Shared Cheap CV]
      D[YOLO26n-pose<br/>사람 검출 + 17 keypoints] --> T[Timestamp-aware<br/>Sparse Tracker]
      T --> F[Feature Extractor<br/>motion · posture · proximity · entry/exit]
    end
    F --> S[Canonical CV State v1]
    S --> C[Compact Decision State<br/>결정적 serializer]
    C --> P1[Stage 1 Decision]
    P1 --> R{Routing}
    R -->|고신뢰 위험| Q[Attention Queue]
    R -->|불확실 · 경계 · 상호작용 · 다시점| P4[Stage 2 Vision]
    P4 --> Q
    Q --> O[관제사 확인 / 종결 / Audit]
```

## Shared Cheap CV 계층

- **모델:** YOLO26n-pose (COCO 사전학습, 추가 학습 없음). 한 번의 forward로 사람 박스와 자세를 함께 얻어 별도 검출기+자세 모델보다 가볍습니다.
- **추적:** 희소 샘플링(64프레임) 환경에 맞춘 timestamp-aware sparse tracking.
- **특징:** 시간적 움직임, 자세 proxy(서기 → 눕기 전환, 낮은 자세 지속), 사람 간 근접·상대 움직임, 화면 진입/이탈, CV 신뢰도, 다시점 가시성 보완.

## Canonical CV State

모델 독립적인 관찰 상태입니다.

- JSON Schema(draft 2020-12, `additionalProperties: false`)로 형식 고정.
- `fight_detected`, `fall_detected`, `event_type` 같은 **사건 판정 키는 검증 단계에서 거부**합니다. 상태에는 관찰 사실만 담기고, 해석은 다음 단계 모델의 몫입니다.
- 같은 상태를 P1·P2·P3가 공통 입력으로 사용해 모델 간 비교가 공정합니다.

## Compact Decision State

LLM에 프레임 단위 원시 관찰을 그대로 보내지 않고, 결정적 serializer로 요약 상태를 만듭니다.

- 파일 경로, item ID, 지문, 이전 단계의 판정 결과 등은 제거하고, forbidden-key 검사로 유출을 막습니다.
- 후보 1건당 입력 약 2,500~10,000 토큰 수준으로 Decision API 비용을 후보당 $0.0005 이하로 유지합니다.

## Escalation 기준

P3(CV 상태) vs P4(원본 프레임) ablation 결과에서 도출했습니다. 자세한 내용은 [03-experiments.md](03-experiments.md)에 있습니다.

| 사건 특성 | 경로 |
|---|---|
| 뚜렷한 자세 변화(쓰러짐) + 높은 신뢰도 | Stage 1 → 관제사 |
| 경계·담장 의미가 필요한 진입 | Vision escalation |
| 사람 간 상호작용(폭행·충돌) 신뢰도 낮음 | Vision escalation |
| Stage 1 내부 판단 불일치(확률과 범주가 모순) | Vision escalation |
| 다중 카메라 동일 사건 판단 | Vision escalation |

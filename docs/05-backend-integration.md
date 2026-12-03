# 05. 백엔드 비동기 분석 파이프라인 연동

실험에서 freeze한 Cheap CV, P1, P4 모델을 팀 FastAPI 백엔드에 **비동기 분석 작업**으로 연결했습니다.
([커밋 1c6b833](https://github.com/477-devhub/backend/commit/1c6b83357309): +4.7k lines)

## 실행 흐름

```text
등록된 camera + clip_ref + 분석 구간(start_ms / end_ms)
  → 분석 job 생성, 중복 job 조회
  → 고정 프레임 준비 (실제 PTS / frame_id 기록)
  → Cheap CV worker → Canonical CV State
  → Compact State + 고정 질문 → P1 Decision
  → Stage 1 policy 판정 및 기록
  → (필요한 후보) P4 Vision worker
  → common-adapter-v2 → BackendAssessmentMapper
  → 실행 결과 검증 → Incident / Review / Suppressed 반영
  → 기존 snapshot · WebSocket → 프론트 사건 카드 · 상세 · 근거 영상
```

## 구현 내용

| 모듈 | 역할 |
|---|---|
| `app/services/analysis_jobs.py` | bounded queue 기반 분석 job 서비스 |
| `app/api/analysis.py` | 분석 job 생성·조회 HTTP API |
| `app/models/adapters/cascade_v1.py`, `cascade_worker.py` | Cascade 실행과 카메라별 worker |
| `app/models/adapters/cascade_media.py` | 고정 64프레임 준비 |
| `app/models/adapters/frozen_v1/` | 실험에서 freeze한 pose detector, sparse tracker, feature extractor, compact serializer, decision client, visual prompt builder, JSON schema |
| `app/models/adapters/assessment_mapper.py` | 모델 출력을 백엔드 Incident 계약으로 매핑 |
| `frozen_v1/provenance.json` | 실험 원본과의 출처·해시 매핑 |
| `docs/ai-integration.md`, `api-contract.md`, `evaluation-contract.md` | AI 연동, API, 평가 계약 문서 |

## 설계 포인트

- **버전 고정 이식:** 실험 코드를 다시 짜지 않고 frozen 파일을 그대로 옮긴 뒤 provenance로 원본 해시와 연결했습니다. 실험 결과와 운영 동작이 같은 코드에서 나옵니다.
- **기존 계약 유지:** 백엔드의 ModelAdapter → execute → ingest 흐름과 Incident 계약을 바꾸지 않고 어댑터 계층에서 매핑했습니다.
- **Shadow 모드:** 기본 검증 모드에서는 Stage 1 라우팅 판정을 기록만 하고 모든 후보를 P4로 보냅니다. 라우팅 정책을 운영 데이터로 검증한 뒤 켤 수 있게 설계했습니다.
- **카메라별 분석 우선:** 카메라별 분석을 먼저 완성하고, 다중 카메라 사건 자동 병합은 명시적인 후속 범위로 분리했습니다.
- **설정 분리:** 모델·키·경로를 `.env`와 config로 분리하고, `.env.example`만 커밋했습니다.

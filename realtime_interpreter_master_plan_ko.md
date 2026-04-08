# Claude Code 구현용 실시간 영어→한국어 동시 통역 프로그램 개발 계획서
### 개인용 · 로컬 실행 · 무과금 운영 · 고품질/저지연 우선 버전
작성일: 2026-04-08  
문서 목적: Claude Code가 이 문서를 기반으로 바로 설계·구현·테스트에 착수할 수 있도록, 제품 방향·권장 모델·아키텍처·역할별 작업지시·수용 기준을 일괄 정리한다.

---

## 0. 한 줄 결론

이 프로젝트의 1차 정답은 **“Windows 11 전용 데스크톱 앱 + 시스템 오디오 캡처 + 로컬 STT + 로컬 번역 전용 모델 + 실시간 통역 텍스트 패널”**이다.  
기본 권장 조합은 **Qwen3-ASR-1.7B(영어 음성 인식) + TranslateGemma 4B(영→한 번역) + 앱 레벨 glossary 엔진**이며, 개인용 고사양 장비에서는 **TranslateGemma 12B**를 품질 업그레이드 옵션으로 제공한다.  
핵심 이유는 다음과 같다.

- Qwen3-ASR-1.7B는 공식 모델 카드 기준으로 **52개 언어/방언 지원**, **streaming/offline unified inference**, **timestamp 지원**, 그리고 공개 벤치마크에서 Whisper-large-v3 대비 일부 영어/회의 데이터셋에서 더 낮은 WER를 제시한다.
- TranslateGemma는 2026년 공개된 **번역 전용 오픈 모델 패밀리**이며, **55개 언어**를 다루고, 공식 벤치마크에서 4B/12B/27B 스케일별 번역 성능을 제시한다.
- TranslateGemma는 일반 LLM처럼 system prompt나 terminology prompt를 받는 구조가 아니므로, **용어 일관성은 앱의 전처리/후처리 계층**에서 강제해야 한다.
- Electron 공식 문서는 Windows에서 `loopback` 시스템 오디오 캡처를 지원하므로, 화상회의/브라우저/동영상 플레이어의 영어 음성을 입력으로 받는 개인용 도구를 구현하기에 현실적이다.

---

## 1. 문제 정의와 최종 제품 정의

### 1.1 문제 정의
사용자는 대학원 강의나 화상회의에서 외국인이 말하는 영어를 실시간으로 이해하기 어렵다.  
기존 자막이 없거나, 영어 듣기 부담 때문에 핵심 내용을 놓치기 쉽다.  
따라서 필요한 것은 **“기존 영상에 붙은 자막을 번역하는 도구”가 아니라, 시스템에서 재생되는 영어 음성을 거의 실시간으로 한국어로 해석해서 화면에 보여주는 동시 통역형 프로그램”**이다.

### 1.2 최종 제품 정의
- 입력: Zoom / Google Meet / Teams / 브라우저 강의 / 로컬 동영상 플레이어 등에서 재생되는 **영어 오디오**
- 처리:
  1. 오디오 캡처
  2. 영어 STT
  3. 한국어 번역
  4. 화면 표시용 실시간 통역 문장 생성
- 출력: **프로그램 내 통역 패널 또는 오버레이 창에 한국어 통역 텍스트 표시**
- 범위: **개인용 로컬 실행**, API 비용이 들지 않는 구조, 모델은 PC/노트북에 설치
- 비범위: 음성 합성(TTS), 자동 회의록 전체 작성, 기업용 다중 사용자 관리

### 1.3 이 프로젝트에서 “동시 통역”의 의미
이 문서에서 동시 통역은 **오디오 더빙**이 아니라 **실시간 한국어 통역 텍스트 표시**를 뜻한다.  
즉, 외국인이 영어로 말하면 사용자는 자신의 프로그램 화면에서 거의 즉시 한국어 해석을 읽을 수 있어야 한다.

---

## 2. 우선순위와 설계 원칙

### 2.1 우선순위
1. **영어→한국어 품질이 최대한 좋아야 한다.**
2. **지연이 짧아야 한다.**  
   단, “말이 완전히 끝난 뒤 몇 초 후에 문장 전체가 뜨는 번역기”가 아니라 **부분적으로라도 빠르게 의미를 이해할 수 있는 동시 통역형 출력**이어야 한다.
3. **반복 비용이 없어야 한다.**  
   외부 API 호출 기반 운영은 1차 목표에서 제외한다.
4. **개인 장비에서 자주 쓸 수 있어야 한다.**
5. **기술적으로 제어 가능한 구조여야 한다.**  
   즉, STT·번역·용어 처리·UI를 분리해서 바꿔 끼울 수 있어야 한다.

### 2.2 설계 원칙
- **하나의 범용 LLM로 전부 해결하지 않는다.**
- **STT와 번역은 분리한다.**
- **부분 결과(partial)** 와 **확정 결과(final)** 를 분리한다.
- 영어→한국어는 어순 차이 때문에 토큰 단위 직결 번역보다 **의미 단위(chunk)** 기반 통역이 안정적이다.
- 번역 전용 모델이 glossary를 잘 받지 못할 수 있으므로 **용어 엔진은 앱 로직으로 구현**한다.
- 개인용 1차 버전은 **Windows 11 우선**으로 설계한다.
- 하드웨어에 따라 모델 팩을 분리한다.
- 품질과 지연은 추정하지 말고 **실제 장비에서 bake-off**로 결정한다.

---

## 3. 권장 기술 방향

## 3.1 최종 권장안
### 기본 권장 조합(1차 MVP)
- **OS**: Windows 11
- **앱 셸**: Electron + TypeScript
- **추론 서비스**: Python 서비스 분리
- **오디오 입력**: 시스템 오디오(loopback)
- **STT 기본 모델**: `Qwen/Qwen3-ASR-1.7B`
- **번역 기본 모델**: `google/translategemma-4b-it`
- **용어/후처리**: 앱 레벨 glossary protector + enforcer
- **출력 UI**: always-on-top 통역 패널 + 최근 히스토리

### 품질 업그레이드 조합(고사양 옵션)
- **STT**: `Qwen/Qwen3-ASR-1.7B`
- **번역**: `google/translategemma-12b-it`
- **비고**: 더 좋은 번역을 기대할 수 있으나 지연과 장비 요구사항이 증가한다.

### 안정적 대체 조합(호환/저사양)
- **STT**: `openai/whisper-large-v3-turbo` + `faster-whisper`
- **번역**: `google/translategemma-4b-it`
- **비고**: 구축 난이도가 비교적 낮고 생태계가 풍부하다.

### 극저사양 fallback(품질보다 실행 우선)
- **STT**: `faster-whisper` 경량 설정
- **번역**: `Helsinki-NLP/opus-mt-tc-big-en-ko` 또는 `google/madlad400-3b-mt`
- **비고**: 개인용 CPU 중심 환경에서 최소 기능을 유지하는 대안이다.

## 3.2 왜 “단일 범용 LLM 1개”가 아닌가
단일 범용 LLM 하나로 영어 음성을 넣고 한국어 텍스트를 바로 뽑아내는 접근은 겉보기에는 단순하지만, 실제 제품에서는 아래 문제가 크다.

- 음성 인식 오류와 번역 오류가 한 모델 내부에 섞여 원인 파악이 어렵다.
- 실시간 partial/final 제어가 까다롭다.
- 용어 고정, 숫자/고유명사 보존, UI 흔들림 제어가 어렵다.
- 특정 단계만 교체해서 개선하기 어렵다.
- 소비자 장비에서 지연 최적화가 어렵다.

따라서 **실제 제품 구조는 “오디오 → STT → 번역 → 표시”의 계층형 파이프라인**이 더 낫다.

## 3.3 왜 TranslateGemma를 기본 번역기로 보는가
TranslateGemma는 공개 문서 기준으로 2026년 공개된 **번역 전용 오픈 모델 패밀리**이며, 55개 언어를 대상으로 설계되었다.  
4B/12B/27B 모델에 대해 WMT24++/WMT25 결과가 공개되어 있고, 상대적으로 작은 모델도 랩톱·데스크톱 배포를 염두에 두고 소개된다.  
다만 일반 LLM처럼 시스템 프롬프트를 넣는 구조가 아니므로, **“전문용어를 반드시 이렇게 번역하라”** 같은 제어는 앱 로직으로 빼야 한다.

## 3.4 왜 Qwen3-ASR-1.7B를 기본 STT로 보는가
Qwen3-ASR-1.7B는 공식 모델 카드 기준으로 **52개 언어/방언**을 다루고, **streaming과 offline을 같은 모델에서 지원**하며, timestamp도 지원한다.  
공식 벤치마크 표에는 Whisper-large-v3 대비 회의/영어 데이터셋 일부에서 더 낮은 WER가 제시된다.  
즉, 영어 회의/강의 인식의 1차 후보로 볼 만하다.

## 3.5 왜 Whisper 계열을 완전히 버리지는 않는가
Whisper-large-v3-turbo는 여전히 강력한 오픈 ASR 계열이고, 모델 카드 기준으로 99개 언어/ MIT 라이선스를 가진다.  
또한 faster-whisper는 CTranslate2 기반 구현으로, 동일 정확도 기준 `openai/whisper` 대비 더 빠른 실행을 내세운다.  
따라서 Whisper 계열은 **fallback 및 비교 기준선(baseline)** 으로 반드시 유지한다.

---

## 4. 실시간 동시 통역용 핵심 UX 정의

### 4.1 출력 방식
사용자가 보는 최종 결과는 다음 셋 중 하나 또는 조합이다.

1. **미니 오버레이 패널**
   - 항상 위에 표시
   - 현재 통역 1~2줄
   - 이전 통역 1~2줄
   - 회의 화면을 많이 가리지 않음

2. **사이드 패널**
   - 오른쪽 고정
   - 최근 20~100개 통역 문장 스크롤
   - 원문/번역 토글 가능

3. **집중 모드**
   - 큰 글씨
   - 현재 한국어 통역만 크게 출력
   - 강의 이해도 우선

### 4.2 partial/final UX
동시 통역형 UI의 핵심은 “문장이 계속 갈아엎어지지 않는 것”이다.

- **Draft line**: 아직 안정화되지 않은 임시 해석
- **Stable line**: 의미 단위가 확보된 통역
- **Final line**: 문장 종료 또는 강한 무음 이후 확정된 통역

권장 규칙:
- 초기에 지나치게 공격적으로 번역하지 않는다.
- 0.5~1.2초 정도의 안정 구간이 생긴 뒤 초안 표시
- 최종 문장은 기존 draft를 부드럽게 교체
- UI가 깜빡이거나 문장이 계속 바뀌면 실패로 간주

### 4.3 왜 “토큰 단위 번역”이 아니라 “의미 단위 번역”인가
영어→한국어는 어순 차이 때문에, 영어 발화가 끝나기 전에 무리하게 번역하면 문장이 자주 뒤집힌다.  
따라서 다음 기준으로 chunk를 끊는다.

- 짧은 무음
- 구문 경계
- 접속사/쉼표 역할 표현
- STT 안정도
- 문장 길이 상한

즉, **완전한 문장 종결까지 기다리지 않되, 최소한의 의미 단위는 확보한 뒤 통역을 출력**하는 방식이 가장 현실적이다.

---

## 5. 권장 아키텍처

```text
[회의/강의 시스템 오디오]
          ↓
[Audio Capture Layer]
          ↓
[Resample / Mono / VAD / Chunker]
          ↓
[STT Service]
  ├─ Qwen3ASRProvider
  └─ WhisperProvider
          ↓
[Segment Stabilizer]
  ├─ partial tracking
  ├─ stability scoring
  ├─ clause boundary detection
  └─ finalization
          ↓
[Terminology Protector]
          ↓
[Translation Service]
  ├─ TranslateGemmaProvider
  ├─ OpusProvider
  └─ MadladProvider
          ↓
[Terminology Enforcer]
          ↓
[Subtitle/Interpreter Composer]
          ↓
[Overlay UI + History Panel + Settings]
```

### 5.1 모듈 분리 원칙
- **앱 UI** 와 **모델 추론** 을 분리한다.
- Electron은 오디오 캡처와 UI 표시를 맡는다.
- Python 서비스는 STT/번역 추론을 맡는다.
- 모든 모델은 provider interface 뒤에 둔다.
- 모델 교체가 가능해야 한다.
- 저장/로그는 최소화한다.

### 5.2 프로세스 구조
- `apps/desktop`: Electron 데스크톱 UI
- `services/inference`: Python 추론 서버
- `packages/shared`: 타입/프로토콜/설정 스키마
- `packages/glossary`: 용어 엔진
- `packages/subtitle-engine`: partial/final 조합 및 UI용 결과 생성

### 5.3 Windows 우선 이유
Electron 공식 문서 기준으로 `loopback` 시스템 오디오 캡처는 현재 Windows에서 공식 지원된다.  
1차 목표가 개인용 동시 통역이므로, **Windows 11 단일 플랫폼 완성**이 전체 성공 가능성을 가장 높인다.

---

## 6. 모델 전략과 모델 팩

## 6.1 모델 팩 개념
사용자 장비에 따라 성능이 달라지므로 모델을 아래처럼 묶는다.

| 모델 팩 | STT | 번역 | 목표 | 권장 대상 |
|---|---|---|---|---|
| Standard | Qwen3-ASR-1.7B | TranslateGemma 4B | 품질/속도 균형 | 외장 GPU가 있는 일반 노트북/PC |
| Quality | Qwen3-ASR-1.7B | TranslateGemma 12B | 최고 품질 우선 | 고사양 GPU 사용자 |
| Compatibility | faster-whisper + whisper-large-v3-turbo | TranslateGemma 4B | 구축 안정성 | Qwen3-ASR 도입 전/비교 기준 |
| Lite | faster-whisper 경량 설정 | OPUS-MT 또는 MADLAD-400 3B | 실행 우선 | 저사양 테스트 환경 |
| Research | SeamlessM4T v2 또는 Qwen3-Omni 기반 실험 | 직접 S2TT 또는 텍스트 응답 | 실험 | 제품 기본 경로 아님 |

## 6.2 권장 모델별 역할
### STT 1순위: Qwen3-ASR-1.7B
- 장점: 최신 공개 ASR, streaming/offline 통합, timestamp, 공식 벤치 표 제공
- 단점: Whisper 대비 생태계가 아직 상대적으로 덜 성숙할 수 있음
- 역할: 기본 실시간 영어 인식

### STT 2순위: whisper-large-v3-turbo + faster-whisper
- 장점: 널리 검증된 생태계, 빠른 구현, 풍부한 사례
- 단점: Qwen3-ASR 대비 회의/영어 특정 환경에서 열세일 수 있음
- 역할: baseline / fallback

### 번역 1순위: TranslateGemma 4B
- 장점: 번역 전용, 55개 언어, 개인 장비 배치 가능성
- 단점: system prompt/terminology prompting 미지원
- 역할: 기본 실시간 번역

### 번역 2순위: TranslateGemma 12B
- 장점: 더 좋은 품질 기대
- 단점: 장비 요구량과 지연 증가
- 역할: 고사양 옵션

### fallback 번역기: OPUS-MT en-ko / MADLAD-400 3B
- 장점: 로컬 배포가 단순하고 fallback 체인 구축이 쉬움
- 단점: TranslateGemma 대비 자연스러움/정확도 열세 가능성
- 역할: 저사양/장애 시 대체

## 6.3 번역 후처리 모델은 기본에서 제외
Qwen3-8B 같은 범용 다국어 LLM은 instruction following과 translation 능력이 강하지만,  
실시간 통역 1차 경로에 후처리 LLM을 넣으면 지연이 늘고 불안정성이 커진다.  
따라서 **1차 기본 경로에서는 후처리 LLM을 끈다.**  
단, 아래 경우에만 옵션으로 허용한다.

- Study 모드
- Review 모드
- final 문장에 대해서만 간단 압축/가독성 보정

---

## 7. 용어 엔진(glossary engine) 설계

### 7.1 왜 필수인가
TranslateGemma는 공식적으로 일반 LLM식 system prompt나 terminology prompt를 받지 않는다.  
따라서 전문용어와 고유명사를 일관되게 유지하려면, 앱이 직접 용어를 관리해야 한다.

### 7.2 용어 엔진 기본 동작
1. 번역 전 원문에서 용어를 탐지
2. 용어를 placeholder로 보호
3. 나머지 텍스트를 번역
4. 번역 결과에 canonical 한국어 용어 복원
5. 후처리 검증

### 7.3 관리 대상
- 과목명
- 교재명
- 이론/모델명
- 저자명
- 인명/기관명
- 프로젝트명
- 약어
- 숫자와 단위
- 수식 주변 핵심 용어

### 7.4 저장 구조 예시
```json
{
  "courseProfile": "deep_learning_2026_spring",
  "glossary": [
    { "source": "backpropagation", "target": "역전파", "category": "term" },
    { "source": "gradient descent", "target": "경사하강법", "category": "term" },
    { "source": "OpenAI", "target": "OpenAI", "category": "proper_noun" },
    { "source": "RLHF", "target": "RLHF", "category": "acronym" }
  ]
}
```

### 7.5 1차 버전 범위
- 수동 입력
- CSV import/export
- 과목/회의별 glossary profile 저장
- 번역 전/후 치환
- low-confidence 표시

### 7.6 2차 버전 확장
- PDF / 슬라이드 업로드 후 용어 후보 추출
- 최근 transcript에서 후보 용어 추천
- 사용자 승인 기반 반자동 glossary 업데이트

---

## 8. 성능 목표(SLO)와 수용 기준

## 8.1 지연 목표
정확한 수치는 장비마다 다르므로 아래를 **설계 목표치**로 둔다.

- **초안 통역 표시**: 영어 발화 안정화 후 가능한 빨리
- **확정 통역 표시**: 문장 또는 의미 단위 종료 후 사용자가 회의 흐름을 따라갈 수 있는 수준
- **UI 반응**: 버튼/설정/표시 전환 즉시 반응
- **장시간 안정성**: 1회 회의 이상 지속 가능

권장 측정 지표:
- First Draft Delay
- Final Delay
- Segment Drop Rate
- UI Flicker Count
- Average Korean chars/sec displayed

## 8.2 품질 목표
- 사람 평가 기준으로 “회의 이해 가능” 수준
- 전문용어 번역 일관성 확보
- 숫자/이름/고유명사 누락 최소화
- 긴 문장을 화면용 한국어로 적절히 압축
- 과도한 직역/의역 모두 억제

## 8.3 개인용 보안/개인정보 목표
- 오디오/텍스트 기본 비저장
- 사용자가 켠 경우에만 transcript 저장
- 로그에는 민감 원문 최소화
- 외부 API 호출 없음
- 모든 추론은 로컬 기본값

---

## 9. 상세 작업 지시서 — 기획/PM

### 9.1 해야 할 일
- 이 문서 내용을 바탕으로 PRD를 작성하라.
- 제품명을 “실시간 통역 텍스트 패널”로 정의하라.
- 강의 모드와 회의 모드를 분리 정의하라.
- 1차 릴리스 범위를 **Windows 11 + 개인용 + 로컬 추론 + 한국어 텍스트 출력**으로 고정하라.
- 모델 팩 정책서를 작성하라.
- Glossary 정책서를 작성하라.
- 오류/권한/성능 저하 UX 문구를 작성하라.

### 9.2 기능 요구사항 정리
#### 필수
- 시스템 오디오 선택/시작/중지
- 실시간 통역 패널
- partial/final 분리 표시
- 최근 통역 히스토리
- 원문 보기 토글
- glossary 관리
- 설정 저장
- 모델 팩 선택
- 오류 상태 표시

#### 있으면 좋음
- 회의별 프로필
- 지연 보정 슬라이더
- 통역 일시정지
- 핫키
- transcript 저장
- 세션 종료 후 요약

#### 제외
- 음성 더빙
- 자동 회의록 완성본
- 조직 계정/멀티유저
- 모바일 앱
- macOS 1차 지원

### 9.3 완료 기준
- 개발팀이 추가 질문 없이 바로 구현 착수 가능
- 기능 우선순위와 제외 범위가 명확
- 품질/지연 목표가 문서화됨
- 모델 팩 선택 기준이 정의됨

---

## 10. 상세 작업 지시서 — 아키텍트

### 10.1 해야 할 일
- Electron UI와 Python inference service를 분리하라.
- provider abstraction을 설계하라.
- partial/final 상태 머신을 설계하라.
- 설정/세션/로그 정책을 분리하라.
- glossary engine을 모델과 독립 모듈로 설계하라.
- translation orchestrator를 구현 가능한 스키마로 정의하라.

### 10.2 필수 인터페이스 예시
```ts
type TranscriptSegment = {
  id: string
  text: string
  startMs: number
  endMs: number
  isFinal: boolean
  stability: number
  confidence?: number
}

type GlossaryEntry = {
  source: string
  target: string
  category: "term" | "proper_noun" | "acronym"
  preserveCase?: boolean
}

type TranslationRequest = {
  segmentId: string
  english: string
  glossary: GlossaryEntry[]
  mode: "live" | "study"
}

type TranslationResult = {
  segmentId: string
  korean: string
  isFinal: boolean
  lowConfidence: boolean
  glossaryHits: string[]
  provider: string
}
```

### 10.3 설계 원칙
- TranslateGemma adapter는 generic chat wrapper와 분리하라.
- Qwen3-ASR와 Whisper는 동일 이벤트 형태를 반환하라.
- UI는 모델 종류를 몰라도 되게 하라.
- fallback translator chain을 넣어라.
- 품질 모드 변경이 런타임에 가능하게 하라.
- 장기적으로 macOS와 Linux 확장이 가능하게 설계하라.

### 10.4 완료 기준
- 모델 교체가 가능하다.
- partial/final 정책이 코드와 문서에서 일치한다.
- 장애 시 fallback 경로가 존재한다.

---

## 11. 상세 작업 지시서 — 데스크톱 앱/UI 엔지니어

### 11.1 해야 할 일
- Electron 셸을 구성하라.
- 시스템 오디오 캡처 시작/중지 UI를 구현하라.
- 통역 패널(always-on-top)을 구현하라.
- 최근 통역 히스토리 패널을 구현하라.
- 원문/번역 토글을 구현하라.
- 설정 창을 구현하라.
- 모델 팩 다운로드/선택 UI를 구현하라.
- glossary 편집기를 구현하라.

### 11.2 UI 정책
- 회의 화면을 최소한만 가린다.
- 클릭 스루 옵션을 제공한다.
- 큰 글씨/작은 글씨 모드를 제공한다.
- 화면 가장자리 스냅 기능을 넣는다.
- draft와 final이 시각적으로 구분되되 과하지 않아야 한다.
- 통역이 끊기면 즉시 상태 배지로 알린다.

### 11.3 완료 기준
- 사용자가 앱 실행 후 30초 내 시작 가능
- 회의 중 UI가 작업을 방해하지 않음
- 설정이 재실행 후 유지됨

---

## 12. 상세 작업 지시서 — 오디오 캡처/STT 엔지니어

### 12.1 기본 방침
- 1차 기본 STT는 `Qwen3-ASR-1.7B`
- baseline/fallback는 `faster-whisper + whisper-large-v3-turbo`

### 12.2 해야 할 일
- 시스템 오디오 스트림을 받아라.
- mono / resample / chunking / VAD를 구현하라.
- partial transcript와 final transcript 이벤트를 생성하라.
- timestamps를 붙여라.
- 안정도 점수(stability score)를 계산하라.
- 재연결과 끊김 복구를 구현하라.

### 12.3 세부 규칙
- chunk를 너무 길게 잡지 마라.
- 무음과 구문 경계를 활용하라.
- 완전히 흔들리는 partial은 UI로 바로 내보내지 마라.
- final이 오면 이전 partial을 교체하라.
- STT 응답 지연이 쌓이면 backlog 경고를 띄워라.
- STT provider는 모두 공통 타입으로 변환하라.

### 12.4 완료 기준
- 영어 회의 음성이 안정적으로 partial/final로 분리된다.
- 장시간 세션에서 메모리 누수가 없다.
- 같은 오디오로 baseline과 challenger를 비교할 수 있다.

---

## 13. 상세 작업 지시서 — 번역 엔지니어

### 13.1 기본 방침
- 기본 번역기: `TranslateGemma 4B`
- 고품질 옵션: `TranslateGemma 12B`
- fallback: `OPUS-MT en-ko`, `MADLAD-400 3B`

### 13.2 해야 할 일
- TranslateGemmaProvider를 구현하라.
- OpusProvider를 구현하라.
- MadladProvider를 구현하라.
- TranslationOrchestrator를 구현하라.
- glossary protector/enforcer를 구현하라.
- draft/final 번역 정책을 구현하라.

### 13.3 TranslateGemma 전용 주의사항
- 공식 structured chat template를 사용하라.
- `source_lang_code="en"` 과 `target_lang_code="ko"` 를 명시하라.
- system prompt를 넣으려 하지 마라.
- glossary 지시를 프롬프트에 넣지 마라.
- 용어 제어는 앱 레벨에서 처리하라.

### 13.4 번역 정책
- 의미 보존 우선
- 회의 이해용 자연스러운 한국어
- 수식/숫자/고유명사는 보존
- 너무 긴 문장은 화면용 길이로 압축
- 과도한 요약 금지
- 불확실하면 lowConfidence 표시

### 13.5 draft/final 전략
- draft는 더 짧고 안정적인 표현 우선
- final은 문맥을 반영해 더 자연스럽게 보정
- draft를 지나치게 자주 새로 쓰지 마라
- final이 도착하면 이전 line을 부드럽게 교체하라

### 13.6 완료 기준
- 기본 번역기가 안정적으로 동작
- glossary가 일관되게 적용
- fallback chain이 동작
- 잘못된 출력이 UI 전체를 깨지 않음

---

## 14. 상세 작업 지시서 — glossary 엔지니어

### 14.1 해야 할 일
- glossary schema를 정의하라.
- 보호 placeholder 전략을 구현하라.
- 고유명사/약어/전문용어를 분리 관리하라.
- CSV import/export를 구현하라.
- 회의별/과목별 profile 저장을 구현하라.

### 14.2 검증 규칙
- 원문 용어가 보호되었는지
- 번역 후 target term이 정확히 복원되었는지
- 약어 대소문자가 깨지지 않았는지
- 숫자와 단위가 오염되지 않았는지

### 14.3 완료 기준
- 같은 전문용어가 세션 내 일관 번역
- 고유명사/숫자 오류가 눈에 띄게 줄어듦

---

## 15. 상세 작업 지시서 — QA / 평가 엔지니어

### 15.1 핵심 원칙
모델 이름만 보고 선택하지 말고, **실제 회의/강의 음성 데이터로 bake-off** 하라.

### 15.2 평가셋 구성
- 대학원 강의 3개
- Zoom/Meet 회의 3개
- 억양 강한 영어 2개
- 빠른 발화 2개
- 전문용어 다량 포함 2개
- 주변 잡음/겹침 발화 2개

### 15.3 비교 조합
- A: Qwen3-ASR-1.7B + TranslateGemma 4B
- B: Qwen3-ASR-1.7B + TranslateGemma 12B
- C: faster-whisper + TranslateGemma 4B
- D: faster-whisper + OPUS-MT en-ko
- E: faster-whisper + MADLAD-400 3B

### 15.4 평가 지표
- STT WER
- 번역 이해도(사람 평가)
- 용어 정확도
- 숫자/고유명사 정확도
- first-draft delay
- final delay
- UI flicker
- CPU/GPU/RAM 사용량
- 1시간 연속 세션 안정성

### 15.5 완료 기준
- 기본 모델 팩 1개 선정
- fallback 모델 팩 1개 선정
- 각 팩의 장단점 문서화
- 회의/강의별 추천값 정리

---

## 16. 상세 작업 지시서 — 릴리스/운영 엔지니어

### 16.1 해야 할 일
- 앱 본체와 모델 팩을 분리 배포하라.
- 모델 캐시 경로를 사용자 설정으로 노출하라.
- checksum 검증을 넣어라.
- 설정과 glossary를 버전 호환되게 저장하라.
- 민감 로그를 최소화하라.
- crash 보고에 transcript 전체를 포함하지 마라.

### 16.2 정책
- 기본은 오디오/텍스트 비저장
- transcript 저장은 opt-in
- 모델 업데이트는 앱 업데이트와 독립
- 실험 모델 팩은 stable 채널과 분리

### 16.3 완료 기준
- 재설치/업데이트 후 설정이 깨지지 않음
- 모델 다운로드 실패를 복구 가능
- 로그가 민감 정보를 과하게 담지 않음

---

## 17. Claude Code 실행 지침

## 17.1 저장소 구조
```text
realtime-interpreter/
├─ CLAUDE.md
├─ apps/
│  └─ desktop/
├─ services/
│  └─ inference/
├─ packages/
│  ├─ shared/
│  ├─ glossary/
│  ├─ subtitle-engine/
│  └─ protocol/
├─ scripts/
├─ docs/
└─ tests/
```

## 17.2 CLAUDE.md에 반드시 넣을 내용
- 제품 목표: 실시간 영어→한국어 동시 통역 텍스트 프로그램
- 1차 범위: Windows 11, Electron UI, Python inference, 로컬 모델
- 금지사항: 외부 유료 API 의존, raw audio 기본 저장, 마이크 기본 캡처
- 아키텍처 규칙: capture / STT / translation / glossary / UI 분리
- 기본 모델: Qwen3-ASR-1.7B + TranslateGemma 4B
- fallback 모델: faster-whisper + whisper-large-v3-turbo + OPUS/MADLAD
- 테스트 원칙: 핵심 로직에는 단위테스트와 샘플 오디오 회귀 테스트 필수
- acceptance criteria: partial/final, glossary, latency, stability

## 17.3 Claude Code에게 바로 줄 수 있는 초기 작업
### 작업 1 — 스캐폴딩
```text
이 프로젝트는 개인용 로컬 실시간 영어→한국어 동시 통역 프로그램이다.
Windows 11 기준 Electron UI + Python inference service 구조의 모노레포를 생성하라.
apps/desktop, services/inference, packages/shared, packages/glossary, packages/subtitle-engine를 만들고
기본 실행/빌드/테스트 스크립트를 설정하라.
```

### 작업 2 — 시스템 오디오 캡처 + 더미 UI
```text
apps/desktop에 시스템 오디오 캡처 시작/중지 UI와 always-on-top 통역 패널을 구현하라.
실제 모델은 연결하지 말고 더미 partial/final 이벤트를 받아 화면에 표시하게 하라.
draft line과 final line의 교체 규칙을 구현하라.
```

### 작업 3 — STT provider 인터페이스
```text
services/inference에 STTProvider 인터페이스를 정의하고
Qwen3ASRProvider와 WhisperProvider를 추가하라.
partial/final/timestamp/stability를 공통 타입으로 정규화하라.
샘플 오디오로 동작 검증 테스트를 작성하라.
```

### 작업 4 — TranslateGemma adapter
```text
TranslateGemma 전용 adapter를 구현하라.
공식 structured chat template를 사용하고,
source_lang_code='en', target_lang_code='ko'를 명시하라.
system prompt나 terminology prompt를 사용하지 말고,
glossary는 별도 전처리/후처리 모듈로 연결하라.
```

### 작업 5 — glossary 엔진
```text
packages/glossary에 placeholder 기반 glossary protector/enforcer를 구현하라.
용어/고유명사/약어를 분리 관리하고,
CSV import/export 및 세션 프로필 저장을 지원하라.
```

### 작업 6 — TranslationOrchestrator
```text
partial/final 세그먼트를 받아 번역기 호출 시점을 제어하는 TranslationOrchestrator를 구현하라.
지나치게 불안정한 partial에는 호출하지 말고,
최소 안정 구간과 무음/구문 경계 기준으로 draft와 final 번역을 분리하라.
fallback translator chain도 추가하라.
```

### 작업 7 — 실측 평가 harness
```text
샘플 오디오 세트에 대해 STT/번역 조합별 latency, term accuracy, flicker count를 측정하는 evaluation harness를 구현하라.
결과를 CSV와 markdown 리포트로 출력하라.
```

---

## 18. 단계별 개발 순서

### Phase 0 — 제품 고정
- Windows 11 고정
- 개인용 로컬 추론 고정
- 통역 텍스트 패널 목표 확정
- 모델 팩 전략 확정

### Phase 1 — UI/오디오 MVP
- 시스템 오디오 캡처
- always-on-top 패널
- 더미 partial/final 표시
- 설정 저장

### Phase 2 — STT 통합
- Qwen3-ASR 연동
- faster-whisper baseline 연동
- partial/final 안정화
- sample replay 테스트

### Phase 3 — 번역 통합
- TranslateGemma 4B 연동
- glossary 전처리/후처리
- OPUS/MADLAD fallback
- latency 측정

### Phase 4 — 품질 고도화
- TranslateGemma 12B 옵션
- 용어 profile
- low-confidence 표시
- UI polishing

### Phase 5 — 릴리스 준비
- 모델 팩 다운로드 관리자
- installer
- 로그/설정/업데이트 정책
- 베타 테스트

---

## 19. 리스크와 보완책

| 리스크 | 설명 | 보완책 |
|---|---|---|
| CPU-only 환경에서 지연 과다 | 로컬 모델 추론이 느릴 수 있음 | GPU 우선, Lite 팩 제공, 실제 장비 벤치 |
| STT 오류가 번역을 망침 | 회의 억양/잡음/겹침 발화 | Qwen3-ASR/Whisper bake-off, VAD 튜닝 |
| 영어→한국어 어순 차이로 draft 흔들림 | 토큰 단위 번역 불안정 | 의미 단위 chunking, stability threshold |
| 전문용어 일관성 부족 | 모델 자체 프롬프트 제어 한계 | glossary engine 필수화 |
| 시스템 오디오에 잡음이 섞임 | 알림음/기타 오디오 혼입 | 회의 전용 출력 장치 가이드, 추후 앱별 캡처 |
| 모델/라이선스 혼선 | 모델별 라이선스 상이 | model pack metadata + license 안내 |
| UI가 회의 화면을 방해 | 오버레이 배치 문제 | 컴팩트 패널, 투명도, 클릭 스루 |

---

## 20. 최종 추천안

### 20.1 지금 당장 구현할 기본 스택
- **Windows 11**
- **Electron + TypeScript**
- **Python inference service**
- **Qwen3-ASR-1.7B**
- **TranslateGemma 4B**
- **glossary engine**
- **실시간 통역 패널**
- **최근 히스토리**
- **설정 저장**

### 20.2 고사양 장비가 있다면
- 번역기를 `TranslateGemma 12B`로 올려 품질을 비교한다.
- 단, 기본값은 4B로 유지하고, 사용자가 Quality 모드로 전환하게 한다.

### 20.3 저사양 또는 호환성 문제 시
- STT를 `faster-whisper + whisper-large-v3-turbo`로 낮춘다.
- 번역기를 `OPUS-MT` 또는 `MADLAD-400 3B`로 fallback한다.
- 목표는 “실행 가능한 최소 동시 통역” 유지다.

### 20.4 중요한 원칙
이 프로젝트의 핵심은 “최신 모델 이름을 많이 붙이는 것”이 아니다.  
핵심은 **STT 정확도 + chunk 안정화 + glossary + 번역 전용 모델 + 오버레이 UX** 의 조합이다.  
이 다섯 가지가 맞아야 사용자가 회의와 강의를 실제로 이해할 수 있다.

---

## 21. 참고 근거(2026-04 확인)

1. Google AI for Developers — Gemma / TranslateGemma 소개  
   https://ai.google.dev/gemma

2. Hugging Face — `google/translategemma-4b-it` 모델 카드  
   https://huggingface.co/google/translategemma-4b-it

3. Hugging Face Discussion — `google/translategemma-12b-it` terminology/system prompt 제한 설명  
   https://huggingface.co/google/translategemma-12b-it/discussions/2

4. Hugging Face — `Qwen/Qwen3-ASR-1.7B` 모델 카드  
   https://huggingface.co/Qwen/Qwen3-ASR-1.7B

5. Hugging Face — `openai/whisper-large-v3-turbo` 모델 카드  
   https://huggingface.co/openai/whisper-large-v3-turbo

6. GitHub — `SYSTRAN/faster-whisper` README  
   https://github.com/SYSTRAN/faster-whisper

7. Hugging Face — `google/madlad400-3b-mt` 모델 카드  
   https://huggingface.co/google/madlad400-3b-mt

8. Hugging Face — `Helsinki-NLP/opus-mt-tc-big-en-ko` 모델 카드  
   https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-ko

9. Electron 공식 문서 — `desktopCapturer`  
   https://www.electronjs.org/docs/latest/api/desktop-capturer

10. Electron 공식 문서 — `session` loopback audio  
   https://www.electronjs.org/docs/latest/api/session

11. Google AI for Developers — Gemma Terms  
   https://ai.google.dev/gemma/terms

---
이 문서는 **Claude Code가 바로 구현에 착수할 수 있도록 만든 실행용 마스터 문서**다.  
실제 착수 순서는 **Phase 1(UI/오디오) → Phase 2(STT) → Phase 3(번역) → Phase 4(품질/용어) → Phase 5(릴리스)** 를 따른다.
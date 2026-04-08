# 프로젝트 개요
이 프로젝트는 **개인용 로컬 실시간 영어→한국어 동시 통역 텍스트 프로그램**이다.

## 목표
- 화상회의/대학원 강의/브라우저 영상/로컬 플레이어에서 재생되는 **영어 음성**을 받아
- **거의 실시간으로 한국어 통역 텍스트**를 프로그램 화면에 표시한다.
- 기본 출력은 **오디오 더빙이 아니라 텍스트 통역 패널**이다.
- 외부 유료 API 없이 **로컬 모델**로 동작한다.

## 1차 범위
- OS: **Windows 11**
- UI: **Electron + TypeScript**
- 추론: **Python service**
- 입력: **시스템 오디오(loopback)**
- 기본 STT: **Qwen3-ASR-1.7B**
- fallback STT: **whisper-large-v3-turbo + faster-whisper**
- 기본 번역: **TranslateGemma 4B**
- 고품질 옵션: **TranslateGemma 12B**
- fallback 번역: **OPUS-MT en-ko / MADLAD-400 3B**
- 필수 기능: partial/final 통역, glossary, always-on-top 패널, 최근 히스토리, 설정 저장

## 절대 금지
- 외부 유료 API를 기본 경로로 넣지 말 것
- raw audio를 기본 저장하지 말 것
- microphone 캡처를 기본값으로 켜지 말 것
- STT/번역/UI/glossary를 한 모듈로 뭉개지 말 것
- TranslateGemma에 system prompt나 terminology prompt를 넣으려 하지 말 것

## 아키텍처 원칙
- `apps/desktop`: Electron UI + 오디오 캡처 + 오버레이
- `services/inference`: Python STT/번역 추론 서비스
- `packages/shared`: 타입 및 프로토콜
- `packages/glossary`: glossary protector / enforcer
- `packages/subtitle-engine`: partial/final 조합 로직
- 모든 모델은 provider interface 뒤에 둘 것
- UI는 특정 모델 구현을 직접 알지 않게 할 것

## partial / final 정책
- partial은 안정화되지 않은 임시 결과
- final은 문장 종료 또는 강한 무음 뒤 확정된 결과
- partial이 지나치게 흔들리면 UI에 내보내지 말 것
- final이 오면 이전 partial을 부드럽게 교체할 것
- 영어→한국어는 어순 차이가 있으므로 의미 단위(chunk) 기반으로 처리할 것

## glossary 정책
- TranslateGemma는 일반 prompt 기반 terminology 제어가 어려우므로 glossary는 반드시 앱 레벨에서 처리
- 용어 / 고유명사 / 약어 / 숫자를 분리 관리
- 번역 전 placeholder 보호 → 번역 → canonical target term 복원
- 회의/강의별 profile 저장 지원

## 구현 우선순위
1. 모노레포 스캐폴딩
2. Electron 통역 패널 + 시스템 오디오 캡처 MVP
3. STT provider 인터페이스 + Qwen3-ASR / Whisper baseline
4. TranslateGemmaProvider
5. glossary engine
6. TranslationOrchestrator
7. 평가 harness
8. 모델 팩 다운로드/선택 UI
9. 릴리스 준비

## 테스트 원칙
- 핵심 로직에는 단위 테스트 필수
- 샘플 오디오 회귀 테스트 필수
- 최소 비교 조합:
  - Qwen3-ASR-1.7B + TranslateGemma 4B
  - Qwen3-ASR-1.7B + TranslateGemma 12B
  - faster-whisper + TranslateGemma 4B
- 평가 지표:
  - latency
  - term accuracy
  - UI flicker
  - session stability

## 구현 완료 조건
- 시스템 오디오를 받아 partial/final 통역 텍스트가 화면에 표시된다.
- glossary가 적용된다.
- 기본 모델 팩과 fallback 팩이 동작한다.
- 1시간 이상 세션에서 크래시/메모리 누수 없이 동작한다.
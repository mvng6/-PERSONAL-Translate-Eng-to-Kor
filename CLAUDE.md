# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**개인용 로컬 실시간 영어→한국어 동시 통역 텍스트 프로그램**

- 시스템 오디오(loopback)로 영어 음성 수신 → STT → 번역 → 화면에 한국어 텍스트 패널 표시
- 오디오 더빙 없이 텍스트 통역 패널만 출력
- 모든 추론은 로컬 모델로 처리 (외부 유료 API 없음)
- 초기 타겟 OS: **Windows 11**

## Tech Stack

| Layer | Technology |
|---|---|
| UI + 오디오 캡처 | Electron + TypeScript |
| 추론 서비스 | Python |
| 기본 STT | Qwen3-ASR-1.7B |
| fallback STT | whisper-large-v3-turbo + faster-whisper |
| 기본 번역 | TranslateGemma 4B |
| 고품질 번역 | TranslateGemma 12B |
| fallback 번역 | OPUS-MT en-ko / MADLAD-400 3B |

## Monorepo Structure (planned)

```
realtime-interpreter/
├── apps/desktop/          # Electron UI, 시스템 오디오 캡처, 오버레이
├── services/inference/    # Python STT/번역 추론 서비스
├── packages/
│   ├── shared/            # 공통 타입 및 프로토콜 정의
│   ├── glossary/          # GlossaryProtector / GlossaryEnforcer
│   ├── subtitle-engine/   # partial/final 조합 및 UI 전달 로직
│   └── protocol/          # IPC/API 계약 (Electron ↔ Python)
├── scripts/
├── docs/
└── tests/                 # 샘플 오디오 회귀 테스트 포함
```

## Build & Run Commands

> 현재 구현 전 단계. 아래는 스캐폴딩 후 사용할 예정 명령어.

```bash
# Electron 앱 (apps/desktop)
npm install
npm run dev          # 개발 모드 실행
npm run build        # 프로덕션 빌드

# Python 추론 서비스 (services/inference)
pip install -r requirements.txt
python main.py       # 추론 서버 실행

# 테스트
npm test             # TypeScript 단위 테스트
pytest               # Python 단위 테스트
npm run test:regression  # 샘플 오디오 회귀 테스트
```

## Architecture Principles

**절대 지켜야 하는 분리 원칙:**
- `apps/desktop`은 UI 렌더링, 오디오 캡처, 오버레이만 담당
- `services/inference`는 STT/번역 추론만 담당
- `packages/glossary`는 placeholder 기반 용어 보호/복원만 담당
- `packages/subtitle-engine`은 partial/final 조합 로직만 담당
- 모든 모델은 **provider interface** 뒤에 위치 — UI는 특정 모델 구현을 직접 참조하지 않음

**데이터 흐름:**
```
System Audio → Audio Capture → Chunking/VAD → STT Provider
→ Partial/Final Transcripts → GlossaryProtector → Translation Provider
→ GlossaryEnforcer → SubtitleEngine → Overlay UI + History Panel
```

## Partial / Final Policy

- **partial**: STT의 불안정한 임시 결과. 과도하게 흔들리면 UI에 내보내지 않음
- **final**: 문장 종료 또는 강한 무음 후 확정된 결과. partial을 부드럽게 교체
- 청킹은 token 단위가 아닌 **의미 단위(clause/pause/conjunction)** 기반 — 영한 어순 차이 때문

## Glossary Policy

- TranslateGemma는 system prompt / terminology prompt 지원 없음 → **앱 레벨에서 처리 필수**
- 번역 전: 용어/고유명사/약어/숫자를 placeholder로 치환 (GlossaryProtector)
- 번역 후: placeholder를 canonical 한국어 term으로 복원 (GlossaryEnforcer)
- 회의/강의별 glossary profile 저장 지원

## Absolute Prohibitions

- 외부 유료 API를 기본 경로로 사용하지 말 것
- raw audio를 기본으로 저장하지 말 것
- 마이크 캡처를 기본값으로 활성화하지 말 것
- STT / 번역 / UI / glossary를 단일 모듈로 합치지 말 것
- TranslateGemma에 system prompt나 terminology prompt를 추가하지 말 것

## Implementation Priority

1. 모노레포 스캐폴딩 (디렉터리 구조 + 빌드 설정)
2. Electron 통역 패널 + 시스템 오디오 캡처 MVP
3. STT provider 인터페이스 + Qwen3-ASR / Whisper 어댑터
4. TranslateGemmaProvider
5. Glossary engine (placeholder 보호/복원)
6. TranslationOrchestrator (partial/final 제어)
7. 평가 harness (latency / term accuracy / UI flicker / session stability)
8. 모델 팩 다운로드 및 선택 UI
9. 릴리스 준비

## Testing Principles

- 핵심 로직(GlossaryEngine, SubtitleEngine, Orchestrator)에는 단위 테스트 필수
- 샘플 오디오 회귀 테스트 필수 (최소 3가지 모델 조합)
  - Qwen3-ASR-1.7B + TranslateGemma 4B
  - Qwen3-ASR-1.7B + TranslateGemma 12B
  - faster-whisper + TranslateGemma 4B
- 평가 지표: latency, term accuracy, UI flicker 횟수, 세션 안정성(1시간+)

## Completion Criteria

- 시스템 오디오를 받아 partial/final 통역 텍스트가 화면에 표시됨
- glossary가 정확히 적용됨
- 기본 모델 팩과 fallback 팩 모두 동작함
- 1시간 이상 세션에서 크래시 및 메모리 누수 없음

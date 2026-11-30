---
title: "퍼징(Fuzzing) 정리: 기본 개념과 주요 퍼저 비교"
date: 2026-11-30 09:38:56 +0900
categories: [Bug Bounty, 블로그/기술문서]
tags: [리서치, 퍼징, Fuzzing]
---

## 퍼징이란?

퍼징(Fuzzing)은 1989년 University of Wisconsin-Madison의 Barton Miller 교수와 학생들이 개발한 기법으로, 소프트웨어에 의도적이고 무작위적인 데이터를 입력하여 예기치 않은 동작이나 충돌, 메모리 누수, 입력 검증 실패 등을 찾아내는 테스트 기법입니다.

프로그램의 취약점을 찾는 방법은 여러 가지가 있습니다. 프로그램은 입력을 받으면 출력을 내보내는데, 퍼징은 **자동으로 입력을 생성하여 반복적으로 프로그램에 넣고 그 결과를 관찰하는 것**입니다. 퍼징을 좀 더 정확하게 정의하면 다음과 같습니다.

> "Fuzzing refers to a process of repeatedly running a program with generated inputs to test if a program violates a correctness policy."

![퍼저의 동작 구조: 입력 생성, 실행 평가, 설정 갱신의 반복]({{ '/assets/img/posts/fuzzing-overview/fuzzer_workflow.png' | relative_url }})

### 퍼저의 동작 구조

위 그림은 퍼저가 동작하는 흐름을 나타낸 것입니다.

1. **PreProcess (사전 준비)**: 퍼징을 시작하기 전에 필요한 준비를 합니다. 커버리지를 측정하기 위해 프로그램에 계측 코드를 삽입하거나, 처음 사용할 시드(seed) 입력을 준비하는 단계입니다.
2. **Schedule (스케줄링)**: 이번 차례에 어떤 시드를 사용할지, 얼마나 오래 퍼징할지 등을 결정합니다.
3. **InputGen (입력 생성)**: 선택한 시드를 변형하거나 입력 구조에 맞게 새로 만들어 테스트 케이스를 생성합니다.
4. **InputEval (입력 평가)**: 생성한 테스트 케이스를 대상 프로그램에 넣어 실행하고, 크래시 같은 오류가 발생하는지 확인합니다. 이때 실행 정보(execinfos)를 수집합니다.
5. **ConfUpdate (설정 갱신)**: 수집한 실행 정보를 바탕으로 퍼저의 상태를 업데이트합니다. 예를 들어 새로운 코드 경로를 발견한 입력은 다음 시드로 저장합니다.

PreProcess는 처음에 한 번만 실행되고, 이후 2~5번 과정(Schedule → InputGen → InputEval → ConfUpdate)을 계속 반복하면서 점점 더 많은 코드 경로를 탐색합니다. 그림 가운데의 순환 화살표가 바로 이 반복을 나타냅니다.

## 퍼징의 종류

프로그램 내부 정보를 얼마나 활용하느냐에 따라 세 가지로 나눌 수 있습니다.

- **Black-box Fuzzing**: 프로그램의 내부를 알지 못하고, 입력에 따른 출력만 확인할 수 있는 상태에서 퍼징하는 방식입니다.
- **White-box Fuzzing**: 소스 코드 등 프로그램 내부를 모두 아는 상태에서, 이를 분석해 입력을 만들어 퍼징하는 방식입니다.
- **Grey-box Fuzzing**: 프로그램 내부의 일부 정보(예: 코드 커버리지)를 활용하여 퍼징하는 방식입니다.

## 퍼징 기법

### 1. Mutation-based Fuzzing (Dumb Fuzzing)

기존 입력 파일을 기반으로 데이터를 무작위로 변형하여 새로운 테스트 케이스를 생성하는 방식입니다.

- 입력 포맷에 대한 사전 지식이 없음
- 무작위로 바이트를 삽입, 삭제, 치환함
- 구조가 복잡한 파일 포맷에는 잘 작동하지 않지만, 단순한 프로그램이나 에러 핸들링이 약한 코드에서는 효과적임

**대표 도구**: AFL (American Fuzzy Lop), Radamsa, zzuf

### 2. Generation-based Fuzzing (Smart Fuzzing)

입력 포맷의 구조(Grammar, Protocol 등)를 이해한 후, 유효하고 의미 있는 입력을 생성하는 방식입니다.

- 파일 포맷, 프로토콜, API 구조 등을 모델링한 후 그에 따라 입력을 생성
- 포맷이 까다로운 입력(JSON, PNG, PDF, HTTP 등)에 유리
- 구조화된 입력 덕분에 깊은 코드 경로까지 탐색 가능

**대표 도구**: Peach Fuzzer, Boofuzz, Domato(웹용 DOM 퍼저)

### 3. Coverage-guided Fuzzing (Feedback-driven Fuzzing)

테스트 실행 후 얻은 커버리지, 경로 정보, 실행 결과를 피드백으로 받아 다음 테스트 케이스 생성에 반영하는 방식입니다. 앞에서 본 Grey-box Fuzzing과 분류 기준만 다를 뿐, 대부분의 Coverage-guided 퍼저는 Grey-box 방식에 해당합니다.

- 실행 중 새로운 분기 경로에 도달했는지를 기준으로 입력을 평가
- 더 많은 커버리지를 확보할 수 있도록 입력을 점진적으로 진화시킴
- 취약점 탐지에 매우 효과적이어서 현대 퍼저의 표준 방식으로 자리잡음

**대표 도구**: AFL(Edge Coverage 기반), WinAFL, libFuzzer, Honggfuzz, Syzkaller(커널 퍼징)

## 대표 퍼저

### AFL++

코드 커버리지 정보를 활용하여 새로운 실행 경로를 탐색합니다. 프로그램의 실행 경로를 분석하고 입력을 변경하면서, 새로운 경로를 발견한 입력을 저장합니다. 소스 코드가 없는 바이너리도 QEMU 모드 등을 이용해 테스트할 수 있습니다.

### libFuzzer

LLVM 프로젝트에서 제공하는 In-process Coverage-guided Fuzzer입니다. 테스트 대상 라이브러리와 퍼저를 하나의 프로세스로 연결하여 특정 함수를 반복 실행합니다. 프로세스를 매번 새로 시작하지 않아 빠르게 테스트할 수 있습니다.

### Honggfuzz

보안 취약점 탐지에 초점을 맞춘 피드백 기반 퍼저입니다. 소프트웨어 계측뿐 아니라, 지원되는 환경에서는 하드웨어 기반 실행 정보도 활용할 수 있습니다.

### Boofuzz

네트워크 프로토콜 퍼징에 특화된 Python 기반 프레임워크입니다. 프로토콜의 메시지 구조를 정의하고 필드별 입력값을 변경하여 네트워크 서비스의 오류를 탐색할 수 있습니다.

## 퍼저별 차이점

| 비교 항목 | AFL++ | libFuzzer | Honggfuzz | Boofuzz |
|---|---|---|---|---|
| 주요 대상 | 실행 파일·라이브러리 | 함수·라이브러리 | 실행 파일·라이브러리 | 네트워크 서비스 |
| 대표 방식 | Grey-box | Grey-box | Grey-box | 모델 기반 |
| 커버리지 활용 | 지원 | 지원 | 지원 | 기본 방식 아님 |
| 소스 코드 없이 사용 | 가능 | 일반적으로 어려움 | 모드에 따라 가능 | 가능 |
| 주요 언어·환경 | C/C++, 바이너리 | C/C++ | C/C++, 바이너리 | Python 스크립트 |
| 특징 | 범용성 | 함수 단위 고속 실행 | 다양한 피드백 | 프로토콜 구조·상태 |

## 출처

- https://ndb796.tistory.com/522
- https://tjdmin1.tistory.com/22
- https://github.com/AFLplusplus/AFLplusplus
- https://llvm.org/docs/LibFuzzer.html
- https://github.com/google/honggfuzz
- https://boofuzz.readthedocs.io

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="MIRAE ACE3 — Pension AI Agent. AI Festival 2026 team project." />
</p>

<h1 align="center">MIRAE ACE3 · Pension AI Agent</h1>

<p align="center">
  <strong>연금 질문에 문서 근거와 계산 결과를 함께 제시하는 AI Agent</strong><br />
  제10회 미래에셋증권 AI Festival · 연금 Agent 부문 · 미래ace3
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/HyperCLOVA_X-03C75A?style=flat-square&amp;logo=naver&amp;logoColor=white" alt="HyperCLOVA X" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&amp;logo=langgraph&amp;logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&amp;logo=qdrant&amp;logoColor=white" alt="Qdrant" />
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#engineering-highlights">Engineering</a> ·
  <a href="#my-contributions">My Contributions</a> ·
  <a href="#quick-start">Quick Start</a>
</p>

## Overview

연금 질문은 제도 설명, 과세 조건, 실제 금액 계산, 상품 비교가 함께 필요한 경우가 많습니다.
MIRAE ACE3는 질문을 **Policy · Tax/Payout · Product** 영역으로 나누고, 문서 검색과 Python 도구의 결과를 조합해 답변하는 API 서비스입니다.

**계산 도구가 지원하는 항목은 Python으로 계산하고, 답변에 사용한 문서 근거를 함께 반환합니다.**
필수 조건이 부족하면 임의의 값을 채우지 않고 확인할 조건과 조건별 판단을 안내합니다.

| 영역 | 구현한 기능 |
|---|---|
| **Policy** | 가입·이전·중도인출 등 연금 제도와 절차 확인 |
| **Tax / Payout** | 세액공제, 수령한도, 인출 과세, 퇴직급여 관련 검색과 계산 |
| **Product** | 상품 카탈로그 조회, 상품별 문서 검색, 위험·비용·전략 비교 |
| **Evidence** | 답변에 사용한 문서 본문·출처·위치와 계산 결과 검증 |

대회 참가 팀 프로젝트이며, 아래 시스템 설명은 **팀 전체 구현**을 다룹니다. 개인 담당 작업은 [My Contributions](#my-contributions)에 구분했습니다.

## Architecture

<p align="center">
  <img src="assets/architecture.svg" width="100%" alt="Main Supervisor가 Policy, Tax/Payout, Product Agent를 조정하고 문서 검색·계산 도구의 결과를 검증해 답변하는 구조" />
</p>

위 그림은 읽기 쉽게 단순화한 논리 구조입니다. 실제 실행 그래프와 세부 계약은 [Agent Graphs](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/architecture/agent-graphs.md)에 정리되어 있습니다.

오프라인에서는 **문서 → Docling 파싱/OCR → 정규화·청킹 → 인덱싱**으로 검색 자료를 준비합니다.
온라인에서는 Domain Agent별 문서 접근 범위를 제한하고, 검색된 원문 청크와 도구 결과를 검증한 뒤 응답을 조립합니다.

## Engineering Highlights

### 01. 검색 전에 문서의 구조와 누락부터 확인

PDF·DOCX 등 형식이 다른 자료를 공통 청크 형식으로 정규화했습니다. OCR 잡음, FAQ와 일반 본문이 섞인 문서, 자동 파싱 실패 문서를 별도로 처리하고, 원본 대비 누락·중복을 검증했습니다.

**PR #40의 통합 기록:** 연금 참고자료 58개를 점검하고, 참고자료 청크 782개와 상품설명서 청크 18,995개를 합쳐 **19,777개 청크**를 구성했습니다. 이 수치는 해당 PR 당시의 전처리 산출물이며, 검색 정확도나 현재 운영 DB 크기를 의미하지 않습니다. [구현·검증 기록 ↗](https://github.com/nayeon653/MIRAE_ACE3/pull/40)

### 02. 문장 의미와 키워드를 함께 검색

CLOVA `bge-m3` dense embedding과 Kiwi 전처리를 적용한 BM25 sparse 검색을 Qdrant에서 결합합니다. 결과는 RRF로 통합하고, SearchService가 검색 경로와 근거 정제를 담당합니다. Policy·Tax/Payout은 연금 참고자료, Product는 상품 문서를 검색합니다. [검색 설계 ↗](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/qdrant-retrieval-spec.md)

### 03. 숫자의 계산과 사용 조건을 함께 검증

지원하는 계산은 Pydantic 입력 검증과 `Decimal` 기반 Python 함수로 처리합니다. Agent 경계에서는 입력값의 출처와 의미를 확인하고, 검증되지 않은 수치가 최종 답변에 새로 추가되는 경로를 차단하도록 개선했습니다.

예를 들어, 특정 과세 기준을 다른 재원에 적용하는 오류와 계산 실패 후 새 숫자를 생성하는 문제를 회귀 테스트로 다뤘습니다. **PR #168의 특정 질문 10회 반복 검증에서는 미검증 숫자 유출이 0회로 기록되었습니다.** 전체 질의에 대한 정확도 보장이나 대회 점수는 아닙니다. [적용 조건 검증 #166 ↗](https://github.com/nayeon653/MIRAE_ACE3/pull/166) · [최종 응답 검증 #168 ↗](https://github.com/nayeon653/MIRAE_ACE3/pull/168)

## My Contributions

**[@nayeon653](https://github.com/nayeon653)** · 아래는 본인 명의로 병합된 PR을 근거로 정리한 담당 작업입니다.

| 담당 영역 | 구현·개선한 내용 | 근거 |
|---|---|---|
| **Document Pipeline** | 파싱 품질 검증, 상품설명서 정규화·청킹, 연금 참고자료와 통합 코퍼스 구성 | [#26](https://github.com/nayeon653/MIRAE_ACE3/pull/26) · [#36](https://github.com/nayeon653/MIRAE_ACE3/pull/36) · [#40](https://github.com/nayeon653/MIRAE_ACE3/pull/40) |
| **Calculation Tools** | 세액공제·연금 과세·분할 수령·퇴직급여·ISA 이전 기한 등 계산 경로 구현 | [#126](https://github.com/nayeon653/MIRAE_ACE3/pull/126) · [#127](https://github.com/nayeon653/MIRAE_ACE3/pull/127) · [#131](https://github.com/nayeon653/MIRAE_ACE3/pull/131) · [#135](https://github.com/nayeon653/MIRAE_ACE3/pull/135) · [#138](https://github.com/nayeon653/MIRAE_ACE3/pull/138) |
| **Tax/Payout Evaluation** | 기준 성능·실패 유형 확인, 계산 도구 및 도메인 경계 개선 | [#107](https://github.com/nayeon653/MIRAE_ACE3/pull/107) · [#111](https://github.com/nayeon653/MIRAE_ACE3/pull/111) |
| **Numeric Validation** | 과세 기준의 적용 범위 검증, 계산 실패 후 미검증 숫자 생성 차단, 최종 응답 회귀 테스트 | [#164](https://github.com/nayeon653/MIRAE_ACE3/pull/164) · [#166](https://github.com/nayeon653/MIRAE_ACE3/pull/166) · [#168](https://github.com/nayeon653/MIRAE_ACE3/pull/168) |

## Tech Stack

| Layer | Technologies |
|---|---|
| Language & API | Python 3.12 · FastAPI · Pydantic |
| Agent | HyperCLOVA X HCX-007 · LangChain · LangGraph |
| Retrieval | CLOVA bge-m3 · Kiwi · BM25 · Qdrant · RRF |
| Document Processing | Docling · OCR · 정규화·청킹 파이프라인 |
| Calculation | Python · Decimal · 명시적으로 등록된 계산 함수 |
| Quality & Packaging | pytest · Ruff · mypy · uv |

## Quick Start

Python 3.12와 `uv`, CLOVA Studio API 키, 문서가 적재된 Qdrant 환경이 필요합니다.
**원본 문서·전처리 산출물·벡터 DB는 저장소에 포함되지 않으므로, clone만으로 전체 답변 서비스를 재현할 수는 없습니다.**

```bash
git clone https://github.com/nayeon653/MIRAE_ACE3.git
cd MIRAE_ACE3
uv sync --dev
cp .env.example .env
```

`.env`의 CLOVA Studio 및 Qdrant 연결값을 설정한 뒤 실행합니다. Windows PowerShell에서는 `cp` 대신 `Copy-Item .env.example .env`를 사용할 수 있습니다.

```bash
uv run uvicorn pension_agent.api.app:app --env-file .env
```

```bash
curl --fail http://127.0.0.1:8000/health
curl --fail --get http://127.0.0.1:8000/answer \
  --data-urlencode 'question_id=DEMO-001' \
  --data-urlencode 'question=연금계좌를 이전할 수 있나요?'
```

`/health`는 서버 상태를 확인하며, `/answer`는 실제 모델·검색 API를 호출합니다. 위 명령은 호출 형식 예시이며 실행 결과나 서비스 성능을 나타내지 않습니다. [환경 설정·실행 문서 ↗](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/operations/api-server.md)

<details>
<summary><strong>개발 검증 명령</strong></summary>

```bash
make check         # Ruff · mypy · pytest
make build         # Python 배포 패키지
make parser-test   # 별도 Docling 파서 환경 테스트
```

Make 타깃을 사용하려면 `make`가 필요합니다. 파서 환경은 `make setup-parser`로 별도 설치합니다. 세부 실행 범위는 [Makefile](https://github.com/nayeon653/MIRAE_ACE3/blob/main/Makefile)을 참고하세요. README 개편 과정에서는 제품 테스트나 유료 모델 호출을 새로 실행하지 않았습니다.

</details>

## Limitations

- 질문 표현에 따라 라우팅과 검색 결과가 달라질 수 있으며, 도메인이 호출되지 않거나 도구 실행이 완료되지 않는 사례가 남아 있습니다.
- 문서 근거와 수치 적용 조건의 검증 범위는 전체 연금 제도를 포괄하지 않습니다.
- 지원되는 계산은 도구를 우선 사용하며, 제한적인 LLM fallback 조건은 [프로젝트 규칙](https://github.com/nayeon653/MIRAE_ACE3/blob/main/PROJECT_RULES.md)에 정의되어 있습니다.
- 위 검증 수치는 각 PR에 기록된 특정 시점·사례의 결과입니다. 대회 순위, 전체 정확도, 현재 운영 상태는 별도 확인이 필요합니다.

## Documentation

| 읽고 싶은 내용 | 문서 |
|---|---|
| 전체 Agent 실행 구조 | [Agent Graphs](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/architecture/agent-graphs.md) |
| API 요청·응답 계약 | [API Specification](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/specs/api.md) |
| 계산 도구와 입력 검증 | [Calculation Service](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/specs/components/calculation-service.md) |
| 문서 파싱·검색 데이터 준비 | [Document Processing](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/operations/document-parsing.md) · [Qdrant Indexing](https://github.com/nayeon653/MIRAE_ACE3/blob/main/docs/operations/qdrant-indexing.md) |
| 실험·평가 자료 | [Evaluation](https://github.com/nayeon653/MIRAE_ACE3/tree/main/evals) · [Notebooks](https://github.com/nayeon653/MIRAE_ACE3/tree/main/notebooks) |

<details>
<summary><strong>About AI Festival</strong></summary>

미래에셋증권과 네이버클라우드가 공동 개최한 제10회 AI Festival의 연금 Agent 주제로 개발했습니다. 대회 소개는 [주최사 공식 웹진](https://webzine.securities.miraeasset.com/webzine2611/vol2611_page31.php), 모집 포스터는 [대학내일 공모전 안내](https://www.univ20.com/ContestCalendar/Detail/1315)에서 볼 수 있습니다.

상단 배너는 이 저장소를 위한 자체 제작 그래픽이며, 주최사의 공식 홍보물이 아닙니다.

</details>

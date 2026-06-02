<img width="1408" height="768" alt="Gemini_Generated_Image_ojmwheojmwheojmw" src="https://github.com/user-attachments/assets/204ddaaf-c9cd-49fa-acaa-8d18e4e6f510" />

# Liecense Detector

오픈소스 라이선스 코드의 무단 복제와 리팩터링을 탐지하는 ML 기반 코드 유사도 검색 시스템입니다.

단순한 자동 위반 판정이 아니라, 사람이 검토할 수 있도록 신뢰도 높은 후보 코드를 surface 하는 것을 목표로 합니다.

---

## Project Overview

오픈소스 라이선스 코드(GPL, LGPL, MIT 등)는 변수명 변경, 구조 변형, 의미 보존 리팩터링을 거치면 표면적인 코드 비교로는 탐지가 어렵습니다. 본 프로젝트는 GraphCodeBERT 기반 코드 임베딩과 rule-based 정적 분석, kNN 벡터 검색을 결합한 hybrid retrieval 파이프라인으로 이러한 변형된 코드 사용을 탐지합니다.

전체 시스템은 4개의 독립 저장소로 구성되며, 각 저장소는 데이터 수집, 모델, 평가, 사용자 인터페이스라는 명확한 역할을 가집니다.

---

## System Architecture

```
[ 공개 코드 수집 ]
        |
    pipeline  --- Airflow DAG으로 repo 수집, 청킹, 메타데이터 적재
        |
        v
[ 코드 청크 + 임베딩 ]
        |
    ml        --- GraphCodeBERT bi-encoder 학습, 임베딩 추출, 서빙
        |
        v
[ OpenSearch Index ]
        |
    pipeline  --- Hybrid Retrieval API (rule-based + kNN)
        |
        v
[ License Review Reranker ]
        |
        v
[ Production 평가 ]  ---  eval  (TP, TN, FP, FN 4 카테고리 평가셋)
        |
        v
[ 사용자 인터페이스 ]  ---  proxy
```

---

## Repositories

### ml — 모델 학습 및 임베딩 서빙

GraphCodeBERT 기반의 bi-encoder 모델을 학습하고 임베딩을 서빙하는 ML 핵심 저장소입니다.

- Base model: microsoft/graphcodebert-base 125M 파라미터
- Embedding: 768차원 L2 정규화 벡터
- 학습 전략: Contrastive Learning과 Hard Negative Mining을 결합한 다단계 점진 학습 (stage1부터 stage6까지)
- 서빙: ProcessPoolExecutor 기반 DFG 전처리와 TensorRT FP16 transformer 추론을 분리한 split 아키텍처
- 지원 언어: Python, Java, JavaScript, Go, Ruby, PHP, C#
- 성능: RTX 3090 환경에서 초당 365건 처리, 768차원 임베딩 추출

또한 본 저장소의 test-suite 디렉토리에는 production 평가용으로 큐레이션한 364 페어 테스트셋이 포함되어 있습니다. TP, FN, FP, TN 4개 카테고리로 구성되며 휴리스틱 필터, LLM judge, 휴먼 체크 3단계로 검증된 데이터입니다.

### pipeline — 데이터 수집 및 검색 API

공개 저장소를 수집해 검색 가능한 코드 corpus로 변환하고 Hybrid Retrieval API를 제공하는 백엔드 파이프라인입니다.

- repo 수집부터 snapshot 다운로드, 파일 추출, 코드 청킹, 임베딩 적재, 유사도 검색까지 순차 처리
- Airflow DAG으로 batch orchestration
- PostgreSQL에 메타데이터 적재, OpenSearch에 코드 인덱스 구축
- FastAPI 기반 retrieval API 제공
- tree-sitter로 다언어 코드 파싱
- rule-based와 kNN을 결합한 hybrid 검색 지원
- 임베딩 backfill 기능

자동 위반 판정이 아니라 사람이 검토할 수 있도록 신뢰도 높은 후보를 제공하는 데 초점이 있습니다.

### eval — Production Pipeline 평가셋

Production 파이프라인의 end-to-end 성능을 측정하기 위한 평가 데이터셋입니다.

- TP, TN, FP, FN 4개 카테고리 디렉토리로 분류된 코드 샘플
- 각 샘플의 메타정보가 담긴 manifest.jsonl
- Python, Go, JavaScript, Java 등 다언어 케이스 포함
- ml 저장소의 production 평가 파이프라인에서 직접 참조

이 평가셋을 활용해 4회 iteration 끝에 Strict Accuracy 0.866에서 0.926으로, F1 0.809에서 0.896으로 성능을 끌어올렸습니다.

### proxy — 사용자 인터페이스

TypeScript와 Vite 기반의 프론트엔드 게이트웨이입니다. 검색 결과를 사용자에게 시각화하고 검토 워크플로를 제공합니다.

---

## ML Pipeline 상세

본 시스템의 핵심인 ML 파이프라인은 다음과 같이 동작합니다.

### 1. 데이터 수집과 청킹 (pipeline)

Airflow DAG이 주기적으로 공개 저장소를 수집하고 tree-sitter로 함수 단위로 청킹합니다. 각 청크는 raw_code, file_path, language, repo metadata와 함께 OpenSearch와 PostgreSQL에 적재됩니다.

### 2. 임베딩 추출 (ml)

수집된 코드 청크에 대해 GraphCodeBERT 기반 bi-encoder가 768차원 임베딩을 생성합니다. 학습 단계에서는 Contrastive Learning으로 코드 의미 표현을 학습하고, Hard Negative Mining으로 까다로운 false positive 패턴까지 분리할 수 있도록 강화 학습을 수행합니다.

### 3. 인덱싱 (pipeline)

생성된 임베딩은 OpenSearch의 kNN 인덱스에 적재되고, 원본 코드는 rule-based 검색용 inverted index에 함께 등록됩니다.

### 4. Hybrid Retrieval (pipeline)

쿼리 코드가 들어오면 다음 두 경로로 검색합니다.

- rule-based: 코드 구조와 식별자 기반 정적 분석
- kNN: bi-encoder 임베딩 기반 의미 유사도

두 결과를 merge한 후 license review heuristic reranker가 review priority를 산정해 low, medium, high, critical 4단계로 surface 합니다.

### 5. Production 평가 (ml + eval)

eval 저장소의 364 페어 테스트셋을 활용해 6단계 자동 평가 파이프라인과 7단계 신뢰도 검증을 거쳐 Strict Accuracy, F1, 카테고리별 정확도를 정량 측정합니다.

---

## 주요 성과

- Production Strict Accuracy 0.9264, F1 0.8957
- Bi-encoder 단독 성능 대비 production pipeline gap을 4.1pp 이내로 축소
- Rule-based 단독 대비 Strict Accuracy 6.0pp, F1 8.7pp 향상
- False Positive 11건에서 3건으로 축소
- 평가 신뢰도 자체를 별도 검증 스크립트로 입증

---

## Tech Stack

| 영역 | 사용 기술 |
|------|----------|
| Model | GraphCodeBERT, PyTorch, HuggingFace Transformers, TensorRT FP16 |
| Pipeline | Airflow, PostgreSQL, tree-sitter |
| Search | OpenSearch (Hybrid, kNN) |
| API | FastAPI |
| Frontend | TypeScript, Vite |
| Languages | Python, Java, JavaScript, Go, Ruby, PHP, C# |

---

## Repository Map

```
kkbang/
├── ml         모델 학습, 임베딩 서빙, 평가 파이프라인, 테스트셋
├── pipeline   데이터 수집, 청킹, 인덱싱, Hybrid Retrieval API
├── eval       Production 평가 데이터셋 (TP, TN, FP, FN)
└── proxy      사용자 인터페이스
```

---

## License

각 저장소의 라이선스를 따릅니다.

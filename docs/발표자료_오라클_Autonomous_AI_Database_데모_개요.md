# Oracle Autonomous AI Database 기반 문서 벡터화·RAG 데모 — 발표용 개요

> 고객사 발표용: Oracle Cloud 및 Autonomous AI Database 관점에서의 데모 구성과 각 모듈 의미를 정리한 텍스트입니다.  
> PPT 슬라이드에 그대로 또는 요약해서 적용하실 수 있습니다.

---

## 1. 데모 한 줄 요약 (Title / Opening)

**"Oracle Autonomous Database 안에서 문서를 자동으로 벡터화하고, Vector Search + GenAI로 질의응답(RAG)까지 완성하는 엔드투엔드 데모"**

- **키워드:** Oracle Autonomous Database, Object Storage, DBMS_CLOUD_AI, Vector, RAG, Select AI, Cohere Embed/Chat

---

## 2. 데모가 보여주는 가치 (Why This Demo)

- **DB 중심의 AI 파이프라인:** 애플리케이션 서버 없이 **ADB 내부**에서 스케줄러·프로시저만으로 문서 수집 → 청킹 → 임베딩 → 벡터 저장까지 처리
- **Oracle Cloud 네이티브:** Object Storage(파일 저장), ADB(처리·저장·검색), OCI GenAI(Cohere 임베딩/채팅)를 한 생태계로 사용
- **운영 단순화:** 외부 ETL/스크립트 최소화, Credential·프로필만 설정하면 DB만으로 파이프라인 구동
- **RAG 완성도:** 벡터 검색으로 유사 청크를 찾고, 그 컨텍스트로 GenAI 답변 생성 — 실제 업무용 지식봇 구성의 기본 패턴 시연

---

## 3. 데모 아키텍처 (슬라이드: 전체 구성도)

```
[사용자] → PDF/TXT 업로드
    ↓
[OCI Object Storage]  ← 버킷에 파일 저장
    ↓ (주기 폴링)
[ADB Poller]  ← DBMS_SCHEDULER, DBMS_CLOUD.LIST_OBJECTS
    ↓ 작업 등록
[Job Queue 테이블]  ← doc_ingest_jobs (PENDING → CHUNKING → CHUNKED → EMBEDDING → DONE)
    ↓ (Worker 처리)
[ADB Worker 2단계]
  Stage1: 다운로드(GET_OBJECT) → 텍스트 추출(UTL_TO_TEXT) → 청킹(UTL_TO_CHUNKS) → doc_chunks 저장
  Stage2: DBMS_CLOUD_AI.GENERATE(embedding) → embed_vector 업데이트
    ↓
[Vector Table + Vector Index]  ← doc_chunks (chunk_text + embed_vector), 코사인 유사도 검색
    ↓
[RAG / Knowledge Bot]  ← 유사 청크 검색 → OCI Cohere Chat으로 답변 생성
```

**한 슬라이드 문장 예시:**  
"사용자가 Object Storage에 문서를 올리면, Autonomous Database의 Poller가 새 파일을 감지해 Job으로 등록하고, Worker가 2단계(청킹 → 임베딩)로 벡터화합니다. 이 벡터 데이터를 활용해 Vector Search와 GenAI로 RAG 질의응답을 제공합니다."

---

## 4. 각 모듈의 의미 (모듈별 슬라이드용)

### 4-1. Object Storage (OCI)

- **역할:** 고객/내부 문서(PDF, TXT 등)의 **원본 저장소**
- **데모에서의 의미:** "문서가 쌓이는 곳" — ADB는 여기를 주기적으로 조회해 **새 파일만** 감지하고, 다운로드해 처리
- **Oracle Cloud 관점:** OCI 표준 스토리지, ADB와 동일 테넌시에서 Credential 하나로 접근 가능

**PPT용 한 줄:**  
"OCI Object Storage에 올라온 문서를 ADB가 주기적으로 확인하고, 새 파일만 선별해 파이프라인에 넣습니다."

---

### 4-2. Poller (ADB 내부)

- **역할:** **주기적으로** Object Storage 버킷 목록을 조회(`DBMS_CLOUD.LIST_OBJECTS`)하고, "아직 처리하지 않은 오브젝트"를 **Job Queue 테이블**에 INSERT
- **구현:** 저장 프로시저(e.g. `POLL_OBJECT_STORAGE_TO_JOBS`) + **DBMS_SCHEDULER** (예: 1분마다 실행)
- **중복 방지:** `obj_manifest` 테이블로 "이미 본 오브젝트(bucket, object_name, etag)"를 기록해 동일 파일 재등록 방지

**PPT용 한 줄:**  
"ADB 안의 Poller가 매 1분마다 버킷을 조회하고, 새로 올라온 파일만 Job 테이블에 등록합니다. manifest 테이블로 중복 등록을 막습니다."

---

### 4-3. Job Queue 테이블 (doc_ingest_jobs)

- **역할:** 처리할 **문서 단위 작업**을 담는 큐. 상태 값으로 2단계 파이프라인 진행 상황 표현
- **상태 흐름:**  
  `PENDING` → `CHUNKING` → `CHUNKED` → `EMBEDDING` → `DONE`  
  (실패 시: `CHUNK_ERROR`, `EMBED_ERROR` — 각 단계별 재시도 가능)
- **Autonomous Database 관점:** "작업 목록"을 DB 테이블로 두어 트랜잭션·이력·재시도 정책을 DB만으로 관리

**PPT용 한 줄:**  
"각 문서는 Job 한 건으로 등록되고, 상태가 PENDING → 청킹 → CHUNKED → 임베딩 → DONE으로 바뀌며, 실패 시 단계별로 재시도할 수 있습니다."

---

### 4-4. Worker — Stage 1 (청킹)

- **역할:** PENDING(또는 CHUNK_ERROR) Job 한 건을 가져와 **다운로드 → 텍스트 추출 → 청킹**까지 수행
- **주요 API:**  
  - `DBMS_CLOUD.GET_OBJECT`: Object Storage에서 파일 다운로드  
  - `DBMS_VECTOR_CHAIN.UTL_TO_TEXT`: BLOB → 텍스트(예: PDF)  
  - `DBMS_VECTOR_CHAIN.UTL_TO_CHUNKS`: 텍스트 → 청크 목록
- **결과:** `doc_chunks`에 청크 텍스트 저장, `embed_vector`는 NULL(Stage 2에서 채움). Job 상태는 `CHUNKED`

**PPT용 한 줄:**  
"Worker 1단계는 스토리지에서 파일을 받아 PDF를 텍스트로 바꾸고, 적절한 크기의 청크로 나눈 뒤 doc_chunks에 저장합니다. 이때 벡터는 아직 만들지 않습니다."

---

### 4-5. Worker — Stage 2 (임베딩)

- **역할:** CHUNKED(또는 EMBED_ERROR) Job의 청크들에 대해 **벡터 임베딩 생성** 후 `doc_chunks.embed_vector` 업데이트
- **주요 API:**  
  - `DBMS_CLOUD_AI.GENERATE(..., profile_name => 'OCI_COHERE_EMBED', action => 'embedding')`  
  - OCI Cohere Embed 모델(e.g. cohere.embed-v4.0) 사용, Select AI와 동일 Credential(GENAI_CRED) 활용 가능
- **결과:** Job 상태 `DONE`. Vector Index가 있으면 유사도 검색에 활용

**PPT용 한 줄:**  
"Worker 2단계는 DBMS_CLOUD_AI와 OCI Cohere Embed로 각 청크의 임베딩을 만들고, doc_chunks의 embed_vector에 저장해 Vector Search가 가능하게 합니다."

---

### 4-6. doc_chunks + Vector Index

- **역할:** **청크 텍스트 + 임베딩 벡터** 저장. Vector Index로 유사도 검색(ANN) 가속
- **인덱스 예:**  
  `CREATE VECTOR INDEX ... ON doc_chunks(embed_vector) ORGANIZATION INMEMORY NEIGHBOR GRAPH DISTANCE COSINE`
- **Autonomous AI Database 관점:** Oracle 23ai Vector 기능으로 RAG의 "검색" 단계를 DB 안에서 안정적으로 수행

**PPT용 한 줄:**  
"doc_chunks 테이블에 텍스트와 벡터가 함께 저장되고, Vector Index로 코사인 유사도 기반 검색이 빠르게 동작합니다."

---

### 4-7. RAG / Knowledge Bot (데모 UI)

- **역할:** 사용자 **질문** → (선택) 질문 임베딩 → **유사 청크 검색** → 검색된 청크를 **컨텍스트**로 GenAI에 전달 → **한 문단 답변** 생성
- **구성:**  
  - **DB 내 RAG:** 프로시저로 유사 청크 조회 + (선택) DBMS_CLOUD_AI로 답변 생성  
  - **Streamlit Knowledge Bot:** 문서 선택 드롭다운 + 질문 입력 → 해당 문서 내 벡터 검색 → OCI Cohere Chat API로 답변
- **Select AI 연계:** 같은 GENAI Credential/프로필 체계로 채팅·임베딩을 통일 가능

**PPT용 한 줄:**  
"질문을 벡터로 바꾼 뒤 유사한 청크를 찾고, 그 내용을 컨텍스트로 OCI GenAI(Cohere)에 넘겨 답변을 생성하는 RAG 흐름을 DB 프로시저와 Streamlit 데모로 보여줍니다."

---

### 4-8. Setup Pipeline (setup_pipeline.py)

- **역할:** 테이블 생성, Poller/Worker 프로시저 생성, DBMS_SCHEDULER Job 등록을 **한 번에 또는 단계별** 수행
- **의미:** 고객 환경에 맞춰 **네임스페이스·버킷·리전·Credential 이름** 등만 설정하면, ADB에서 파이프라인을 재현하기 쉽게 함

**PPT용 한 줄:**  
"Setup 스크립트로 테이블·프로시저·스케줄러 Job을 한 번에 구성해, 다른 고객사/테넌시에서도 동일 데모를 빠르게 구축할 수 있습니다."

---

## 5. 데모 구성 요약 (슬라이드: 데모 시나리오)

| 순서 | 단계 | 설명 |
|------|------|------|
| 1 | 환경 소개 | Oracle Autonomous Database, Object Storage, OCI GenAI(Cohere) 사용 |
| 2 | 문서 업로드 | Object Storage 버킷에 PDF/TXT 업로드 |
| 3 | 자동 수집 | Poller가 새 파일을 감지해 Job Queue에 등록 (매 1분) |
| 4 | 2단계 처리 | Worker가 청킹 → 임베딩 순으로 처리, 상태는 PENDING → CHUNKED → DONE |
| 5 | 벡터 검색 | doc_chunks + Vector Index로 유사도 검색 확인 (SQL 또는 스크립트) |
| 6 | RAG 데모 | Knowledge Bot에서 문서 선택 후 질문 입력 → 유사 청크 기반 답변 생성 |

**PPT용 한 문단:**  
"먼저 Object Storage에 문서를 올리고, ADB Poller가 이를 감지해 Job으로 넣는 것을 보여준 뒤, Worker가 청킹·임베딩해 벡터 테이블을 채우는 과정을 설명합니다. 마지막으로 Vector Search와 RAG(Knowledge Bot)로 질의응답을 시연합니다."

---

## 6. Oracle Cloud / Autonomous AI Database 관점 정리

- **Autonomous Database:**  
  - Poller·Worker가 **DBMS_SCHEDULER**로 동작 → 별도 애플리케이션 서버 없이 DB만으로 파이프라인 구동  
  - **DBMS_CLOUD**: Object Storage 목록 조회·파일 다운로드  
  - **DBMS_VECTOR_CHAIN**: PDF→텍스트, 텍스트→청크 (DB 내 문서 처리)  
  - **DBMS_CLOUD_AI**: OCI GenAI 연동 — 임베딩(Cohere Embed), 채팅(Select AI / Cohere Chat)  
  - **Vector 타입 + Vector Index**: 유사도 검색을 DB 내에서 안정적으로 제공  

- **Oracle Cloud 통합:**  
  - **Object Storage**: 문서 원본 보관, ADB와 같은 테넌시에서 Credential 기반 접근  
  - **OCI GenAI (Cohere)**: 임베딩·채팅 모두 OCI 컴파트먼트 내에서 호출, 데이터 외부 유출 최소화  
  - **Credential 통일**: Object Storage용 Credential, GenAI용 Credential(GENAI_CRED)을 ADB에 등록해 일관된 보안 정책 적용  

- **운영·확장:**  
  - Worker를 여러 개(예: CHUNK_WORKER_01/02, EMBED_WORKER_01/02) 등록해 처리량 조절  
  - 단계별 상태(CHUNK_ERROR, EMBED_ERROR)로 실패 지점 파악 및 재시도 가능  
  - Setup 스크립트로 테이블·프로시저·스케줄만 배포하면 새 환경에서도 동일 데모 재현 용이  

---

## 7. 슬라이드 제목·불릿 추천 (복사용)

- **표지:** Oracle Autonomous AI Database — 문서 벡터화·RAG 데모  
- **아키텍처:** 데모 전체 구성 — Object Storage → Poller → Job Queue → Worker(청킹·임베딩) → Vector Table → RAG  
- **모듈 1:** Object Storage — 문서 원본 저장, ADB가 주기적으로 새 파일만 감지  
- **모듈 2:** ADB Poller — DBMS_CLOUD.LIST_OBJECTS + 스케줄러, manifest로 중복 방지  
- **모듈 3:** Job Queue — 문서 단위 작업·상태 관리, 2단계 파이프라인 상태 추적  
- **모듈 4:** Worker Stage1 — 다운로드·텍스트 추출·청킹(DBMS_VECTOR_CHAIN)  
- **모듈 5:** Worker Stage2 — DBMS_CLOUD_AI + Cohere Embed로 임베딩 저장  
- **모듈 6:** Vector Table + Index — 청크·벡터 저장, 코사인 유사도 검색  
- **모듈 7:** RAG / Knowledge Bot — 유사 청크 검색 + GenAI 답변 생성  
- **마무리:** Oracle Cloud 한 생태계로 문서 수집·벡터화·RAG까지 DB 중심 구축  

---

이 문서의 문장과 표를 PPT 슬라이드 제목·본문·불릿에 맞게 잘라서 사용하시면 됩니다.  
필요하면 "Autonomous AI Database", "Select AI", "DBMS_CLOUD_AI" 등 용어를 회사/고객사 네이밍에 맞게 바꿔서 사용하시면 됩니다.

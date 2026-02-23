# 🏗️ System Architecture

한밭메이트(Hanbat-Agent)의 기술적 핵심은 **RAG (Retrieval-Augmented Generation)** 아키텍처입니다.  
단순히 모델의 지식에 의존하지 않고, 한밭대학교의 최신 데이터를 실시간으로 검색하여 답변의 신뢰도를 높입니다.

---

## 🔄 전체 데이터 흐름 (Overall Flow)

사용자가 질문을 입력하면 시스템은 다음과 같은 단계를 거쳐 응답을 생성합니다.

1. **Query Embedding**: 사용자의 질문을 벡터 모델을 통해 수치화(Embedding)합니다.
2. **Similarity Search**: 질문 벡터를 **Supabase Vector DB**에 저장된 학교 데이터와 대조하여 관련성이 높은 문서 조각(Chunks)들을 찾아냅니다.
3. **Context Augmentation**: 찾아낸 문서 조각들을 사용자의 질문과 결합하여 '참고 자료'가 포함된 프롬프트를 구성합니다.
4. **Inference**: 최적화된 프롬프트를 **Gemini 3 API**에 전달합니다.
5. **Generation**: Gemini 3가 제공된 근거를 바탕으로 최종 답변을 생성하여 웹 UI에 출력합니다.

---

## 🛠️ 핵심 구성 요소

### 1. AI & LLM (Gemini 3 API)
- **역할**: 자연어 이해 및 문맥 기반 답변 생성
- **특징**: Gemini 3의 긴 컨텍스트 윈도우를 활용해 방대한 학사 규정이나 강의 자료도 한 번에 분석 가능합니다.

### 2. Vector Database (Supabase)
- **역할**: 고차원 벡터 데이터 저장 및 유사도 검색(Semantic Search)
- **특징**: pgvector를 활용하여 별도의 복잡한 인프라 없이 SQL로 벡터 데이터를 관리하며, 효율적인 RAG 시스템을 구현합니다.

### 3. Authentication (Firebase Auth)
- **역할**: 안전한 사용자 인증 및 세션 관리
- **특징**: Firebase의 안정적인 인증 시스템을 통해 사용자별 개인화된 학습 보조(업로드 파일 관리 등) 환경을 제공합니다.

### 4. Frontend & Serverless (Next.js & Cloudflare)
- **역할**: 반응형 웹 인터페이스 및 최적화된 배포 플랫폼
- **특징**: Cloudflare Pages를 통해 전 세계 어디서든 빠른 로딩 속도를 보장하며, Serverless 환경에서 API 비용을 효율적으로 관리합니다.

---

## 📊 데이터 구조 시각화 (Conceptual Diagram)

```mermaid
graph TD
    A[사용자 질문] --> B{Next.js App}
    B --> C[Embedding 모델]
    C --> D[Supabase Vector DB]
    D -- 관련 데이터 추출 --> E[Prompt 제작]
    E --> F[Gemini 3 API]
    F -- 답변 생성 --> B
    B --> G[사용자에게 답변 출력]
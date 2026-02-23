# 🗄️ Database & Search

한밭메이트는 **Supabase**를 메인 데이터베이스로 활용하여, 일반적인 관계형 데이터 관리와 고차원 벡터 검색(Semantic Search)을 통합한 하이브리드 시스템을 구축했습니다.

---

## 🏗️ Database 구조

시스템의 데이터는 크게 세 가지 카테고리로 관리됩니다.

### 1. Vector Storage (RAG 핵심)
- **Extension**: `pgvector` 활용
- **Table**: `documents_embeddings`
- **역할**: 한밭대학교 공지사항, 학사 일정, PDF 파싱 데이터를 벡터화하여 저장합니다.
- **검색 방식**: 코사인 유사도(Cosine Similarity)를 이용한 시맨틱 검색을 수행합니다.

### 2. User Data & Logs
- **Table**: `users`, `chat_history`
- **역할**: 사용자의 프로필 정보와 과거 대화 내역을 보관하여 연속성 있는 대화 경험을 제공합니다.
- **보안**: **RLS (Row Level Security)** 정책을 적용하여, 본인의 데이터만 접근 가능하도록 엄격히 제한합니다.

### 3. Files (Storage)
- **Object Storage**: 사용자가 업로드한 강의 자료 및 족보 PDF 파일을 안전하게 보관합니다.

---

## 🔍 Search Strategy (검색 전략)

사용자의 질문에 대해 최적의 답변 근거를 찾기 위해 두 가지 방식을 병행합니다.

### 📍 Semantic Search (의미론적 검색)
- 질문의 '키워드'가 일치하지 않아도 '의미'가 유사한 문서를 찾아냅니다.
- 예: "장학금 받는 법" 질문 시 → "성적 우수 국가 장학 선발 기준" 문서 검색

### 📍 Hybrid Approach (예정)
- 키워드 기반의 **BM25** 검색과 **Vector** 검색을 결합하여, 고유 명사(건물 번호, 학과명 등)에 대한 검색 정확도를 극대화할 계획입니다.

---

## 🛠️ Supabase 활용 포인트 (Implementation)

```sql
-- 유사도 검색을 위한 SQL Function 예시
create or replace function match_documents (
  query_embedding vector(1536),
  match_threshold float,
  match_count int
)
returns table (
  id bigint,
  content text,
  similarity float
)
language plpgsql
as $$
begin
  return query
  select
    documents.id,
    documents.content,
    1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where 1 - (documents.embedding <=> query_embedding) > match_threshold
  order by similarity desc
  limit match_count;
end;
$$;
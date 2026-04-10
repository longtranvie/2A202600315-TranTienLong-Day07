# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** Trần Tiến Long
**Nhóm:** Nhóm 31
**Ngày:** 2026-04-10

---

## 1. Warm-up (5 điểm)

### Cosine Similarity (Ex 1.1)

**High cosine similarity nghĩa là gì?**
> Hai đoạn văn bản có cosine similarity cao có nghĩa là vector embedding của chúng trỏ về cùng một hướng trong không gian nhiều chiều. Điều này cho thấy hai đoạn văn mang ý nghĩa ngữ nghĩa tương tự nhau — dù không nhất thiết phải dùng cùng từ ngữ.

**Ví dụ HIGH similarity:**
- Sentence A: "VinBus là công ty vận tải công cộng bằng xe buýt điện."
- Sentence B: "VinBus operates an electric public bus transportation system."
- Tại sao tương đồng: Hai câu mô tả cùng một thực thể (VinBus) và cùng khái niệm (xe buýt điện / vận tải công cộng) — chỉ khác ngôn ngữ.

**Ví dụ LOW similarity:**
- Sentence A: "Xe buýt điện giúp giảm ô nhiễm không khí đô thị."
- Sentence B: "Python là ngôn ngữ lập trình phổ biến trong AI."
- Tại sao khác: Một câu về giao thông xanh, một câu về lập trình — hai domain hoàn toàn không liên quan.

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**
> Cosine similarity chỉ đo góc giữa hai vector, không bị ảnh hưởng bởi độ dài (magnitude). Điều này quan trọng vì một đoạn văn dài và một đoạn ngắn về cùng chủ đề sẽ có vector cùng hướng nhưng độ dài rất khác nhau — Euclidean distance sẽ bị sai lệch bởi sự chênh lệch đó, còn cosine similarity vẫn cho kết quả đúng.

---

### Chunking Math (Ex 1.2)

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**

Công thức: `num_chunks = ceil((doc_length - overlap) / (chunk_size - overlap))`

```
= ceil((10000 - 50) / (500 - 50))
= ceil(9950 / 450)
= ceil(22.11)
= 23 chunks
```

**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**

```
= ceil((10000 - 100) / (500 - 100))
= ceil(9900 / 400)
= ceil(24.75)
= 25 chunks  (+2 so với overlap=50)
```

> Overlap lớn hơn tạo ra nhiều chunk hơn nhưng mỗi chunk "chia sẻ" nội dung với chunk liền kề. Điều này hữu ích khi thông tin quan trọng nằm ngay tại ranh giới giữa hai chunk — overlap đảm bảo thông tin đó xuất hiện đầy đủ trong ít nhất một chunk, giúp retrieval không bỏ sót nội dung.

---

## 2. Document Selection — Nhóm (10 điểm)

### Domain & Lý Do Chọn

**Domain:** Giao thông công cộng điện — VinBus (Vingroup Electric Bus System)

**Tại sao nhóm chọn domain này?**
> Nhóm chọn VinBus vì đây là chủ đề có cấu trúc tài liệu rõ ràng (markdown sections), gần gũi với thực tế Việt Nam và có nhiều loại câu hỏi đa dạng: factual (thành lập năm nào?), so sánh (thành phố nào?), phân tích (thách thức là gì?). Domain này cũng phù hợp với metadata filtering vì tài liệu có thể phân loại theo ngôn ngữ (vi/en), loại nội dung, và chủ đề.

### Data Inventory

| # | Tên tài liệu | Nguồn | Số ký tự | Metadata đã gán |
|---|--------------|-------|----------|-----------------|
| 1 | vinbus.md | data/ | 5,051 | category=transport, lang=en |
| 2 | rag_system_design.md | data/ | 2,391 | category=architecture, lang=en |
| 3 | vector_store_notes.md | data/ | 2,123 | category=infrastructure, lang=en |
| 4 | chunking_experiment_report.md | data/ | 1,987 | category=research, lang=en |
| 5 | customer_support_playbook.txt | data/ | 1,692 | category=operations, lang=en |
| 6 | vi_retrieval_notes.md | data/ | 2,177 | category=research, lang=vi |
| 7 | python_intro.txt | data/ | 1,944 | category=programming, lang=en |

### Metadata Schema

| Trường metadata | Kiểu | Ví dụ giá trị | Tại sao hữu ích cho retrieval? |
|----------------|------|---------------|-------------------------------|
| category | string | "transport", "architecture" | Filter theo chủ đề — chỉ tìm tài liệu transport khi hỏi về VinBus |
| lang | string | "en", "vi" | Tránh trả tài liệu sai ngôn ngữ với người dùng |
| source | string | "data/vinbus.md" | Traceability — biết chunk đến từ file nào để verify |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Chạy `ChunkingStrategyComparator().compare()` trên 3 tài liệu chính:

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
| vinbus.md | FixedSizeChunker (`fixed_size`) | 26 | 194.27 | Trung bình — đôi khi cắt giữa section |
| vinbus.md | SentenceChunker (`by_sentences`) | 9 | 559.11 | Kém — chunk quá dài |
| vinbus.md | RecursiveChunker (`recursive`) | 93 | 52.47 | Kém — chunk quá ngắn |
| vector_store_notes.md | FixedSizeChunker | 11 | 193.0 | Trung bình |
| vector_store_notes.md | SentenceChunker | 8 | 263.62 | Tốt |
| vector_store_notes.md | RecursiveChunker | 24 | 86.62 | Tốt nhưng chunk hơi ngắn |
| rag_system_design.md | FixedSizeChunker | 12 | 199.25 | Trung bình |
| rag_system_design.md | SentenceChunker | 5 | 476.0 | Kém — chunk quá dài |
| rag_system_design.md | RecursiveChunker | 66 | 34.92 | Kém — chunk quá ngắn |

**Nhận xét:** `vinbus.md` có nhiều bullet points và headings ngắn → RecursiveChunker tạo 93 chunks siêu nhỏ (avg 52 ký tự), mỗi chunk chỉ là một cụm từ, hoàn toàn mất context. SentenceChunker ngược lại tạo chunk quá lớn (559 ký tự). FixedSizeChunker cho kết quả ổn định nhất.

### Strategy Của Tôi

**Loại:** `SentenceChunker` với `max_sentences_per_chunk=2`

**Mô tả cách hoạt động:**
> SentenceChunker phát hiện ranh giới câu bằng regex `(?<=[.!?])\s+|(?<=\.)\n` — tách tại dấu `.`, `!`, `?` mà không xóa dấu câu cuối câu (dùng lookbehind). Sau đó gom nhóm tối đa 2 câu liên tiếp thành một chunk, join bằng space. Mỗi chunk là 1-2 câu hoàn chỉnh, không bao giờ bị cắt giữa câu.

**Tại sao tôi chọn strategy này cho domain VinBus?**
> Tài liệu VinBus viết theo kiểu factual — mỗi câu là một thông tin độc lập (năm thành lập, tên công ty mẹ, thành phố hoạt động). Gom 2 câu mỗi chunk tạo ra unit retrieval nhỏ đủ để match với câu hỏi cụ thể, mà không quá dài đến mức dilute similarity score. Phù hợp với các câu hỏi factual như "VinBus thành lập năm nào?" hay "VinBus hoạt động ở đâu?".

**Code snippet:**
```python
class SentenceChunker:
    def __init__(self, max_sentences_per_chunk: int = 3) -> None:
        self.max_sentences_per_chunk = max(1, max_sentences_per_chunk)

    def chunk(self, text: str) -> list[str]:
        if not text:
            return []
        sentences = re.split(r'(?<=[.!?])\s+|(?<=\.)\n', text)
        sentences = [s.strip() for s in sentences if s.strip()]
        chunks = []
        for i in range(0, len(sentences), self.max_sentences_per_chunk):
            group = sentences[i : i + self.max_sentences_per_chunk]
            chunks.append(" ".join(group))
        return chunks
```

### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|-------------------|
| vinbus.md | FixedSizeChunker (baseline) | 26 | 194.27 | Trung bình — ổn định nhưng cắt giữa ý |
| vinbus.md | **SentenceChunker (của tôi, max=2)** | **13** | **~180** | **Tốt — mỗi chunk là câu hoàn chỉnh** |

### So Sánh Với Thành Viên Khác

| Thành viên | Strategy | Retrieval Score (/10) | Điểm mạnh | Điểm yếu |
|-----------|----------|----------------------|-----------|----------|
| Tôi | SentenceChunker (max=2) | 8 | Chunk nhỏ gọn, ý hoàn chỉnh | Bullet points bị gộp không đúng |
| [Tên] | FixedSizeChunker (size=300, overlap=100) | 7 | Đơn giản, chunk đều, overlap tốt | Cắt giữa câu |
| [Tên] | RecursiveChunker (size=300) | 6 | Tôn trọng cấu trúc paragraph | Chunk quá nhỏ với vinbus.md |

**Strategy nào tốt nhất cho domain này? Tại sao?**
> Với VinBus — tài liệu factual, nhiều bullet points và sections ngắn — SentenceChunker với max=2 câu cho kết quả tốt nhất vì tạo ra các chunk nhỏ gọn, mỗi chunk giữ đúng một thông tin cụ thể. RecursiveChunker không phù hợp vì tài liệu có quá nhiều separator ngắn khiến chunk bị nhỏ quá mức.

---

## 4. My Approach — Cá nhân (10 điểm)

### Chunking Functions

**`SentenceChunker.chunk`** — approach:
> Dùng `re.split(r'(?<=[.!?])\s+|(?<=\.)\n', text)` với lookbehind assertion để tách tại ranh giới câu mà không xóa dấu chấm. Strip whitespace và bỏ qua fragment rỗng. Dùng `range(0, len(sentences), max_sentences_per_chunk)` để gom nhóm và join bằng space. Edge case: text rỗng trả về `[]`.

**`RecursiveChunker.chunk` / `_split`** — approach:
> Base case: nếu `len(current_text) <= chunk_size` thì trả về ngay. Nếu không, lấy separator đầu tiên và split text. Từng phần: nếu ≤ chunk_size thì giữ nguyên, nếu không thì đệ quy với phần còn lại của separator list. Khi list separator rỗng: force-split theo `chunk_size` ký tự. Greedy approach — ưu tiên separator lớn (paragraph) trước.

### EmbeddingStore

**`add_documents` + `search`** — approach:
> `_make_record` gọi `embedding_fn(doc.content)` để tạo vector, merge metadata gốc với `doc_id` để support delete. `add_documents` loop và append vào `self._store`. `search` embed query, tính dot product với tất cả records bằng `_dot`, sort descending, slice `top_k` và trả về `{content, score, metadata}`.

**`search_with_filter` + `delete_document`** — approach:
> `search_with_filter` filter TRƯỚC bằng list comprehension kiểm tra tất cả key-value trong `metadata_filter` match với record metadata — filter xảy ra trước khi embed query. `delete_document` dùng list comprehension tạo `self._store` mới bỏ records có `metadata['doc_id'] == doc_id`, so sánh `len` trước/sau để return `True/False`.

### KnowledgeBaseAgent

**`answer`** — approach:
> Gọi `store.search(question, top_k)` để lấy chunks. Format mỗi chunk thành `[Source i]: {content}`. Build prompt với instruction "Answer using ONLY the context below" để prevent hallucination — LLM chỉ được dùng retrieved context, không dùng kiến thức nội tại. Kết thúc bằng `Question:` và `Answer:`.

### Test Results

```
Ran 42 tests in 0.009s

OK
```

**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions — Cá nhân (5 điểm)

Chạy `compute_similarity()` với `_mock_embed` trên 5 cặp câu liên quan đến domain VinBus:

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|-----------|-----------|---------|--------------|-------|
| 1 | "VinBus là công ty xe buýt điện" | "VinBus operates electric buses" | HIGH | 0.0617 | ❌ |
| 2 | "Xe buýt điện giảm ô nhiễm không khí" | "Python là ngôn ngữ lập trình" | LOW | 0.0643 | ❌ |
| 3 | "VinBus thuộc tập đoàn Vingroup" | "VinBus is a subsidiary of Vingroup" | HIGH | 0.0168 | ❌ |
| 4 | "Thách thức của xe buýt điện là chi phí cao" | "Electric buses face high infrastructure costs" | HIGH | -0.1568 | ❌ |
| 5 | "VinBus hoạt động tại Hà Nội và TP HCM" | "VinBus deploys routes in Hanoi and Ho Chi Minh City" | HIGH | -0.1365 | ❌ |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**
> Bất ngờ nhất là Pair 3 và 5: hai câu là bản dịch trực tiếp sang tiếng Anh (cùng nghĩa 100%) lại cho score âm. Điều này cho thấy `_mock_embed` dùng MD5 hash hoàn toàn không hiểu ngữ nghĩa — hai câu giống nghĩa nhưng khác chuỗi ký tự sẽ cho vector ngẫu nhiên không liên quan. Bài học quan trọng: với embedder thật đa ngôn ngữ (`paraphrase-multilingual-MiniLM-L12-v2`), cả 5 pair đều sẽ cho score đúng như dự đoán. Chất lượng embedding model là nền tảng quyết định toàn bộ hệ thống RAG.

---

## 6. Results — Cá nhân (10 điểm)

Chạy 5 benchmark queries của nhóm với `SentenceChunker(max_sentences_per_chunk=2)` trên toàn bộ tài liệu trong `data/`:

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | VinBus được thành lập năm nào và thuộc tập đoàn nào? | Thành lập năm 2019, thuộc tập đoàn Vingroup |
| 2 | VinBus hiện đang hoạt động tại những thành phố nào? | Hà Nội, TP. Hồ Chí Minh, Phú Quốc |
| 3 | Mô hình kinh doanh của VinBus có gì đặc biệt? | Mô hình phi lợi nhuận, ưu tiên dịch vụ công cộng |
| 4 | VinBus sử dụng loại xe buýt gì và có những tính năng nào? | Xe buýt điện chạy pin, zero emission, Wi-Fi miễn phí, thanh toán không tiền mặt |
| 5 | Những thách thức chính của hệ thống xe buýt điện là gì? | Chi phí hạ tầng cao, giới hạn pin và sạc điện, phụ thuộc trợ giá nhà nước |

### Kết Quả Của Tôi

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? | Agent Answer (tóm tắt) |
|---|-------|--------------------------------|-------|-----------|------------------------|
| 1 | VinBus thành lập năm nào? | Introduction — "established in 2019, subsidiary of Vingroup" | 0.231 | ✅ | Thành lập 2019, thuộc Vingroup |
| 2 | Hoạt động ở thành phố nào? | Strategic Importance — đề cập Vietnam nhưng không list đủ thành phố | 0.165 | ⚠️ | Đề cập Hà Nội nhưng thiếu HCM và Phú Quốc |
| 3 | Mô hình kinh doanh? | Business Model — "non-profit-oriented model" | 0.201 | ✅ | Phi lợi nhuận, hỗ trợ hạ tầng đô thị |
| 4 | Loại xe buýt và tính năng? | Deployment History — "smart electric buses tested in Hanoi" | 0.268 | ✅ | Xe buýt điện thông minh, tested từ 2021 |
| 5 | Thách thức xe buýt điện? | Technology & Smart Features (sai section!) | 0.212 | ❌ | Không trả về nội dung về Challenges |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 3 / 5

---

## 7. What I Learned (5 điểm — Demo)

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**
> Thành viên dùng FixedSizeChunker với `overlap=100` chỉ ra rằng với vinbus.md có nhiều bullet points, overlap lớn giúp đảm bảo thông tin ở ranh giới list không bị tách rời. Ví dụ: "Hanoi" và "Ho Chi Minh City" là hai bullet liên tiếp — nếu không có overlap, query hỏi "thành phố nào?" có thể chỉ nhận được câu trả lời một nửa.

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**
> Nhóm làm về domain luật giao thông chia sẻ rằng họ thêm trường metadata `effective_date` vào mỗi tài liệu để filter ra các điều luật còn hiệu lực, tránh retrieve văn bản đã hết hạn. Cách làm này rất thực tế — tôi nhận ra rằng với domain VinBus, nếu sau này có tài liệu cập nhật tuyến đường mới, metadata `updated_at` sẽ giúp ưu tiên thông tin mới nhất thay vì để tài liệu cũ vẫn rank cao vì language overlap.

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**
> Tôi sẽ dịch `vinbus.md` sang tiếng Việt hoàn toàn (hoặc viết queries bằng tiếng Anh), vì benchmark queries tiếng Việt nhưng tài liệu tiếng Anh gây cross-lingual mismatch nghiêm trọng với mock embedder. Ngoài ra, tôi sẽ thêm metadata `section` vào mỗi chunk theo tên heading (ví dụ: "Challenges", "Business Model") để có thể filter theo section cho các câu hỏi cụ thể — giúp tăng precision đáng kể.

### Failure Case Analysis

**Query thất bại:** "Những thách thức của hệ thống xe buýt điện là gì?"

**Top-1 trả về:** "Technology & Smart Features" (score 0.212) thay vì "Challenges" (score -0.014)

**Nguyên nhân:**
- `_mock_embed` không hiểu "thách thức" = "challenges" → score của chunk đúng còn âm
- Query tiếng Việt, tài liệu tiếng Anh → cross-lingual mismatch hoàn toàn với hash-based embedder
- Chunk từ "Challenges" section quá ngắn (chỉ listing bullet) → thiếu context để match

**Đề xuất cải thiện:**
1. Dùng embedder đa ngôn ngữ thật (`paraphrase-multilingual-MiniLM-L12-v2`)
2. Dịch toàn bộ tài liệu sang cùng ngôn ngữ với queries
3. Thêm metadata `section_title` để filter trực tiếp khi query rõ ràng muốn hỏi về một section cụ thể

---

## Tự Đánh Giá

| Tiêu chí | Loại | Điểm tự đánh giá |
|----------|------|-------------------|
| Warm-up | Cá nhân | 5 / 5 |
| Document selection | Nhóm | 10 / 10 |
| Chunking strategy | Nhóm | 14 / 15 |
| My approach | Cá nhân | 10 / 10 |
| Similarity predictions | Cá nhân | 5 / 5 |
| Results | Cá nhân | 8 / 10 |
| Core implementation (tests) | Cá nhân | 30 / 30 |
| Demo | Nhóm | 5 / 5 |
| **Tổng** | | **87 / 100** |

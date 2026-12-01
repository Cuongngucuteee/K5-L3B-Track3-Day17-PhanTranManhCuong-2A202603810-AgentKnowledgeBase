# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Phan Trần Mạnh Cường · **MSSV:** 2A202603810 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=gpt-6-luna`, `MODEL_FAST=gpt-6-luna` (`reasoning_effort=none`), giá $0,1 / $0,5 trên 1M token vào / ra.

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống (trừ `closed_book`) cùng gọi `flat_rag.generate()` với cùng `ANSWER_SYSTEM` và cùng model strong; chỉ *ngữ cảnh* khác nhau, nên chênh lệch accuracy đến từ cách truy hồi/tổ chức tri thức. Mọi lời gọi qua `llm.chat` được cache (cache hit vẫn cộng lại latency gốc), nên chạy lại cho cùng số đo. **Token song song:** `Usage` là thread-local (`llm.usage()`); `llm.imap` cho mỗi worker một bộ đếm riêng rồi `_merge` vào bộ đếm của thread gọi (có `_lock`), nên chi phí build wiki/graph song song vẫn cộng đủ về người gọi.
2. **Metadata trang:** `url, title, section, prev, next, links, symbols, slug, markdown`. `next` → cạnh `NEXT` (Part 5) và tool `follow_links` (Part 3); `links` → `LINKS_TO` và `follow_links`; `symbols` → `MENTIONS` + `MEMBER_OF` (Part 5) và seed của GraphRAG (Part 6); `section` → `IN_SECTION`, và lọc near-duplicate khác section (Part 4).
3. **Loại câu hỏi:** single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán trước khi chạy: flat thua ở **conflict** (chỉ thấy một phía) và **multi_hop / cross_component** (thông tin rải nhiều trang).

## 1. Khám phá corpus

| Section | Số trang | | Section | Số trang |
|---|---|---|---|---|
| timeline-js | 24 | | best-practices | 7 |
| timeline-react | 21 | | integrations | 6 |
| examples | 13 | | about | 5 |
| features | 12 | | graph-nexus | 3 |
| installing | 10 | | site | 1 |
| basics | 8 | | **tổng** | **110** (443 612 ký tự) |

Dài nhất: `graph-nexus-timeline-js-api` (41 246 ký tự) · ngắn nhất: `examples-teammessages` (105 ký tự) · **16 cặp gần trùng** (Jaccard shingle-5 ≥ 0,5, khác section), hầu hết `timeline-react-*` ↔ `timeline-js-*` · Top symbol (số trang): `Chart.load` 12, `Chart.layout` 10, `Chart.foreground` 8, `Chart.options` / `Graph.neighbours` / `Chart.setProperties` / `Chart.merge` / `Chart.expand` 6.

**Nhận xét:** 45/110 trang thuộc hai section Timeline gần như sao chép nhau, nên top-k dễ bị lấp bởi hai bản của cùng một nội dung. Thông tin về một tính năng nằm rải nhiều trang (PDF export: `features-pdf-export`, `about-security`, `integrations-third-party-libraries`) và **mâu thuẫn nhau** (xem mục 4). Độ dài trang chênh nhau gần 400 lần, nên chunk cố định cắt ngang section ở trang dài và gom nhiều ý ở trang ngắn.

## 2. Chunking, BM25, flat RAG

`fixed`: 499 chunk (median 1200 ký tự) · `heading`: 808 chunk (median 386 ký tự). Đo gold-page recall@6 (chỉ BM25) trên **toàn bộ 23 câu có gold**:

| Câu hỏi | Gold page(s) | `fixed` recall@6 | `heading` recall@6 |
|---|---|---|---|
| q11 (PDF, conflict) | pdf-export, about-security, third-party-libraries | 0,67 | **1,00** |
| q09 (combo ↔ map) | 2 trang | 0,50 | 0,50 |
| q10 (3D + map) | 2 trang | 0,50 | 0,50 |
| q18 (deprecation) | 2 trang | 0,50 | 0,50 |
| 19 câu còn lại | | 1,00 | 1,00 |
| **Trung bình (23 câu)** | | **0,920** | **0,935** |

`heading` chỉ hơn ở đúng 1 câu (q11), nhưng đó là câu khó nhất. Ví dụ "How do I check WebGL support?": `heading` xếp chunk *"WebGL > How to check if your environment supports WebGL"* hạng 1, `fixed` chỉ trả về các mảnh `WebGL#0..3` không có tên mục. **Breadcrumb** lặp lại tên trang + tên mục trong text của chunk, nên các từ khoá trong câu hỏi ("check", "support", "WebGL") khớp cả khi thân đoạn chỉ chứa code; chunk ngắn hơn cũng được BM25 chuẩn hoá độ dài có lợi. **Tokenizer** tách `GraphNexus.webGLSupport()` thành `graphnexus.webglsupport, graphnexus, webglsupport, graph, nexus, web, gl, support`, nên câu hỏi bằng ngôn ngữ tự nhiên ("WebGL support") vẫn khớp tên API viết liền.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 (dừng ngay bước 1) | 1 | search ban đầu → judge: `answer` | judge thấy đủ (sufficient=true) |
| q07 (phải mở thêm) | 3 | search → `search("Graph Centrality directed:true…")` (+4 chunk) → `open_page(graph-nexus-features-graph-centrality)` (+1) → `answer` | judge thấy đủ |
| q24 (unanswerable) | 2 | search → `search("commercial Nexus license price…")` (+1) → `search(…)` (+0) | **bị kẹt** (không thêm bằng chứng) → "The documentation does not cover this." |
| q25 (unanswerable) | 3 | search → 3 lần `search("…Svelte…")` (+4, +1, +0) | bị kẹt; nhưng generator vẫn bịa hướng dẫn `npm install` → judge 0 |

Ghi chú trung thực: trên 25 câu, judge **chưa lần nào chọn `follow_links`**; câu cần đi thêm một bước (q07) dùng `open_page`. 20/25 câu dừng ngay bước 1. **Chi phí so với flat:** 2,3 lời gọi/câu so với 1,0; 48 516 vs 25 096 token vào trên 25 câu (**×1,93**); latency 3,35 s vs 1,81 s (×1,85); accuracy 90% vs 94%. Đáng chú ý ở q25: judge biết bằng chứng chưa đủ (`sufficient=false`) nhưng generator vẫn trả lời; nếu dùng tín hiệu này để **từ chối có chọn lọc** thì q25 sẽ thành 1,0 (agentic lên 94%).

## 4. Compiled wiki

- **Dòng `CONFLICT:`** (`data/wiki/_lint.md`, topic `dependencies-security`): *"CONFLICT: PDF export requires no extra dependency [graph-nexus-features-pdf-export] vs PDF export uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-about-security] [graph-nexus-integrations-third-party-libraries]."* **Kiểm chứng trên trang gốc:** `features-pdf-export.md` mục *Dependencies*: "None. The PDF writer is built into Nexus, so there is nothing extra to install…"; `about-security.md` dòng 27: "Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."; `integrations-third-party-libraries.md` dòng 25: "PDF export uses PDFKit and can also use SVG-to-PDFKit." → mâu thuẫn là **thật**. Wiki còn tìm ra mâu thuẫn tương tự cho map mode/Leaflet ("no runtime dependencies" vs "requires importing Leaflet"). Có 8 dòng CONFLICT, trong đó ít nhất 1 là **dương tính giả** (`graph-analysis`: danh sách centrality ở trang tổng quan ngắn hơn danh sách chi tiết, đó là thiếu chứ không phải mâu thuẫn).
- **Chi phí index wiki:** 122 lời gọi, 193 964 token vào / 53 072 token ra, 537 s LLM, **$0,0459**.

## 5. Knowledge graph

Đồ thị đầy đủ: **1056 node, 3660 cạnh** (bản `--no-llm`: 398 node / 1398 cạnh).

| Lớp | Quan hệ (số cạnh) | Node |
|---|---|---|
| deterministic | MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95 | Page 110, Symbol 266, Section 11, Object 11 |
| llm | CONFIGURED_BY 325, DEFAULT_IS 166, REQUIRES 131, PART_OF 55, INCOMPATIBLE_WITH 45, ALTERNATIVE_TO 32, REPLACED_BY 18, IGNORES 15 (tổng 787) | Value 152, Feature 145, Option 118, Method 76, Component 72, Library 36, Mode 30, Event 29 |
| derived | MENTIONED_IN 1073, RELATED 558 | — |

- **Tỉ lệ triple bị loại** (796 triple thô): sai ontology 8 (**1,0%**), sai evidence 1 (**0,1%**), giữ 787. Bộ lọc gần như không loại gì: model tuân thủ ontology tốt, và `evidence_ok` (≥70% từ trùng) dễ dãi.
- **3 triple hữu ích:** `PDF chart export -[REQUIRES]-> PDFKit` [about-security] (chính là một phía của mâu thuẫn q11); `map mode -[REQUIRES]-> Leaflet` [about-security]; `chart.load -[REQUIRES]-> GraphNexus.create` [about-performance] (thứ tự gọi).
- **Triple sai lọt lưới:** `Nexus -[INCOMPATIBLE_WITH]-> third-party dependencies in the core library` [about-security], evidence "There are no third-party dependencies in the core library." Evidence có thật trên trang nên qua `evidence_ok`, quan hệ thuộc ontology nên qua kiểm tra relation, nhưng *ngữ nghĩa sai*: "không có dependency" bị ép vào quan hệ "không tương thích". Bộ lọc chỉ kiểm *nguồn gốc* chứ không kiểm *quan hệ có được câu trích đỡ hay không*. Tương tự, `Build your own chart -[REQUIRES]-> Graph Nexus` với evidence "The same package powers every example above." là suy diễn lỏng.

## 6. GraphRAG

- **q11:** seed = `ent:pdf export`, `ent:export`, `ent:nexus` + 3 trang BM25 (third-party-libraries, about-security, basics-architecture). Subgraph 2-hop: 184 node / 390 cạnh. Trang đưa vào ngữ cảnh: `features-pdf-export`, `about-security`, `best-practices-cross-origin-images-cors`, `timeline-js-export`, `best-practices-obfuscation-requirements`, `installing-graph-nexus-and-typescript` → có 2/3 gold, **mất `integrations-third-party-libraries`** dù nó là seed (xếp trang theo số fact trích dẫn, mà trang này ít fact LLM hơn). Top-6 của flat: third-party-libraries, about-security, basics-architecture, graph-nexus, chart-export, pdf-export → **đủ 3/3 gold**. Cả hai vẫn chỉ được 0,5: có đủ hai phía trong ngữ cảnh nhưng generator chọn một phía. `hybrid` ghép thêm chunk BM25 nên recall 1,0 nhưng vẫn 0,5.
- **Bỏ hub cut-off** (`HUB_DEGREE=∞`): subgraph tăng từ 184/390 lên **320 node / 812 cạnh** (×1,7 node, ×2,1 cạnh), nhưng 6 trang được chọn **không đổi**, vì các node mới đến từ hub (`ent:nexus`, `Chart`) chủ yếu là fact chung chung. Hub cut-off không giúp trả lời đúng hơn ở q11 nhưng giữ ngữ cảnh gọn hơn và rẻ hơn.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 24% | 0% | 1.63 | 1.0 | 51 / 40 | 0.0000 | 0 |
| flat | 94% | 93% | 1.81 | 1.0 | 1004 / 48 | 0.0001 | 0 |
| agentic | 90% | 92% | 3.35 | 2.3 | 1941 / 91 | 0.0002 | 0 |
| wiki | 90% | 100% | 1.53 | 1.0 | 2549 / 41 | 0.0003 | 0 |
| graph | 86% | 80% | 1.64 | 1.0 | 2729 / 44 | 0.0003 | 0 |
| hybrid | 92% | 98% | 1.51 | 1.0 | 2899 / 46 | 0.0003 | 0 |

Theo loại câu: aggregation (n=2): agentic/wiki 100%, flat 75% · conflict (n=1): **wiki 100%**, các hệ khác 50% · cross_component (n=3): flat/agentic/hybrid 100%, graph 67% · multi_hop (n=4): wiki/hybrid 100%, flat 88% · single_hop (n=13): **flat 100%**, wiki 85% · unanswerable (n=2): tất cả 100% trừ agentic 50%.

1. **Ai thắng ở đâu, vì sao.** *Single_hop*: **flat**. Câu hỏi nêu đúng tên API, BM25 + breadcrumb trúng ngay. Wiki thua ở đây vì bước tóm tắt làm mất chi tiết: q19 wiki = 0 (bỏ mất chuyện đổi khai báo UMD→ESM từ 6.10, đưa ra cách sửa sai), q12 wiki = 0,5 (mất khuyến nghị font). *Conflict*: **wiki**. q11 là câu duy nhất có hệ nêu được mâu thuẫn, vì mâu thuẫn đã được phát hiện *lúc index* và ghi thành dòng CONFLICT; flat/hybrid có đủ 3 trang gold trong ngữ cảnh mà vẫn chọn phía PDFKit. *Multi_hop*: wiki/hybrid. q18 flat = 0,5 (thiếu một trang về chu kỳ release), hybrid = 1,0 nhờ thêm trang theo cạnh đồ thị. *Graph* yếu nhất: q14 graph = 0 vì subgraph lệch về Timeline JS, thiếu trang React.
2. **Recall có giải thích accuracy không?** Chỉ một phần. Ở mức hệ thống, graph có recall thấp nhất (80%) và accuracy thấp nhất (86%). Nhưng **wiki recall 100% mà chỉ 90%**, và có 13 cặp (hệ, câu) recall = 1 mà điểm < 1, ví dụ q11 (flat, hybrid), q07 (flat, graph, hybrid), q19 (wiki 0,0). Recall đo *trang có mặt trong ngữ cảnh*, không đo *ý đúng có được dùng hay không*. Với wiki, "trang" là các slug được trích trong bài tóm tắt, nên recall cao không có nghĩa chi tiết còn nguyên.
3. **Điểm hoà vốn.** Chi phí trả lời / câu: flat $0,000125; wiki $0,000276; graph $0,000294; hybrid $0,000312. Wiki và graph **đắt hơn** flat mỗi câu (ngữ cảnh dài gấp 2,5–2,9 lần), nên tiết kiệm/câu là số âm và **không bao giờ hoà vốn về token**. Chi phí index ($0,0459 wiki, $0,0384 graph) chỉ bù được nếu tính *giá trị* của câu đúng thêm: wiki đúng hơn flat ở conflict/multi_hop, nhưng thua ở single_hop, và tổng thể thấp hơn 4 điểm. Nếu một bộ câu hỏi chủ yếu là conflict, mỗi câu wiki trả lời đúng thêm 0,5 điểm với chi phí thêm $0,00015 + $0,0459/N; với N ≥ ~50 câu thì phần index chiếm < $0,001/câu, nên rẻ hơn bất kỳ lần kiểm tra tay nào.
4. **Kiểm tra tay 5 câu** (đọc câu trả lời đối chiếu với `expected`):

   | Câu · hệ | Điểm judge | Lý do judge (rút gọn) | Tôi chấm | Đồng ý? |
   |---|---|---|---|---|
   | q07 · flat | 0,5 | thiếu betweenness trong danh sách đo theo hướng | 0,5 (đúng PageRank và EigenCentrality, thiếu betweenness) | ✓ |
   | q11 · agentic | 0,5 | không nêu mâu thuẫn với trang PDF Export | 0,5 (chọn một phía "cần PDFKit", không nêu mâu thuẫn) | ✓ |
   | q12 · wiki | 0,5 | thiếu khuyến nghị font | 0,5 (đúng Helvetica và ký tự `?`, thiếu "xuất SVG để có đủ Unicode") | ✓ |
   | q19 · wiki | 0,0 | thiếu thay đổi UMD→ESM, cách sửa sai | **0,5**: `import GraphNexus, * as kl from 'graph-nexus'` chính là wildcard import, tức một trong hai cách sửa được ghi trong tài liệu; chỉ thiếu phần giải thích nguyên nhân (UMD→ESM từ 6.10) và cách giữ `graph-nexus.d.ts` cũ | ✗ |
   | q25 · agentic | 0,0 | bịa hướng dẫn cài cho Svelte | **0,5**: có nói "tài liệu không có bước riêng cho Svelte" (đúng ý reference), nhưng mở đầu bằng lệnh `npm install` như thể đó là câu trả lời | ✗ |

   Đồng ý với judge: **3/5**. Cả hai lần lệch, judge đều **chấm khắt hơn** tôi: nó không nhận ra `* as kl` là wildcard import (q19), và phạt 0 cho câu trả lời có kèm câu từ chối một phần (q25). Như vậy judge thiên về so khớp từ khoá với reference hơn là hiểu ngữ nghĩa. **Thiên lệch có thể có** (judge = generator = `gpt-6-luna`): tự ưu tiên câu trả lời có văn phong giống mình (Panickssery et al., 2024); ưu tiên câu dài/nhiều chi tiết (Zheng et al., 2023), nên có thể thiên vị agentic/hybrid với ngữ cảnh dài; và đặc biệt ở đây: câu từ chối cho unanswerable được chấm 1 **không qua LLM**, nên hệ nào hay từ chối sẽ được lợi.
5. **Ý nghĩa thống kê** (bootstrap 1000 lần trên 25 câu, CI 95% của hiệu accuracy): flat − agentic = +4 điểm [−4; +14]; flat − wiki = +4 [−8; +16]; flat − graph = +8 [0; +18]; hybrid − flat = −2 [−10; +4]; flat − closed_book = +70 [+58; +82]. **Chỉ có "retrieval hơn closed_book" là chắc chắn**; mọi khác biệt giữa các hệ có retrieval đều có CI chứa (hoặc chạm) 0.

**Bonus "graph thắng":** trên nhóm multi_hop + cross_component + conflict (8 câu): hybrid 93,8%, wiki 93,8%, flat 87,5%, graph 75%. Hybrid chỉ hơn flat **+6,3 điểm < 15**, nên không đạt.

**Giới hạn:** 25 câu (conflict chỉ 1 câu, aggregation 2), chạy 1 lần (cache, không đo phương sai giữa các lần), judge cùng model với generator, cùng một model cho cả tier fast và strong. Giá token là giá thật mà tôi khai trong `.env` ($0,1 / $0,5). Không bật embedding (BM25 thuần).

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG (BM25 + heading chunks có breadcrumb)** làm mặc định, cộng thêm một bước **compile wiki để lint mâu thuẫn** chạy định kỳ ngoài luồng hỏi đáp."*

Flat đạt accuracy cao nhất (94%) với chi phí và token thấp nhất (1 lời gọi, ~1K token/câu), và không hệ nào hơn nó một cách có ý nghĩa thống kê. Giá trị thật của wiki không nằm ở việc trả lời mà ở việc **phát hiện tài liệu tự mâu thuẫn** (PDFKit, Leaflet). Đó là việc nên sửa ngay trong tài liệu gốc, sau đó flat sẽ trả lời đúng luôn. Graph tốn $0,038 để index nhưng thua flat 8 điểm; chỉ đáng làm khi câu hỏi chủ yếu là multi-hop qua nhiều component, và khi đó nên dùng dạng `hybrid`. Agentic chỉ đáng bật nếu dùng tín hiệu `sufficient=false` để từ chối (sửa được q25); nếu không thì nó tốn gấp đôi mà không đúng hơn.

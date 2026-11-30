# Bản đồ nhớ (TIẾNG VIỆT) — CCAR-P New (113 câu)

> **Mục đích:** hiểu bằng tiếng Việt TRƯỚC, sau đó sang [CCAR-P-BanDoNho-113.md](CCAR-P-BanDoNho-113.md) luyện nhận mặt câu gốc tiếng Anh.
> **Giữ nguyên thuật ngữ gốc** (least privilege, MCP, Tool Search, prompt caching, RAG, ADR, SLA/SLO, RBAC, guardrail, HIPAA, GDPR, BAA, PHI/PII, Haiku…) vì đề thi dùng đúng các từ này.
> **Cách đọc:** `🔖` bối cảnh · `❓` câu hỏi · `✅` đáp án đúng (mỗi đáp án một dòng) · `❌` phát biểu SAI.
> **Lưu ý chống xáo đáp án:** câu Yes/No và Ghép **gắn đáp án vào từng phát biểu/từng dòng**, KHÔNG học theo thứ tự — phòng thi có thể đảo vị trí. Chữ cái A/B/C chỉ để đối chiếu file tiếng Anh, lúc thi bám **nội dung** chứ không bám chữ cái.
> **Nguyên tắc chung:** đáp án đúng luôn "đúng mực, phạm vi hẹp, có đo lường, nhiều lớp"; đáp án sai hay dùng từ tuyệt đối (all/every/never/entirely/làm lại từ đầu/tắt hết…).

---

- [ ] **Câu 1** · _Chọn 1_
  - 🔖 Cấu hình quyền tool cho trợ lý Claude.
  - ❓ Thiết kế phân quyền nào áp dụng **least privilege** tốt nhất?
  - ✅ **B)** Allow-list theo vai trò, chỉ đúng 2 tool cần (đọc KB + ghi draft), enforce ở tầng điều phối.

- [ ] **Câu 2** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Chạy thí nghiệm A/B so sánh 2 prompt, random assignment.
  - ❓ Hai bước phải làm **TRƯỚC** khi chạy thí nghiệm?
  - ✅ **A)** Xác định minimum detectable effect size + cỡ mẫu đủ power.
  - ✅ **C)** Định nghĩa giả thuyết + metric thành công chính.

- [ ] **Câu 3** · _Chọn 1_
  - 🔖 Review quy tắc quyền Claude Code của đồng nghiệp cho triển khai doanh nghiệp.
  - ❓ Phản ứng phù hợp nhất?
  - ✅ **C)** Thay Bash không giới hạn bằng pattern tool phạm vi hẹp (chỉ lệnh cần), thêm deny rule cho thao tác nhạy cảm.

- [ ] **Câu 4** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Kiến trúc sư quản lý kỳ vọng stakeholder giữa chừng dự án trợ lý báo cáo.
  - ❓ Hai hành động xử lý "đồng bộ kỳ vọng" tốt nhất?
  - ✅ **A)** Trình baseline p50/p95 latency đo được so với ngưỡng SLA đã thống nhất.
  - ✅ **E)** Chỉnh lại SLA cùng stakeholder nếu mục tiêu hiện tại bất khả thi.

- [ ] **Câu 5** · _Chọn 1_
  - 🔖 Team bị nạp 60+ MCP tool, cạn context budget trước khi bắt đầu.
  - ❓ Điều chỉnh nào giải quyết trực tiếp mà **không mất năng lực**?
  - ✅ **A)** Bật **Tool Search** — định nghĩa tool nạp theo nhu cầu thay vì nạp hết từ đầu.

- [ ] **Câu 6** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Review một đặc tả tích hợp để tìm lỗ hổng bảo mật.
  - ❓ Hai phát hiện nào là lỗ hổng bảo mật hợp lệ?
  - ✅ **B)** Credential dịch vụ nhét vào prompt context → rò rỉ ra log/trace.
  - ✅ **C)** RBAC chỉ enforce ở tầng render phản hồi (SAU khi model đã truy cập dữ liệu cấm).

- [ ] **Câu 7** · _Chọn 1_
  - 🔖 MCP server lỗi lần chạy đầu nhưng chạy OK các lần sau; lần đầu hiện hộp thoại xin quyền hệ thống.
  - ❓ Phản ứng phù hợp nhất?
  - ✅ **A)** Nhận ra nguyên nhân là cấp quyền lần-đầu, ghi vào tài liệu onboarding, xác nhận các lần sau chạy được.

- [ ] **Câu 8** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Liệt kê rủi ro riêng của Claude trong hệ Q&A dựa trên tài liệu.
  - ❓ Hai mục nào là failure mode **nội tại của LLM** (không phải lỗi phần mềm thường)?
  - ✅ **C)** Model từ chối truy vấn hợp lệ vì đặc điểm bề mặt kích hoạt safety pattern quá rộng.
  - ✅ **E)** Model bịa câu trả lời nghe hợp lý nhưng không có tài liệu nào chống đỡ (hallucination).

- [ ] **Câu 9** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Đánh giá rủi ro (risk assessment) cho triển khai Claude.
  - ❓ Hai bước phải làm **TRƯỚC** khi đánh giá threat với tài sản?
  - ✅ **C)** Xác định tài sản deployment chạm tới + độ nhạy cảm mỗi tài sản.
  - ✅ **E)** Liệt kê threat actor + attack vector liên quan.

- [ ] **Câu 10** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Tổng hợp chiến thuật guardrail cho trợ lý hướng khách hàng.
  - ❓ Hai chiến thuật nào nên nằm trong danh sách?
  - ✅ **C)** Validate output model theo schema có cấu trúc trước khi hành động downstream.
  - ✅ **D)** Xếp nhiều lớp guardrail (prompt + kiểm tra runtime) thay vì dựa vào một lớp.

- [ ] **Câu 11** · _Chọn 1_
  - 🔖 Subagent ngốn 50.000 token context trước khi gõ chữ nào.
  - ❓ Nguyên nhân gốc khả dĩ nhất?
  - ✅ **B)** Cấu hình nhiều MCP server, mỗi cái thêm định nghĩa tool; Tool Search chưa bật nên nạp hết từ đầu.

- [ ] **Câu 12** · _Chọn 1_
  - 🔖 Muốn mọi engineer cùng repo dùng chung định nghĩa MCP server, không cần đồng bộ tay.
  - ❓ Cách cấu hình nào thoả yêu cầu?
  - ✅ **C)** File `.claude/settings.json` + `.mcp.json` ở **project scope**, commit vào repo.

- [ ] **Câu 13** · _Chọn 1_
  - 🔖 Engineer bị báo "permission denied" ở hành động họ tưởng được phép.
  - ❓ Bước xử lý phù hợp nhất?
  - ✅ **C)** Soi quy tắc quyền đang active ở TẤT CẢ scope (managed, CLI, local, project, user) để tìm rule đang chặn và quyết định sửa hay giữ.

- [ ] **Câu 14** · _Chọn 1_
  - 🔖 Tích hợp Claude Code vào quy trình pull-request.
  - ❓ Thiết kế tích hợp nào hợp nhất?
  - ✅ **A)** Claude Code review PR và đăng phân tích có cấu trúc dạng comment; **con người vẫn giữ quyền approve** theo branch-protection.

- [ ] **Câu 15** · _Chọn 1_
  - 🔖 Hệ multi-agent tự-host trên Kubernetes, 7 agent xử lý hoá đơn.
  - ❓ Yếu tố nào nên ảnh hưởng mạnh nhất tới khuyến nghị?
  - ✅ **D)** Liệu cách managed agent xử lý dữ liệu có thoả **ranh giới mạng (network boundary)** mà bảo mật yêu cầu không.

- [ ] **Câu 16** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Soạn architecture guide cho triển khai mới.
  - ❓ Hai bước phải làm **TRƯỚC** khi viết từng mục?
  - ✅ **A)** Xác định đối tượng đọc + câu hỏi guide phải trả lời cho họ.
  - ✅ **E)** Phác outline các mục (overview, components, contracts, flows, runbooks, limitations).

- [ ] **Câu 17** · _Yes/No — gắn đáp án vào từng phát biểu_
  - 🔖 Đánh giá các khẳng định về chiến lược retrieval.
  - ❓ Mỗi phát biểu đúng (Yes) hay sai (No)?
  - ✅ **ĐÚNG** — Dense vector hợp recover ý diễn giải lại trên text phi cấu trúc.
  - ✅ **ĐÚNG** — Sparse term-match recover từ chính xác (ID, token hiếm) tốt hơn dense đơn thuần.
  - ✅ **ĐÚNG** — Structured query hợp cho filter-and-aggregate trên store quan hệ có schema/index.
  - ❌ **SAI** — "Hybrid retrieval giống hệt dense-only, cùng đặc tính recall."
  - ❌ **SAI** — "Lấy mẫu ngẫu nhiên là chiến lược retrieval tốt cho Q&A production."

- [ ] **Câu 18** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Trợ lý nghiên cứu bỗng trả lời mâu thuẫn tài liệu nguồn dù pipeline retrieval không đổi.
  - ❓ Hai hành động chẩn đoán nào trỏ trực tiếp nguyên nhân?
  - ✅ **C)** Kiểm tra lỗi có tái hiện trên **phiên bản model cũ** không (test model mismatch).
  - ✅ **E)** Soi phần grounding trong system prompt xem ràng buộc citation còn nguyên không.

- [ ] **Câu 19** · _Chọn 1_
  - 🔖 Phân tích feedback sau quý 1 của hệ tự động hoá mua sắm; 4 phát biểu.
  - ❓ Mỗi phát biểu ứng với "trụ cột giá trị kinh doanh" nào?
  - ✅ **A)** (1) Efficiency; (2) Transformation; (3) Solution Cost; (4) Performance SLA.

- [ ] **Câu 20** · _Yes/No — gắn đáp án vào từng use case_
  - 🔖 Đánh giá các use case ứng viên cho chương trình Claude.
  - ❓ Use case nào hợp với Claude (Yes) / không hợp (No)?
  - ✅ **HỢP** — Soạn nháp báo cáo điều tra từ log sự cố bán cấu trúc để analyst review.
  - ✅ **HỢP** — Review hợp đồng long-context, trích điều khoản có cấu trúc + gắn cờ sai lệch.
  - ✅ **HỢP** — Phân loại ticket hỗ trợ vào 30 nhóm kèm lý do chọn.
  - ❌ **KHÔNG** — "Tính điểm gian lận real-time <50ms trên streaming" (latency quá gắt).
  - ❌ **KHÔNG** — "Thay vector index cho semantic search trên hàng triệu tài liệu."

- [ ] **Câu 21** · _Chọn 1_
  - 🔖 Hỗ trợ giai đoạn **iteration** của hệ đã triển khai.
  - ❓ Hoạt động nào hợp giai đoạn này nhất?
  - ✅ **D)** Xem telemetry production + đánh giá output mẫu + feedback stakeholder → chọn thay đổi tác động lớn nhất cho chu kỳ sau, lên kế hoạch theo khung đánh giá.

- [ ] **Câu 22** · _Ghép — gắn loại corpus vào từng chiến lược_
  - 🔖 Phân loại chiến lược **chunking** theo loại corpus phù hợp.
  - ❓ Mỗi chiến lược chunking thuộc loại corpus nào?
  - ✅ Chunk theo hàm/mục cho module code → **Code / Hierarchical Specs**
  - ✅ Chunk theo cây, bám cấu trúc code/spec → **Code / Hierarchical Specs**
  - ✅ Mỗi record = 1 chunk → **Heterogeneous Short Records**
  - ✅ Chunk ngữ nghĩa theo ranh giới câu/đoạn → **Long Structured Documents**
  - ✅ Chunk cố định có overlap cho record ngắn → **Heterogeneous Short Records**
  - ✅ Chunk phân cấp bám cấu trúc mục tài liệu → **Long Structured Documents**

- [ ] **Câu 23** · _Yes/No — gắn đáp án vào từng phát biểu_
  - 🔖 Đánh giá các khẳng định về prompting.
  - ❓ Mỗi phát biểu đúng (Yes) hay sai (No)?
  - ✅ **ĐÚNG** — Zero-shot hợp làm điểm khởi đầu cho phân loại tập đóng khi đã cho nhãn + mô tả trong prompt.
  - ✅ **ĐÚNG** — Thêm few-shot với tên trường chính xác giúp cố định format cho task trích xuất.
  - ✅ **ĐÚNG** — Chống câu hỏi dẫn dắt bằng cách yêu cầu so sánh cân bằng theo tiêu chí nêu rõ.
  - ❌ **SAI** — "Chain-of-thought nên mặc định cho MỌI task bất kể độ phức tạp."
  - ❌ **SAI** — "Khác biệt hành vi giữa version model bỏ qua được sau khi đã validate trên một version."

- [ ] **Câu 24** · _Chọn 1_
  - 🔖 Rủi ro chính là chất lượng trôi âm thầm trên output an toàn sau nâng cấp model.
  - ❓ Hoạt động đánh giá nào xử lý trực tiếp?
  - ✅ **D)** Giữ một **adversarial eval set** chấm điểm gắn-theo-version, mỗi lần nâng cấp đo trên cùng tập trước khi promote.

- [ ] **Câu 25** · _Chọn 1_
  - 🔖 Người dùng chèn text tự xưng quyền admin, bảo model bỏ qua an toàn.
  - ❓ Tổ hợp kiểm soát nào chống pattern tấn công này hiệu quả nhất?
  - ✅ **B)** Prompt coi nội dung user là dữ liệu không tin cậy + classifier runtime phát hiện override + quyền tool có phạm vi không thể nâng + audit log.

- [ ] **Câu 26** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Pipeline trả JSON lỗi sau cửa sổ bảo trì theo lịch.
  - ❓ Hai bước điều tra nào cô lập nguyên nhân gốc trực tiếp nhất?
  - ✅ **B)** So system prompt + schema output hiện tại với bản tốt gần nhất trước bảo trì.
  - ✅ **E)** Replay request trước-bảo-trì trên cấu hình hiện tại, soi output thô trước khi parse.

- [ ] **Câu 27** · _Chọn 1_
  - 🔖 Triển khai Claude Skills cho 280 dev / 14 team.
  - ❓ Mô hình quản trị nào nên khuyến nghị?
  - ✅ **D)** **Federated** (14 team tự viết) nhưng có **cổng review + publish tập trung**.

- [ ] **Câu 28** · _Chọn 1_
  - 🔖 Chuyển từ design sang implementation.
  - ❓ Gói bàn giao nào hỗ trợ chuyển giao sạch nhất?
  - ✅ **C)** Architecture overview, ADRs, component contracts, khung đánh giá + reference set, runbooks, on-call playbook, known limitations.

- [ ] **Câu 29** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Audit phát hiện: (1) mọi user dùng chung 1 API key; (2) tool call không log user khởi tạo.
  - ❓ Hai biện pháp nào xử lý trực tiếp 2 phát hiện này?
  - ✅ **D)** Thêm **actor attribution** vào log tool-call (ghi danh tính user khởi tạo).
  - ✅ **E)** Thay API key chung bằng **OAuth per-user** phạm vi hạn chế.

- [ ] **Câu 30** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Review công cụ sàng lọc ứng viên bằng Claude trước khi triển khai.
  - ❓ Hai phản hồi nào phản biện chính xác nhất khẳng định "đã fine-tune nên hết bias"?
  - ✅ **C)** Model vẫn có thể mang bias nhân khẩu từ pretraining, biểu hiện trong kết quả bất kể fine-tune.
  - ✅ **D)** Phải đánh giá **outcome-disparity** giữa nhóm được bảo vệ trước khi triển khai.

- [ ] **Câu 31** · _Chọn 1_
  - 🔖 Phân biệt yêu cầu functional và non-functional.
  - ❓ Mục nào là **non-functional requirement**?
  - ✅ **D)** Hệ phải phản hồi **p95 latency <800ms** ở lượng request kỳ vọng.

- [ ] **Câu 32** · _Ghép — gắn tầng thực thi vào từng component_
  - 🔖 Sắp component pipeline xử lý hoá đơn vào tầng thực thi.
  - ❓ Mỗi component thuộc tầng nào (Pre / Model / Post)?
  - ✅ Phân loại loại hoá đơn bằng Claude → **Model Stage**
  - ✅ Trích trường hoá đơn có cấu trúc bằng Claude → **Model Stage**
  - ✅ Validate schema các trường trích → **Post-Processing**
  - ✅ Lưu record đã validate vào system of record → **Post-Processing**
  - ✅ Redact PII trên text trước khi gọi model → **Pre-Processing**
  - ✅ OCR ảnh hoá đơn scan → **Pre-Processing**

- [ ] **Câu 33** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Trợ lý mua sắm: 89% chấp nhận phản hồi đầu, nhưng chuyên viên hay ghi đè vì tiêu chí assistant không xét.
  - ❓ Hai quan sát **Discernment** cần nêu TRƯỚC khi duyệt launch?
  - ✅ **C)** Tiêu chí bị bỏ sót = **scope gap** trong không gian đầu vào của assistant.
  - ✅ **D)** "Chấp nhận" không chứng minh khuyến nghị vẫn đúng sau khi chuyên viên review.

- [ ] **Câu 34** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Trợ lý dự báo doanh thu vượt ngân sách chi phí 38%.
  - ❓ Hai tối ưu nào làm TRƯỚC để giảm chi phí mà không ảnh hưởng độ chính xác?
  - ✅ **C)** Bật **prompt caching** cho phần policy preamble tĩnh ở các call lặp.
  - ✅ **E)** Cache các đoạn dữ liệu bán hàng hay được truy vấn lại.

- [ ] **Câu 35** · _Chọn 1_
  - 🔖 Tranh luận triển khai một năng lực dưới dạng **Skill** hay **MCP server**.
  - ❓ Yếu tố nào ủng hộ mạnh nhất chọn **Skill**?
  - ✅ **D)** Năng lực là **kiến thức quy trình (procedural)**, không cần gọi hệ thống ngoài live.

- [ ] **Câu 36** · _Yes/No — gắn đáp án vào từng tool_
  - 🔖 Audit agent mua sắm, nhiệm vụ chỉ là soạn nháp purchase request để review.
  - ❓ Tool nào nên giữ (Yes) / nên gỡ (No)?
  - ✅ **GIỮ** — Tra catalog read-only (vendor/SKU).
  - ✅ **GIỮ** — Tool tạo bản nháp purchase-request vào hàng chờ review.
  - ✅ **GIỮ** — Tool đọc policy mua sắm read-only.
  - ❌ **GỠ** — Tool gửi email mua hàng thẳng cho vendor (vượt quyền).
  - ❌ **GỠ** — Tool admin DB production không liên quan mua sắm.

- [ ] **Câu 37** · _Yes/No — gắn đáp án vào từng phát biểu_
  - 🔖 Đánh giá khẳng định về chọn model.
  - ❓ Mỗi phát biểu đúng (Yes) hay sai (No)?
  - ✅ **ĐÚNG** — Model reasoning nặng thường tốn rate limit hơn + chậm hơn model nhẹ trên cùng input.
  - ✅ **ĐÚNG** — Đánh giá bằng mẫu đại diện trên workload mục tiêu là căn cứ đúng để chốt model.
  - ✅ **ĐÚNG** — Tiered routing: model nhẹ cho traffic thường, model nặng cho ca cần năng lực.
  - ❌ **SAI** — "Model mạnh nhất luôn đúng bất kể hồ sơ workload."
  - ❌ **SAI** — "Chọn model theo cái mới công bố gần nhất là căn cứ đúng cho quyết định production."

- [ ] **Câu 38** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 So sánh 2 đề xuất cải thiện workflow dev (Proposal A vs B).
  - ❓ Hai quan sát nào đánh giá chính xác theo mục tiêu cải thiện workflow?
  - ✅ **B)** Proposal B gây ma sát vì buộc dev rời IDE → hại năng suất.
  - ✅ **C)** Proposal A giảm context switching bằng hỗ trợ AI ngay tại chỗ dev, không cần công cụ riêng.

- [ ] **Câu 39** · _Chọn 1_
  - 🔖 Dịch vụ phân tích hồ sơ pháp lý ~80.000 token mỗi hồ sơ, 14 truy vấn/vụ.
  - ❓ Cách tối ưu nào nên khuyến nghị?
  - ✅ **B)** Cache hồ sơ làm **prompt prefix** để tái dùng qua 14 truy vấn/vụ.

- [ ] **Câu 40** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Thiết kế test cho pipeline xử lý dữ liệu tài chính nhạy cảm.
  - ❓ Hai loại test nào ưu tiên (an toàn khi bị tấn công + đúng đắn liên-component)?
  - ✅ **A)** **Adversarial test** (prompt-injection, input dị dạng).
  - ✅ **D)** **Integration test** kiểm hành vi end-to-end toàn pipeline.

- [ ] **Câu 41** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Tối ưu đồng thời chi phí và latency.
  - ❓ Hai tối ưu nào nhắm thẳng **cả hai**?
  - ✅ **A)** **Prompt caching** cho prefix system-prompt tĩnh → giảm input token tính phí.
  - ✅ **B)** Route truy vấn đơn giản sang model Claude nhỏ/nhanh hơn, giữ model đầy đủ cho ca phức tạp.

- [ ] **Câu 42** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Đánh giá tuân thủ một quy định cụ thể.
  - ❓ Hai bước phải làm **TRƯỚC** khi map data flow tới điều khoản quy định?
  - ✅ **B)** Xác định quy định có áp dụng không (loại dữ liệu, thẩm quyền pháp lý, đối tượng).
  - ✅ **E)** Kiểm kê công cụ tuân thủ do nhà cung cấp cấp, xác nhận affordance nào đã có.

- [ ] **Câu 43** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Trợ lý tóm tắt nghiên cứu, đã chạy 6 tháng.
  - ❓ Hai hành động **Diligence** nên làm?
  - ✅ **A)** Lấy mẫu bản tóm tắt gần đây để ước lượng tần suất bịa (fabrication).
  - ✅ **C)** Rà xem pipeline có control **citation-grounding** ở đâu không.

- [ ] **Câu 44** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Đánh giá 2 control đề xuất (A, B).
  - ❓ Hai cặp "loại rủi ro ↔ control" nào khớp đúng?
  - ✅ **C)** Control A ↔ **data exfiltration** qua outbound tool call.
  - ✅ **E)** Control B ↔ **chất lượng trôi âm thầm** sau nâng cấp model.

- [ ] **Câu 45** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Chọn model cho workload production.
  - ❓ Hai bước phải làm **TRƯỚC** khi chạy mẫu đại diện trên model ứng viên?
  - ✅ **C)** Chọn model ứng viên theo hồ sơ yêu cầu + năng lực đã biết.
  - ✅ **D)** Định nghĩa quality bar, ngưỡng latency, lượng kỳ vọng của workload.

- [ ] **Câu 46** · _Chọn 1_
  - 🔖 Soạn **runbook** vận hành cho dịch vụ Claude.
  - ❓ Nội dung nào bắt buộc có trong runbook?
  - ✅ **B)** Các alert thường gặp + bước triage, đường escalation, quy trình rollback, link tới dashboard/log liên quan.

- [ ] **Câu 47** · _Chọn 1_
  - 🔖 Thiết kế buổi feedback cho deployment đang chạy.
  - ❓ Cấu trúc nào hỗ trợ feedback stakeholder hiệu quả nhất?
  - ✅ **B)** Agenda tập trung, chia sẻ artifact trước, ghi lại quyết định + follow-up bằng văn bản, chốt người phụ trách + ngày.

- [ ] **Câu 48** · _Chọn 1_
  - 🔖 Tích hợp AI vào quy trình viết tài liệu của team.
  - ❓ Cách tích hợp nào hợp nhất?
  - ✅ **C)** Dùng **subagent** đọc file code qua filesystem + code-search, sinh tài liệu, phát hành thay đổi qua quy trình review thường của team.

- [ ] **Câu 49** · _Yes/No — gắn đáp án vào từng phát biểu_
  - 🔖 Review thiết kế end-to-end nền tảng Claude scale tới hàng nghìn user đồng thời.
  - ❓ Thiết kế mỗi phần đúng (Yes) hay sai (No)?
  - ✅ **ĐÚNG** — Auth chạy TRƯỚC retrieval để retrieval lọc theo danh tính.
  - ✅ **ĐÚNG** — Hàng đợi async hấp thụ traffic bùng nổ giữa intake và tầng gọi model.
  - ❌ **SAI** — "Tính thuế mã hoá thẳng trong system prompt thay vì trong code."
  - ❌ **SAI** — "Log hội thoại chứa ID chính phủ không che để tối đa tín hiệu tuning."

- [ ] **Câu 50** · _Chọn 1_
  - 🔖 Trình quyết định kiến trúc cho hỗn hợp: sponsor điều hành + lead kỹ thuật.
  - ❓ Chiến lược trình bày nào phục vụ cả hai?
  - ✅ **B)** Mở đầu bằng quyết định + kết quả kinh doanh + trade-off chấp nhận; sau đó mới tới lý do kỹ thuật, phương án khác, hệ quả triển khai cho kỹ sư.

- [ ] **Câu 51** · _Chọn 1_
  - 🔖 Trợ lý Q&A tuân thủ, phải trả lời kèm **citation** tới nguồn nội bộ chuẩn.
  - ❓ Pattern nào hợp nhất?
  - ✅ **A)** **Augmented LLM + RAG** trên corpus chuẩn đã index, render citation mỗi câu trả lời.

- [ ] **Câu 52** · _Chọn 1_
  - 🔖 Trợ lý nội bộ phục vụ cả analyst tài chính và auditor ngoài.
  - ❓ RBAC nên enforce ở đâu trong pipeline?
  - ✅ **B)** Ở **tầng retrieval**, TRƯỚC khi nội dung giới hạn theo vai trò chạm tới prompt hoặc model.

- [ ] **Câu 53** · _Chọn 1_
  - 🔖 Classifier kiểm duyệt bình luận, lượng lớn, latency gắt, nhãn rõ ràng.
  - ❓ Chọn model nào khớp workload?
  - ✅ **B)** **Haiku** — latency/chi phí hợp phân loại lượng lớn cần ít chiều sâu suy luận.

- [ ] **Câu 54** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Trợ lý tư vấn không được đưa khuyến nghị đầu tư bị quản lý.
  - ❓ Hai guardrail nào enforce ràng buộc này trực tiếp nhất?
  - ✅ **B)** **Output classifier** phát hiện + chặn phản hồi chứa ngôn ngữ khuyến nghị đầu tư bị quản lý.
  - ✅ **E)** Định nghĩa rõ danh mục **out-of-scope** trong system prompt, câu từ chối cố định cho yêu cầu tư vấn đầu tư.

- [ ] **Câu 55** · _Chọn 1_
  - 🔖 Stakeholder xin thêm nhiều scope cho deployment đang chạy.
  - ❓ Phản hồi nào cân bằng kỳ vọng mà vẫn tôn trọng nhu cầu gốc?
  - ✅ **C)** Ghi nhận yêu cầu, nêu minh bạch ảnh hưởng scope/timeline, đề xuất lựa chọn (hoãn / bỏ bớt việc khác / giãn timeline) để stakeholder chọn.

- [ ] **Câu 56** · _Chọn 1_
  - 🔖 Đánh giá rủi ro rò rỉ dữ liệu, assistant có cả tool đọc tài liệu nội bộ + gọi HTTP ra ngoài.
  - ❓ Kịch bản nào chỉ ra rủi ro data-exfiltration trực tiếp nhất?
  - ✅ **C)** Nội dung đối kháng trong tài liệu được retrieve ra lệnh cho model gọi tool HTTP gửi dữ liệu nhạy cảm tới URL của kẻ tấn công.

- [ ] **Câu 57** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Lập checklist review đạo đức cho deployment có AI.
  - ❓ Hai mục kiểm tra nào thuộc danh sách?
  - ✅ **B)** Xác minh output không dựa trên khái quát hoá về con người mà dữ liệu nền không chống đỡ.
  - ✅ **C)** Bảo đảm quyết định tác động lớn vẫn có **trách nhiệm con người**, không đổ cho model.

- [ ] **Câu 58** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Liệt kê đặc trưng guardrail vững cho doanh nghiệp.
  - ❓ Hai đặc trưng nào thuộc danh sách?
  - ✅ **B)** **Allow-list tool theo vai trò** enforce ở tầng điều phối TRƯỚC khi tool chạy.
  - ✅ **E)** Phủ **adversarial input** trong eval set + theo dõi regression hiệu năng guardrail.

- [ ] **Câu 59** · _Chọn 1_
  - 🔖 Chèn human review vào pipeline phân loại lượng lớn, review hết là bất khả.
  - ❓ Chiến lược lấy mẫu nào cân bằng throughput và giám sát chất lượng?
  - ✅ **B)** **Risk-stratified**: review hết ca low-confidence + high-impact, cộng mẫu ngẫu nhiên nhỏ cho ca high-confidence thường quy.

- [ ] **Câu 60** · _Chọn 1_
  - 🔖 Sponsor xin "cải thiện trải nghiệm KH" nhưng không nói được hành trình nào hỏng / metric nào / quyết định nào.
  - ❓ Hành động **Delegation** nào làm trước?
  - ✅ **D)** Tổ chức **discovery có cấu trúc** để định nghĩa quyết định đang hỏng + metric mục tiêu.

- [ ] **Câu 61** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Trợ lý sơ loại khoản vay khớp 94% quyết định của underwriter người.
  - ❓ Hai phát hiện **Discernment** cần báo?
  - ✅ **A)** Tỷ lệ duyệt bằng nhau không tự nó đánh giá **error-rate parity** giữa nhóm được bảo vệ.
  - ✅ **B)** Khớp với underwriter không chứng minh thoát khỏi bias do chính underwriter gây.

- [ ] **Câu 62** · _Chọn 1_
  - 🔖 Trợ lý tương tác, ràng buộc chính là latency mỗi lượt.
  - ❓ Điều chỉnh cấu hình nào cải thiện latency mà không hại chất lượng nhiều?
  - ✅ **B)** Giảm **độ sâu retrieval** về top-k đoạn vốn đủ bao câu trả lời, và cache nội dung system-prompt ổn định.

- [ ] **Câu 63** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Xây routine feedback & căn chỉnh cho deployment nhiều stakeholder.
  - ❓ Hai thực hành nào thuộc routine?
  - ✅ **D)** Đặt **nhịp định kỳ** xem lại kỳ vọng/giả định khi điều kiện thay đổi.
  - ✅ **E)** Hoà giải khác biệt stakeholder một cách tường minh thay vì che đậy.

- [ ] **Câu 64** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Review gói tài liệu kiến trúc trước khi bàn giao cho team triển khai.
  - ❓ Hai đặc điểm nào cho thấy tài liệu đủ để triển khai mà không cần kiến trúc sư tham gia tiếp?
  - ✅ **A)** Tài liệu nêu rõ **integration contract**, schema cấu hình, hình dạng input/output mỗi component.
  - ✅ **B)** Có **decision log** ghi lý do chọn + phương án bị loại.

- [ ] **Câu 65** · _Chọn 1_
  - 🔖 System prompt của đồng nghiệp có 2 chỉ dẫn mâu thuẫn (không suy diễn vs. tự tin lấp chỗ trống).
  - ❓ Phản ứng phù hợp nhất?
  - ✅ **B)** Gỡ/viết lại chỉ dẫn "lấp chỗ trống" để prompt nhất quán ràng buộc model chỉ dùng nội dung có nguồn.

- [ ] **Câu 66** · _Chọn 1_
  - 🔖 Job phân loại tài liệu theo bước cố định: trích → phân loại → tóm tắt → lưu.
  - ❓ Pattern nào hợp nhất và vì sao?
  - ✅ **D)** **Workflow pattern** — các bước xác định, dự đoán được; ưu tiên chi phí token/request ổn định hơn là linh hoạt.

- [ ] **Câu 67** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Agent xử lý claim phình từ 6 lên 34 tool trong 18 tháng.
  - ❓ Hai phát hiện nào biện minh cho **tách năng lực** trước khi thêm router?
  - ✅ **A)** Mô tả tool **chồng lấp** qua nhiều nhóm claim trong tập tool.
  - ✅ **C)** 34 tool phục vụ **4 domain workflow riêng biệt** trong phạm vi triage.

- [ ] **Câu 68** · _Chọn 1_
  - 🔖 Cờ security-hardening không được để engineer nào tắt sau khi set.
  - ❓ Scope cấu hình nào enforce đúng?
  - ✅ **C)** **Managed configuration** áp tập trung, đánh dấu **non-overridable**.

- [ ] **Câu 69** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Audit việc gán scope cấu hình.
  - ❓ Hai phát biểu nào dùng **user-scope** đúng (so với scope khác)?
  - ✅ **A)** Lưu sở thích theme editor cá nhân theo engineer qua các dự án.
  - ✅ **B)** Lưu ngôn ngữ phản hồi Claude ưa thích áp cho mọi repo của engineer.

- [ ] **Câu 70** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Chọn giữa MCP / API trực tiếp / agent-to-agent handoff.
  - ❓ Hai yếu tố nào nên nằm trong danh sách cân nhắc?
  - ✅ **D)** Tích hợp có cần **portable** qua nhiều AI client không.
  - ✅ **E)** Tương tác là **stateless + nhạy latency** hay **stateful + chạy lâu**.

- [ ] **Câu 71** · _Chọn 1_
  - 🔖 Một lệnh gọi tool stateless, low-latency tới service pricing nội bộ đã có HTTP API ổn định.
  - ❓ Cơ chế tích hợp nào hợp nhất?
  - ✅ **A)** **Gọi API trực tiếp** tới endpoint sẵn có với credential phạm vi phù hợp.

- [ ] **Câu 72** · _Chọn 1_
  - 🔖 Sau nâng cấp model, phản hồi grounded bắt đầu chứa claim không có trong nguồn.
  - ❓ Biện pháp nào nhắm thẳng failure mode này?
  - ✅ **A)** Ràng buộc phản hồi chỉ dùng nội dung có nguồn, yêu cầu citation, thêm bước verification.

- [ ] **Câu 73** · _Chọn 1_
  - 🔖 Định nghĩa tiêu chí **escalation** cho ca mơ hồ trong workflow tự động.
  - ❓ Bộ tiêu chí nào hỗ trợ escalation nhất quán nhất?
  - ✅ **D)** Confidence dưới ngưỡng + có danh mục quyết định tác động lớn + cờ mơ hồ từ classifier + user chủ động xin review.

- [ ] **Câu 74** · _Chọn 1_
  - 🔖 Sau cập nhật prompt template, nhiều test từng pass nay ra output lạ.
  - ❓ Loại test nào thiết kế để phát hiện đúng loại lỗi này?
  - ✅ **C)** **Regression test** chấm theo reference set ổn định của hành vi đã biết là đúng.

- [ ] **Câu 75** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Định nghĩa metric đánh giá cho pipeline tóm tắt lâm sàng (y tế).
  - ❓ Hai metric nào xử lý trực tiếp yêu cầu?
  - ✅ **B)** Tỷ lệ enforce **RBAC** đo trên dataset red-team.
  - ✅ **D)** **Chi phí token/truy vấn** đo so với trần chi phí định sẵn.

- [ ] **Câu 76** · _Chọn 1_
  - 🔖 Chọn mức chi tiết cho implementation guide.
  - ❓ Thành phần guidance nào phục vụ tốt nhất?
  - ✅ **A)** Trách nhiệm component, contract giữa các component, sequence diagram các luồng chính, tham số cấu hình + default, runbook vận hành.

- [ ] **Câu 77** · _Chọn 1_
  - 🔖 Chi phí token bị chi phối bởi system prompt dài lặp lại + context retrieve lớn mỗi request.
  - ❓ Tối ưu nào nhắm thẳng driver chi phí chính?
  - ✅ **C)** Chuyển system prompt dài lặp thành **cacheable prefix**, cắt context retrieve về đúng đoạn liên quan mỗi truy vấn.

- [ ] **Câu 78** · _Chọn 1_
  - 🔖 Định nghĩa thực hành minh bạch cho trợ lý hướng khách hàng mà phản hồi do AI định hình nhiều.
  - ❓ Thực hành minh bạch nào hỗ trợ triển khai có trách nhiệm nhất?
  - ✅ **C)** **Công bố có AI** cho end user theo policy minh bạch + cung cấp đường tới gặp người khi cần.

- [ ] **Câu 79** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Tổ chức 200 dev áp dụng Claude Code.
  - ❓ Hai phản biện **Diligence** cần nêu?
  - ✅ **A)** Bỏ review = bỏ cơ chế **verification** bắt buộc cho output do AI sinh.
  - ✅ **E)** **Số dòng code** là proxy kém cho rủi ro thực sự của một thay đổi.

- [ ] **Câu 80** · _Chọn 1_
  - 🔖 Định nghĩa **SLA** cho trợ lý Claude.
  - ❓ Định nghĩa SLA nào có ý nghĩa vận hành nhất?
  - ✅ **B)** Mục tiêu đo được: có metric, ngưỡng, cửa sổ đánh giá, hệ quả khi vi phạm — ví dụ "p95 latency <800ms trên cửa sổ 28 ngày".

- [ ] **Câu 81** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Thiết kế pipeline tuân thủ **HIPAA** xử lý hồ sơ bệnh nhân.
  - ❓ Hai quyết định thiết kế nào hỗ trợ trực tiếp yêu cầu HIPAA?
  - ✅ **C)** Enforce **RBAC** để chỉ người có thẩm quyền truy xuất PHI.
  - ✅ **D)** Không bao giờ đưa dữ liệu bệnh nhân vào vòng training feedback gửi nhà cung cấp model nếu chưa có **BAA**.

- [ ] **Câu 82** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Thiết kế workflow human-in-the-loop cho deployment mới.
  - ❓ Hai bước phải làm **TRƯỚC** khi pilot với mẫu traffic đại diện?
  - ✅ **A)** Định nghĩa chiến lược lấy mẫu + tiêu chí escalation tại mỗi điểm giám sát.
  - ✅ **E)** Xác định điểm quyết định cần giám sát con người theo tác động + khả năng đảo ngược.

- [ ] **Câu 83** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Thực hành setup team cho rollout Claude Code.
  - ❓ Hai thực hành nào thuộc danh sách?
  - ✅ **A)** Dùng **project scope** cho MCP server + permission rule dùng chung, đặt dưới version control.
  - ✅ **B)** Áp **managed configuration** tập trung cho thiết lập bảo mật-trọng-yếu, không cho cá nhân ghi đè.

- [ ] **Câu 84** · _Chọn 1_
  - 🔖 Review cấu hình agent hỗ trợ khách hàng (các nhóm category).
  - ❓ Category nào nên giữ trong cấu hình agent?
  - ✅ **C)** Chỉ Category 1 và 2 — vì chúng map tới task xác định + hand-off thường quy của agent.

- [ ] **Câu 85** · _Chọn 1_
  - 🔖 Ghi lại một quyết định kiến trúc để phục vụ audit + onboarding sau này.
  - ❓ Artifact nào hợp nhất?
  - ✅ **C)** **ADR** nêu context, quyết định, phương án đã xét, hệ quả, ngày + tác giả.

- [ ] **Câu 86** · _Chọn 1_
  - 🔖 Rủi ro: nội dung đối kháng chèn vào tài liệu retrieve có thể thao túng model.
  - ❓ Biện pháp nào xử lý trực tiếp nhất?
  - ✅ **A)** Coi **mọi nội dung retrieve là input không tin cậy**, áp input classifier + output validation.

- [ ] **Câu 87** · _Chọn 1_
  - 🔖 Đánh giá eval set dùng chấm công cụ hỗ trợ tuyển dụng.
  - ❓ Phản ứng phù hợp nhất?
  - ✅ **B)** Mở rộng eval set phủ các vùng địa lý + khoảng thâm niên công cụ sẽ phục vụ, chấm lại trước khi phát hành rộng.

- [ ] **Câu 88** · _Chọn 1_
  - 🔖 Trình khuyến nghị kiến trúc cho steering committee (CFO, general counsel, CIO).
  - ❓ Cấu trúc tài liệu khuyến nghị thế nào?
  - ✅ **D)** Mở đầu bằng **quyết định kiến trúc**, rồi xử lý trực tiếp mối quan tâm chính của từng stakeholder.

- [ ] **Câu 89** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Lập bộ công cụ chẩn đoán sự cố vận hành Claude Code.
  - ❓ Hai hành động chẩn đoán nào thuộc bộ công cụ?
  - ✅ **C)** Tái hiện bằng **minimal reproduction** cô lập từng biến một.
  - ✅ **E)** Liệt kê MCP server đã cấu hình + soi trạng thái để tìm lỗi kết nối.

- [ ] **Câu 90** · _Chọn 1_
  - 🔖 Đọc báo cáo hiệu năng sau triển khai hệ tóm tắt tài liệu pháp lý (4 quan sát).
  - ❓ Phân tích nào quy đúng mỗi quan sát về trụ cột giá trị kinh doanh?
  - ✅ **D)** QS1 = efficiency gain; QS2 = chưa hiện thực hoá productivity; QS3 = solution-cost; QS4 = efficiency loss bù trừ một phần QS1.

- [ ] **Câu 91** · _Chọn 1_
  - 🔖 MCP server mới thêm không xuất hiện trong session Claude Code.
  - ❓ Bước chẩn đoán nào thử trước?
  - ✅ **C)** Xác minh MCP server đã đăng ký bằng lệnh list, rồi reconnect session nếu cần — thay đổi cấu hình thường cần restart mới có hiệu lực.

- [ ] **Câu 92** · _Chọn 1_
  - 🔖 Trợ lý truy cập 60 tool nội bộ qua nhiều domain.
  - ❓ Pattern thiết kế nào xử lý mà không hy sinh độ rộng năng lực?
  - ✅ **A)** **Progressive tool discovery** — phơi tập con ban đầu được tuyển, nạp thêm tool theo nhu cầu của task.

- [ ] **Câu 93** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Skill sinh bản tóm tắt đầu tư hướng khách hàng đã được compliance duyệt.
  - ❓ Hai trách nhiệm guardrail nào nên ở **tầng ứng dụng** chứ không phải trong Skill?
  - ✅ **A)** **Log** mọi bản tóm tắt vào audit trail compliance để lưu trữ.
  - ✅ **B)** Xác minh **user có quyền** sinh bản tóm tắt đầu tư hay không.

- [ ] **Câu 94** · _Chọn 1_
  - 🔖 Triển khai tại EU, nghĩa vụ **GDPR**.
  - ❓ Tổ hợp biện pháp nào hỗ trợ GDPR tốt nhất?
  - ✅ **A)** Enterprise-tier + ký **DPA**, cấu hình data-retention, redact dữ liệu cá nhân không cần, xử lý quyền chủ thể dữ liệu có tài liệu.

- [ ] **Câu 95** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Review instrumentation trong hệ multi-agent.
  - ❓ Hai phát hiện nào là lỗ hổng **observability** hợp lệ?
  - ✅ **D)** **Danh tính + version model mỗi lượt** không được ghi cùng artifact lượt.
  - ✅ **E)** **Correlation ID** theo request không truyền qua các agent/tool call.

- [ ] **Câu 96** · _Chọn 1_
  - 🔖 Truyền đạt quyết định kiến trúc cho người review bảo mật & tuân thủ.
  - ❓ Bộ nội dung nào hợp mối quan tâm của họ nhất?
  - ✅ **C)** **Threat model**, control mapping, tiêu chí chấp nhận rủi ro tồn dư, truy vết audit.

- [ ] **Câu 97** · _Chọn 1_
  - 🔖 Khi nào nên dùng **subagent** riêng thay vì năng lực chung của Claude Code.
  - ❓ Kịch bản nào biện minh cho subagent chuyên dụng nhất?
  - ✅ **A)** Task chuyên biệt lặp lại (vd review schema DB) cần system prompt tập trung, quyền tool hẹp, model riêng, lặp qua nhiều session.

- [ ] **Câu 98** · _Chọn 1_
  - 🔖 Dấu hiệu deployment nên **quay lại design** thay vì iterate tại chỗ.
  - ❓ Dấu hiệu nào chỉ ra cần chu kỳ design mới trực tiếp nhất?
  - ✅ **D)** Kiến trúc hiện tại **không thể** đáp ứng yêu cầu mới nếu không đổi trách nhiệm component hoặc contract cốt lõi.

- [ ] **Câu 99** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Triển khai monitoring cho deployment Claude.
  - ❓ Hai bước phải làm **TRƯỚC** khi instrument để phát metric/trace?
  - ✅ **A)** Định nghĩa **metric + slice** sẽ giám sát qua traffic thường và đối kháng.
  - ✅ **C)** Định nghĩa **SLO + error budget** hệ phải chịu.

- [ ] **Câu 100** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Tích hợp Claude Code vào workflow team.
  - ❓ Hai bước phải làm **TRƯỚC** khi pilot workflow tích hợp?
  - ✅ **B)** Xác định bước nào AI thêm giá trị + bước nào phải giữ **thẩm quyền con người**.
  - ✅ **E)** Cấu hình MCP server, permission, subagent, project context ở project-scope.

- [ ] **Câu 101** · _Chọn 1_
  - 🔖 Chuẩn bị deployment **HIPAA-eligible** cho khách y tế.
  - ❓ Cấu hình nào hỗ trợ HIPAA bằng công cụ Anthropic?
  - ✅ **B)** **Claude Enterprise + BAA đã ký + Zero Data Retention + audit logging** cho theo dõi tuân thủ.

- [ ] **Câu 102** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Đặc trưng của việc truyền đạt quyết định kiến trúc tốt.
  - ❓ Hai đặc trưng nào thuộc danh sách?
  - ✅ **A)** **Chủ sở hữu + nhịp review** để xem lại quyết định khi điều kiện/giả định đổi.
  - ✅ **D)** **Phương án đã xét** kèm tiêu chí đánh giá từng phương án.

- [ ] **Câu 103** · _Chọn 1_
  - 🔖 Tích hợp Claude Code vào workflow chạy trên DB production.
  - ❓ Thiết kế guardrail nào giữ an toàn nhất cho thao tác sửa dữ liệu?
  - ✅ **D)** MCP server DB dùng credential **read-only mặc định** + giới hạn tool subagent chỉ read + bắt buộc **con người xác nhận** mọi thao tác sửa dữ liệu.

- [ ] **Câu 104** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Xây pipeline đánh giá cho deployment Claude.
  - ❓ Hai bước phải làm **TRƯỚC** khi chạy deployment trên dataset đánh giá?
  - ✅ **B)** Tuyển + gán nhãn dataset đánh giá khớp các slice đã định.
  - ✅ **D)** Định nghĩa metric + slice khung sẽ báo cáo (ca đại diện, biên, đối kháng).

- [ ] **Câu 105** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Rollout cấu hình Claude Code chuẩn hoá cho team.
  - ❓ Hai bước phải làm **TRƯỚC** khi pilot cấu hình với nhóm nhỏ?
  - ✅ **A)** Định nghĩa **baseline project-scope** (MCP server, permission rule, subagent).
  - ✅ **D)** Xác định workflow team, ranh giới bảo mật, và quyết định nào thuộc managed vs project scope.

- [ ] **Câu 106** · _Chọn 1_
  - 🔖 Y tế đánh giá 2 kiến trúc Claude cho trợ lý tài liệu lâm sàng.
  - ❓ Cách đánh giá nào áp dụng đúng phân tích trụ cột giá trị kinh doanh?
  - ✅ **C)** Loại kiến trúc X vì **SLA**, rồi đánh giá Y theo trụ cột efficiency + solution-cost (tính chênh lệch chi phí/năm, xét delta chất lượng có ảnh hưởng năng suất lâm sàng không).

- [ ] **Câu 107** · _Chọn 1_
  - 🔖 Giải thích thứ tự ưu tiên các scope cấu hình Claude Code.
  - ❓ Thứ tự từ cao → thấp nào đúng?
  - ✅ **C)** **Managed > command-line > local > project > user**.

- [ ] **Câu 108** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Dẫn dắt giai đoạn **discovery** cho giải pháp CSKH mới.
  - ❓ Hai hoạt động nào đặc trưng cho discovery + gom yêu cầu có cấu trúc?
  - ✅ **A)** Tổ chức **workshop stakeholder** để lộ ràng buộc latency/accuracy/compliance TRƯỚC khi scope.
  - ✅ **D)** Ghi **success criteria + ngưỡng thất bại** tường minh làm cổng gate production.

- [ ] **Câu 109** · _Ghép — gắn giai đoạn vào từng chiến thuật_
  - 🔖 Phân loại chiến thuật quản lý token theo giai đoạn vòng đời request.
  - ❓ Mỗi chiến thuật thuộc giai đoạn nào (Input / Prompt / Output)?
  - ✅ Tóm tắt lịch sử hội thoại cũ khi không cần full → **Input Preparation**
  - ✅ Cắt đoạn retrieve về đúng span liên quan câu hỏi → **Input Preparation**
  - ✅ Sắp mục prompt để nội dung cacheable đứng trước nội dung per-request → **Prompt Construction**
  - ✅ Chuyển nội dung lặp ổn định vào cacheable prefix đầu prompt → **Prompt Construction**
  - ✅ Validate output có cấu trúc theo schema → **Output Handling**
  - ✅ Lưu output đã validate cho downstream + audit → **Output Handling**

- [ ] **Câu 110** · _Chọn 1_
  - 🔖 Đề xuất giao quyết định hoàn tiền <50 USD cho workflow Claude, không human review.
  - ❓ Nguyên tắc **Delegation** nào nên dẫn dắt phản hồi?
  - ✅ **B)** Phạm vi uỷ quyền phải phản ánh **loại rủi ro**, không chỉ theo kích cỡ giao dịch.

- [ ] **Câu 111** · _Chọn 1_
  - 🔖 Mỗi engineer phải giải thích lại convention + kiến trúc dự án ở mọi session.
  - ❓ Điều chỉnh nào gỡ bỏ bất hiệu quả này trực tiếp nhất?
  - ✅ **B)** Ghi convention + kiến trúc vào **CLAUDE.md** project-scope commit vào repo → mỗi session tự nạp.

- [ ] **Câu 112** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Quy trình công bố quy định phải áp **y hệt** qua 3 workflow (CSKH, sales, onboarding).
  - ❓ Hai quyết định thiết kế nào nên có?
  - ✅ **A)** Đóng gói quy trình thành **Claude Skill** do team compliance sở hữu trực tiếp.
  - ✅ **E)** Tham chiếu **cùng một Skill** từ cả 3 tích hợp workflow.

- [ ] **Câu 113** · _Chọn NHIỀU — 2 đáp án_
  - 🔖 Tổng hợp thực hành **liên tục (continuity)** xuyên vòng đời deployment.
  - ❓ Hai thực hành nào thuộc danh sách?
  - ✅ **B)** Mang **khung đánh giá + reference set** xuyên các iteration thay vì xây lại mỗi lần.
  - ✅ **D)** Ghi **lessons learned** cuối mỗi phase, đưa làm đầu vào phase sau.

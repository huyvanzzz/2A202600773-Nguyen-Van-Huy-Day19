# BÁO CÁO KẾT QUẢ THỰC HÀNH
## BÀI 19: XÂY DỰNG HỆ THỐNG GRAPHRAG VỚI TECH COMPANY CORPUS

---

### THÔNG TIN SINH VIÊN
*   **Họ và tên**: Nguyễn Văn Huy
*   **Mã sinh viên**: 2A202600773
*   **Lớp**: Kỹ thuật Hệ thống & Công nghệ thông tin
*   **Bài Lab**: Lab Day 19 - Xây dựng hệ thống GraphRAG

---

## 1. PHẦN 1: NGHIÊN CỨU & TRẢ LỜI CÂU HỎI LÝ THUYẾT (RESEARCH)

### 1.1. Quy trình xử lý dữ liệu đồ thị (Graph Data Processing)

#### Câu hỏi 1: Entity Extraction – Làm sao để LLM phân biệt được đâu là thực thể (Node) và đâu là thuộc tính (Attribute)?
*   **Nguyên lý phân biệt**: Để hướng dẫn LLM trích xuất chính xác thực thể (Node) và phân biệt với thuộc tính (Attribute), chúng ta sử dụng kỹ thuật **Few-shot Prompting** kèm theo định nghĩa kiểu cụ thể (Type definitions).
    *   **Thực thể (Node)**: Là các danh từ hoặc thực thể định danh đại diện cho các đối tượng độc lập có danh tính riêng trong hệ thống (như *Tên công ty*, *Con người*, *Quốc gia*, *Công nghệ*, *Chính sách*). Ví dụ: `OpenAI`, `Sam Altman`, `Inflation Reduction Act`.
    *   **Thuộc tính (Attribute)**: Là các thông tin bổ nghĩa mô tả hoặc lượng hóa cho thực thể đó (như *Năm thành lập*, *Số vốn*, *Trụ sở*, *Doanh số*).
*   **Phương pháp thiết kế Prompt**:
    *   Cung cấp một tập hợp các lớp thực thể được định nghĩa sẵn (Schema/Ontology) như `organization`, `person`, `metric`, `policy`, `technology`.
    *   Trong cấu trúc Few-shot, chỉ ra rõ cách biểu diễn: Các thực thể chính sẽ đứng ở vị trí **Subject** (Chủ thể) hoặc **Object** (Đối tượng) trong bộ ba quan hệ (Triples), trong khi các thuộc tính sẽ được mô tả trực tiếp dưới dạng mối quan hệ mang giá trị (ví dụ: `(OpenAI, founded_in, 2015)` với `2015` là đối tượng thuộc tính kiểu số lượng/thời gian, thay vì coi nó là một thực thể độc lập lớn).

#### Câu hỏi 2: Graph Construction – Tại sao việc khử trùng lặp (Deduplication) lại quan trọng trong đồ thị?
*   **Tầm quan trọng của Khử trùng lặp**:
    *   **Tránh phân mảnh tri thức**: Trong văn bản tự nhiên, một thực thể có thể được nhắc đến dưới nhiều tên gọi khác nhau (ví dụ: "Tesla Inc.", "Tesla", "hãng xe Tesla" hay "Tesla Motors"). Nếu không khử trùng lặp, hệ thống sẽ tạo ra nhiều node khác nhau cho cùng một thực thể thực tế. Điều này làm đứt gãy các liên kết đồ thị (khiến mối quan hệ bị phân tán).
    *   **Bảo toàn tính toàn vẹn của cấu trúc liên kết**: Việc gộp các tên gọi đồng nghĩa về một thực thể chuẩn hóa duy nhất (**Canonical Entity**) giúp tập trung các kết nối (Edges). Nhờ đó, các thuật toán đo lường độ quan trọng của node như *Node Degree* hay *PageRank* mới phản ánh chính xác tầm ảnh hưởng thực tế của thực thể đó.
    *   **Tối ưu hóa tìm kiếm đa bước (Multi-hop Querying)**: Khi thực hiện duyệt đồ thị (traversal) từ thực thể A sang B, việc liên kết liền mạch qua một node canonical giúp đường đi ngắn nhất được thiết lập chính xác, giúp LLM tổng hợp thông tin từ nhiều nguồn tài liệu khác nhau.
*   **Giải pháp áp dụng**: Trong bài thực hành này, thuật toán chuẩn hóa sử dụng biểu thức chính quy (Regex) kết hợp chuẩn hóa chữ thường và loại bỏ các ký tự thừa để đưa các thực thể đồng dạng về một thực thể canonical (giảm từ **1389** thực thể bề mặt xuống còn **1320** thực thể chuẩn hóa).

#### Câu hỏi 3: Query Answering – Sự khác biệt giữa duyệt đồ thị theo chiều rộng (BFS) và tìm kiếm Vector thông thường là gì?
*   **Tìm kiếm Vector thông thường (Flat RAG / Vector Similarity Search)**:
    *   **Cách hoạt động**: Chuyển đổi câu hỏi thành vector biểu diễn ngữ nghĩa (embedding), sau đó tính độ tương đồng cosine (Cosine Similarity) với tất cả các chunk văn bản trong cơ sở dữ liệu để lấy ra $K$ đoạn văn bản giống nhất.
    *   **Hạn chế**: Chỉ tìm kiếm các đoạn văn độc lập có độ tương đồng ngữ nghĩa trực tiếp với câu hỏi. Flat RAG gặp khó khăn lớn với các câu hỏi phức tạp đòi hỏi liên kết thông tin gián tiếp hoặc tổng hợp từ nhiều nguồn phân tán không cùng chia sẻ từ khóa ngữ nghĩa trực tiếp (ví dụ: tìm mối liên hệ gián tiếp giữa 2 công ty qua một chính sách chung).
*   **Duyệt đồ thị (Graph Traversal / BFS)**:
    *   **Cách hoạt động**: Nhận diện thực thể chính xuất hiện trong câu hỏi (gọi là *Seed Entity*), định vị node tương ứng trong đồ thị tri thức, sau đó duyệt qua các node lân cận trong phạm vi liên kết $N$-hop (ví dụ: 2-hop bằng thuật toán duyệt theo chiều rộng BFS).
    *   **Ưu điểm**: Khai thác mối quan hệ có cấu trúc rõ ràng. Phương pháp này có thể kết nối các mẩu thông tin nằm rải rác ở các tài liệu hoàn toàn khác nhau thông qua các node trung gian mà không cần các tài liệu đó phải tương đồng ngữ nghĩa với nhau. Nó giúp giải quyết triệt để bài toán suy luận đa bước (multi-hop reasoning).

---

### 1.2. Tìm hiểu và so sánh công cụ Đồ thị

| Tiêu chí so sánh | NetworkX | Neo4j | NodeRAG |
| :--- | :--- | :--- | :--- |
| **Bản chất** | Thư viện Python xử lý cấu trúc dữ liệu đồ thị trong bộ nhớ (In-memory). | Hệ quản trị cơ sở dữ liệu đồ thị chuẩn doanh nghiệp (Graph Database). | Framework GraphRAG mã nguồn mở xây dựng sẵn trên nền Python/NetworkX. |
| **Ngôn ngữ truy vấn** | API lập trình Python thuần (ví dụ: `G.nodes`, `G.edges`). | Ngôn ngữ Cypher (tương tự SQL nhưng tối ưu cho đồ thị). | API trừu tượng hóa cao (ví dụ: `.indexing()`, `.query()`). |
| **Trực quan hóa** | Hỗ trợ vẽ đồ thị tĩnh thông qua thư viện `Matplotlib` hoặc `PyVis`. | Giao diện đồ họa tương tác cao qua Neo4j Browser và Neo4j Bloom. | Xuất file tương tác HTML trực quan hóa dữ liệu trích xuất (Extraction Viz). |
| **Môi trường phù hợp** | Phân tích toán học, nghiên cứu thuật toán, làm prototype nhỏ. | Hệ thống Production lớn, yêu cầu lưu trữ ổn định, truy vấn thời gian thực. | Triển khai nhanh các hệ thống RAG đồ thị mà không cần cài đặt DB phức tạp. |

---

## 2. PHẦN 2: THIẾT LẬP MÔI TRƯỜNG & PIPELINE THỰC HIỆN

### 2.1. Cài đặt môi trường trên Kaggle
Hệ thống được cấu hình chạy trên nền tảng **Kaggle Notebook** với các thư viện chính:
*   `networkx` và `matplotlib`: Xây dựng, quản lý và vẽ đồ thị cục bộ.
*   `langextract`: Thư viện Few-shot trích xuất bộ ba (triples) hiệu năng cao.
*   `sentence-transformers`: Tải mô hình nhúng cục bộ `all-MiniLM-L6-v2` để mã hóa ngữ nghĩa mà không tốn phí API.
*   `openai`: Gọi mô hình ngôn ngữ lớn (LLM) `gpt-4o-mini` thông qua API của cổng trung gian **OpenRouter** để tối ưu hóa chi phí và đảm bảo độ ổn định cao.

### 2.2. Chi tiết cấu hình kết nối OpenRouter API
Do thư viện `langextract` mặc định kiểm tra cứng nhà cung cấp API, nhóm thực hiện đã áp dụng kỹ thuật cấu hình đặc biệt để định tuyến các yêu cầu OpenAI client sang OpenRouter:
```python
import os
# Thiết lập API key của OpenRouter làm API key mặc định cho OpenAI Client
os.environ["OPENAI_API_KEY"] = os.environ.get("OPENROUTER_API_KEY")
os.environ["OPENAI_API_BASE"] = "https://openrouter.ai/api/v1"
```
Mô hình sử dụng là `gpt-4o-mini`. Để kích hoạt định tuyến chính xác trên OpenRouter thông qua LangExtract, tên mô hình được cấu hình trực tiếp là `"gpt-4o-mini"` (thay vì `"openai/gpt-4o-mini"` để tránh thư viện nhận diện sai nhà cung cấp).

---

## 3. PHẦN 3: KẾT QUẢ XÂY DỰNG ĐỒ THỊ TRI THỨC (INDEXING & CONSTRUCTION)

### 3.1. Thống kê dữ liệu đầu vào và Trích xuất
*   **Dữ liệu thô**: Bộ dữ liệu **Tech Company Corpus** gồm **12 tài liệu văn bản** (`doc_1.txt` đến `doc_12.txt`).
*   **Chia chunk**: Tài liệu được chia nhỏ thành **211 chunks** văn bản để trích xuất tốt hơn.
*   **Số lượng bộ ba trích xuất (Triples)**: Sử dụng mô hình `gpt-4o-mini` thông qua thư viện `langextract`, hệ thống đã trích xuất thành công **1057 bộ ba (triples)** dạng `(subject, relation, object)`.

### 3.2. Kết quả chuẩn hóa và Cấu trúc Đồ thị
*   **Chuẩn hóa thực thể (Deduplication)**: Sau khi chuẩn hóa chữ thường, khoảng trắng và ký tự đặc biệt, số thực thể bề mặt giảm từ **1389** xuống còn **1320 thực thể canonical**.
*   **Thông số đồ thị NetworkX**:
    *   **Số Node (Đỉnh)**: 1320
    *   **Số Edge (Cạnh quan hệ)**: 1057

### 3.3. Các thực thể quan trọng nhất (Top Entities by Degree)
Độ bậc (Degree) của Node thể hiện số lượng mối quan hệ kết nối trực tiếp với thực thể đó. Dưới đây là các thực thể đứng đầu:

| Thứ hạng | Thực thể (Entity) | Loại thực thể | Số bậc (Degree) |
| :--- | :--- | :--- | :--- |
| 1 | **Polestar** | Company | 141 |
| 2 | **REE** | Company | 47 |
| 3 | **VinFast** | Company | 45 |
| 4 | **Company** | Entity | 18 |

*   **Nhận xét**: Sự tập trung lớn vào các thực thể như `Polestar`, `REE` và `VinFast` phản ánh nội dung bộ dữ liệu kiểm tra xoay quanh thị trường xe điện toàn cầu, các thách thức tài chính, sự cạnh tranh và chuỗi cung ứng của các doanh nghiệp ô tô điện mới nổi.

### 3.4. Trực quan hóa đồ thị tri thức (Graph Visualization)
Đồ thị dưới đây được trực quan hóa bằng `matplotlib` và `networkx` cho các node có kết nối mạnh nhất từ bộ dữ liệu Tech Company Corpus:

![Đồ thị Tri thức Tech Company Corpus](tech_company_knowledge_graph.png)

*(Ảnh chụp màn hình cấu trúc đồ thị tri thức các công ty công nghệ được vẽ trực tiếp từ Notebook kết quả)*

---

## 4. PHẦN 4: ĐÁNH GIÁ & SO SÁNH BENCHMARK: FLAT RAG vs GRAPHRAG

Hệ thống đã thực thi **4 câu hỏi phức tạp** đại diện cho các khía cạnh khác nhau của bộ dữ liệu để kiểm tra hiệu năng trả lời của Flat RAG (dựa trên Vector Search truyền thống) và GraphRAG (dựa trên duyệt đồ thị 2-hop kết hợp LLM).

### 4.1. Bảng so sánh kết quả chi tiết

| Câu hỏi Benchmark | Câu trả lời của Flat RAG | Câu trả lời của GraphRAG |
| :--- | :--- | :--- |
| **Q1: How does the electric vehicle sector connect to charging infrastructure and government policy?** <br>*(Ngành xe điện kết nối thế nào với hạ tầng sạc và chính sách chính phủ?)* | The electric vehicle sector connects to charging infrastructure and government policy through the establishment and support of publicly available charging stations, which are essential for the economic viability of electric vehicles (EVs). Governments play a crucial role by implementing regulations that require the development of charging infrastructure and providing fiscal support to ensure equitable access to charging. Additionally, stringent vehicle efficiency and emission standards promoted by government policies have been effective in increasing EV adoption. As the market matures, reliance on direct subsidies is expected to decrease, with alternative policies like "feebate" programs being suggested to support the transition to electromobility. | The electric vehicle (EV) sector is closely connected to charging infrastructure and government policy in several ways:<br><br>1. **Charging Infrastructure Development**: As the demand for electric vehicles grows, the need for a robust charging infrastructure becomes critical. More charging points are being built to support the increasing number of EVs on the road. Each country is working towards an optimal mix of home, workplace, and public chargers to facilitate this transition. For instance, companies like Mercedes-Benz are actively rolling out dedicated high-power charging networks in various regions, including China, the U.S., and Germany, to support their electric vehicle offerings.<br>2. **Government Policy and Support**: Government policies play a crucial role in the growth of the electric vehicle market. Ambitious policies are essential for sustaining EV sales growth, which is necessary to reduce CO2 emissions from road transport. These policies can include incentives for EV purchases, investments in charging infrastructure, and regulations aimed at reducing emissions from conventional vehicles. The electric vehicle sector is seen as a key technology to decarbonize road transport, which is a significant contributor to global emissions.<br>3. **Market Dynamics and Competition**: The electric vehicle market is influenced by the competitive landscape, where companies like Tesla and BYD are major players. Government policies can affect market dynamics by promoting competition and innovation within the sector, which in turn can lead to advancements in both EV technology and charging solutions.<br><br>In summary, the electric vehicle sector's growth is intertwined with the development of charging infrastructure and is heavily influenced by government policies aimed at promoting sustainability and reducing emissions. |
| **Q2: Which companies are mentioned in relation to EV market growth, and how are they connected?** <br>*(Các công ty nào được nhắc đến liên quan đến sự tăng trưởng thị trường EV, và họ kết nối thế nào?)* | The companies mentioned in relation to EV market growth are Tesla, BYD, VinFast, Polestar, Canoo, Fisker, Lucid, and Nikola. They are connected through their involvement in the electric vehicle market, with Tesla and BYD being major players whose stock values have declined, while emerging companies like VinFast, Polestar, Canoo, Fisker, Lucid, and Nikola are facing challenges such as missing sales targets and trading low amidst increased competition. | The companies mentioned in relation to EV market growth include Polestar and Nio.<br><br>Polestar is highlighted in the context of its reliance on vehicle production and sales for future growth, while also facing risks associated with international operations and market competition. Nio, on the other hand, is noted for its significant net losses in 2023, indicating challenges within the EV market in China.<br><br>Both companies are connected through the broader context of the Chinese EV market, which is experiencing consolidation as less profitable companies exit the market. This consolidation is driven by regulations that promote greater electric vehicle model availability, which in turn supports market growth. Additionally, the growth of Chinese auto exports, which increased significantly in 2023, positions China as the world's largest car exporter, further linking these companies to the overall expansion of the EV market. |
| **Q3: What financial trends or sentiments are associated with renewable energy investments?** <br>*(Các xu hướng hoặc tâm lý tài chính nào đi liền với đầu tư năng lượng tái tạo?)* | **I don't have enough information.** *(Không đủ thông tin)* | The financial trends and sentiments associated with renewable energy investments, particularly in the electric vehicle (EV) sector, indicate a strong correlation between investment and market performance. Key observations include:<br><br>1. **Market Capitalization Growth**: The combined market capitalization of pure play EV makers surged from USD 100 billion in 2020 to USD 1 trillion by the end of 2023, reflecting a significant increase in investor confidence and interest in the sector. This trend was driven by companies like Tesla, which has a substantial influence on market dynamics.<br>2. **Investment in Technologies**: Investments in EV and battery technologies have been on the rise, correlating with increased demand for electric vehicles and battery storage applications. This trend suggests that financial backing is closely tied to advancements in technology and infrastructure, which are critical for the growth of the renewable energy sector.<br>3. **Performance of EV Stocks**: Stocks of EV companies, including those involved in battery manufacturing and the extraction of battery metals, have consistently outperformed traditional carmakers and other segments of clean technology. This indicates a positive sentiment among investors regarding the future profitability and growth potential of renewable energy investments.<br>4. **Impact of Market Dynamics**: The performance of major players like Tesla affects overall market dynamics, influencing investor sentiment and financial trends within the sector. For instance, Tesla's reported lower global deliveries in Q1 2024 had a noticeable impact on the market, highlighting the interconnectedness of company performance and investor confidence.<br>5. **Challenges and Risks**: Despite the positive trends, there are challenges such as regulatory delays and the need for companies like Polestar to meet sales expectations to maintain profitability. These factors can create volatility in investor sentiment and financial outcomes.<br><br>Overall, the financial trends associated with renewable energy investments reflect a growing market with significant potential, driven by technological advancements and changing consumer preferences, but also face challenges that can impact investor confidence. |
| **Q4: How do government incentives relate to EV adoption across regions?** <br>*(Chính sách khuyến khích của chính phủ liên quan thế nào đến việc áp dụng EV ở các khu vực?)* | Government incentives relate to EV adoption across regions by promoting regulations such as zero-emission vehicle (ZEV) standards, which significantly increase the availability of electric vehicle models and consequently boost market growth. Regions with such regulations tend to have a higher share of electric vehicles and are responsible for a substantial portion of overall EV sales. Additionally, government support for charging infrastructure and fiscal policies can facilitate the transition to electric mobility, ensuring equitable access and encouraging adoption in both established and emerging markets. | Government incentives play a significant role in the adoption of electric vehicles (EVs) across different regions. These incentives can take various forms, such as tax credits, rebates, and subsidies, which are designed to lower the cost of EVs for consumers and encourage manufacturers to produce more electric models.<br><br>In the U.S., for instance, the Inflation Reduction Act (IRA) provides benefits for manufacturers that meet certain criteria, which can influence their production strategies and pricing. This has led to increased competition among carmakers, as seen with Hyundai-Kia planning to establish manufacturing operations in Georgia to qualify for IRA benefits. Such incentives can drive more manufacturers to enter the EV market, thereby increasing the availability of electric vehicles and potentially lowering prices through competition.<br><br>In China, the competitive landscape has also been shaped by government policies. The rapid decline in electric car prices, with reductions of up to 10% in 2023, can be attributed to greater competition among leading brands like BYD and Tesla. The Chinese government has historically supported the EV market through various incentives, which has helped companies like BYD become top sellers in the domestic market.<br><br>Overall, government incentives are crucial in shaping market dynamics, influencing both consumer behavior and manufacturer strategies, which in turn affects the overall adoption rates of EVs across different regions. |

---

### 4.2. Phân tích chi tiết và So sánh hiệu năng

#### Trường hợp 1: Flat RAG bị thiếu thông tin / Ảo giác (Hallucination)
*   **Minh chứng tiêu biểu ở Q3**: Khi hỏi về *"financial trends or sentiments associated with renewable energy investments"*, Flat RAG trả về câu trả lời **"I don't have enough information."**
*   **Nguyên nhân**: Dữ liệu về đầu tư tài chính xe điện nằm rải rác trên nhiều đoạn văn bản khác nhau (liên quan đến vốn hóa của Tesla, sự tăng trưởng doanh số của Polestar, hay các xu hướng cổ phiếu pin). Vector Search thuần túy không tìm thấy một chunk đơn lẻ nào chứa đầy đủ các từ khóa ngữ nghĩa "renewable energy investments" kết hợp với "financial trends".
*   **Sự vượt trội của GraphRAG**: Bằng cách bắt đầu từ seed entity `"investment"`, GraphRAG thực hiện duyệt **2-hop** trên đồ thị, kết nối node đầu tư với các node như `market capitalization`, `EV stocks`, `Tesla`, `Polestar`. Hệ thống gom toàn bộ các cạnh liên quan này thành ngữ cảnh văn bản mới để gửi cho LLM. Kết quả là GraphRAG đưa ra câu trả lời xuất sắc chia làm 5 điểm rõ rệt bao gồm cả vốn hóa thị trường đạt 1 nghìn tỷ USD năm 2023, hiệu năng cổ phiếu xe điện, và cả các rủi ro.

#### Trường hợp 2: Khả năng liên kết thông tin đa bước (Multi-hop Reasoning) và Cấu trúc hóa câu trả lời
*   **Phân tích ở Q2**: Câu hỏi hỏi về cách các công ty liên hệ với nhau trong tăng trưởng thị trường xe điện.
    *   **Flat RAG**: Liệt kê hàng loạt cái tên (Tesla, BYD, VinFast, Polestar, Canoo...) nhưng chỉ có thể giải thích chung chung rằng họ đều thuộc ngành xe điện và đang gặp khó khăn/cạnh tranh. Các mối liên kết rất nông vì chỉ dựa vào sự xuất hiện đồng thời của từ khóa.
    *   **GraphRAG**: Đi sâu vào liên kết thực sự của hai công ty tiêu biểu là **Polestar** và **Nio**. Đồ thị chỉ ra liên kết gián tiếp cực kỳ đắt giá: cả hai đều đang hoạt động trong bối cảnh thị trường xe điện Trung Quốc, nơi đang diễn ra quá trình thanh lọc dữ dội do chính sách tăng tính sẵn có của mẫu mã, dẫn tới việc xuất khẩu xe của Trung Quốc tăng vọt năm 2023 biến nước này thành nước xuất khẩu ô tô lớn nhất thế giới. Đây là thông tin suy luận logic cao mà Flat RAG không thể tự kết nối.

---

## 5. PHẦN 5: PHÂN TÍCH CHI PHÍ VÀ HIỆU NĂNG XỬ LÝ (COST & PERFORMANCE)

Việc đánh giá chi phí và thời gian xử lý rất quan trọng khi triển khai GraphRAG trong thực tế. Dưới đây là ước lượng từ bài thực hành:

1.  **Chi phí API (Token usage)**:
    *   **Quy trình Indexing**: Xử lý **211 chunks**. Mỗi chunk sử dụng few-shot prompt chi tiết của thư viện `langextract` (bao gồm các ví dụ mẫu có sẵn để LLM học theo).
    *   **Ước lượng Token**: Mỗi API call ước tính tốn khoảng **800 tokens đầu vào** và **200 tokens đầu ra**. Tổng cộng cho 211 chunks khoảng **170,000 - 200,000 input tokens** và **40,000 output tokens**.
    *   **Chi phí thực tế**: Nhờ sử dụng mô hình giá rẻ `gpt-4o-mini` qua OpenRouter ($0.15 / 1M input tokens và $0.60 / 1M output tokens), tổng chi phí chỉ rơi vào khoảng **$0.05 - $0.10 USD** (khoảng 2.500 VNĐ), cực kỳ tiết kiệm cho một hệ thống GraphRAG.
2.  **Thời gian xử lý (Execution Time)**:
    *   **Trích xuất bộ ba (Indexing)**: Mất khoảng **2.5 phút** để chạy toàn bộ 211 chunks qua OpenRouter API.
    *   **Xây dựng đồ thị (Graph Construction)**: Chạy offline bằng NetworkX trong bộ nhớ mất **chưa tới 1 giây** để tạo 1320 nodes và 1057 edges.
    *   **Tạo Vector Index**: Sử dụng mô hình nhúng nội bộ `sentence-transformers/all-MiniLM-L6-v2` ngay trên GPU/CPU của Kaggle chỉ mất **khoảng 8 giây** cho 211 chunks.
    *   **Thời gian truy vấn (Querying)**: Trung bình khoảng **1 - 2 giây/câu hỏi** (phụ thuộc hoàn toàn vào thời gian phản hồi của LLM qua API, việc duyệt đồ thị 2-hop diễn ra tức thì).

---

## 6. PHẦN 6: KẾT LUẬN & ĐỀ XUẤT KHI TRIỂN KHAI THỰC TẾ

### 6.1. Ưu điểm của GraphRAG so với Flat RAG
1.  **Không bỏ sót thông tin liên kết**: Giải quyết triệt để vấn đề "mất kết nối dữ liệu" mà Flat RAG gặp phải khi thông tin nằm rải rác.
2.  **Độ chính xác cao, giảm ảo giác**: Do LLM được cung cấp ngữ cảnh có cấu trúc rõ ràng (chỉ gồm các quan hệ thực thể đã được xác minh), câu trả lời có tính xác thực cao hơn và tránh tự bịa thông tin.
3.  **Khả năng tổng hợp tốt**: Thích hợp cho các báo cáo phân tích thị trường, nghiên cứu mối quan hệ cổ đông, hoặc điều tra chuỗi cung ứng phức tạp.

### 6.2. Hạn chế và Đề xuất tối ưu
*   **Hạn chế lớn nhất**: Quá trình Indexing ban đầu tốn thời gian và chi phí API đáng kể do phải gọi LLM trích xuất từng chunk văn bản.
*   **Đề xuất tối ưu**:
    *   Sử dụng các mô hình nhỏ được tinh chỉnh (Fine-tuned Small Language Models) hoặc các mô hình mã nguồn mở chạy local (như Llama-3-8B, Qwen-2.5) chuyên dụng cho tác vụ trích xuất thực thể để loại bỏ hoàn toàn chi phí API.
    *   Áp dụng các thuật toán gom cụm đồ thị (Community Detection như Leiden/Louvain) để nhóm các thực thể lân cận thành các chủ đề lớn, giúp GraphRAG có thể trả lời các câu hỏi mang tính khái quát cực cao (Global Queries) thay vì chỉ dừng lại ở các câu hỏi cục bộ (Local Queries).

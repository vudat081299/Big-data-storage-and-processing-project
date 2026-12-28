# Kế hoạch đồ án: Nền tảng Big Data hỗ trợ ban huấn luyện bóng đá

Môn: Big Data Storage and Processing. Trọng số: 60% big data, 15% EDA, 25% visualization.
Ai làm gì: xem [TASKS.md](TASKS.md).

## 1. Dự án là gì

Ta xây một hệ thống giúp ban huấn luyện trả lời **5 câu hỏi (BQ)** trước và trong trận đấu.

- **Đầu vào:** dữ liệu sự kiện của StatsBomb. Mỗi dòng là một hành động của một cầu thủ: chuyền, sút, ép…, có toạ độ và thời điểm. 3.961 trận, 13,9 triệu dòng, 12 GB JSON.
- **Trước trận (xử lý lô):** đọc các trận đã đá của đối thủ, tìm thói quen của họ.
- **Trong trận (xử lý luồng):** phát lại một trận cũ như đang đá thật, báo khi đối thủ lấn sân.
- **Đầu ra:** dashboard ba màn hình: Trước trận, Trong trận, Sức khoẻ hệ thống.

**Đích đến khi bảo vệ:** mở dashboard, trả lời 5 BQ cho một trận thật, phát trực tiếp một trận, tắt một máy mà hệ vẫn chạy.

Trận dùng để demo: **Manchester City 1–3 Leicester City**, 06/02/2016, `match_id` 3754290. "Ta" là City.

## 2. Năm câu hỏi

| BQ | Câu hỏi | Ban huấn luyện quyết định | Kiểu xử lý | Người làm |
|---|---|---|---|---|
| 1 | Đối thủ vào vòng cấm qua làn nào nhiều hơn mức chung của giải? | Dồn người bít làn nào | lô | Đạt |
| 2 | Ép khi bóng ở đâu thì lợi hơn rủi ro? | Đẩy đội hình lên ép cao tới đâu | lô | Đạt |
| 3 | Đối thủ đang lấn sân: nhất thời hay đã thành thế trận? | Can thiệp ngay hay chờ | luồng | Thành viên B |
| 4 | Đối thủ đưa phạt góc vào đâu? | Xếp người kèm ở đâu | lô | Thành viên A |
| 5 | Ai là đầu mối tấn công của đối thủ, nhận bóng ở đâu? | Kèm riêng ai, chặn khu nào | lô | Đạt |

BQ1, 2, 4, 5 dùng bốn giải nam mùa 2015/16 (Premier League, La Liga, Serie A, Ligue 1): 1.517 trận.
Khi trả lời cho một trận, **chỉ dùng các trận trước ngày đấu**. Dùng trận sau là lấy dữ liệu của tương lai.

### Cách tính

Sân trong dữ liệu dài 120, rộng 80. Đội có bóng luôn tấn công về phía x = 120.

**BQ1. Làn vào vòng cấm**

1. Lấy đường chuyền bóng sống thành công và Carry của đội đang cầm bóng, bắt đầu ngoài và kết thúc trong vòng cấm (x ≥ 102, y từ 18 tới 62).
2. Chia năm làn theo y lúc bắt đầu: dưới 18; dưới 30; tới 50; tới 62; còn lại.
3. So tỉ trọng từng làn của đối thủ với mọi đội khác trong giải. Cần ít nhất 5 trận trước đó.
4. Tính z = độ lệch chia cho sai số (công thức ở tài liệu chi tiết, mục 10). z ≥ 3: **Dồn người**. Từ 2 tới dưới 3: **Nghiêng nhẹ**. Còn lại: **Giữ cân, đừng dồn**.

**BQ2. Vị trí ép**

1. Lấy mỗi đường chuyền bóng sống của đối thủ ở x < 80, chia vùng theo x, mỗi vùng 10 đơn vị.
2. "Bị ép" khi đội kia có một hành động Pressure trong 5 giây trước đó.
3. Trong 30 giây sau, đếm cú sút của bên ép (lợi) và của bên bị ép (rủi ro).
4. Lợi ròng = (lợi khi ép − lợi khi không ép) − (rủi ro khi ép − rủi ro khi không ép), kèm khoảng tin cậy 95%.

**BQ3. Thế trận**

1. Mỗi phút: số đường chuyền có x ≥ 80 của đối thủ trừ của ta.
2. Trừ đi mức thường của cặp đấu, tính từ các trận trước (lớp lô tính sẵn).
3. **Vàng:** tổng 5 phút qua ≥ 10. **Đỏ:** đang vàng và tổng 15 phút qua ≥ 20.

**BQ4. Phạt góc**

1. Lật toạ độ để mọi quả đá từ cùng một góc: `ny = 80 − end_y` nếu `y` > 40, không thì `ny = end_y`.
2. Chia vùng, dừng ở điều kiện đúng đầu tiên: ngắn (`ny` < 18), ngoài vòng cấm (`end_x` < 102), cột gần (`ny` < 36), trước khung thành (`ny` ≤ 44), cột xa.
3. So với giải và chia ba mức như BQ1. Cần thêm ít nhất 20 quả.

**BQ5. Đầu mối tấn công**

1. Một đợt tấn công là một lượt cầm bóng có cú sút, không bắt đầu từ phạt góc hay đá phạt.
2. Cầu thủ "có mặt" nếu chạm bóng trong 15 giây trước cú sút cuối của đợt.
3. Xếp hạng theo số đợt có mặt mỗi 90 phút, đưa ra **ba tên** đá chính. Cần ít nhất 5 trận và 450 phút; bỏ thủ môn.
4. Vẽ bản đồ nhiệt chỗ nhận bóng, cạnh người cùng vị trí ở đội khác.

Mỗi BQ phải **bấm ra được** các trận và từng pha tạo nên câu trả lời.

## 3. Kiến trúc

```mermaid
flowchart LR
  F[File JSON] --> BR[(HDFS<br/>Bronze)] --> SV[(Silver)] --> GD[(Gold)]
  F --> RP[Bộ phát lại] --> KF[[Kafka]] --> SS[Spark Streaming<br/>BQ3]
  KF --> AR[Lưu tin thô] --> BR
  GD -->|mức thường| SS
  GD --> CA[(Cassandra)]
  SS --> CA
  CA --> DB[Dashboard]
  SV -.-> TR[Trino, làm thêm]
  GD -.-> TR
```

- **Bronze:** dữ liệu thô, chỉ gộp file nhỏ. **Silver:** đã làm sạch, lưu Parquet. **Gold:** bảng trả lời BQ.
- Có cả đường lô và đường luồng, gọi là **kiến trúc Lambda**. Sau trận, lô tính lại BQ3 từ tin thô để kiểm luồng.

| Công nghệ | Để làm gì | Vì sao chọn |
|---|---|---|
| HDFS, 3 node, mỗi khối 3 bản | lưu trữ | mất một máy vẫn còn dữ liệu |
| YARN | chia tài nguyên | một chỗ quản lý mọi job |
| Spark | xử lý lô | chạy song song, có bộ tối ưu |
| Kafka, 3 broker | nhận sự kiện của trận | đọc lại được sau sự cố |
| Spark Structured Streaming | tính BQ3 theo phút | cùng cách viết với phần lô |
| Cassandra, 3 node | trả lời nhanh cho dashboard | mất một node vẫn đọc và ghi được |
| Streamlit + Plotly | dashboard | vẽ được sân bóng, bấm ra từng pha |
| Docker Compose | dựng cả cụm trên một máy | mỗi container đóng vai một máy |
| *Làm thêm:* MapReduce | một phép đếm để so với Spark | thấy khác nhau giữa hai mô hình |
| *Làm thêm:* Trino | hỏi SQL trên HDFS và Cassandra | không phải viết job |

Máy chạy đủ dữ liệu: khoảng 4 core, 15 GB RAM, 60 GB đĩa trống. RAM không đủ bật mọi thứ cùng lúc nên chia nhóm: lô, luồng, xem dashboard. Máy yếu hơn thì làm với 50 trận.

## 4. Dữ liệu và các lỗi phải xử lý

Tải ở [StatsBomb Open Data](https://github.com/statsbomb/open-data). Phải ghi nguồn StatsBomb trong báo cáo, slide và dashboard. **Không commit dữ liệu thô.**

| Lỗi hoặc bẫy | Xử lý |
|---|---|
| 576 dòng nhận bóng có thời gian nhảy về đầu hiệp | gán bằng thời gian lớn nhất trước đó trong hiệp, gắn cờ |
| Gần 1/3 số dòng trùng thời gian với dòng trước | xếp thứ tự bằng `index`, không dùng `timestamp` |
| Đường chuyền không có `outcome` | nghĩa là **thành công**, không phải thiếu dữ liệu |
| Phản lưới ghi thành loại riêng | cộng `Own Goal For` vào tỷ số |
| Luân lưu nằm ở `period` 5 | không cộng vào tỷ số |
| Thời gian quay về 0 ở mỗi hiệp | luôn gom theo cả `match_id` và `period` |

## 5. Lịch 7 ngày

Mỗi người mỗi ngày một việc chính, có AI hỗ trợ viết code và gỡ lỗi.

| Ngày | Làm gì | Mốc cuối ngày |
|---|---|---|
| **1. Dựng nền** | Tải dữ liệu, chốt tên bảng và cột. A dựng cụm lô, B dựng cụm luồng, Đạt thử BQ trên file JSON | Cả hai cụm thấy đủ 3 node |
| **2. Làm sạch** | A làm Silver 50 trận. B làm bộ phát lại. Đạt xong EDA, hàm vẽ sân | Có Silver 50 trận; phát được một trận vào Kafka |
| **3. Tính** | A chạy Silver đủ. B viết app luồng BQ3. Đạt làm BQ1, BQ2 | Silver đủ 13.911.986 dòng |
| **4. Đủ 5 BQ** | A làm BQ4. B hoàn thiện BQ3. Đạt làm BQ5 | Cả 5 BQ khớp số ở mục 6, có biểu đồ |
| **5. Nối lại** | B nạp Cassandra. Đạt ráp dashboard. A đo hiệu năng | Dashboard chạy với dữ liệu thật |
| **6. Viết** | Sáng thử tắt máy. Chiều viết báo cáo, làm slide | Báo cáo đủ chương, slide có nháp |
| **7. Tập và nộp** | Ghép slide, quay video dự phòng, tập hai lần | Nộp |

- Cuối ngày nhắn nhóm ba dòng: xong gì, kẹt gì, mai làm gì. Lưu luôn ảnh và số để viết báo cáo.
- Silver chưa xong thì Đạt và B vẫn làm được trên file JSON.
- Silver đủ chạy không nổi thì chỉ xử lý bốn giải dùng cho BQ (1.517 trận, 5.321.459 dòng) và ghi rõ trong báo cáo.
- Trễ mốc nào thì bỏ phần "làm thêm" trước, rồi nhờ người đang rảnh hỗ trợ.

**Dùng AI thế nào:**

| AI đỡ | Người làm phải tự lo |
|---|---|
| Viết cấu hình Docker, khung job Spark, app luồng, biểu đồ | Đưa đúng định nghĩa BQ ở mục 2 và lỗi dữ liệu ở mục 4 |
| Đọc log, tìm lỗi | Chạy thật và so với số ở mục 6 |
| Giải thích khái niệm, hỏi thử như thầy cô | Tự nói lại được, không nhìn giấy |
| Nháp báo cáo, slide từ kết quả đã có | Kiểm từng con số, sửa lại bằng lời của mình |

Xem trước quy định của môn về dùng AI.

## 6. Số để đối chiếu

Các số này chỉ đúng khi chạy **đủ** dữ liệu. Bản 50 trận chỉ để thử code.

| Phần | Phải ra |
|---|---|
| Silver | 13.911.986 dòng, 3.961 trận, `event_id` không trùng, 0 trận sai tỷ số |
| *Làm thêm:* MapReduce đếm đường chuyền thành công theo đội và ô sân (chia 6 × 5) | 10.555 dòng, tổng 2.973.962 |
| BQ1, số lượt theo năm làn | 10.068; 5.307; 5.184; 5.163; 10.173 |
| BQ2, đường chuyền ở x < 30 | 45.335 bị ép; 113.490 không bị ép |
| BQ3, mức thường của City ở trận gặp Leicester | −0,613 đường chuyền mỗi phút |
| BQ3, cảnh báo cho City ở trận ấy | vàng ở phút 20, 73–75, 80; đỏ ở phút 81 |
| BQ4, phạt góc (ngắn, gần, giữa, xa, ngoài) | 2.229; 5.190; 5.405; 2.202; 449 |
| BQ5, số đợt tấn công có cú sút | 21.587 |
| BQ5, ba tên của Leicester | Mahrez, Vardy, Drinkwater |

Ra số khác thì tìm nguyên nhân trước, đừng sửa số cho khớp.

## 7. Phần big data phải chứng minh

**Chịu lỗi:**

- Tắt một máy khi Spark đang ghi: dữ liệu vẫn đủ, không trùng.
- Tắt một broker Kafka khi đang phát trận: không mất tin.
- Tắt rồi bật lại app luồng giữa trận: kết quả BQ3 không đổi.
- Tắt một node Cassandra: dashboard vẫn đọc được.

**Hiệu năng** (viết dự đoán trước khi đo, mỗi phép chạy 3 lần):

- Spark với 1, 2, 3 executor.
- Đọc JSON so với Parquet.
- Spark trên cụm so với DuckDB trên một máy.
- Độ trễ của luồng khi phát một trận (một lần phát là đủ).

**Làm thêm nếu kịp, theo thứ tự:** chặn bản Gold lỗi trước khi lên dashboard → Trino → MapReduce so với Spark → nhiều file nhỏ so với ít file gộp → phát 12 trận cùng lúc.

## 8. Phải nói thẳng khi bảo vệ

- Cụm là **mô phỏng**: nhiều container trên một máy thật. Trận "trực tiếp" là **phát lại**.
- Ở cỡ 12 GB, **một máy vẫn đủ** và còn nhanh hơn. Dùng cụm để học và chứng minh chia việc, chịu lỗi.
- BQ2 là liên hệ, không phải nhân quả. Nó là luật chung, không riêng cho từng đối thủ.
- BQ3 báo thế trận, không báo bàn thua: ba bàn thua của City đều không có cảnh báo trước.
- BQ4 yếu nhất: bản tham khảo đúng 53% số trận, mức nền 41%, chưa tới mốc 55% đặt ra từ đầu.
- Ngưỡng của các mức cảnh báo được chọn sau khi đã xem dữ liệu.

## 9. Làm việc chung

Cấu trúc repo:

```text
infra/       Docker, cấu hình cụm, lệnh bật tắt
jobs/        job Spark, MapReduce
stream/      bộ phát lại, app luồng
eda/         khám phá dữ liệu, mỗi BQ một file
dashboard/   ba màn hình
docs/        báo cáo, nhật ký quyết định, kết quả đo
slides/      slide và video dự phòng
```

- Mỗi việc một nhánh, vào `main` qua pull request, người khác xem nhanh rồi gộp trong ngày.
- Mỗi lựa chọn quan trọng ghi một dòng vào `docs/decisions.md`: chọn gì, bỏ gì, vì sao.
- Không nộp dòng code nào mà mình không giải thích được.

**Không được bỏ dù thiếu giờ:** Bronze → Silver → Gold, luồng BQ3, một phép tắt máy, biểu đồ của cả 5 BQ.

## 10. Tham khảo

[Trang kể cả đồ án](https://vudat081299.github.io/Papers/masters-degree/big-data-storage-processing/football-data-platform.html) và [tài liệu chi tiết](https://github.com/vudat081299/Papers/tree/main/masters-degree/big-data-storage-processing/project/docs): định nghĩa đầy đủ từng BQ, cấu hình cụm, lỗi hay gặp. Phân công thì theo repo này.

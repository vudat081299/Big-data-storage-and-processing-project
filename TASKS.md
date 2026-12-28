# Giao việc

Đọc [PLAN.md](PLAN.md) trước. File này nói ai làm gì, xong khi nào, giao gì cho ai.

Lịch 7 ngày. Việc ghi *(làm thêm)* chỉ làm khi mọi việc khác đã xong.

## Tóm tắt

| | Hệ thống | BQ (EDA, tính, biểu đồ) | Phần chung |
|---|---|---|---|
| **Đạt** | – | BQ1, BQ2, BQ5 | Ráp dashboard, kiểu hình chung |
| **Thành viên A** | Lưu trữ và xử lý lô: HDFS, YARN, Spark | BQ4 | Hồ sơ dữ liệu, làm sạch |
| **Thành viên B** | Luồng và phục vụ: Kafka, Spark Streaming, Cassandra | BQ3 | Màn Sức khoẻ hệ thống |
| **Cả ba** | Chọn công nghệ, giải thích được cả hệ | Kiểm chéo số của nhau | **Báo cáo và slide** |

Mỗi người lo **trọn** BQ của mình: xem dữ liệu → tính → kiểm → vẽ → viết → tự thuyết trình.

| Ngày | Đạt | Thành viên A | Thành viên B |
|---|---|---|---|
| 1 | EDA BQ1, BQ2 trên JSON | Dựng HDFS, YARN, Spark | Dựng Kafka, Cassandra |
| 2 | EDA BQ5, hàm vẽ sân | Silver 50 trận | Bộ phát lại, EDA BQ3 |
| 3 | BQ1, BQ2 trên Spark | Silver đủ, mức thường BQ3 | App luồng BQ3 |
| 4 | BQ5 trên Spark | BQ4 | BQ3 đúng số, lưu tin thô |
| 5 | Ráp dashboard | Đo hiệu năng, BQ3 bản lô | Nạp Cassandra, màn Sức khoẻ |
| 6 | Rà hình, viết, slide | Thử tắt máy, viết, slide | Thử tắt máy, viết, slide |
| 7 | Ghép slide, tập | Kiểm số lần cuối, tập | Quay video demo, tập |

## Đạt: BQ1, BQ2, BQ5 và visualization

- [ ] **Ngày 1.** Thử định nghĩa BQ1, BQ2 trên 50 file JSON bằng Python hoặc DuckDB. Xong khi: mỗi BQ có một file EDA.
- [ ] **Ngày 2.** EDA BQ5. Hàm vẽ sân, màu, cỡ chữ dùng chung. Xong khi: A và B dùng được hàm vẽ sân.
- [ ] **Ngày 3.** Job Spark và biểu đồ cho BQ1, BQ2. Viết trên Silver 50 trận trước.
  - BQ1: sân chia năm làn, ghi phần trăm và mức chung của giải.
  - BQ2: cột lợi ròng theo khoảng cách tới khung thành, có khoảng tin cậy.
- [ ] **Ngày 4.** Job Spark và biểu đồ BQ5: thanh ngang ba tên, bấm vào tên thì hiện bản đồ nhiệt. Chạy lại BQ1, BQ2 trên Silver đủ. Xong khi: cả ba BQ khớp số ở mục 6 của PLAN, và mỗi câu trả lời kèm danh sách trận, phút.
- [ ] **Ngày 5.** Ráp dashboard, gồm cả hình của A và B. Xong khi: chạy với dữ liệu thật, bấm ra được từng pha.
- [ ] **Ngày 6.** Rà mọi hình: tiêu đề là một kết luận, chiếu lên màn hình lớn vẫn đọc được. Viết báo cáo, làm slide.
- [ ] **Ngày 7.** Ghép slide cho cùng một kiểu. Tự bật được cả hệ và demo từ đầu tới cuối.

**Phải trả lời được:**

- Vì sao đa số trận ra "Giữ cân"? Bao nhiêu cảnh báo có thể chỉ là may rủi?
- Ép thì lợi, hay đội mạnh mới hay ép?
- BQ5 hơn gì so với đếm cú sút và đường chuyền dẫn tới cú sút?

## Thành viên A: lưu trữ, xử lý lô, BQ4

- [ ] **Ngày 1.** Dựng HDFS, YARN, Spark bằng Docker. Để máy tải đủ dữ liệu qua đêm. Xong khi: HDFS và YARN đều thấy 3 node.
- [ ] **Ngày 2.** Gộp file nhỏ (Bronze), làm sạch 50 trận (Silver), đếm từng lỗi ở mục 4 của PLAN. **Giao Silver 50 trận cho Đạt và B cuối ngày**, kèm danh sách cột.
- [ ] **Ngày 3.** Silver đủ. Xong khi: 13.911.986 dòng, không trùng, 0 trận sai tỷ số. **Giao mức thường BQ3 cho B cuối ngày.**
- [ ] **Ngày 4.** BQ4: EDA, job Spark, biểu đồ (vòng cấm chia vùng, phần trăm và mức chung). Xong khi: khớp số ở mục 6 của PLAN, giao hình cho Đạt.
- [ ] **Ngày 5.** Đo: số executor, JSON và Parquet, DuckDB và Spark. Tính lại BQ3 bằng lô từ tin thô của B. Xong khi: khớp bản luồng từng phút.
- [ ] **Ngày 6.** Sáng: tắt một máy khi Spark đang ghi, kiểm dữ liệu vẫn đủ. Chiều: viết báo cáo, làm slide.
- [ ] **Ngày 7.** Kiểm lại mọi số trong slide và báo cáo khớp với hệ thống.
- [ ] *(làm thêm)* Chặn bản Gold lỗi trước khi lên dashboard. MapReduce so với Spark. File nhỏ so với file gộp.

**Phải trả lời được:**

- 12 GB thì cần gì cụm? Một máy thì phân tán ở đâu?
- Mất một máy giữa job thì chuyện gì xảy ra?
- Vì sao gộp file nhỏ, vì sao dùng Parquet?
- BQ4 đáng tin tới đâu?

## Thành viên B: luồng, phục vụ, BQ3

- [ ] **Ngày 1.** Dựng Kafka và Cassandra bằng Docker. Chốt topic và bảng Cassandra với A và Đạt. Xong khi: đủ 3 broker và 3 node.
- [ ] **Ngày 2.** Bộ phát lại: đọc file JSON của một trận, gửi vào Kafka đúng thứ tự, chỉnh được tốc độ. EDA BQ3. Xong khi: phát trận 3754290 không lỗi.
- [ ] **Ngày 3.** App Spark Streaming tính BQ3, ghi vào Cassandra. Dùng tạm mức thường −0,613 ở mục 6 của PLAN.
- [ ] **Ngày 4.** Xong khi:
  - BQ3 ra vàng ở phút 20, 73–75, 80 và đỏ ở phút 81.
  - Gửi thử tin hỏng, trùng, trễ mà kết quả vẫn đúng.
  - Mọi tin thô nằm trong HDFS, **giao cho A cuối ngày**.
  - Có biểu đồ BQ3: cột theo phút có màu cảnh báo, đường 15 phút, vạch bàn thắng. Giao cho Đạt.
- [ ] **Ngày 5.** Sáng: nạp Gold vào Cassandra, chạy lại không bị nhân đôi. Chiều: màn Sức khoẻ (độ trễ, tin hỏng, tin trễ, số máy đang chạy).
- [ ] **Ngày 6.** Sáng: tắt một broker; tắt rồi bật app luồng; tắt một node Cassandra. Chiều: viết báo cáo, làm slide.
- [ ] **Ngày 7.** Quay video demo dự phòng.
- [ ] *(làm thêm)* Trino đọc HDFS và Cassandra. Phát 12 trận cùng lúc.

**Phải trả lời được:**

- Mỗi giây chưa tới một sự kiện, sao cần Kafka?
- App chết giữa trận thì sao, vì sao không mất và không trùng?
- Sao dùng Cassandra mà không dùng PostgreSQL?
- Ba bàn thua không có cảnh báo, vậy BQ3 để làm gì?

## Giao và nhận

| Giao cái gì | Từ → cho | Hạn | Trong lúc chờ |
|---|---|---|---|
| Tên topic, bảng Cassandra, tên cột | cả ba chốt | ngày 1 | – |
| Silver 50 trận | A → Đạt, B | cuối ngày 2 | làm thẳng trên file JSON |
| Hàm vẽ sân, kiểu hình chung | Đạt → A, B | cuối ngày 2 | – |
| Silver đủ | A → Đạt | cuối ngày 3 | viết job trên 50 trận |
| Mức thường BQ3 | A → B | cuối ngày 3 | dùng số −0,613 |
| Tin thô của trận đã phát | B → A | cuối ngày 4 | – |
| Gold BQ1, 2, 4, 5 | Đạt, A → B | cuối ngày 4 | tạo bảng với dữ liệu giả |
| Biểu đồ BQ3, BQ4 | B, A → Đạt | cuối ngày 4 | ráp hình của mình trước |

## Báo cáo: cả ba cùng viết

Ai làm phần nào viết phần đó. Mỗi ngày lưu sẵn số và ảnh, chiều ngày 6 viết thành chương; AI nháp được, người viết phải kiểm từng số.

| Chương | Viết chính | Đọc soát |
|---|---|---|
| 1. Bài toán, người dùng, năm BQ | Đạt | A |
| 2. Dữ liệu, lỗi, cách làm sạch | A | Đạt |
| 3. Kiến trúc, vì sao chọn từng công nghệ | A phần lô, B phần luồng | Đạt |
| 4. BQ1, BQ2, BQ5 | Đạt | A |
| 5. BQ3 | B | Đạt |
| 6. BQ4 | A | B |
| 7. Dashboard | Đạt; B viết màn Sức khoẻ | A |
| 8. Thử lỗi và hiệu năng | A phần lô, B phần luồng | người còn lại |
| 9. Hạn chế, hướng làm tiếp | mỗi người phần mình, Đạt gộp | cả ba |

## Slide: cả ba cùng làm

Ai trình bày slide nào thì làm slide đó. Xong nháp cuối ngày 6, Đạt gộp sáng ngày 7.

| Phần | Số slide | Người |
|---|---|---|
| Bài toán, năm câu hỏi | 2 | Đạt |
| Dữ liệu và lỗi dữ liệu | 2 | A |
| Kiến trúc tổng thể | 1 | A |
| Lưu trữ và xử lý lô | 2 | A |
| Luồng và phục vụ | 2 | B |
| BQ1, BQ2, BQ5 | 3 | Đạt |
| BQ4 | 1 | A |
| BQ3 và **demo trực tiếp** | 2 | B |
| Tắt máy, đo hiệu năng | 2 | A 1, B 1 |
| Hạn chế và kết luận | 1 | Đạt |

## Trước khi nộp

- [ ] Mỗi người bật được và giải thích được phần **không phải của mình** trong 5 phút.
- [ ] Mọi số ở mục 6 của PLAN khớp, có log hoặc ảnh.
- [ ] Cả 5 BQ bấm ra được trận và từng pha.
- [ ] Báo cáo, slide, dashboard đều ghi nguồn StatsBomb.
- [ ] Có video dự phòng phòng khi demo lỗi.
- [ ] Tập đủ hai lần, mỗi người trả lời được câu hỏi của mình.
- [ ] Repo không có dữ liệu thô, mật khẩu.

# Giao việc

Đọc [PLAN.md](PLAN.md) trước. File này nói ai làm gì, xong khi nào, giao gì cho ai.

## Tóm tắt

| | Hệ thống | BQ (EDA, tính, biểu đồ) | Phần chung |
|---|---|---|---|
| **Đạt** | – | BQ1, BQ2, BQ5 | Ráp dashboard, kiểu hình chung |
| **Thành viên A** | Lưu trữ và xử lý lô: HDFS, YARN, Spark, MapReduce | BQ4 | Hồ sơ dữ liệu, làm sạch |
| **Thành viên B** | Luồng và phục vụ: Kafka, Spark Streaming, Cassandra, Trino | BQ3 | Màn Sức khoẻ hệ thống |
| **Cả ba** | Chọn công nghệ, giải thích được cả hệ | Kiểm chéo số của nhau | **Báo cáo và slide** |

Mỗi người lo **trọn** BQ của mình: xem dữ liệu → tính → kiểm → vẽ → viết → tự thuyết trình.

## Đạt: BQ1, BQ2, BQ5 và visualization

**Tuần 1**

- [ ] Thử định nghĩa BQ1, 2, 5 trên 50 file JSON bằng Python hoặc DuckDB. Xong khi: có file EDA cho từng BQ.
- [ ] Vẽ phác ba màn hình dashboard. Xong khi: A và B đồng ý chỗ đặt hình của mình.
- [ ] Chốt kiểu hình chung: màu, cỡ chữ, cách vẽ sân. Xong khi: có hàm vẽ sân dùng chung cho cả nhóm.

**Tuần 2**

- [ ] Job Spark cho BQ1, 2, 5, chạy trên Silver của A. Xong khi: khớp số ở mục 6 của PLAN.
- [ ] Bảng bằng chứng: mỗi dòng một pha góp vào câu trả lời. Xong khi: từ câu trả lời tìm ra được trận và phút.
- [ ] Kiểm độ tin cậy từng BQ. Xong khi: nói được câu nào chắc, câu nào không, vì sao.

**Tuần 3**

- [ ] BQ1: sân chia năm làn, ghi phần trăm và mức chung của giải.
- [ ] BQ2: cột lợi ròng theo khoảng cách tới khung thành, có khoảng tin cậy.
- [ ] BQ5: thanh ngang ba tên; bấm vào tên thì hiện bản đồ nhiệt.
- [ ] Ráp hình của A và B vào dashboard. Xong khi: màn Trước trận và Trong trận chạy với dữ liệu thật, bấm ra được từng pha.

**Tuần 4**

- [ ] Rà mọi hình: tiêu đề là một kết luận, đọc được khi chiếu lên màn hình lớn.
- [ ] Tự bật được cả hệ thống và demo từ đầu tới cuối.

**Phải trả lời được:**

- Vì sao đa số trận ra "Giữ cân"? Bao nhiêu cảnh báo có thể chỉ là may rủi?
- Ép thì lợi, hay đội mạnh mới hay ép?
- BQ5 hơn gì so với đếm cú sút và đường chuyền dẫn tới cú sút?

## Thành viên A: lưu trữ, xử lý lô, BQ4

**Tuần 1**

- [ ] Dựng HDFS, YARN, Spark bằng Docker. Xong khi: HDFS và YARN đều thấy 3 node.
- [ ] Hồ sơ dữ liệu: số trận, số dòng, loại sự kiện, các lỗi ở mục 4 của PLAN. Xong khi: tự đếm lại được từng con số.
- [ ] Bronze: gộp file nhỏ, tách file hỏng ra riêng.
- [ ] Silver cho 50 trận. **Giao cho Đạt và B cuối tuần 1**, kèm danh sách cột.

**Tuần 2**

- [ ] Silver đủ. Xong khi: 13.911.986 dòng, không trùng, 0 trận sai tỷ số.
- [ ] Mức thường của BQ3 cho từng cặp đấu. **Giao cho B giữa tuần 2.**
- [ ] BQ4: EDA và job Spark. Xong khi: khớp số ở mục 6 của PLAN.
- [ ] MapReduce đếm đường chuyền thành công theo đội và ô sân. Xong khi: khớp Spark.

**Tuần 3**

- [ ] Biểu đồ BQ4: vòng cấm chia vùng, ghi phần trăm và mức chung. Giao cho Đạt ráp.
- [ ] Công bố Gold: kiểm chất lượng đạt mới cho dashboard dùng bản mới. Xong khi: cố ý làm sai dữ liệu thì bản cũ vẫn được giữ.
- [ ] Tính lại BQ3 bằng lô từ tin thô của B, để so với luồng.
- [ ] Thử tắt một máy khi Spark đang ghi.

**Tuần 4**

- [ ] Đo: số executor, JSON và Parquet, file nhỏ và file gộp, MapReduce và Spark, DuckDB và Spark.
- [ ] Đổi vai: dựng phần của B từ đầu theo hướng dẫn của B, ghi lại chỗ thiếu.

**Phải trả lời được:**

- 12 GB thì cần gì cụm? Một máy thì phân tán ở đâu?
- Mất một máy giữa job thì chuyện gì xảy ra?
- Vì sao gộp file nhỏ, vì sao dùng Parquet?
- BQ4 đáng tin tới đâu?

## Thành viên B: luồng, phục vụ, BQ3

**Tuần 1**

- [ ] Dựng Kafka và Cassandra bằng Docker. Xong khi: đủ 3 broker và 3 node.
- [ ] Bộ phát lại: đọc file JSON của một trận, gửi vào Kafka theo đúng thứ tự, chỉnh được tốc độ. Xong khi: phát trận 3754290 không lỗi.
- [ ] Chốt topic và bảng Cassandra với A và Đạt **trong ba ngày đầu**.

**Tuần 2**

- [ ] BQ3: EDA và app Spark Streaming. Xong khi: vàng ở phút 20, 73–75, 80 và đỏ ở phút 81.
- [ ] Xử lý tin hỏng, tin trùng, tin đến trễ. Xong khi: cố ý gửi tin xấu mà kết quả vẫn đúng.
- [ ] App lưu mọi tin thô vào HDFS. Xong khi: số dòng lưu bằng số tin đã gửi. **Giao cho A.**

**Tuần 3**

- [ ] Nạp Gold vào Cassandra. Xong khi: số dòng bằng nhau, chạy lại không bị nhân đôi.
- [ ] Trino đọc được HDFS và Cassandra. Xong khi: một câu SQL ghép được hai kho.
- [ ] Biểu đồ BQ3: cột theo phút có màu cảnh báo, đường 15 phút, vạch bàn thắng. Giao cho Đạt ráp.
- [ ] Màn Sức khoẻ: độ trễ, tin hỏng, tin trễ, số máy đang chạy.
- [ ] So BQ3 của luồng với bản lô của A. Xong khi: khớp từng phút.

**Tuần 4**

- [ ] Thử lỗi: tắt một broker, tắt rồi bật app luồng, tắt một node Cassandra.
- [ ] Đo độ trễ khi phát 1 trận và 12 trận.
- [ ] Đổi vai: dựng phần của A từ đầu theo hướng dẫn của A, ghi lại chỗ thiếu.

**Phải trả lời được:**

- Mỗi giây chưa tới một sự kiện, sao cần Kafka?
- App chết giữa trận thì sao, vì sao không mất và không trùng?
- Sao dùng Cassandra mà không dùng PostgreSQL?
- Ba bàn thua không có cảnh báo, vậy BQ3 để làm gì?

## Giao và nhận

| Giao cái gì | Từ → cho | Hạn | Trong lúc chờ |
|---|---|---|---|
| Tên topic, bảng Cassandra, tên cột | cả ba chốt | ngày 3 | – |
| Silver 50 trận | A → Đạt, B | cuối tuần 1 | làm thẳng trên file JSON |
| Hàm vẽ sân, kiểu hình chung | Đạt → A, B | cuối tuần 1 | – |
| Mức thường BQ3 | A → B | giữa tuần 2 | dùng tạm số −0,613 ở mục 6 của PLAN |
| Tin thô của trận đã phát | B → A | cuối tuần 2 | – |
| Gold BQ1, 2, 4, 5 | Đạt, A → B | cuối tuần 2 | B tạo bảng với dữ liệu giả |
| Biểu đồ BQ3, BQ4 | B, A → Đạt | giữa tuần 3 | ráp hình của mình trước |

## Báo cáo: cả ba cùng viết

Ai làm phần nào viết phần đó. Viết ngay khi làm xong, đừng để dồn tuần 4.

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

Ai trình bày slide nào thì làm slide đó. Đạt gộp và chỉnh cho cùng một kiểu.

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

- [ ] Một người dựng lại phần **không phải của mình** từ máy sạch, theo hướng dẫn mà người kia viết.
- [ ] Mọi số ở mục 6 của PLAN khớp, có log hoặc ảnh.
- [ ] Cả 5 BQ bấm ra được trận và từng pha.
- [ ] Báo cáo, slide, dashboard đều ghi nguồn StatsBomb.
- [ ] Có video dự phòng phòng khi demo lỗi.
- [ ] Tập đủ hai lần, mỗi người trả lời được câu hỏi của mình.
- [ ] Repo không có dữ liệu thô, mật khẩu.

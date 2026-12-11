# Bài 3 · Thiết kế AI team

Ở giai đoạn đề xuất thử nghiệm mô phỏng 90 ngày với một tổ vận hành (trần chi 18 triệu đồng để xét Mức 1) và hướng tới Mức 2 ở mốc 6 tháng, thiết kế đội ngũ dưới đây căn cứ vào nhu cầu từ lộ trình Day 23 cùng phân vai RACI ở Bài 2 để ưu tiên tháo gỡ nút thắt kỹ thuật trước khi mở rộng.

## Kiến trúc đội ngũ và loại team

**Kiến trúc tập trung** là lựa chọn phù hợp cho giai đoạn hiện tại, với một đội AI dùng chung làm việc sát cùng tổ vận hành thí điểm. Về nhu cầu phối hợp, đội cần khớp nhịp hằng tuần giữa điều phối dự án, kỹ sư mô phỏng, người phụ trách bộ đề và tổ vận hành để khóa phiên bản, chạy đủ tối thiểu 600 ca, ghi hồ sơ truy vết và xử lý nhanh mỗi lần dừng ca. Lợi ích của mô hình tập trung là giữ gọn nguồn lực trong trần chi 18 triệu đồng, bảo đảm thống nhất tiêu chuẩn khóa nhãn và đánh giá trên cùng một tập ca giữ riêng thay vì phân tán nhân sự quá sớm. Hạn chế cần quản lý là đội tập trung dễ chậm nắm vướng mắc thao tác thực tế của người trực ca; nhóm khắc phục bằng cách gắn vai trò chịu trách nhiệm chung theo RACI (Trưởng vận hành giữ vai A cho việc chạy ca và xử lý sau dừng) kèm buổi rà ngoại lệ và giờ công hằng tuần.

Theo Team Topologies, nhóm tổ chức theo mô hình **Stream-aligned** (đội gắn dòng giá trị). Cách tổ chức này phù hợp vì dự án đang tập trung giao trọn vẹn một luồng giá trị duy nhất trên tuyến nội khu cố định, cần vòng phản hồi nhanh từ người trực ca về đội mô phỏng thay vì tách sớm thành đội nền tảng. Mục tiêu team sở hữu gồm hai phần rõ ràng: đầu ra là bộ hồ sơ thử nghiệm đạt tối thiểu 600 ca giữ riêng, 0 lỗi nghiêm trọng, từ 95% hồ sơ đầy đủ trở lên, chi dưới trần 18 triệu đồng và có số đo thực tế giờ công chuyển sang kiểm bộ đề ở ngày 90 (làm căn cứ xét Mức 1 và chuẩn bị Mức 2 ở tháng 6); phạm vi trách nhiệm bao trùm toàn bộ quy trình từ khóa bộ đề, chạy mô phỏng, ghi hồ sơ, kích hoạt ngắt khẩn cấp đến tái hiện sửa lỗi và lập hồ sơ trình đơn vị chủ quản (không tự quyết duyệt ngân sách hay ký cho dùng chính thức).

## Sơ đồ và vai trò

Từ cấu trúc tập trung và luồng giá trị trên, sơ đồ dưới đây thể hiện sáu vai trò cần phối hợp (nét liền cho giai đoạn thử 90 ngày, nét đứt cho phần bổ sung ở mốc 6 tháng khi xét Mức 2).

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}}}%%
flowchart LR
    PM["Điều phối dự án (có, kiêm nhiệm)"] -->|"Rà chi, giờ công và hồ sơ"| Gate["Hồ sơ xét Mức 1 và Mức 2"]
    Data["Phụ trách bộ đề (thiếu chuyên trách)"] -->|"Khóa nhãn 600 ca"| Sim["Kỹ sư mô phỏng (thiếu chuyên trách)"]
    Sim -->|"Bản mô phỏng và tái hiện lỗi"| Ops["Tổ vận hành: Trưởng vận hành và Người trực ca (có 1 tổ dự kiến)"]
    Ops -->|"Hồ sơ ca và tín hiệu ngắt"| Sim
    Ops -->|"Báo cáo ca và ngoại lệ"| Gate
    Safety["Trưởng an toàn (hợp tác 4 giờ theo mốc)"] -->|"Rà bộ đề và tiêu chí dừng"| Gate
    Infra["Kỹ sư hạ tầng và log tự động (thiếu ở mốc 6 tháng)"] -.->|"Tự động hóa log khi xét Mức 2"| Sim
```

| Vai trò | Hiện tại (pilot 90 ngày) | Sau 6 tháng (xét Mức 2) | Trách nhiệm chính |
| --- | --- | --- | --- |
| Điều phối dự án (PM) | Có (kiêm nhiệm trong nhóm) | Cần có ổn định (còn thiếu người chuyên trách nếu mở rộng) | Quản lý phạm vi, đối chiếu chi lũy kế và giờ công hằng tuần, lập hồ sơ trình đơn vị chủ quản |
| Kỹ sư mô phỏng | Thiếu chuyên trách (tạm kiêm nhiệm) | Còn thiếu, cần bổ sung chuyên trách | Khóa phiên bản mô phỏng, tái hiện ca lỗi, cập nhật thuật toán cho Mức 2 |
| Tổ vận hành (Trưởng vận hành và Người trực ca) | Có 1 tổ dự kiến thử (cần xác nhận lịch trực) | Cần có thêm tổ phối hợp (còn thiếu khi mở rộng tuyến) | Chạy ca, bấm giờ, ghi hồ sơ, ngắt ngay khi có lỗi nghiêm trọng và xử lý sau dừng |
| Người phụ trách bộ đề và dữ liệu | Thiếu chuyên trách (tạm kiêm nhiệm) | Còn thiếu, cần bổ sung chuyên trách | Khóa nhãn, tách riêng tập đánh giá từ 600 ca trở lên, mở rộng kịch bản cho Mức 2 |
| Trưởng an toàn / Cố vấn an toàn | Có theo hợp tác 4 giờ theo mốc | Cần có thời lượng đồng hành tăng thêm | Rà bộ đề, chốt tiêu chí dừng và thẩm định hồ sơ an toàn khi xét Mức 1 và Mức 2 |
| Kỹ sư hạ tầng mô phỏng và log tự động | Chưa bắt buộc ở pilot 1 tổ | Còn thiếu, cần bổ sung | Tự động hóa lưu mã ca, phiên bản và tái hiện hàng loạt khi mở rộng Mức 2 |

**Giả định và cách xác minh:** Các mốc 90 ngày, tối thiểu 600 ca, trần chi 18 triệu đồng, cổng chi 12 triệu đồng tại ngày 60 và 4 giờ rà soát của Trưởng an toàn được lấy trực tiếp từ lộ trình Day 23 và mô hình Day 24. Phần còn là giả định cần kiểm chứng trước khi chạy thử gồm nhân sự kiêm nhiệm ba vai trò Điều phối, Kỹ sư mô phỏng và Phụ trách bộ đề trong nội bộ nhóm, cùng lịch trực của một tổ vận hành và lịch 4 giờ của Trưởng an toàn. Nhóm sẽ chốt bằng biên bản phân công nội bộ và xác nhận lịch làm việc với Trưởng vận hành, Trưởng an toàn ngay trong tuần đầu trước khi khóa bộ đề.

## Thứ tự bổ sung 3 vị trí

Thứ tự bổ sung dưới đây bám sát các khoảng trống trong bảng trên, đồng thời tuân thủ cổng kiểm soát chi phí ngày 60 (hoãn tuyển nếu chi vượt 12 triệu đồng) và lộ trình xét Mức 2 ở mốc 6 tháng. Riêng vai trò an toàn đã có cơ chế hợp tác 4 giờ từ lộ trình Day 23 nên khi sang Mức 2 sẽ mở rộng thỏa thuận sẵn có.

| Thứ tự | Vị trí và thời điểm | Cách bổ sung | Vì sao cần ở thứ tự này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư mô phỏng chuyên trách (hiện tại, pilot 90 ngày) | Hợp tác (bán thời gian trong 60 ngày đầu; chỉ xét tuyển dài hạn khi chi ngày 60 không vượt 12 triệu đồng) | Đây là nút thắt trực tiếp quyết định khả năng khóa phiên bản, chạy đủ tối thiểu 600 ca và tái hiện nhanh mỗi ca lỗi tổ vận hành gửi về. Hình thức hợp tác bán thời gian gỡ nghẽn ngay từ tuần đầu mà không làm vỡ trần chi 18 triệu đồng. |
| 2 | Người phụ trách bộ đề và dữ liệu đánh giá (cuối pilot, chuẩn bị mốc 6 tháng) | Tự tuyển (sau cổng ngày 60 dưới 12 triệu đồng hoặc khi đạt Mức 1 ở ngày 90) | Trong 90 ngày đầu với một tuyến cố định, nhóm có thể tạm kiêm nhiệm khóa nhãn. Khi mở rộng kịch bản cho Mức 2, việc giữ tập đánh giá tách biệt và quyền duyệt nhãn (vai A trong RACI) là năng lực cốt lõi cần nhân sự nội bộ phụ trách lâu dài. |
| 3 | Kỹ sư hạ tầng mô phỏng và tự động hóa hồ sơ (mốc 6 tháng, khi xét Mức 2) | Thuê ngoài (theo gói thiết lập và bàn giao vận hành) | Ở quy mô một tổ thí điểm, ghi hồ sơ theo biểu mẫu chuẩn vẫn đáp ứng yêu cầu từ 95% hồ sơ đầy đủ trở lên nên chưa cần đầu tư hạ tầng sớm. Khi nâng lên Mức 2, số ca tăng mạnh cần tự động hóa lưu mã ca, phiên bản và tái hiện lỗi, phù hợp thuê ngoài theo gói rồi bàn giao để tối ưu chi phí. |

**Đề xuất gửi sang phần Team Health (Bài 4):** Trong 30 ngày tới, nhóm nên ưu tiên bổ sung **Kỹ sư mô phỏng chuyên trách** theo dạng hợp tác bán thời gian để gỡ ngay điểm nghẽn khóa phiên bản và rút ngắn vòng lặp tái hiện, sửa ca lỗi trong giai đoạn chạy thử.

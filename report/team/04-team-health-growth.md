# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

## Hiện trạng

Điểm tính trên **đủ 5/5 phiếu** trong [phiếu nháp](../working/04-diem-ca-nhan.md).

| Khía cạnh | Điểm từng người (Tuấn, Hiệp, Thắng, Hùng, Minh) | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- | --- |
| Chất lượng AI | 2, 2, 2, 2, 2 | 2,0 | 2 – 2 | Cả năm người đồng ý: đã có tiêu chí (≥600 ca, 0 lỗi nghiêm trọng, ≥95% hồ sơ đủ) nhưng chưa chạy ca mô phỏng nào. |
| Tiến độ | 3, 3, 3, 3, 3 | 3,0 | 3 – 3 | Cả năm người đồng ý: đủ bối cảnh, RACI và bốn bài, nhưng thử nghiệm thật chưa bắt đầu và hai giả định ở Bài 2 chưa được hỏi. |
| Tinh thần team | 3, 4, 3, 3, 3 | 3,2 | 3 – 4 | Hiệp thấy phân công trong TEAM.md rõ. Thắng và Minh thấy việc nằm giữa các bài (thẩm quyền ký, vai R/A của Trưởng vận hành) chưa ai đi hỏi. Hiệp và Hùng đều đề nghị thêm nhịp trao đổi ngắn. |
| Tốc độ ra sản phẩm | 3, 2, 2, 2, 2 | 2,2 | 2 – 3 | Hiệp, Thắng, Hùng, Minh: chưa đo được vòng từ phát hiện lỗi đến khi sửa xong, vì thiếu kỹ sư mô phỏng chuyên trách. Tuấn: đã có đầu ra đầu tiên, nhưng chưa đo thời gian một vòng thử. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Không khía cạnh nào lệch quá 1 điểm. **Tốc độ ra sản phẩm** (Tuấn 3, bốn người còn lại 2) và **tinh thần team** (Hiệp 4, bốn người còn lại 3) cùng lệch 1 điểm. Nhóm bàn tốc độ trước vì điểm trung bình thấp hơn (2,2) và chỗ lệch đến từ cách hiểu chỉ số khác nhau: Tuấn nhìn việc đã có đầu ra đầu tiên, bốn người còn lại nhìn vòng phát hiện → sửa → chạy lại ca, vốn chưa đo được. Điều rút ra: nhóm phải thống nhất định nghĩa "tốc độ" là số giờ của vòng sửa lỗi rồi mới đo. Với tinh thần team, Hiệp chấm theo bảng phân công rõ, còn Thắng và Minh chỉ ra các việc nằm giữa các bài, như đi hỏi người ký, chưa có ai nhận. Vì vậy nhóm cần một nhịp kiểm tra định kỳ.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Việc giữa các bài chưa ai nhận (tinh thần 3 – 4) | Họp 15 phút mỗi thứ Hai để nêu trở ngại, chốt người và hạn xử lý. Trong tuần 1, hỏi đơn vị chủ quản ai ký trần 18 triệu đồng, và hỏi Trưởng vận hành có nhận vai R/A không | Nguyễn Văn Tuấn (họp, hỏi đơn vị chủ quản), Đào Hồng Thắng (hỏi Trưởng vận hành) | Hai giả định trong Bài 2 có câu trả lời bằng văn bản; mọi trở ngại đã nêu có người và hạn xử lý |
| Chất lượng AI chưa có bằng chứng (2,0) | Khóa bộ đề v1 cho 4 họ rủi ro; chạy lô 50 ca đầu với hồ sơ đủ mã ca, phiên bản, thời điểm ngắt | Đoàn Anh Hùng (bộ đề, mô phỏng), Nguyễn Quang Hiệp (hồ sơ ca) | Có báo cáo lô 50 ca: số ca, lỗi nghiêm trọng, % hồ sơ đầy đủ |
| Chưa thống nhất và chưa đo tốc độ sửa lỗi (2,2) | Thống nhất định nghĩa tốc độ là số giờ của vòng phát hiện → tái hiện → sửa → chạy lại ca, rồi bấm giờ ít nhất một vòng; gửi báo cáo tuần chi lũy kế và giờ chuyển sang kiểm bộ đề | Hoàng Nhật Minh | Có số giờ của ít nhất một vòng sửa lỗi; 4 báo cáo tuần liên tiếp đúng mẫu |

- **Một năng lực cần nâng cho một vai trò:** *Điều phối dự án* · trục **Governance** · hiện **L1 (AI Literate)**: biết cần tiêu chí dừng và RACI nhưng chưa vận hành thực tế → mục tiêu **L2 (AI Practitioner)** cho riêng việc quản lý hồ sơ bằng chứng. Việc học trong 30 ngày: lập checklist hồ sơ ca cùng trưởng an toàn, tổ chức một buổi diễn tập ngắt ca có biên bản, đối chiếu cách ghi sự cố với hồ sơ NTSB vụ Uber Tempe đã dùng ở Day 22. Nhóm đánh giá lại ở ngày 30, không coi 30 ngày là bảo đảm đạt L2.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư mô phỏng chuyên trách**, hợp tác bán thời gian trong 60 ngày đầu và chỉ xét tuyển dài hạn khi chi ngày 60 không vượt 12 triệu đồng (vị trí số 1 ở [Bài 3](03-ai-team.md), Hùng chuyển sang). Lý do: bốn trong năm người chấm tốc độ 2 chính vì thiếu vị trí này. Không có người dựng và tái hiện ca thì việc thứ hai và thứ ba trong kế hoạch không làm được, và nhóm sẽ không đạt 600 ca trước ngày 90.

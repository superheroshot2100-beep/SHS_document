# SBOND.REG.APP.01 – Đăng ký giao dịch TPRL (App) – Test checklist v2.2

Nguồn: SRS SBOND.REG.APP.01 (export Confluence 05/12/2026) + Figma trong SRS  
Người viết: Nguyễn Sỹ Hà · Ngày: 06/12/2026 · Phiên bản: v2.2 – dạng checklist, bỏ case API; hạng mục "Kiểm tra + vấn đề", thêm cột Các bước  
Ký hiệu: TK-THx = tài khoản test theo trường hợp ma trận; C01 = pop-up consent, C02 = pop-up đăng ký sub88, I01 = popup yêu cầu đang xử lý; BM = biểu mẫu; [GĐ] = theo giả định ở Q-xx.

## 1. Tóm tắt chức năng
- Khi KH bấm đăng ký (màn Dịch vụ, Danh sách chào bán) hoặc "Đặt mua", App kiểm tra lại trạng thái sub86 / sub88 / NĐTCN và chỉ yêu cầu phần còn thiếu.
- Màn này **không tạo yêu cầu**. Bấm "Xác nhận" / "Đăng ký" thì chuyển sang SBOND.REG.APP.02 (OTP, tạo yêu cầu).
- Ngoài phạm vi: REG.APP.02, bản Web, Portal duyệt yêu cầu, API R1/R2.

| TH | Sub86 | Sub88 | NĐTCN | App hiện |
|---|---|---|---|---|
| TH0 | – | – | – | Có yêu cầu đang xử lý → I01 |
| TH1 | Có | Có | Có | Ẩn button đăng ký |
| TH2 | Chưa | Chưa | Chưa | C01: Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ + Biểu mẫu Đăng ký dịch vụ GDTPRL |
| TH3 | Có | Chưa | Có | C02 (mở sub88) |
| TH4 | Có | Có | Chưa | C01: Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ |
| TH5 | Có | Chưa | Chưa | C01: Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ |

## 2. Business Rule
| BR ID | Mô tả | Nguồn |
|---|---|---|
| BR-01 | Màn Dịch vụ: khi tải màn, App gọi R1. showRegisterButton = true → hiện button "Đăng ký giao dịch Trái phiếu" trong thẻ "Giao dịch Trái phiếu" (nhãn "Mới ra mắt"); false (đủ sub86, sub88, NĐTCN) → ẩn | Luồng bước 0; mục 2.1; BIZ-REG-03 |
| BR-02 | SH Bond – Danh sách chào bán: showRegisterButton = true → hiện button "Đăng ký giao dịch"; false → ẩn button, hiện cụm Tổng quan (Số dư khả dụng, Tổng mệnh giá TP) | Luồng bước 0; mục 2.1; BIZ-REG-03 |
| BR-03 | Bấm button đăng ký: khóa button, hiện loading, gọi lại R1. Dùng trạng thái lúc bấm, không dùng dữ liệu lúc tải màn | Luồng bước 1; BIZ-REG-02 |
| BR-04 | BE trả caseCode theo ma trận 1.1; App hiện đúng pop-up: TH2/TH4/TH5 → C01; TH3 → C02; TH0 → I01. Chỉ yêu cầu dịch vụ KH còn thiếu | Mục 1.1; bước 2–3; BIZ-REG-01 |
| BR-05 | TH0 – có yêu cầu Mở TK hoặc NĐTCN đang xử lý: hiện pop-up I01, không tạo yêu cầu mới | Mục 1.1; V02; mục 6 #3 |
| BR-06 | Lúc bấm R1 trả TH1 (trạng thái đã đủ): không hiện pop-up, ẩn button và tải lại màn | V03; BIZ-REG-03 |
| BR-07 | Pop-up consent C01: icon tài liệu, tiêu đề, nội dung, tickbox mặc định chưa tick, nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với [BM1] và [BM2]" (1 biểu mẫu thì bỏ "và [..]"), tên biểu mẫu là link; nút "Xác nhận", "Đóng", X | Mục 2.2 |
| BR-08 | Biểu mẫu theo trường hợp: TH2 → NĐTCKCN + GDTPRL; TH4, TH5 → NĐTCKCN. Tên: "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" / "Biểu mẫu Đăng ký dịch vụ GDTPRL" | Mục 1.1; BIZ-REG-04 |
| BR-09 | Phải tick mới bấm được "Xác nhận": tick → enable; bỏ tick → disable | Luồng bước 5; V01 |
| BR-10 | Bấm "Xác nhận" → chuyển SBOND.REG.APP.02 kèm caseCode, danh sách biểu mẫu + version đã hiển thị. Bước này không tạo yêu cầu | Luồng bước 6; Post-Condition |
| BR-11 | Bấm tên biểu mẫu → màn "Mẫu biểu liên quan" (R2): 2 biểu mẫu → header "Mẫu biểu liên quan" + tab, mở tab của link đã bấm; 1 biểu mẫu → header = tên biểu mẫu. PDF điền sẵn thông tin KH, cuộn dọc, zoom. Back → về pop-up, giữ trạng thái tick | Luồng bước 4; mục 2.4 |
| BR-12 | TH3 – pop-up C02 (icon ví + chấm than, tiêu đề, nội dung, "Đăng ký", "Đóng"). "Đăng ký" → SBOND.REG.APP.02 luồng mở sub88, không OTP | Mục 2.3; bước 7; mục 6 #2 |
| BR-13 | "Đóng" / "Quay lại" / X → đóng pop-up, không gọi API, KH ở lại màn hiện tại, không tạo yêu cầu | Luồng bước 8; Post-Condition |
| BR-14 | Lỗi R1 / R2 / hết phiên → popup lỗi chuẩn SHSmart (AUTH_001 / BND-901 / BND-999), mở khóa button | Luồng bước 9; V04; mục 6 #4 |
| BR-15 | Điểm vào (3)(4): button "Đặt mua" ở Danh sách chào bán và Chi tiết TP cũng kích hoạt kiểm tra đăng ký (sự kiện SBOND.REG.OPEN.ORDER – R1) | Entry (3)(4); mục 7 #3; API P5 |
| BR-16 | Ghi 5 sự kiện tracking: REG.OPEN.SERVICE, REG.OPEN.BOND, REG.OPEN.ORDER, REG.FORM.VIEW, REG.CONFIRM | Mục 7 |

## 3. Dữ liệu cần chuẩn bị
| Mã | Điều kiện |
|---|---|
| TK-TH0 | Có yêu cầu Mở TK hoặc NĐTCN trạng thái "Đang xử lý" (tạo bằng cách đăng ký qua REG.APP.02, BO chưa duyệt) |
| TK-TH1 | Đủ sub86, sub88, NĐTCN = Có |
| TK-TH2 | Có sub thường; chưa sub86, chưa sub88, NĐTCN = Chưa; không có yêu cầu chờ xử lý |
| TK-TH3 | Có sub86, NĐTCN = Có; chưa sub88 |
| TK-TH4 | Có sub86, sub88; NĐTCN = Chưa |
| TK-TH5 | Có sub86; chưa sub88; NĐTCN = Chưa |
| Công cụ | Proxyman/Charles (giả lập lỗi, mạng chậm); tài khoản BO/Flex UAT để đổi trạng thái sub86/sub88/NĐTCN; Portal xem yêu cầu; tool xem tracking; 2 máy (iOS + Android) |

## 4. Checklist
| STT | Nhóm | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | BR | Q&A |
|---|---|---|---|---|---|---|---|
| 1 | Giao diện | Kiểm tra hiển thị thẻ "Giao dịch Trái phiếu" ở màn Dịch vụ | 1. Đăng nhập TK-TH2<br>2. Vào Home › tab "Dịch vụ" | Có nhãn "Mới ra mắt" và button "Đăng ký giao dịch Trái phiếu" | Low | BR-01 |  |
| 2 | Giao diện | Kiểm tra giao diện pop-up consent C01 khi có 2 biểu mẫu | 1. Đăng nhập TK-TH2, vào tab "Dịch vụ"<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | - Icon tài liệu, tiêu đề "Đăng ký giao dịch trái phiếu", nội dung "Để thực hiện giao dịch trái phiếu, Quý khách vui lòng đọc kỹ và xác nhận các văn bản đính kèm trước khi đăng ký"<br>- Tickbox chưa tick, nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ và Biểu mẫu Đăng ký dịch vụ GDTPRL" (2 tên BM là link)<br>- "Xác nhận" disable; có "Đóng" và X | Low | BR-07, BR-08 | Q-02, Q-07 |
| 3 | Giao diện | Kiểm tra nhãn tickbox C01 khi chỉ có 1 biểu mẫu | 1. Đăng nhập TK-TH4, vào tab "Dịch vụ"<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | Nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", chỉ 1 link, không có chữ "và" | Medium | BR-07, BR-08 | Q-02 |
| 4 | Giao diện | Kiểm tra giao diện pop-up C02 khi KH thiếu sub88 | 1. Đăng nhập TK-TH3, vào tab "Dịch vụ"<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | Icon ví + chấm than, tiêu đề "Đăng ký tiểu khoản để tiếp tục", nội dung "Để giao dịch trái phiếu, Quý khách cần đăng ký Tiểu khoản 88.", nút "Đăng ký" / "Đóng"; không có tickbox | Low | BR-12 |  |
| 5 | Giao diện | Kiểm tra giao diện popup I01 khi KH có yêu cầu chờ xử lý | 1. Đăng nhập TK-TH0, vào tab "Dịch vụ"<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | Tiêu đề "Yêu cầu đang được xử lý", nội dung "Yêu cầu đăng ký giao dịch trái phiếu của Quý khách đã được ghi nhận và đang chờ xử lý. Liên hệ CSKH để được hỗ trợ về giao dịch Trái phiếu SH Bond.", nút "Liên hệ CSKH" / "Đóng" | Low | BR-05 | Q-08 |
| 6 | Giao diện | Kiểm tra giao diện màn xem biểu mẫu khi có 1 và 2 biểu mẫu | 1. TK-TH2 mở pop-up đăng ký, bấm tên 1 biểu mẫu<br>2. Back, đăng nhập TK-TH4, mở pop-up, bấm tên biểu mẫu | - 2 BM: header "Mẫu biểu liên quan" + Back, 2 tab tên BM<br>- 1 BM: header là tên BM + Back, không có tab | Low | BR-11 |  |
| 7 | Hiển thị button | Kiểm tra ẩn/hiện button đăng ký ở màn Dịch vụ theo trạng thái KH | 1. Đăng nhập TK-TH1, vào tab "Dịch vụ"<br>2. Đăng nhập TK-TH5, vào tab "Dịch vụ" | - TK-TH1 (đủ sub86, sub88, NĐTCN): không có button, thẻ bị ẩn<br>- TK-TH5: hiện button "Đăng ký giao dịch Trái phiếu" | High | BR-01 | Q-01 |
| 8 | Hiển thị button | Kiểm tra ẩn/hiện button đăng ký ở Danh sách chào bán theo trạng thái KH | 1. Đăng nhập TK-TH1, vào SH Bond › Danh sách chào bán<br>2. Đăng nhập TK-TH4, vào SH Bond › Danh sách chào bán | - TK-TH1: không có button, hiện cụm Tổng quan (Số dư khả dụng, Tổng mệnh giá TP)<br>- TK-TH4: hiện button "Đăng ký giao dịch" | High | BR-02 | Q-06 |
| 9 | Hiển thị button | Kiểm tra button đăng ký vẫn hiện khi KH có yêu cầu chờ xử lý | 1. Đăng nhập TK-TH0<br>2. Vào tab "Dịch vụ" | Vẫn hiện button đăng ký (để bấm thấy I01) | Medium | BR-01, BR-05 | Q-05 |
| 10 | Ma trận trường hợp | Kiểm tra pop-up hiển thị khi KH chưa có sub86, sub88, NĐTCN (TH2) | 1. Đăng nhập TK-TH2<br>2. Bấm "Đăng ký giao dịch Trái phiếu" ở tab Dịch vụ, đóng pop-up<br>3. Bấm "Đăng ký giao dịch" ở Danh sách chào bán | Cả 2 nơi hiện C01 với 2 biểu mẫu: "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", "Biểu mẫu Đăng ký dịch vụ GDTPRL" | High | BR-03, BR-04, BR-08 | Q-02 |
| 11 | Ma trận trường hợp | Kiểm tra pop-up hiển thị khi KH chỉ thiếu NĐTCN (TH4) hoặc thiếu NĐTCN + sub88 (TH5) | 1. Đăng nhập TK-TH4, bấm "Đăng ký giao dịch Trái phiếu"<br>2. Làm lại với TK-TH5 | Hiện C01 chỉ có "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", không có "Biểu mẫu Đăng ký dịch vụ GDTPRL" | High | BR-04, BR-08 |  |
| 12 | Ma trận trường hợp | Kiểm tra pop-up hiển thị khi KH chỉ thiếu sub88 (TH3) | 1. Đăng nhập TK-TH3<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | Hiện C02, không hiện pop-up consent | High | BR-04, BR-12 |  |
| 13 | Ma trận trường hợp | Kiểm tra pop-up hiển thị khi KH có yêu cầu chờ xử lý (TH0) | 1. Đăng nhập TK-TH0<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Kiểm tra trên Portal | - Hiện I01, không hiện C01/C02<br>- Portal: không có yêu cầu mới | High | BR-04, BR-05 |  |
| 14 | Ma trận trường hợp | Kiểm tra chặn bấm nhiều lần khi button đang loading | 1. Bật Proxyman, làm chậm phản hồi 5 giây<br>2. TK-TH2 bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bấm tiếp 3 lần khi đang loading | Button khóa + loading; chỉ mở 1 pop-up | Medium | BR-03 |  |
| 15 | Pop-up consent | Kiểm tra trạng thái nút "Xác nhận" theo tickbox | 1. TK-TH2 mở pop-up đăng ký<br>2. Bấm "Xác nhận" khi chưa tick<br>3. Tick, rồi bỏ tick | - Tick → "Xác nhận" enable; bỏ tick → disable<br>- Chưa tick bấm "Xác nhận": không phản hồi, vẫn ở C01 | High | BR-09 |  |
| 16 | Pop-up consent | Kiểm tra chuyển sang bước OTP khi tick và bấm "Xác nhận" | 1. TK-TH2 mở pop-up, tick, bấm "Xác nhận"<br>2. Kiểm tra Portal<br>3. Làm lại với TK-TH5 | - Chuyển sang màn "Mã xác thực OTP" (REG.APP.02)<br>- Portal: chưa có yêu cầu mới (chưa qua OTP) | High | BR-10 |  |
| 17 | Pop-up consent | Kiểm tra bấm nhanh 2 lần nút "Xác nhận" | 1. TK-TH2 mở pop-up, tick<br>2. Bấm "Xác nhận" 2 lần thật nhanh<br>3. Bấm Back | Chỉ mở 1 màn OTP; Back 1 lần là về lại | Medium | BR-10 |  |
| 18 | Biểu mẫu | Kiểm tra mở biểu mẫu từ link trên pop-up C01 | 1. TK-TH2 mở pop-up đăng ký<br>2. Bấm tên biểu mẫu 1, cuộn đến cuối, zoom<br>3. Back, bấm tên biểu mẫu 2 | - Mở đúng tab của link đã bấm<br>- PDF điền sẵn họ tên, số TKCK của KH; cuộn đến cuối, zoom được | High | BR-11 |  |
| 19 | Biểu mẫu | Kiểm tra giữ trạng thái tick khi xem biểu mẫu rồi quay lại | 1. TK-TH2 mở pop-up, tick, bấm tên biểu mẫu<br>2. Bấm Back (thử icon Back, Back cứng Android, vuốt iOS)<br>3. Bỏ tick, xem biểu mẫu, Back | - Về C01, giữ nguyên trạng thái tick (đã tick vẫn tick, chưa tick vẫn chưa tick)<br>- Không thoát khỏi màn đang đứng | High | BR-11, BR-09 | Q-12 |
| 20 | Pop-up C02 | Kiểm tra chuyển sang luồng mở sub88 khi bấm "Đăng ký" ở C02 | 1. Đăng nhập TK-TH3, mở pop-up đăng ký tiểu khoản<br>2. Bấm "Đăng ký" | Sang REG.APP.02 luồng mở sub88, không có màn OTP | High | BR-12 |  |
| 21 | Đặt mua | Kiểm tra bấm "Đặt mua" khi KH chưa đăng ký đủ | 1. TK-TH2 bấm "Đặt mua" ở Danh sách chào bán<br>2. TK-TH2 bấm "Đặt mua" ở Chi tiết TP<br>3. Làm lại với TK-TH3 | - TK-TH2 → C01 2 BM; TK-TH3 → C02<br>- Không vào màn đặt mua | High | BR-15, BR-04 | Q-04 |
| 22 | Đặt mua | Kiểm tra bấm "Đặt mua" khi KH đã đủ điều kiện | 1. Đăng nhập TK-TH1<br>2. Bấm "Đặt mua" ở Danh sách chào bán | Không hiện pop-up đăng ký, đi tiếp luồng đặt mua (ORDER.APP.01) | Medium | BR-15 | Q-04 |
| 23 | Đóng pop-up | Kiểm tra đóng pop-up C01 bằng "Đóng" hoặc X | 1. TK-TH2 mở pop-up, tick, bấm "Đóng"<br>2. Mở lại pop-up, bấm X<br>3. Kiểm tra Portal | - Pop-up đóng, ở lại màn hiện tại; Portal không có yêu cầu mới<br>- Mở lại: tickbox về chưa tick | Medium | BR-13 | Q-07, Q-13 |
| 24 | Đóng pop-up | Kiểm tra đóng pop-up C02 và I01 | 1. TK-TH3 mở pop-up tiểu khoản, bấm "Đóng"<br>2. TK-TH0 mở popup I01, bấm "Đóng" | Pop-up đóng, ở lại màn hiện tại, không tạo yêu cầu | Low | BR-13, BR-05 |  |
| 25 | Đóng pop-up | Kiểm tra nút "Liên hệ CSKH" ở popup I01 | 1. TK-TH0 bấm "Đăng ký giao dịch Trái phiếu"<br>2. Bấm "Liên hệ CSKH" | Mở chức năng liên hệ CSKH của SHSmart, I01 đóng | Low | BR-05 | Q-09 |
| 26 | Trạng thái đổi giữa chừng | Kiểm tra bấm đăng ký khi KH vừa đủ điều kiện sau lúc mở màn | 1. TK-TH4 mở tab "Dịch vụ"<br>2. BO cập nhật NĐTCN = Có<br>3. Không tải lại màn, bấm "Đăng ký giao dịch Trái phiếu"<br>4. Làm lại ở Danh sách chào bán | - Không hiện pop-up; button ẩn, màn tải lại<br>- Danh sách chào bán hiện cụm Tổng quan | High | BR-03, BR-06 |  |
| 27 | Trạng thái đổi giữa chừng | Kiểm tra bấm đăng ký khi KH vừa gửi yêu cầu ở máy khác | 1. Máy A: TK-TH2 mở tab "Dịch vụ"<br>2. Máy B: cùng TK đăng ký đến hết bước OTP<br>3. Máy A bấm "Đăng ký giao dịch Trái phiếu"<br>4. Kiểm tra Portal | - Máy A hiện I01, không hiện C01<br>- Portal chỉ có 1 yêu cầu | High | BR-03, BR-05 |  |
| 28 | Trạng thái đổi giữa chừng | Kiểm tra biểu mẫu khi KH vừa được mở sub86, sub88 sau lúc mở màn | 1. TK-TH2 mở tab "Dịch vụ"<br>2. BO/Flex mở sub86, sub88 cho TK<br>3. Bấm "Đăng ký giao dịch Trái phiếu" | C01 chỉ còn "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" | Medium | BR-03, BR-08 |  |
| 29 | Lỗi | Kiểm tra bấm đăng ký khi hệ thống lỗi | 1. Proxyman giả lập lỗi BND-901 (rồi BND-999)<br>2. TK-TH2 bấm "Đăng ký giao dịch Trái phiếu"<br>3. Đóng popup lỗi, tắt giả lập, bấm lại | - Popup lỗi "Hệ thống đang bận" / "Có lỗi xảy ra. Vui lòng thử lại sau"; không hiện pop-up đăng ký<br>- Đóng lỗi bấm lại được (button đã mở khóa) | Medium | BR-14 | Q-11 |
| 30 | Lỗi | Kiểm tra bấm đăng ký khi hết phiên đăng nhập | 1. TK-TH2 đăng nhập trên máy khác để hết phiên máy test<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bấm "Đăng nhập" | Popup "Phiên đăng nhập không hợp lệ hoặc đã hết hạn", bấm "Đăng nhập" → về màn đăng nhập | High | BR-14 |  |
| 31 | Lỗi | Kiểm tra bấm đăng ký khi mất mạng | 1. Tắt Wifi và 4G<br>2. TK-TH2 bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bật mạng, bấm lại | Popup lỗi chuẩn, không treo loading; bật mạng bấm lại được | Medium | BR-14 |  |
| 32 | Lỗi | Kiểm tra mở biểu mẫu khi hệ thống lỗi | 1. TK-TH2 mở pop-up, tick<br>2. Proxyman giả lập lỗi khi mở biểu mẫu<br>3. Bấm tên biểu mẫu, đóng popup lỗi | Popup lỗi; không mở màn biểu mẫu; đóng lỗi vẫn ở C01, giữ tick | Medium | BR-14, BR-11 | Q-10 |
| 33 | Lỗi | Kiểm tra mở màn Dịch vụ khi hệ thống lỗi lúc tải màn | 1. Proxyman giả lập lỗi lúc tải màn<br>2. TK-TH2 vào tab "Dịch vụ" | Popup lỗi chuẩn; không hiện button đăng ký; các thẻ khác vẫn dùng được | Low | BR-14, BR-01 | Q-14 |
| 34 | Tracking | Kiểm tra ghi sự kiện tracking | 1. Mở tool xem tracking<br>2. TK-TH2 bấm đăng ký ở Dịch vụ, SH Bond, "Đặt mua"<br>3. Xem biểu mẫu, tick, bấm "Xác nhận" | Bấm đăng ký ở Dịch vụ / SH Bond / Đặt mua → REG.OPEN.SERVICE / .BOND / .ORDER; xem BM → REG.FORM.VIEW; Xác nhận hoặc Đăng ký → REG.CONFIRM; mỗi thao tác 1 sự kiện | Low | BR-16 |  |

## 5. Q&A (chưa có Blocker)
| Q ID | Câu hỏi | Mức | Giả định đang dùng | Mục checklist |
|---|---|---|---|---|
| Q-01 | Mục 2.1 ghi thẻ "Giao dịch Trái phiếu" "hiển thị cho mọi KH đã đăng nhập", nhưng dòng button lại ghi "false → ẩn button & thẻ". KH đủ điều kiện (TH1) có còn thấy thẻ không? | Major | TH1 ẩn cả button và thẻ | 7 |
| Q-02 | Tên biểu mẫu: BIZ-REG-04 ghi "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" / "Biểu mẫu Đăng ký dịch vụ GDTPRL"; Figma ghi "Biểu mẫu đăng ký NĐT CN" / "Biểu mẫu thay đổi thông tin". Lấy theo bên nào? | Major | Theo BIZ-REG-04 (formName R1 trả về) | 2, 3, 10 |
| Q-03 | Ma trận 1.1 thiếu tổ hợp: Sub86 Chưa + Sub88 Có; Sub86 Chưa + Sub88 Chưa + NĐTCN Có. BE trả caseCode nào, App hiện gì? | Major | Không thể xảy ra trên dữ liệu thật; chỉ ghi nhận qua API | — |
| Q-04 | Điểm vào (3)(4) "Đặt mua": dùng R1 + pop-up của REG.APP.01 hay đi qua P5 (ORDER.APP.01)? KH chưa đăng ký bấm "Đặt mua" thấy gì? | Major | KH chưa đủ điều kiện → hiện đúng pop-up theo ma trận như bấm button đăng ký | 21, 22 |
| Q-05 | TH0 lúc tải màn: showRegisterButton = true hay false (button có hiện để KH bấm thấy I01 không)? | Major | true – hiện button | 9 |
| Q-06 | Danh sách chào bán khi showRegisterButton = true: cụm Tổng quan còn hiện không hay thay bằng button? | Minor | Button thay chỗ cụm Tổng quan | 8 |
| Q-07 | Nút phụ pop-up C01: mục 2.2 ghi "Đóng", mục 6 ghi "Quay lại". Text đúng là gì? | Minor | "Đóng" | 2, 23 |
| Q-08 | Tiêu đề I01: mục 6 "Yêu cầu đang được xử lý"; ma trận 1.1 "Yêu cầu đang chờ xử lý" (flowchart ghi Dự thảo BA). Chốt text nào? | Minor | Theo mục 6 | 5 |
| Q-09 | CTA "Liên hệ CSKH" ở I01 làm gì: gọi hotline, mở màn hỗ trợ hay chat? | Minor | Mở chức năng liên hệ CSKH chuẩn của SHSmart, đóng I01 | 25 |
| Q-10 | Lỗi R2 khi bấm link biểu mẫu: sau popup lỗi KH ở pop-up consent hay màn Mẫu biểu? Tick có giữ không? | Major | Ở lại pop-up consent, giữ tick | 32 |
| Q-11 | Mapping error code → nội dung và HTTP status: AUTH_001 → "Phiên đăng nhập không hợp lệ hoặc đã hết hạn"; BND-901 → "Hệ thống đang bận"; BND-999 → "Có lỗi xảy ra. Vui lòng thử lại sau"? | Minor | Theo thứ tự liệt kê; AUTH_001 = HTTP 401 | 29 |
| Q-12 | Màn Mẫu biểu: Back cứng Android / vuốt back iOS có xử lý giống icon Back (giữ tick) không? | Minor | Giống icon Back | 19 |
| Q-13 | Đóng pop-up C01 rồi bấm đăng ký lại: tickbox có reset về chưa tick không? | Minor | Reset về chưa tick (mặc định) | 23 |
| Q-14 | R1 lỗi ngay lúc tải màn (bước 0): ẩn button hay hiện popup lỗi? Danh sách chào bán hiện gì? | Major | Hiện popup lỗi chuẩn; không hiện button; DS chào bán hiện Tổng quan | 33 |

## 6. RTM + thống kê
| BR ID | Mục checklist |
|---|---|
| BR-01 | 1, 7, 9, 33 |
| BR-02 | 8 |
| BR-03 | 10, 14, 26, 27, 28 |
| BR-04 | 10, 11, 12, 13, 21 |
| BR-05 | 5, 9, 13, 24, 25, 27 |
| BR-06 | 26 |
| BR-07 | 2, 3 |
| BR-08 | 2, 3, 10, 11, 28 |
| BR-09 | 15, 19 |
| BR-10 | 16, 17 |
| BR-11 | 6, 18, 19, 32 |
| BR-12 | 4, 12, 20 |
| BR-13 | 23, 24 |
| BR-14 | 29, 30, 31, 32, 33 |
| BR-15 | 21, 22 |
| BR-16 | 34 |

- Tổng: **34 mục** (v1: 65 TC). High 15 · Medium 10 · Low 9. Phủ 16/16 BR.
- Đã bỏ so với v1: 8 case API (R1, R2) và 2 case bảo mật làm qua sửa request; BR-17, BR-18 và 3 câu hỏi chỉ về API (bản v1 vẫn giữ nếu cần).
- Gộp: các trạng thái của cùng 1 đối tượng vào 1 mục (VD tick / bỏ tick / bấm khi chưa tick; Đóng / X; TH4 + TH5 cùng kết quả).

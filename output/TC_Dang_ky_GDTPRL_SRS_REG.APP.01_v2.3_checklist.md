# SBOND.REG.APP.01 – Đăng ký giao dịch TPRL (App) – Test checklist v2.3

Nguồn: SRS SBOND.REG.APP.01 (export Confluence 05/12/2026) + Figma trong SRS  
Người viết: Nguyễn Sỹ Hà · Ngày: 06/12/2026 · Phiên bản: v2.3 – dạng checklist, bỏ case API; hạng mục ghi rõ, không dùng ký hiệu; các bước ghi rõ tài khoản đăng nhập  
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
| 1 | Giao diện | Kiểm tra thẻ "Giao dịch Trái phiếu" ở tab Dịch vụ hiển thị nhãn "Mới ra mắt" và nút "Đăng ký giao dịch Trái phiếu" | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp<br>2. Vào Home › "Dành cho quý Khách hàng" › tab "Dịch vụ" | Thẻ có nhãn "Mới ra mắt" và nút "Đăng ký giao dịch Trái phiếu" bấm được | Low | BR-01 |  |
| 2 | Giao diện | Kiểm tra giao diện pop-up "Đăng ký giao dịch trái phiếu" khi phải ký 2 biểu mẫu: icon, tiêu đề, nội dung, ô tick, 2 link biểu mẫu, nút "Xác nhận", "Đóng", X | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp<br>2. Vào Home › "Dành cho quý Khách hàng" › tab "Dịch vụ"<br>3. Bấm "Đăng ký giao dịch Trái phiếu" | - Icon tài liệu, tiêu đề "Đăng ký giao dịch trái phiếu", nội dung "Để thực hiện giao dịch trái phiếu, Quý khách vui lòng đọc kỹ và xác nhận các văn bản đính kèm trước khi đăng ký"<br>- Ô tick chưa tick, nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ và Biểu mẫu Đăng ký dịch vụ GDTPRL", 2 tên biểu mẫu là link<br>- Nút "Xác nhận" bị mờ (không bấm được); có nút "Đóng" và X | Low | BR-07, BR-08 | Q-02, Q-07 |
| 3 | Giao diện | Kiểm tra nhãn ô tick trên pop-up "Đăng ký giao dịch trái phiếu" khi chỉ phải ký 1 biểu mẫu | 1. Đăng nhập tài khoản đã có tiểu khoản 86 và 88, chưa là NĐT chuyên nghiệp<br>2. Vào Home › "Dành cho quý Khách hàng" › tab "Dịch vụ"<br>3. Bấm "Đăng ký giao dịch Trái phiếu" | Nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", chỉ có 1 link, không có chữ "và" phía sau | Medium | BR-07, BR-08 | Q-02 |
| 4 | Giao diện | Kiểm tra giao diện pop-up "Đăng ký tiểu khoản để tiếp tục": icon, tiêu đề, nội dung, nút "Đăng ký", "Đóng" | 1. Đăng nhập tài khoản đã có tiểu khoản 86, đã là NĐT chuyên nghiệp, chưa có tiểu khoản 88<br>2. Vào Home › "Dành cho quý Khách hàng" › tab "Dịch vụ"<br>3. Bấm "Đăng ký giao dịch Trái phiếu" | Icon ví + dấu chấm than, tiêu đề "Đăng ký tiểu khoản để tiếp tục", nội dung "Để giao dịch trái phiếu, Quý khách cần đăng ký Tiểu khoản 88.", nút "Đăng ký" / "Đóng"; không có ô tick | Low | BR-12 |  |
| 5 | Giao diện | Kiểm tra giao diện popup "Yêu cầu đang được xử lý": tiêu đề, nội dung, nút "Liên hệ CSKH", "Đóng" | 1. Đăng nhập tài khoản đang có yêu cầu đăng ký giao dịch trái phiếu chờ xử lý<br>2. Vào Home › "Dành cho quý Khách hàng" › tab "Dịch vụ"<br>3. Bấm "Đăng ký giao dịch Trái phiếu" | Tiêu đề "Yêu cầu đang được xử lý", nội dung "Yêu cầu đăng ký giao dịch trái phiếu của Quý khách đã được ghi nhận và đang chờ xử lý. Liên hệ CSKH để được hỗ trợ về giao dịch Trái phiếu SH Bond.", nút "Liên hệ CSKH" / "Đóng" | Low | BR-05 | Q-08 |
| 6 | Giao diện | Kiểm tra giao diện màn xem biểu mẫu khi có 2 biểu mẫu (có tab) và khi có 1 biểu mẫu (không có tab) | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, Bấm "Đăng ký giao dịch Trái phiếu", bấm tên 1 biểu mẫu<br>2. Đăng nhập tài khoản đã có tiểu khoản 86 và 88, chưa là NĐT chuyên nghiệp, Bấm "Đăng ký giao dịch Trái phiếu", bấm tên biểu mẫu | - 2 biểu mẫu: tiêu đề "Mẫu biểu liên quan", nút Back, 2 tab mang tên 2 biểu mẫu<br>- 1 biểu mẫu: tiêu đề là tên biểu mẫu, nút Back, không có tab | Low | BR-11 |  |
| 7 | Hiển thị nút đăng ký | Kiểm tra nút "Đăng ký giao dịch Trái phiếu" ở tab Dịch vụ bị ẩn khi KH đã đăng ký đủ và hiện khi KH chưa đăng ký đủ | 1. Đăng nhập tài khoản đã có tiểu khoản 86, tiểu khoản 88 và đã là NĐT chuyên nghiệp, vào home › "dành cho quý khách hàng" › tab "dịch vụ"<br>2. Đăng xuất, đăng nhập tài khoản đã có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, vào home › "dành cho quý khách hàng" › tab "dịch vụ" | - Bước 1: không có nút đăng ký, thẻ "Giao dịch Trái phiếu" bị ẩn<br>- Bước 2: hiện nút "Đăng ký giao dịch Trái phiếu" | High | BR-01 | Q-01 |
| 8 | Hiển thị nút đăng ký | Kiểm tra nút "Đăng ký giao dịch" ở Danh sách chào bán bị ẩn khi KH đã đăng ký đủ và hiện khi KH chưa đăng ký đủ | 1. Đăng nhập tài khoản đã có tiểu khoản 86, tiểu khoản 88 và đã là NĐT chuyên nghiệp, vào sản phẩm đầu tư › sh bond › danh sách chào bán<br>2. Đăng xuất, đăng nhập tài khoản đã có tiểu khoản 86 và 88, chưa là NĐT chuyên nghiệp, vào sản phẩm đầu tư › sh bond › danh sách chào bán | - Bước 1: không có nút, hiện cụm Tổng quan (Số dư khả dụng, Tổng mệnh giá trái phiếu)<br>- Bước 2: hiện nút "Đăng ký giao dịch" | High | BR-02 | Q-06 |
| 9 | Hiển thị nút đăng ký | Kiểm tra nút đăng ký vẫn hiện khi KH đang có yêu cầu chờ xử lý | 1. Đăng nhập tài khoản đang có yêu cầu đăng ký giao dịch trái phiếu chờ xử lý<br>2. Vào Home › "Dành cho quý Khách hàng" › tab "Dịch vụ" | Vẫn hiện nút "Đăng ký giao dịch Trái phiếu" | Medium | BR-01, BR-05 | Q-05 |
| 10 | Pop-up theo trạng thái KH | Kiểm tra hiện pop-up "Đăng ký giao dịch trái phiếu" với 2 biểu mẫu khi KH chưa có tiểu khoản 86, 88 và chưa là NĐT chuyên nghiệp | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp<br>2. Vào Home › "Dành cho quý Khách hàng" › tab "Dịch vụ", bấm "đăng ký giao dịch trái phiếu", bấm "Đóng"<br>3. Vào Sản phẩm đầu tư › SH Bond › Danh sách chào bán, bấm "Đăng ký giao dịch" | Cả 2 nơi đều hiện pop-up "Đăng ký giao dịch trái phiếu" với 2 biểu mẫu: "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" và "Biểu mẫu Đăng ký dịch vụ GDTPRL" | High | BR-03, BR-04, BR-08 | Q-02 |
| 11 | Pop-up theo trạng thái KH | Kiểm tra hiện pop-up "Đăng ký giao dịch trái phiếu" chỉ với biểu mẫu NĐT chuyên nghiệp khi KH chưa là NĐT chuyên nghiệp nhưng đã có tiểu khoản 86 | 1. Đăng nhập tài khoản đã có tiểu khoản 86 và 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>2. Đăng xuất, đăng nhập tài khoản đã có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu" | Cả 2 tài khoản đều hiện pop-up "Đăng ký giao dịch trái phiếu" chỉ có "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", không có "Biểu mẫu Đăng ký dịch vụ GDTPRL" | High | BR-04, BR-08 |  |
| 12 | Pop-up theo trạng thái KH | Kiểm tra hiện pop-up "Đăng ký tiểu khoản để tiếp tục" khi KH chỉ thiếu tiểu khoản 88 | 1. Đăng nhập tài khoản đã có tiểu khoản 86, đã là NĐT chuyên nghiệp, chưa có tiểu khoản 88<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | Hiện pop-up "Đăng ký tiểu khoản để tiếp tục", không hiện pop-up "Đăng ký giao dịch trái phiếu" | High | BR-04, BR-12 |  |
| 13 | Pop-up theo trạng thái KH | Kiểm tra hiện popup "Yêu cầu đang được xử lý" và không tạo yêu cầu mới khi KH đang có yêu cầu chờ xử lý | 1. Đăng nhập tài khoản đang có yêu cầu đăng ký giao dịch trái phiếu chờ xử lý<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Mở Portal, tra yêu cầu của tài khoản | - Hiện popup "Yêu cầu đang được xử lý", không hiện pop-up đăng ký<br>- Portal: không có yêu cầu mới | High | BR-04, BR-05 |  |
| 14 | Pop-up theo trạng thái KH | Kiểm tra nút đăng ký bị khóa khi đang tải, bấm nhiều lần chỉ mở 1 pop-up | 1. Dùng Proxyman làm chậm phản hồi 5 giây<br>2. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>3. Bấm tiếp 3 lần khi nút đang quay loading | Nút khóa và hiện loading; chỉ mở 1 pop-up | Medium | BR-03 |  |
| 15 | Pop-up đăng ký | Kiểm tra nút "Xác nhận" chỉ bấm được khi đã tick ô đồng ý | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>2. Bấm "Xác nhận" khi chưa tick<br>3. Tick ô đồng ý<br>4. Bỏ tick | - Bước 2: không có phản hồi, vẫn ở pop-up<br>- Bước 3: "Xác nhận" sáng lên, bấm được<br>- Bước 4: "Xác nhận" mờ lại | High | BR-09 |  |
| 16 | Pop-up đăng ký | Kiểm tra tick đồng ý và bấm "Xác nhận" thì chuyển sang màn nhập OTP, chưa tạo yêu cầu | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>2. Tick ô đồng ý, bấm "Xác nhận"<br>3. Mở Portal, tra yêu cầu<br>4. Làm lại bước 1–2 với tài khoản đã có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp | - Chuyển sang màn "Mã xác thực OTP"<br>- Portal: chưa có yêu cầu mới (chưa nhập OTP) | High | BR-10 |  |
| 17 | Pop-up đăng ký | Kiểm tra bấm nhanh 2 lần nút "Xác nhận" chỉ mở 1 màn OTP | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>2. Tick ô đồng ý<br>3. Bấm "Xác nhận" 2 lần thật nhanh<br>4. Bấm Back | Chỉ mở 1 màn OTP; bấm Back 1 lần là về lại | Medium | BR-10 |  |
| 18 | Xem biểu mẫu | Kiểm tra mở biểu mẫu từ link: đúng biểu mẫu, đã điền sẵn thông tin KH, cuộn và phóng to được | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>2. Bấm tên biểu mẫu thứ 1, cuộn đến cuối, phóng to bằng 2 ngón tay<br>3. Bấm Back, bấm tên biểu mẫu thứ 2 | - Mở đúng tab của biểu mẫu vừa bấm<br>- Biểu mẫu đã điền sẵn họ tên, số tài khoản của KH<br>- Cuộn đến cuối, phóng to được, chữ không vỡ | High | BR-11 |  |
| 19 | Xem biểu mẫu | Kiểm tra quay lại từ màn biểu mẫu vẫn giữ nguyên trạng thái ô tick | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>2. Tick ô đồng ý, bấm tên 1 biểu mẫu, bấm Back<br>3. Bỏ tick, bấm tên biểu mẫu, quay lại bằng nút Back của máy (Android) / vuốt cạnh trái (iOS) | - Bước 2: về pop-up, ô vẫn tick, "Xác nhận" bấm được<br>- Bước 3: về pop-up, ô vẫn chưa tick; không thoát khỏi tab Dịch vụ | High | BR-11, BR-09 | Q-12 |
| 20 | Đăng ký tiểu khoản 88 | Kiểm tra bấm "Đăng ký" trên pop-up "Đăng ký tiểu khoản để tiếp tục" thì chuyển sang luồng mở tiểu khoản 88, không hỏi OTP | 1. Đăng nhập tài khoản đã có tiểu khoản 86, đã là NĐT chuyên nghiệp, chưa có tiểu khoản 88<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bấm "Đăng ký" | Chuyển sang luồng mở tiểu khoản 88; không hiện màn nhập OTP | High | BR-12 |  |
| 21 | Đặt mua | Kiểm tra bấm "Đặt mua" khi KH chưa đăng ký đủ thì hiện pop-up đăng ký, không vào màn đặt mua | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, vào sản phẩm đầu tư › sh bond › danh sách chào bán, bấm "Đặt mua" ở 1 trái phiếu<br>2. Mở chi tiết 1 trái phiếu, bấm "Đặt mua"<br>3. Đăng xuất, đăng nhập tài khoản đã có tiểu khoản 86, đã là NĐT chuyên nghiệp, chưa có tiểu khoản 88, bấm "Đặt mua" | - Bước 1, 2: hiện pop-up "Đăng ký giao dịch trái phiếu" với 2 biểu mẫu<br>- Bước 3: hiện pop-up "Đăng ký tiểu khoản để tiếp tục"<br>- Không vào màn đặt mua | High | BR-15, BR-04 | Q-04 |
| 22 | Đặt mua | Kiểm tra bấm "Đặt mua" khi KH đã đăng ký đủ thì đi tiếp luồng đặt mua | 1. Đăng nhập tài khoản đã có tiểu khoản 86, tiểu khoản 88 và đã là NĐT chuyên nghiệp<br>2. Vào Sản phẩm đầu tư › SH Bond › Danh sách chào bán<br>3. Bấm "Đặt mua" ở 1 trái phiếu | Không hiện pop-up đăng ký; đi tiếp bước kiểm tra đặt mua | Medium | BR-15 | Q-04 |
| 23 | Đóng pop-up | Kiểm tra đóng pop-up "Đăng ký giao dịch trái phiếu" bằng nút "Đóng" hoặc X: ở lại màn, không tạo yêu cầu, mở lại thì ô tick trở về chưa tick | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>2. Tick ô đồng ý, bấm "Đóng"<br>3. Bấm "Đăng ký giao dịch Trái phiếu", bấm X<br>4. Mở Portal, tra yêu cầu | - Pop-up đóng, vẫn ở tab Dịch vụ<br>- Lần mở lại: ô tick chưa được tick<br>- Portal: không có yêu cầu mới | Medium | BR-13 | Q-07, Q-13 |
| 24 | Đóng pop-up | Kiểm tra đóng pop-up "Đăng ký tiểu khoản để tiếp tục" và popup "Yêu cầu đang được xử lý" bằng nút "Đóng" | 1. Đăng nhập tài khoản đã có tiểu khoản 86, đã là NĐT chuyên nghiệp, chưa có tiểu khoản 88, bấm "đăng ký giao dịch trái phiếu", bấm "Đóng"<br>2. Đăng xuất, đăng nhập tài khoản đang có yêu cầu đăng ký giao dịch trái phiếu chờ xử lý, bấm "đăng ký giao dịch trái phiếu", bấm "Đóng" | Pop-up đóng, vẫn ở tab Dịch vụ, không tạo yêu cầu | Low | BR-13, BR-05 |  |
| 25 | Đóng pop-up | Kiểm tra nút "Liên hệ CSKH" trên popup "Yêu cầu đang được xử lý" | 1. Đăng nhập tài khoản đang có yêu cầu đăng ký giao dịch trái phiếu chờ xử lý<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bấm "Liên hệ CSKH" | Mở chức năng liên hệ CSKH của SH Smart; popup đóng | Low | BR-05 | Q-09 |
| 26 | Trạng thái đổi giữa chừng | Kiểm tra bấm đăng ký khi KH vừa được cập nhật thành NĐT chuyên nghiệp sau lúc mở màn: không hiện pop-up, ẩn nút | 1. Đăng nhập tài khoản đã có tiểu khoản 86 và 88, chưa là NĐT chuyên nghiệp, vào home › "dành cho quý khách hàng" › tab "dịch vụ"<br>2. Nhờ Back-office cập nhật tài khoản thành NĐT chuyên nghiệp<br>3. Không tải lại màn, bấm "đăng ký giao dịch trái phiếu"<br>4. Làm lại bước 1–3 ở Danh sách chào bán | - Không hiện pop-up; nút bị ẩn, màn tự tải lại<br>- Danh sách chào bán hiện cụm Tổng quan | High | BR-03, BR-06 |  |
| 27 | Trạng thái đổi giữa chừng | Kiểm tra bấm đăng ký khi KH vừa gửi yêu cầu đăng ký trên máy khác: hiện thông báo đang xử lý, không tạo trùng | 1. Máy A: đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, vào home › "dành cho quý khách hàng" › tab "dịch vụ"<br>2. Máy B: đăng nhập cùng tài khoản, đăng ký đến hết bước nhập OTP<br>3. Máy A: bấm "đăng ký giao dịch trái phiếu"<br>4. Mở Portal, tra yêu cầu | - Máy A hiện popup "Yêu cầu đang được xử lý", không hiện pop-up đăng ký<br>- Portal chỉ có 1 yêu cầu | High | BR-03, BR-05 |  |
| 28 | Trạng thái đổi giữa chừng | Kiểm tra bấm đăng ký khi KH vừa được mở tiểu khoản 86, 88 sau lúc mở màn: chỉ còn biểu mẫu NĐT chuyên nghiệp | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, vào home › "dành cho quý khách hàng" › tab "dịch vụ"<br>2. Nhờ Back-office mở tiểu khoản 86 và 88 cho tài khoản<br>3. Không tải lại màn, bấm "đăng ký giao dịch trái phiếu" | Pop-up "Đăng ký giao dịch trái phiếu" chỉ còn "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" | Medium | BR-03, BR-08 |  |
| 29 | Lỗi | Kiểm tra bấm đăng ký khi hệ thống bận hoặc lỗi: hiện popup lỗi, bấm lại được sau đó | 1. Dùng Proxyman giả lập lỗi "hệ thống bận" (BND-901)<br>2. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu"<br>3. Đóng popup lỗi, tắt giả lập, bấm lại<br>4. Làm lại với lỗi BND-999 | - Hiện popup "Hệ thống đang bận" (BND-999: "Có lỗi xảy ra. Vui lòng thử lại sau"); không hiện pop-up đăng ký<br>- Sau khi tắt giả lập, bấm lại mở được pop-up | Medium | BR-14 | Q-11 |
| 30 | Lỗi | Kiểm tra bấm đăng ký khi hết phiên đăng nhập | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp trên máy test<br>2. Đăng nhập cùng tài khoản trên máy khác để máy test hết phiên<br>3. Trên máy test, bấm "đăng ký giao dịch trái phiếu"<br>4. Bấm "Đăng nhập" | Hiện popup "Phiên đăng nhập không hợp lệ hoặc đã hết hạn"; bấm "Đăng nhập" về màn đăng nhập | High | BR-14 |  |
| 31 | Lỗi | Kiểm tra bấm đăng ký khi mất mạng | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, vào home › "dành cho quý khách hàng" › tab "dịch vụ"<br>2. Tắt Wifi và 4G, bấm "đăng ký giao dịch trái phiếu"<br>3. Bật mạng, bấm lại | - Bước 2: hiện popup lỗi, không quay loading mãi<br>- Bước 3: mở được pop-up đăng ký | Medium | BR-14 |  |
| 32 | Lỗi | Kiểm tra mở biểu mẫu khi hệ thống lỗi: hiện popup lỗi, vẫn ở pop-up và giữ ô tick | 1. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm "đăng ký giao dịch trái phiếu", tick ô đồng ý<br>2. Dùng Proxyman giả lập lỗi khi mở biểu mẫu<br>3. Bấm tên biểu mẫu, đóng popup lỗi | - Hiện popup lỗi, không mở màn biểu mẫu<br>- Đóng lỗi: vẫn ở pop-up, ô vẫn tick | Medium | BR-14, BR-11 | Q-10 |
| 33 | Lỗi | Kiểm tra mở tab Dịch vụ khi hệ thống lỗi lúc tải màn | 1. Dùng Proxyman giả lập lỗi khi tải trạng thái đăng ký<br>2. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, vào home › "dành cho quý khách hàng" › tab "dịch vụ" | Hiện popup lỗi; không hiện nút đăng ký; các thẻ khác trong tab vẫn dùng được | Low | BR-14, BR-01 | Q-14 |
| 34 | Tracking | Kiểm tra ghi nhận sự kiện tracking khi bấm đăng ký, xem biểu mẫu và xác nhận | 1. Mở công cụ xem tracking<br>2. Đăng nhập tài khoản chưa có tiểu khoản 86, chưa có tiểu khoản 88, chưa là NĐT chuyên nghiệp, bấm đăng ký ở tab Dịch vụ, ở Danh sách chào bán, bấm "Đặt mua" (đóng pop-up sau mỗi lần)<br>3. Mở lại pop-up, xem biểu mẫu, tick, bấm "Xác nhận" | Mỗi thao tác ghi đúng 1 sự kiện: REG.OPEN.SERVICE, REG.OPEN.BOND, REG.OPEN.ORDER, REG.FORM.VIEW, REG.CONFIRM | Low | BR-16 |  |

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

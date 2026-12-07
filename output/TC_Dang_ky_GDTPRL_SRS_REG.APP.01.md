# SBOND.REG.APP.01 – Đăng ký giao dịch TPRL tại màn Dịch vụ và SH Bond (App) – Test design B1→B5

Nguồn: SRS SBOND.REG.APP.01 – Đăng ký giao dịch TPRL tại màn Dịch vụ và sản phẩm SH Bond (export Confluence 05/12/2026) + 2 ảnh trong SRS (flowchart, Figma)  
Người viết: Nguyễn Sỹ Hà · Ngày: 06/12/2026 · Lệnh: /FULL  
Phiên bản: v1  
Ký hiệu: [GĐ] = tạm giả định, chờ trả lời câu hỏi Q-xx; PC-xx = điều kiện có sẵn dùng chung; SOP-xx = thao tác dùng chung; C01/C02/I01 = mã pop-up theo mục 6 SRS; BM = biểu mẫu.

## B1. Phân tích yêu cầu
### 1. Tổng quan
- Mục đích: khi KH bấm đăng ký (hoặc "Đặt mua"), App hỏi lại BE trạng thái sub86 / sub88 / NĐTCN và chỉ yêu cầu đúng dịch vụ còn thiếu: ký biểu mẫu (pop-up C01), mở tiểu khoản 88 (pop-up C02), hoặc báo đang có yêu cầu chờ xử lý (I01). Màn này **không tạo yêu cầu**; tạo yêu cầu và OTP nằm ở SBOND.REG.APP.02.
- Người dùng: KH trên SH Smart App. Hệ thống liên quan: BE SH Bond (R1, R2), Flex (nguồn trạng thái sub), Portal (xem yêu cầu), REG.APP.02, ORDER.APP.01.
- Điểm vào: (1) Home › "Dành cho quý Khách hàng" › tab "Dịch vụ" › thẻ "Giao dịch Trái phiếu" › "Đăng ký giao dịch Trái phiếu"; (2) SH Bond › Danh sách chào bán › "Đăng ký giao dịch"; (3) Danh sách chào bán › "Đặt mua"; (4) Chi tiết trái phiếu › "Đặt mua".
- Viết tắt: sub86 = tiểu khoản TPRL; sub88 = tiểu khoản 88; NĐTCN = nhà đầu tư chứng khoán chuyên nghiệp; GDTPRL = giao dịch TPRL.

### 2. Feature
- Hiển thị button theo trạng thái · Gọi lại R1 khi bấm · Ma trận TH0–TH5 · Pop-up consent C01 · Xem biểu mẫu · Pop-up C02 (sub88) · Popup I01 · Đóng pop-up · Điểm vào "Đặt mua" · Lỗi · Bảo mật · Tracking · API R1/R2

### 3. Business Rule
| BR ID | Mô tả | Nguồn | Loại |
|---|---|---|---|
| BR-01 | Màn Dịch vụ: khi tải màn, App gọi R1. showRegisterButton = true → hiện button "Đăng ký giao dịch Trái phiếu" trong thẻ "Giao dịch Trái phiếu" (nhãn "Mới ra mắt"); false (đủ sub86, sub88, NĐTCN) → ẩn | Luồng bước 0; mục 2.1; BIZ-REG-03 | UI/Logic |
| BR-02 | SH Bond – Danh sách chào bán: showRegisterButton = true → hiện button "Đăng ký giao dịch"; false → ẩn button, hiện cụm Tổng quan (Số dư khả dụng, Tổng mệnh giá TP) | Luồng bước 0; mục 2.1; BIZ-REG-03 | UI/Logic |
| BR-03 | Bấm button đăng ký: khóa button, hiện loading, gọi lại R1. Dùng trạng thái lúc bấm, không dùng dữ liệu lúc tải màn | Luồng bước 1; BIZ-REG-02 | Logic |
| BR-04 | BE trả caseCode theo ma trận 1.1; App hiện đúng pop-up: TH2/TH4/TH5 → C01; TH3 → C02; TH0 → I01. Chỉ yêu cầu dịch vụ KH còn thiếu | Mục 1.1; bước 2–3; BIZ-REG-01 | Logic |
| BR-05 | TH0 – có yêu cầu Mở TK hoặc NĐTCN đang xử lý: hiện pop-up I01, không tạo yêu cầu mới | Mục 1.1; V02; mục 6 #3 | Validation |
| BR-06 | Lúc bấm R1 trả TH1 (trạng thái đã đủ): không hiện pop-up, ẩn button và tải lại màn | V03; BIZ-REG-03 | Validation |
| BR-07 | Pop-up consent C01: icon tài liệu, tiêu đề, nội dung, tickbox mặc định chưa tick, nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với [BM1] và [BM2]" (1 biểu mẫu thì bỏ "và [..]"), tên biểu mẫu là link; nút "Xác nhận", "Đóng", X | Mục 2.2 | UI |
| BR-08 | Biểu mẫu theo trường hợp: TH2 → NĐTCKCN + GDTPRL; TH4, TH5 → NĐTCKCN. Tên: "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" / "Biểu mẫu Đăng ký dịch vụ GDTPRL" | Mục 1.1; BIZ-REG-04 | Logic |
| BR-09 | Phải tick mới bấm được "Xác nhận": tick → enable; bỏ tick → disable | Luồng bước 5; V01 | Validation |
| BR-10 | Bấm "Xác nhận" → chuyển SBOND.REG.APP.02 kèm caseCode, danh sách biểu mẫu + version đã hiển thị. Bước này không tạo yêu cầu | Luồng bước 6; Post-Condition | Logic |
| BR-11 | Bấm tên biểu mẫu → màn "Mẫu biểu liên quan" (R2): 2 biểu mẫu → header "Mẫu biểu liên quan" + tab, mở tab của link đã bấm; 1 biểu mẫu → header = tên biểu mẫu. PDF điền sẵn thông tin KH, cuộn dọc, zoom. Back → về pop-up, giữ trạng thái tick | Luồng bước 4; mục 2.4 | UI/Logic |
| BR-12 | TH3 – pop-up C02 (icon ví + chấm than, tiêu đề, nội dung, "Đăng ký", "Đóng"). "Đăng ký" → SBOND.REG.APP.02 luồng mở sub88, không OTP | Mục 2.3; bước 7; mục 6 #2 | UI/Logic |
| BR-13 | "Đóng" / "Quay lại" / X → đóng pop-up, không gọi API, KH ở lại màn hiện tại, không tạo yêu cầu | Luồng bước 8; Post-Condition | Logic |
| BR-14 | Lỗi R1 / R2 / hết phiên → popup lỗi chuẩn SHSmart (AUTH_001 / BND-901 / BND-999), mở khóa button | Luồng bước 9; V04; mục 6 #4 | Lỗi |
| BR-15 | Điểm vào (3)(4): button "Đặt mua" ở Danh sách chào bán và Chi tiết TP cũng kích hoạt kiểm tra đăng ký (sự kiện SBOND.REG.OPEN.ORDER – R1) | Entry (3)(4); mục 7 #3; API P5 | Tích hợp |
| BR-16 | Ghi 5 sự kiện tracking: REG.OPEN.SERVICE, REG.OPEN.BOND, REG.OPEN.ORDER, REG.FORM.VIEW, REG.CONFIRM | Mục 7 | Tích hợp |
| BR-17 | API R1 GET /api/v1/bond/app/registration/status: tài khoản lấy từ token; trả sub86Status, sub88Status, proInvestorStatus, pendingRequest, requestedItems[], caseCode, showRegisterButton, requiredForms[] {formCode, formName, version} | Mục 3 – R1 | Tích hợp/Bảo mật |
| BR-18 | API R2 GET /api/v1/bond/app/registration/forms?formCode=…: trả forms[] {formCode, formName, version, fileUrl}; version được gửi lại ở REG.APP.02 | Mục 3 – R2 | Tích hợp |

### 4. Field list
| Màn | Trường | Kiểu | Bắt buộc | Quy tắc | Khi lỗi |
|---|---|---|---|---|---|
| Dịch vụ | Thẻ "Giao dịch Trái phiếu" + nhãn "Mới ra mắt" | Card | C | Hiện cho KH đã đăng nhập [mâu thuẫn Q-01] | — |
| Dịch vụ | Button "Đăng ký giao dịch Trái phiếu" | Button | C | showRegisterButton (R1) | Lỗi R1 → popup lỗi chuẩn |
| DS chào bán | Button "Đăng ký giao dịch" | Button | C | showRegisterButton (R1); false → cụm Tổng quan | Lỗi R1 → popup lỗi chuẩn |
| Pop-up C01 | Icon / Tiêu đề / Nội dung | Image/Text | Y | Text cố định mục 2.2 | — |
| Pop-up C01 | Tickbox xác nhận | Checkbox | Y | Mặc định chưa tick; nhãn có 1 hoặc 2 link biểu mẫu | — |
| Pop-up C01 | Link biểu mẫu | Link | Y | requiredForms[].formName (R1) | Lỗi R2 → popup lỗi chuẩn |
| Pop-up C01 | Button "Xác nhận" | Button Primary | Y | Disable đến khi tick (V01) | Disable |
| Pop-up C01 | Button "Đóng" / X | Button / Icon | Y | Đóng pop-up, không gọi API | — |
| Pop-up C02 | Icon / Tiêu đề / Nội dung / "Đăng ký" / "Đóng" | — | Y | Text cố định mục 2.3 | — |
| Mẫu biểu liên quan | Header + Back | Text + Icon | Y | 2 BM: "Mẫu biểu liên quan"; 1 BM: tên BM; Back giữ tick | — |
| Mẫu biểu liên quan | Tab biểu mẫu | Tab | C | Chỉ khi 2 BM; mở tab của link đã bấm | — |
| Mẫu biểu liên quan | Nội dung biểu mẫu | PDF viewer | Y | forms[].fileUrl (R2); điền sẵn thông tin KH; cuộn, zoom | Lỗi R2 → popup lỗi chuẩn |

### 5. Q&A
Không có câu Blocker → /FULL chạy tiếp. Tổng 17 câu (Major 8 · Minor 9).

| Q ID | Câu hỏi | Lý do | Mức | Giả định đề xuất | TC liên quan |
|---|---|---|---|---|---|
| Q-01 | Mục 2.1 ghi thẻ "Giao dịch Trái phiếu" "hiển thị cho mọi KH đã đăng nhập", nhưng dòng button lại ghi "false → ẩn button & thẻ". KH đủ điều kiện (TH1) có còn thấy thẻ không? | 2 câu trong cùng mục mâu thuẫn | Major | TH1 ẩn cả button và thẻ | TC_REG_BTN_001 |
| Q-02 | Tên biểu mẫu: BIZ-REG-04 ghi "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" / "Biểu mẫu Đăng ký dịch vụ GDTPRL"; Figma ghi "Biểu mẫu đăng ký NĐT CN" / "Biểu mẫu thay đổi thông tin". Lấy theo bên nào? | SRS và Figma khác nhau | Major | Theo BIZ-REG-04 (formName R1 trả về) | TC_REG_TH_001–003, UI_002–003 |
| Q-03 | Ma trận 1.1 thiếu tổ hợp: Sub86 Chưa + Sub88 Có; Sub86 Chưa + Sub88 Chưa + NĐTCN Có. BE trả caseCode nào, App hiện gì? | Không có expected | Major | Không thể xảy ra trên dữ liệu thật; chỉ ghi nhận qua API | TC_REG_API_008 |
| Q-04 | Điểm vào (3)(4) "Đặt mua": dùng R1 + pop-up của REG.APP.01 hay đi qua P5 (ORDER.APP.01)? KH chưa đăng ký bấm "Đặt mua" thấy gì? | Entry và mục 7 có, luồng xử lý không mô tả | Major | KH chưa đủ điều kiện → hiện đúng pop-up theo ma trận như bấm button đăng ký | TC_REG_DM_001–003 |
| Q-05 | TH0 lúc tải màn: showRegisterButton = true hay false (button có hiện để KH bấm thấy I01 không)? | Ma trận không ghi | Major | true – hiện button | TC_REG_BTN_005 |
| Q-06 | Danh sách chào bán khi showRegisterButton = true: cụm Tổng quan còn hiện không hay thay bằng button? | Mục 2.1 chỉ mô tả nhánh false | Minor | Button thay chỗ cụm Tổng quan | TC_REG_BTN_004 |
| Q-07 | Nút phụ pop-up C01: mục 2.2 ghi "Đóng", mục 6 ghi "Quay lại". Text đúng là gì? | 2 mục khác nhau | Minor | "Đóng" | TC_REG_UI_002, DONG_001 |
| Q-08 | Tiêu đề I01: mục 6 "Yêu cầu đang được xử lý"; ma trận 1.1 "Yêu cầu đang chờ xử lý" (flowchart ghi Dự thảo BA). Chốt text nào? | 2 mục khác nhau | Minor | Theo mục 6 | TC_REG_UI_005 |
| Q-09 | CTA "Liên hệ CSKH" ở I01 làm gì: gọi hotline, mở màn hỗ trợ hay chat? | Không mô tả | Minor | Mở chức năng liên hệ CSKH chuẩn của SHSmart, đóng I01 | TC_REG_DONG_005 |
| Q-10 | Lỗi R2 khi bấm link biểu mẫu: sau popup lỗi KH ở pop-up consent hay màn Mẫu biểu? Tick có giữ không? | Bước 9 chỉ nói popup lỗi | Major | Ở lại pop-up consent, giữ tick | TC_REG_LOI_004 |
| Q-11 | Mapping error code → nội dung và HTTP status: AUTH_001 → "Phiên đăng nhập không hợp lệ hoặc đã hết hạn"; BND-901 → "Hệ thống đang bận"; BND-999 → "Có lỗi xảy ra. Vui lòng thử lại sau"? | Mục 6 ghi gộp 3 mã / 3 câu | Minor | Theo thứ tự liệt kê; AUTH_001 = HTTP 401 | TC_REG_LOI_001–003, API_005 |
| Q-12 | C02 gắn error code BND-205: R1 trả BND-205 kèm caseCode TH3, hay chỉ là mã tham chiếu? | Pop-up confirm nhưng có error code | Minor | R1 HTTP 200, caseCode = TH3; BND-205 chỉ để tham chiếu | TC_REG_API_004 |
| Q-13 | fileUrl biểu mẫu (đã điền thông tin KH) có cần phiên đăng nhập / có hạn dùng không? Người khác có link thì mở được không? | Lộ thông tin cá nhân | Major | Chỉ mở được bằng phiên của chính KH; link có hạn | TC_REG_BMT_002 |
| Q-14 | R2 với formCode không tồn tại / không thuộc requiredForms của KH thì trả gì? | Không mô tả | Minor | Trả lỗi, không trả file | TC_REG_API_007 |
| Q-15 | Màn Mẫu biểu: Back cứng Android / vuốt back iOS có xử lý giống icon Back (giữ tick) không? | Chỉ mô tả icon Back | Minor | Giống icon Back | TC_REG_BM_006 |
| Q-16 | Đóng pop-up C01 rồi bấm đăng ký lại: tickbox có reset về chưa tick không? | Không mô tả | Minor | Reset về chưa tick (mặc định) | TC_REG_DONG_003 |
| Q-17 | R1 lỗi ngay lúc tải màn (bước 0): ẩn button hay hiện popup lỗi? Danh sách chào bán hiện gì? | Bước 9 chỉ nói chung | Major | Hiện popup lỗi chuẩn; không hiện button; DS chào bán hiện Tổng quan | TC_REG_LOI_006 |

### 6. Rủi ro chính
1. Dùng trạng thái cũ lúc tải màn (không gọi lại R1) → KH bị yêu cầu ký lại dịch vụ đã có, hoặc tạo yêu cầu trùng khi đang có yêu cầu chờ xử lý (BIZ-REG-02, TH0).
2. Sai ma trận → yêu cầu thiếu/thừa biểu mẫu (VD TH5 lại bắt ký GDTPRL, TH2 thiếu GDTPRL) → consent pháp lý không đúng.
3. Version biểu mẫu KH đã xem khác version gửi sang REG.APP.02 → ghi nhận consent sai văn bản.
4. Biểu mẫu điền sẵn thông tin KH: link PDF hoặc R1 đọc được dữ liệu người khác (tài khoản không lấy từ token).
5. Button không mở khóa sau lỗi / bấm nhiều lần gọi R1 nhiều lần → KH kẹt hoặc mở nhiều pop-up.

## B2. Chiến lược test
- **In-scope:** hiển thị button ở màn Dịch vụ và Danh sách chào bán; gọi lại R1 khi bấm; ma trận TH0–TH5; pop-up C01, C02, I01; màn Mẫu biểu liên quan; đóng pop-up; điểm vào "Đặt mua"; lỗi R1/R2/hết phiên; bảo mật R1/R2; tracking; API R1, R2.
- **Out-of-scope:** OTP, tạo yêu cầu, mở sub86/sub88, lưu consent (SBOND.REG.APP.02); bản Web (REG.WEB.01); duyệt yêu cầu trên Portal (BO.REG_LIST); nội dung pháp lý từng ô trong PDF; hiệu năng. Với REG.APP.02 chỉ kiểm "chuyển đúng màn + dữ liệu truyền sang".
- **Loại test:** Chức năng, giao diện, API, tích hợp (App – BE – Flex – Portal – tracking), bảo mật cơ bản, đoán lỗi (bấm nhiều lần, mất mạng, đổi trạng thái giữa chừng, 2 máy).

| BR | Kỹ thuật chính | Kỹ thuật phụ | Priority | Số TC |
|---|---|---|---|---|
| BR-01 | DT | EG | High | 5 |
| BR-02 | DT | EG | High | 4 |
| BR-03 | ST | EG | High | 6 |
| BR-04 | DT | — | High | 10 |
| BR-05 | DT | UC | High | 7 |
| BR-06 | ST | DT | High | 4 |
| BR-07 | EP | EG | Medium | 3 |
| BR-08 | DT | EP | High | 6 |
| BR-09 | ST | EP | High | 5 |
| BR-10 | UC | EG | High | 4 |
| BR-11 | UC | ST | High | 10 |
| BR-12 | UC | — | High | 5 |
| BR-13 | UC | ST | Medium | 5 |
| BR-14 | EG | — | High | 7 |
| BR-15 | UC | DT | High | 3 |
| BR-16 | UC | — | Medium | 3 |
| BR-17 | DT | EG | High | 7 |
| BR-18 | EP | EG | High | 5 |

- **Môi trường:** UAT; 1 máy iOS + 1 máy Android (ST_002 cần 2 máy cùng tài khoản); Proxyman/Charles; Postman; tài khoản BO/Flex để đổi trạng thái sub86/sub88/NĐTCN; tool xem tracking.
- **Exit criteria:** chạy hết TC High; không còn bug Critical/Major mở; Q&A Major đã có trả lời (đặc biệt Q-01, Q-02, Q-04); 100% BR có TC Pass.

### Dữ liệu cần có trên môi trường
| Mã | Điều kiện dữ liệu | Dùng cho |
|---|---|---|
| TK-TH0 | Có yêu cầu Mở TK hoặc NĐTCN trạng thái "Đang xử lý" (tạo bằng cách đăng ký qua REG.APP.02, BO chưa duyệt) | TH0, ST_002 |
| TK-TH1 | Đủ sub86, sub88, NĐTCN = Có | TH1, BTN_001/003, DM_003 |
| TK-TH2 | Có sub thường; chưa sub86, chưa sub88, NĐTCN = Chưa; không có yêu cầu chờ xử lý | Hầu hết TC C01 (2 biểu mẫu) |
| TK-TH3 | Có sub86, NĐTCN = Có; chưa sub88 | Pop-up C02 |
| TK-TH4 | Có sub86, sub88; NĐTCN = Chưa | C01 1 biểu mẫu |
| TK-TH5 | Có sub86; chưa sub88; NĐTCN = Chưa | C01 1 biểu mẫu + mở sub88 |
| TK-X | Tài khoản khác bất kỳ, đăng nhập được App UAT | Bảo mật |
| Công cụ | Proxyman/Charles cài cert trên máy test (xem, chặn, sửa request/response); Postman; tài khoản BO/Flex UAT để đổi trạng thái sub86/sub88/NĐTCN; tool xem tracking (Firebase DebugView hoặc log FE) | Tất cả |

### Precondition / thao tác dùng chung
| Mã | Nội dung |
|---|---|
| PC-01 | KH đăng nhập SH Smart App (UAT) bằng tài khoản ở cột Test Data; có sub thường tại SHS |
| PC-02 | PC-01 + đang ở Home › "Dành cho quý Khách hàng" › tab "Dịch vụ" |
| PC-03 | PC-01 + đang ở Sản phẩm đầu tư › SH Bond › Danh sách chào bán |
| PC-04 | TK-TH2, PC-02 + đã bấm "Đăng ký giao dịch Trái phiếu", đang ở pop-up C01 (2 biểu mẫu) |
| PC-05 | TK-TH4, PC-02 + đã bấm "Đăng ký giao dịch Trái phiếu", đang ở pop-up C01 (1 biểu mẫu) |
| PC-06 | TK-TH3, PC-02 + đã bấm "Đăng ký giao dịch Trái phiếu", đang ở pop-up C02 |
| SOP-01 | Bật Proxyman, lọc "/registration/" để xem request/response R1, R2 |
| SOP-02 | Proxyman › Breakpoint/Map Local trên R1 hoặc R2 để trả lỗi hoặc làm chậm response |

## B3. Test condition
### EP (không có trường số/độ dài → không áp dụng BVA)
| Đối tượng | Lớp hợp lệ | Lớp không hợp lệ / đặc biệt |
|---|---|---|
| Tickbox C01 | Đã tick → "Xác nhận" enable (TCO-BR09-1) | Chưa tick / bỏ tick → disable (TCO-BR09-2, -3) |
| Số biểu mẫu | 1 BM: nhãn không có "và", header = tên BM, không tab (TCO-BR07-2, BR11-3) | 2 BM: nhãn "… và …", header "Mẫu biểu liên quan" + tab (TCO-BR07-1, BR11-1) |
| Điểm vào | Dịch vụ, DS chào bán (TCO-BR04-6) | "Đặt mua" DS chào bán, Chi tiết TP (TCO-BR15-1..3) |
| caseCode R1 | TH0–TH5 (TCO-BR17-1..4) | Tổ hợp ngoài ma trận (TCO-BR17-5); không token (TCO-BR17-6) |
| formCode R2 | Mã có trong requiredForms (TCO-BR18-1) | Mã không tồn tại (TCO-BR18-2) |

### Decision table – ma trận 1.1 (lúc bấm button)
| Điều kiện / Rule | TH0 | TH1 | TH2 | TH3 | TH4 | TH5 | Ngoài ma trận |
|---|---|---|---|---|---|---|---|
| Yêu cầu Mở TK / NĐTCN đang xử lý | Có | Không | Không | Không | Không | Không | Không |
| Sub86 | – | Có | Chưa | Có | Có | Có | Chưa |
| Sub88 | – | Có | Chưa | Chưa | Có | Chưa | Có |
| NĐTCN | – | Có | Chưa | Có | Chưa | Chưa | – |
| **Kết quả** | I01 | Không pop-up, ẩn button | C01: NĐTCKCN + GDTPRL | C02 | C01: NĐTCKCN | C01: NĐTCKCN | ? (Q-03) |
| TC | TH_005, API_003 | BTN_001, BTN_003, ST_001, API_002 | TH_001, TH_006, API_001 | TH_004, API_004 | TH_002 | TH_003 | API_008 |

### State transition – trạng thái KH giữa lúc tải màn và lúc bấm (BIZ-REG-02)
| Lúc tải màn \ Thay đổi trước khi bấm | Không đổi | BO cập nhật đủ (→TH1) | Có yêu cầu chờ xử lý (→TH0) | Được mở sub86, sub88 (→TH4) |
|---|---|---|---|---|
| TH2 | C01 2 BM (TH_001) | — | I01 (ST_002) | C01 1 BM (ST_003) |
| TH4 | C01 1 BM (TH_002) | Ẩn button, tải lại (ST_001, ST_004) | — | — |

### State transition – pop-up C01
| Trạng thái \ Hành động | Tick | Bỏ tick | Xem BM rồi Back | Đóng / X rồi mở lại | Xác nhận |
|---|---|---|---|---|---|
| Chưa tick | Đã tick (C01_001) | — | Chưa tick (BM_005) | Chưa tick | ✖ không phản hồi (C01_003) |
| Đã tick | — | Chưa tick (C01_002) | Đã tick (BM_004, BM_006) | Chưa tick (DONG_003) | → REG.APP.02 (C01_004, C01_005) |

### Use case
- Luồng chính: bấm đăng ký → R1 → C01 → xem BM → tick → "Xác nhận" → REG.APP.02.
- Luồng phụ: TH3 → C02 → "Đăng ký"; TH0 → I01; TH1 → ẩn button; điểm vào "Đặt mua"; "Liên hệ CSKH".
- Luồng lỗi: R1/R2 lỗi; hết phiên; mất mạng; trạng thái đổi giữa chừng; sửa request R1; mở fileUrl ngoài phiên.

### Error guessing áp dụng
- Bấm nhiều lần khi đang loading · bấm "Xác nhận" 2 lần · mất mạng · Back cứng / vuốt back · 2 máy cùng tài khoản · sửa request (thêm accountNo) · link PDF ngoài phiên.

## B4. Test case
Thứ tự: Giao diện → Hiển thị button → Ma trận → Pop-up consent → Biểu mẫu → C02 → Đặt mua → Đóng pop-up → Trạng thái thay đổi → Lỗi → Bảo mật → Tracking → API. Tổng 65 TC.


### Giao diện (7 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_UI_001 | BR-01 | Đăng ký GDTPRL – Giao diện | Kiểm tra giao diện thẻ "Giao dịch Trái phiếu" ở màn Dịch vụ khi KH chưa đăng ký đủ | PC-02 | 1. Quan sát thẻ "Giao dịch Trái phiếu" | TK-TH2 | - Thẻ "Giao dịch Trái phiếu" có nhãn "Mới ra mắt"<br>- Có button "Đăng ký giao dịch Trái phiếu" bấm được | Low | UI | EG | Đối chiếu Figma |
| TC_REG_UI_002 | BR-07, BR-08 | Đăng ký GDTPRL – Giao diện | Kiểm tra giao diện pop-up consent C01 khi có 2 biểu mẫu | PC-04 | 1. Quan sát pop-up | TK-TH2 | - Modal giữa màn, nền tối, nút X góc phải<br>- Icon tài liệu; tiêu đề "Đăng ký giao dịch trái phiếu"<br>- Nội dung "Để thực hiện giao dịch trái phiếu, Quý khách vui lòng đọc kỹ và xác nhận các văn bản đính kèm trước khi đăng ký"<br>- Tickbox chưa tick; nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ và Biểu mẫu Đăng ký dịch vụ GDTPRL", 2 tên biểu mẫu là link<br>- "Xác nhận" disable; có "Đóng" | Low | UI | EG | [GĐ] tên BM – Q-02; nút phụ – Q-07 |
| TC_REG_UI_003 | BR-07, BR-08 | Đăng ký GDTPRL – Giao diện | Kiểm tra nhãn tickbox C01 khi chỉ có 1 biểu mẫu | PC-05 | 1. Đọc nhãn tickbox | TK-TH4 | - Nhãn "Tôi xác nhận đã đọc, hiểu rõ và đồng ý với Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>- Không có chữ "và" phía sau; chỉ 1 link | Medium | UI | EP | [GĐ] tên BM – Q-02 |
| TC_REG_UI_004 | BR-12 | Đăng ký GDTPRL – Giao diện | Kiểm tra giao diện pop-up C02 "Đăng ký tiểu khoản để tiếp tục" | PC-06 | 1. Quan sát pop-up | TK-TH3 | - Icon ví + dấu chấm than<br>- Tiêu đề "Đăng ký tiểu khoản để tiếp tục"<br>- Nội dung "Để giao dịch trái phiếu, Quý khách cần đăng ký Tiểu khoản 88."<br>- Button "Đăng ký" (Primary), "Đóng" (Secondary)<br>- Không có tickbox, không có link biểu mẫu | Low | UI | EG |  |
| TC_REG_UI_005 | BR-05 | Đăng ký GDTPRL – Giao diện | Kiểm tra giao diện popup I01 khi có yêu cầu đang xử lý | PC-02 | 1. Bấm "Đăng ký giao dịch Trái phiếu"<br>2. Quan sát popup | TK-TH0 | - Tiêu đề "Yêu cầu đang được xử lý"<br>- Nội dung "Yêu cầu đăng ký giao dịch trái phiếu của Quý khách đã được ghi nhận và đang chờ xử lý. Liên hệ CSKH để được hỗ trợ về giao dịch Trái phiếu SH Bond."<br>- CTA "Liên hệ CSKH" và "Đóng" | Low | UI | EG | [GĐ] tiêu đề – Q-08 |
| TC_REG_UI_006 | BR-11 | Đăng ký GDTPRL – Giao diện | Kiểm tra giao diện màn Mẫu biểu liên quan khi có 2 biểu mẫu | PC-04 | 1. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>2. Quan sát màn | TK-TH2 | - Header "Mẫu biểu liên quan" + icon Back<br>- 2 tab: "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", "Biểu mẫu Đăng ký dịch vụ GDTPRL"<br>- Vùng PDF hiện nội dung biểu mẫu | Low | UI | EG |  |
| TC_REG_UI_007 | BR-11 | Đăng ký GDTPRL – Giao diện | Kiểm tra giao diện màn biểu mẫu khi chỉ có 1 biểu mẫu | PC-05 | 1. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>2. Quan sát màn | TK-TH4 | - Header là tên biểu mẫu "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" + icon Back<br>- Không có thanh tab<br>- Vùng PDF hiện nội dung biểu mẫu | Low | UI | EP |  |

### Hiển thị button (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_BTN_001 | BR-01, BR-06 | Đăng ký GDTPRL – Hiển thị button | Kiểm tra màn Dịch vụ khi KH đã đủ sub86, sub88, NĐTCN | PC-01; SOP-01 | 1. Vào tab "Dịch vụ" | TK-TH1 | - R1 trả showRegisterButton = false, caseCode = TH1<br>- Không có button "Đăng ký giao dịch Trái phiếu"<br>- Thẻ "Giao dịch Trái phiếu" bị ẩn | High | Positive | DT | [GĐ] ẩn cả thẻ – Q-01 |
| TC_REG_BTN_002 | BR-01 | Đăng ký GDTPRL – Hiển thị button | Kiểm tra màn Dịch vụ khi KH chưa đăng ký đủ | PC-01; SOP-01 | 1. Vào tab "Dịch vụ" | TK-TH5 | - R1 được gọi khi tải màn, trả showRegisterButton = true<br>- Hiện button "Đăng ký giao dịch Trái phiếu" | Medium | Positive | DT |  |
| TC_REG_BTN_003 | BR-02 | Đăng ký GDTPRL – Hiển thị button | Kiểm tra Danh sách chào bán khi KH đã đủ sub86, sub88, NĐTCN | PC-01; SOP-01 | 1. Vào SH Bond › Danh sách chào bán | TK-TH1 | - R1 trả showRegisterButton = false<br>- Không có button "Đăng ký giao dịch"<br>- Hiện cụm Tổng quan: Số dư khả dụng, Tổng mệnh giá trái phiếu (như hiện tại) | High | Positive | DT |  |
| TC_REG_BTN_004 | BR-02 | Đăng ký GDTPRL – Hiển thị button | Kiểm tra Danh sách chào bán khi KH chưa đăng ký đủ | PC-01; SOP-01 | 1. Vào SH Bond › Danh sách chào bán | TK-TH4 | - R1 trả showRegisterButton = true<br>- Hiện button "Đăng ký giao dịch" ở vị trí cụm Tổng quan | Medium | Positive | DT | [GĐ] Tổng quan bị thay – Q-06 |
| TC_REG_BTN_005 | BR-01, BR-05 | Đăng ký GDTPRL – Hiển thị button | Kiểm tra button đăng ký khi KH có yêu cầu đang xử lý | PC-01; SOP-01 | 1. Vào tab "Dịch vụ" | TK-TH0 | - R1 trả caseCode = TH0, showRegisterButton = true<br>- Hiện button "Đăng ký giao dịch Trái phiếu" | Medium | Positive | DT | [GĐ] Q-05 |

### Ma trận trường hợp (7 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_TH_001 | BR-03, BR-04, BR-08 | Đăng ký GDTPRL – Ma trận trường hợp | Kiểm tra pop-up khi KH chưa có sub86, sub88, NĐTCN (TH2) | PC-02; SOP-01 | 1. Bấm "Đăng ký giao dịch Trái phiếu" | TK-TH2 | - R1 được gọi lại tại thời điểm bấm, trả caseCode = TH2, requiredForms 2 phần tử<br>- Hiện pop-up C01 có 2 link: "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", "Biểu mẫu Đăng ký dịch vụ GDTPRL" | High | Positive | DT | [GĐ] tên BM – Q-02 |
| TC_REG_TH_002 | BR-04, BR-08 | Đăng ký GDTPRL – Ma trận trường hợp | Kiểm tra pop-up khi KH chỉ thiếu NĐTCN (TH4) | PC-02; SOP-01 | 1. Bấm "Đăng ký giao dịch Trái phiếu" | TK-TH4 | - R1 trả caseCode = TH4, requiredForms 1 phần tử<br>- Hiện pop-up C01 chỉ có link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"; không có "Biểu mẫu Đăng ký dịch vụ GDTPRL" | High | Positive | DT |  |
| TC_REG_TH_003 | BR-04, BR-08 | Đăng ký GDTPRL – Ma trận trường hợp | Kiểm tra pop-up khi KH thiếu sub88 và NĐTCN (TH5) | PC-02; SOP-01 | 1. Bấm "Đăng ký giao dịch Trái phiếu" | TK-TH5 | - R1 trả caseCode = TH5, requiredForms 1 phần tử<br>- Hiện pop-up C01 chỉ có link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" | High | Positive | DT |  |
| TC_REG_TH_004 | BR-04, BR-12 | Đăng ký GDTPRL – Ma trận trường hợp | Kiểm tra pop-up khi KH chỉ thiếu sub88 (TH3) | PC-02; SOP-01 | 1. Bấm "Đăng ký giao dịch Trái phiếu" | TK-TH3 | - R1 trả caseCode = TH3<br>- Hiện pop-up C02 "Đăng ký tiểu khoản để tiếp tục"; không hiện pop-up consent | High | Positive | DT |  |
| TC_REG_TH_005 | BR-04, BR-05 | Đăng ký GDTPRL – Ma trận trường hợp | Kiểm tra pop-up khi KH có yêu cầu đang xử lý (TH0) | PC-02; SOP-01 | 1. Bấm "Đăng ký giao dịch Trái phiếu" | TK-TH0 | - R1 trả caseCode = TH0, có pendingRequest {requestId, status, createdAt}<br>- Hiện popup I01; không hiện C01/C02<br>- Portal: không có yêu cầu mới của TK-TH0 | High | Negative | DT |  |
| TC_REG_TH_006 | BR-02, BR-04 | Đăng ký GDTPRL – Ma trận trường hợp | Kiểm tra pop-up khi bấm "Đăng ký giao dịch" ở Danh sách chào bán | PC-03; SOP-01 | 1. Bấm "Đăng ký giao dịch" | TK-TH2 | - R1 được gọi lại, trả caseCode = TH2<br>- Hiện pop-up C01 với 2 biểu mẫu, giống khi bấm ở màn Dịch vụ | High | Positive | UC |  |
| TC_REG_TH_007 | BR-03 | Đăng ký GDTPRL – Ma trận trường hợp | Kiểm tra button bị khóa khi đang chờ R1 | PC-02; SOP-02 | 1. Đặt breakpoint làm R1 chậm 5 giây<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bấm tiếp 3 lần trong lúc loading | TK-TH2 | - Button chuyển trạng thái loading, không bấm được<br>- Proxyman: chỉ 1 request R1 sau lần bấm<br>- Chỉ mở 1 pop-up C01 | Medium | Negative | EG |  |

### Pop-up consent (6 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_C01_001 | BR-09 | Đăng ký GDTPRL – Pop-up consent | Kiểm tra nút "Xác nhận" khi tick đồng ý | PC-04 | 1. Tick tickbox | TK-TH2 | - Tickbox hiện đã tick<br>- "Xác nhận" chuyển sang enable (màu Primary) | High | Positive | ST |  |
| TC_REG_C01_002 | BR-09 | Đăng ký GDTPRL – Pop-up consent | Kiểm tra nút "Xác nhận" khi bỏ tick | PC-04 | 1. Tick tickbox<br>2. Bỏ tick | TK-TH2 | - "Xác nhận" trở lại disable | Medium | Negative | ST |  |
| TC_REG_C01_003 | BR-09, BR-10 | Đăng ký GDTPRL – Pop-up consent | Kiểm tra bấm "Xác nhận" khi chưa tick | PC-04; SOP-01 | 1. Không tick<br>2. Bấm "Xác nhận" | TK-TH2 | - Không có phản hồi, vẫn ở pop-up C01<br>- Không chuyển sang REG.APP.02, không có request mới | Medium | Negative | EP |  |
| TC_REG_C01_004 | BR-10 | Đăng ký GDTPRL – Pop-up consent | Kiểm tra chuyển màn khi tick và bấm "Xác nhận" (2 biểu mẫu) | PC-04; SOP-01 | 1. Tick tickbox<br>2. Bấm "Xác nhận" | TK-TH2 | - Chuyển sang SBOND.REG.APP.02 (màn "Mã xác thực OTP")<br>- Dữ liệu chuyển sang có caseCode = TH2, 2 formCode + version giống requiredForms của R1<br>- Portal: chưa có yêu cầu mới (chưa qua OTP) | High | Positive | UC | Kiểm version qua request đầu tiên của REG.APP.02 |
| TC_REG_C01_005 | BR-10 | Đăng ký GDTPRL – Pop-up consent | Kiểm tra chuyển màn khi tick và bấm "Xác nhận" (1 biểu mẫu, thiếu sub88) | TK-TH5 ở pop-up C01; SOP-01 | 1. Tick tickbox<br>2. Bấm "Xác nhận" | TK-TH5 | - Chuyển sang SBOND.REG.APP.02 (màn OTP)<br>- Dữ liệu chuyển sang có caseCode = TH5, 1 formCode NĐTCKCN + version | High | Positive | UC |  |
| TC_REG_C01_006 | BR-10 | Đăng ký GDTPRL – Pop-up consent | Kiểm tra bấm nhanh 2 lần nút "Xác nhận" | PC-04 | 1. Tick tickbox<br>2. Bấm "Xác nhận" 2 lần liên tiếp thật nhanh | TK-TH2 | - Chỉ mở 1 màn REG.APP.02; bấm Back chỉ cần 1 lần để về lại | Medium | Negative | EG | [GĐ] không mô tả trong SRS |

### Biểu mẫu (7 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_BM_001 | BR-11, BR-18 | Đăng ký GDTPRL – Biểu mẫu | Kiểm tra mở biểu mẫu 1 từ pop-up consent | PC-04; SOP-01 | 1. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" | TK-TH2 | - Gọi R2 với formCode của 2 biểu mẫu<br>- Mở màn "Mẫu biểu liên quan", tab "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" đang chọn<br>- PDF đã điền sẵn họ tên, số TKCK của TK-TH2 | High | Positive | UC |  |
| TC_REG_BM_002 | BR-11 | Đăng ký GDTPRL – Biểu mẫu | Kiểm tra mở biểu mẫu 2 từ pop-up consent | PC-04 | 1. Bấm link "Biểu mẫu Đăng ký dịch vụ GDTPRL" | TK-TH2 | - Mở màn "Mẫu biểu liên quan", tab "Biểu mẫu Đăng ký dịch vụ GDTPRL" đang chọn<br>- PDF đúng biểu mẫu GDTPRL, điền sẵn thông tin TK-TH2 | Medium | Positive | UC |  |
| TC_REG_BM_003 | BR-11 | Đăng ký GDTPRL – Biểu mẫu | Kiểm tra chuyển tab, cuộn và zoom PDF | PC-04 | 1. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>2. Cuộn PDF đến trang cuối<br>3. Zoom 2 ngón tay<br>4. Chọn tab "Biểu mẫu Đăng ký dịch vụ GDTPRL" | TK-TH2 | - Cuộn dọc tới trang cuối, zoom được, không vỡ chữ<br>- Tab 2 hiện nội dung biểu mẫu GDTPRL | Low | Positive | EG |  |
| TC_REG_BM_004 | BR-11, BR-09 | Đăng ký GDTPRL – Biểu mẫu | Kiểm tra giữ trạng thái tick khi xem biểu mẫu rồi Back | PC-04 | 1. Tick tickbox<br>2. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>3. Bấm icon Back | TK-TH2 | - Về lại pop-up C01<br>- Tickbox vẫn tick, "Xác nhận" vẫn enable | High | Positive | ST |  |
| TC_REG_BM_005 | BR-11, BR-09 | Đăng ký GDTPRL – Biểu mẫu | Kiểm tra giữ trạng thái chưa tick khi xem biểu mẫu rồi Back | PC-04 | 1. Bấm link "Biểu mẫu Đăng ký dịch vụ GDTPRL"<br>2. Bấm icon Back | TK-TH2 | - Về lại pop-up C01<br>- Tickbox vẫn chưa tick, "Xác nhận" disable | Medium | Negative | ST |  |
| TC_REG_BM_006 | BR-11 | Đăng ký GDTPRL – Biểu mẫu | Kiểm tra Back cứng Android / vuốt back iOS ở màn biểu mẫu | PC-04 | 1. Tick tickbox<br>2. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>3. Bấm Back cứng (Android) / vuốt cạnh trái (iOS) | TK-TH2 | - Về lại pop-up C01, tickbox vẫn tick<br>- Không thoát khỏi màn Dịch vụ | Low | Negative | EG | [GĐ] Q-15 |
| TC_REG_BM_007 | BR-11, BR-18 | Đăng ký GDTPRL – Biểu mẫu | Kiểm tra version biểu mẫu hiển thị khớp version R1 | PC-04; SOP-01 | 1. Ghi lại version trong requiredForms của R1<br>2. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>3. So version trong forms[] của R2 | TK-TH2 | - version từng formCode ở R2 bằng version ở R1 | Medium | Integration | EG | Bổ sung B5 |

### Pop-up tiểu khoản 88 (2 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_C02_001 | BR-12 | Đăng ký GDTPRL – Pop-up tiểu khoản 88 | Kiểm tra bấm "Đăng ký" ở pop-up C02 | PC-06 | 1. Bấm "Đăng ký" | TK-TH3 | - Chuyển sang SBOND.REG.APP.02 luồng mở sub88<br>- Không hiện màn nhập OTP | High | Positive | UC | Kết quả mở sub88 kiểm ở REG.APP.02 |
| TC_REG_C02_002 | BR-12, BR-13 | Đăng ký GDTPRL – Pop-up tiểu khoản 88 | Kiểm tra bấm "Đóng" ở pop-up C02 | PC-06; SOP-01 | 1. Bấm "Đóng" | TK-TH3 | - Pop-up đóng, vẫn ở màn Dịch vụ<br>- Không có request mới; button đăng ký vẫn hiện | Medium | Negative | UC |  |

### Đặt mua (3 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_DM_001 | BR-15, BR-04 | Đăng ký GDTPRL – Đặt mua | Kiểm tra bấm "Đặt mua" ở Danh sách chào bán khi KH chưa đăng ký | PC-03; SOP-01 | 1. Bấm "Đặt mua" ở 1 trái phiếu bất kỳ | TK-TH2 | - Gọi R1, caseCode = TH2<br>- Hiện pop-up C01 2 biểu mẫu; không vào màn đặt mua | High | Negative | UC | [GĐ] Q-04 |
| TC_REG_DM_002 | BR-15, BR-04 | Đăng ký GDTPRL – Đặt mua | Kiểm tra bấm "Đặt mua" ở Chi tiết trái phiếu khi KH chỉ thiếu sub88 | PC-03 | 1. Mở chi tiết 1 trái phiếu<br>2. Bấm "Đặt mua" | TK-TH3 | - Hiện pop-up C02 "Đăng ký tiểu khoản để tiếp tục"; không vào màn đặt mua | Medium | Negative | UC | [GĐ] Q-04 |
| TC_REG_DM_003 | BR-15 | Đăng ký GDTPRL – Đặt mua | Kiểm tra bấm "Đặt mua" khi KH đã đủ điều kiện | PC-03 | 1. Bấm "Đặt mua" ở 1 trái phiếu bất kỳ | TK-TH1 | - Không hiện pop-up đăng ký<br>- Đi tiếp luồng kiểm tra đặt mua SBOND.ORDER.APP.01 (P5) | Medium | Positive | UC | [GĐ] Q-04 |

### Đóng pop-up (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_DONG_001 | BR-13 | Đăng ký GDTPRL – Đóng pop-up | Kiểm tra bấm "Đóng" ở pop-up consent | PC-04; SOP-01 | 1. Tick tickbox<br>2. Bấm "Đóng" | TK-TH2 | - Pop-up đóng, vẫn ở màn Dịch vụ<br>- Không có request mới sau khi bấm<br>- Portal: không có yêu cầu đăng ký mới | Medium | Negative | UC | [GĐ] text nút – Q-07 |
| TC_REG_DONG_002 | BR-13 | Đăng ký GDTPRL – Đóng pop-up | Kiểm tra bấm X ở pop-up consent | PC-04; SOP-01 | 1. Bấm X góc phải | TK-TH2 | - Pop-up đóng, vẫn ở màn Dịch vụ<br>- Không có request mới | Medium | Negative | UC |  |
| TC_REG_DONG_003 | BR-13, BR-07 | Đăng ký GDTPRL – Đóng pop-up | Kiểm tra tickbox khi mở lại pop-up sau khi đóng | PC-04 | 1. Tick tickbox<br>2. Bấm "Đóng"<br>3. Bấm lại "Đăng ký giao dịch Trái phiếu" | TK-TH2 | - Pop-up C01 mở lại với tickbox chưa tick, "Xác nhận" disable | Low | Negative | ST | [GĐ] Q-16 |
| TC_REG_DONG_004 | BR-13, BR-05 | Đăng ký GDTPRL – Đóng pop-up | Kiểm tra bấm "Đóng" ở popup I01 | PC-02 | 1. Bấm "Đăng ký giao dịch Trái phiếu"<br>2. Bấm "Đóng" ở I01 | TK-TH0 | - Popup đóng, vẫn ở màn Dịch vụ<br>- Portal: không có yêu cầu mới | Medium | Negative | UC |  |
| TC_REG_DONG_005 | BR-05 | Đăng ký GDTPRL – Đóng pop-up | Kiểm tra bấm "Liên hệ CSKH" ở popup I01 | PC-02 | 1. Bấm "Đăng ký giao dịch Trái phiếu"<br>2. Bấm "Liên hệ CSKH" | TK-TH0 | - Mở chức năng liên hệ CSKH của SHSmart; I01 đóng | Low | Positive | UC | [GĐ] Q-09 |

### Trạng thái thay đổi (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_ST_001 | BR-03, BR-06 | Đăng ký GDTPRL – Trạng thái thay đổi | Kiểm tra bấm đăng ký khi KH vừa được cập nhật đủ điều kiện sau lúc tải màn | PC-02; SOP-01 | 1. Mở tab "Dịch vụ" (button đang hiện)<br>2. BO cập nhật NĐTCN = Có cho tài khoản<br>3. Không tải lại màn, bấm "Đăng ký giao dịch Trái phiếu" | TK-TH4 | - R1 lúc bấm trả caseCode = TH1<br>- Không hiện pop-up nào<br>- Button bị ẩn, màn được tải lại | High | Negative | ST |  |
| TC_REG_ST_002 | BR-03, BR-05 | Đăng ký GDTPRL – Trạng thái thay đổi | Kiểm tra bấm đăng ký khi vừa có yêu cầu chờ xử lý từ thiết bị khác | PC-02 | 1. Máy A mở tab "Dịch vụ"<br>2. Máy B (cùng tài khoản) đăng ký tới hết REG.APP.02<br>3. Máy A bấm "Đăng ký giao dịch Trái phiếu" | TK-TH2 | - Máy A hiện popup I01, không hiện C01<br>- Portal: chỉ có 1 yêu cầu (của máy B) | High | Negative | ST |  |
| TC_REG_ST_003 | BR-03, BR-08 | Đăng ký GDTPRL – Trạng thái thay đổi | Kiểm tra biểu mẫu khi KH vừa được mở sub86, sub88 sau lúc tải màn | PC-02 | 1. Mở tab "Dịch vụ"<br>2. BO/Flex mở sub86, sub88 cho tài khoản<br>3. Bấm "Đăng ký giao dịch Trái phiếu" | TK-TH2 | - R1 lúc bấm trả caseCode = TH4<br>- Pop-up C01 chỉ có link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" | High | Negative | ST |  |
| TC_REG_ST_004 | BR-02, BR-06 | Đăng ký GDTPRL – Trạng thái thay đổi | Kiểm tra Danh sách chào bán khi KH vừa đủ điều kiện sau lúc tải màn | PC-03 | 1. Mở Danh sách chào bán (button đang hiện)<br>2. BO cập nhật NĐTCN = Có<br>3. Bấm "Đăng ký giao dịch" | TK-TH4 | - Không hiện pop-up<br>- Button ẩn; hiện cụm Tổng quan (Số dư khả dụng, Tổng mệnh giá TP) | Medium | Negative | ST |  |

### Lỗi (6 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_LOI_001 | BR-14 | Đăng ký GDTPRL – Lỗi | Kiểm tra bấm đăng ký khi R1 trả BND-901 | PC-02; SOP-02 | 1. Map R1 trả error code BND-901<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Đóng popup lỗi, tắt map, bấm lại | TK-TH2 | - Bước 2: popup lỗi chuẩn "Hệ thống đang bận"; không hiện C01<br>- Bước 3: button đã mở khóa, bấm lại hiện C01 | Medium | Negative | EG | [GĐ] mapping mã – Q-11 |
| TC_REG_LOI_002 | BR-14 | Đăng ký GDTPRL – Lỗi | Kiểm tra bấm đăng ký khi R1 trả BND-999 | PC-02; SOP-02 | 1. Map R1 trả error code BND-999<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | TK-TH2 | - Popup lỗi chuẩn "Có lỗi xảy ra. Vui lòng thử lại sau"<br>- Không hiện C01; button mở khóa | Medium | Negative | EG | [GĐ] Q-11 |
| TC_REG_LOI_003 | BR-14 | Đăng ký GDTPRL – Lỗi | Kiểm tra bấm đăng ký khi phiên đăng nhập đã hết hạn | PC-02 | 1. Đăng nhập tài khoản trên máy khác để phiên máy test hết hiệu lực (hoặc map R1 trả AUTH_001)<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bấm "Đăng nhập" | TK-TH2 | - Popup lỗi "Phiên đăng nhập không hợp lệ hoặc đã hết hạn", CTA "Đăng nhập" / "Đóng"<br>- Bấm "Đăng nhập" → về màn đăng nhập; không hiện C01 | High | Negative | EG |  |
| TC_REG_LOI_004 | BR-14, BR-11 | Đăng ký GDTPRL – Lỗi | Kiểm tra bấm link biểu mẫu khi R2 lỗi | PC-04; SOP-02 | 1. Tick tickbox<br>2. Map R2 trả BND-999<br>3. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" | TK-TH2 | - Popup lỗi chuẩn "Có lỗi xảy ra. Vui lòng thử lại sau"; không mở màn biểu mẫu<br>- Đóng popup lỗi: vẫn ở C01, tickbox vẫn tick | Medium | Negative | EG | [GĐ] Q-10 |
| TC_REG_LOI_005 | BR-14, BR-03 | Đăng ký GDTPRL – Lỗi | Kiểm tra bấm đăng ký khi mất mạng | PC-02 | 1. Tắt Wifi và 4G<br>2. Bấm "Đăng ký giao dịch Trái phiếu"<br>3. Bật mạng, bấm lại | TK-TH2 | - Bước 2: popup lỗi chuẩn SHSmart, không treo loading<br>- Bước 3: button bấm được, hiện C01 | Medium | Negative | EG |  |
| TC_REG_LOI_006 | BR-14, BR-01 | Đăng ký GDTPRL – Lỗi | Kiểm tra màn Dịch vụ khi R1 lỗi lúc tải màn | PC-01; SOP-02 | 1. Map R1 trả BND-901<br>2. Vào tab "Dịch vụ" | TK-TH2 | - Popup lỗi chuẩn "Hệ thống đang bận"<br>- Không hiện button đăng ký; các thẻ khác của tab Dịch vụ vẫn dùng được | Medium | Negative | EG | Bổ sung B5; [GĐ] Q-17 |

### Bảo mật (2 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_BMT_001 | BR-17 | Đăng ký GDTPRL – Bảo mật | Kiểm tra R1 không trả trạng thái của tài khoản khác khi sửa request | PC-01; SOP-02 | 1. Breakpoint R1, thêm query accountNo = số TK của TK-X<br>2. Cho request đi tiếp | Token TK-TH2; số TK của TK-X | - Response vẫn là trạng thái của TK-TH2 (caseCode = TH2) hoặc báo lỗi<br>- Không có dữ liệu nào của TK-X | High | Security | EG |  |
| TC_REG_BMT_002 | BR-18 | Đăng ký GDTPRL – Bảo mật | Kiểm tra mở link PDF biểu mẫu khi không có phiên của KH | PC-04; SOP-01 | 1. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", copy fileUrl trong response R2<br>2. Mở fileUrl trên trình duyệt chưa đăng nhập<br>3. Đăng nhập TK-X, gọi lại fileUrl | TK-TH2; TK-X | - Bước 2 và 3: không xem được biểu mẫu có thông tin TK-TH2 (401/403 hoặc link hết hạn) | High | Security | EG | [GĐ] Q-13 |

### Tracking (3 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_EVT_001 | BR-16 | Đăng ký GDTPRL – Tracking | Kiểm tra sự kiện mở đăng ký ở 3 điểm vào | PC-01; tool xem tracking | 1. Bấm "Đăng ký giao dịch Trái phiếu" (Dịch vụ), đóng pop-up<br>2. Bấm "Đăng ký giao dịch" (SH Bond), đóng pop-up<br>3. Bấm "Đặt mua" (SH Bond), đóng pop-up | TK-TH2 | - Ghi lần lượt: SBOND.REG.OPEN.SERVICE, SBOND.REG.OPEN.BOND, SBOND.REG.OPEN.ORDER<br>- Mỗi lần bấm ghi đúng 1 sự kiện | Low | Integration | UC |  |
| TC_REG_EVT_002 | BR-16 | Đăng ký GDTPRL – Tracking | Kiểm tra sự kiện xem biểu mẫu | PC-04; tool xem tracking | 1. Bấm link "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" | TK-TH2 | - Ghi 1 sự kiện SBOND.REG.FORM.VIEW | Low | Integration | UC |  |
| TC_REG_EVT_003 | BR-16 | Đăng ký GDTPRL – Tracking | Kiểm tra sự kiện xác nhận đăng ký | PC-04, PC-06; tool xem tracking | 1. TK-TH2: tick, bấm "Xác nhận"<br>2. TK-TH3: bấm "Đăng ký" ở C02 | TK-TH2; TK-TH3 | - Mỗi bước ghi 1 sự kiện SBOND.REG.CONFIRM | Low | Integration | UC |  |

### API (8 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG_API_001 | BR-17, BR-04 | Đăng ký GDTPRL – API | Kiểm tra R1 khi KH chưa có sub86, sub88, NĐTCN | Postman; token đăng nhập của tài khoản ở Test Data | 1. GET /api/v1/bond/app/registration/status | Token TK-TH2 | - HTTP 200<br>- sub86Status, sub88Status, proInvestorStatus = N<br>- caseCode = TH2, showRegisterButton = true<br>- requiredForms 2 phần tử, mỗi phần tử có formCode, formName, version | High | Positive | DT |  |
| TC_REG_API_002 | BR-17, BR-06 | Đăng ký GDTPRL – API | Kiểm tra R1 khi KH đã đủ điều kiện | Postman; token đăng nhập của tài khoản ở Test Data | 1. GET /api/v1/bond/app/registration/status | Token TK-TH1 | - HTTP 200; caseCode = TH1; showRegisterButton = false; requiredForms rỗng | Medium | Positive | DT |  |
| TC_REG_API_003 | BR-17, BR-05 | Đăng ký GDTPRL – API | Kiểm tra R1 khi KH có yêu cầu đang xử lý | Postman; token đăng nhập của tài khoản ở Test Data | 1. GET /api/v1/bond/app/registration/status | Token TK-TH0 | - HTTP 200; caseCode = TH0<br>- pendingRequest có requestId, status, createdAt | Medium | Positive | DT |  |
| TC_REG_API_004 | BR-17, BR-12 | Đăng ký GDTPRL – API | Kiểm tra R1 khi KH chỉ thiếu sub88 | Postman; token đăng nhập của tài khoản ở Test Data | 1. GET /api/v1/bond/app/registration/status | Token TK-TH3 | - HTTP 200; caseCode = TH3; sub88Status = N<br>- requiredForms rỗng; requestedItems chỉ có sub88 | Medium | Positive | DT | [GĐ] Q-12 |
| TC_REG_API_005 | BR-17, BR-14 | Đăng ký GDTPRL – API | Kiểm tra R1 khi không có token | Postman; bỏ header Authorization | 1. GET /api/v1/bond/app/registration/status | — | - Lỗi AUTH_001 (HTTP 401)<br>- Không trả trạng thái sub86/sub88/NĐTCN | Medium | Security | EP | [GĐ] HTTP status – Q-11 |
| TC_REG_API_006 | BR-18 | Đăng ký GDTPRL – API | Kiểm tra R2 trả 2 biểu mẫu | Postman; token đăng nhập của tài khoản ở Test Data | 1. GET /api/v1/bond/app/registration/forms?formCode=<mã BM1>&formCode=<mã BM2> | Token TK-TH2; formCode lấy từ R1 | - HTTP 200; forms 2 phần tử, mỗi phần tử có formCode, formName, version, fileUrl<br>- version khớp R1 | Medium | Positive | EP |  |
| TC_REG_API_007 | BR-18 | Đăng ký GDTPRL – API | Kiểm tra R2 khi formCode không tồn tại | Postman; token đăng nhập của tài khoản ở Test Data | 1. GET /api/v1/bond/app/registration/forms?formCode=ABC999 | Token TK-TH2 | - Trả lỗi (BND-999 hoặc mã lỗi tương ứng)<br>- Không có fileUrl | Low | Negative | EP | [GĐ] Q-14 |
| TC_REG_API_008 | BR-17, BR-04 | Đăng ký GDTPRL – API | Kiểm tra R1 với tổ hợp trạng thái ngoài ma trận | Postman; token đăng nhập của tài khoản ở Test Data; BO/Flex tạo được tài khoản Sub86 Chưa + Sub88 Có (nếu hệ thống cho phép) | 1. GET /api/v1/bond/app/registration/status | Token tài khoản tổ hợp ngoài ma trận | - Ghi nhận caseCode, showRegisterButton thực tế, đối chiếu câu trả lời Q-03<br>- Không trả lỗi 500 | Low | Negative | DT | Bổ sung B5; [GĐ] Q-03 |

## B5. Tự review + RTM
### RTM
| BR ID | Mô tả ngắn | Số TC | TC IDs | Phủ |
|---|---|---|---|---|
| BR-01 | Màn Dịch vụ: khi tải màn, App gọi R1. showRegisterButton = true → hiện button … | 5 | TC_REG_UI_001, TC_REG_BTN_001, TC_REG_BTN_002, TC_REG_BTN_005, TC_REG_LOI_006 | Đủ |
| BR-02 | SH Bond – Danh sách chào bán: showRegisterButton = true → hiện button "Đăng ký… | 4 | TC_REG_BTN_003, TC_REG_BTN_004, TC_REG_TH_006, TC_REG_ST_004 | Đủ |
| BR-03 | Bấm button đăng ký: khóa button, hiện loading, gọi lại R1. Dùng trạng thái lúc… | 6 | TC_REG_TH_001, TC_REG_TH_007, TC_REG_ST_001, TC_REG_ST_002, TC_REG_ST_003, TC_REG_LOI_005 | Đủ |
| BR-04 | BE trả caseCode theo ma trận 1.1; App hiện đúng pop-up: TH2/TH4/TH5 → C01; TH3… | 10 | TC_REG_TH_001, TC_REG_TH_002, TC_REG_TH_003, TC_REG_TH_004, TC_REG_TH_005, TC_REG_TH_006, TC_REG_DM_001, TC_REG_DM_002, TC_REG_API_001, TC_REG_API_008 | Đủ |
| BR-05 | TH0 – có yêu cầu Mở TK hoặc NĐTCN đang xử lý: hiện pop-up I01, không tạo yêu c… | 7 | TC_REG_UI_005, TC_REG_BTN_005, TC_REG_TH_005, TC_REG_DONG_004, TC_REG_DONG_005, TC_REG_ST_002, TC_REG_API_003 | Đủ |
| BR-06 | Lúc bấm R1 trả TH1 (trạng thái đã đủ): không hiện pop-up, ẩn button và tải lại… | 4 | TC_REG_BTN_001, TC_REG_ST_001, TC_REG_ST_004, TC_REG_API_002 | Đủ |
| BR-07 | Pop-up consent C01: icon tài liệu, tiêu đề, nội dung, tickbox mặc định chưa ti… | 3 | TC_REG_UI_002, TC_REG_UI_003, TC_REG_DONG_003 | Đủ |
| BR-08 | Biểu mẫu theo trường hợp: TH2 → NĐTCKCN + GDTPRL; TH4, TH5 → NĐTCKCN. Tên: "Bi… | 6 | TC_REG_UI_002, TC_REG_UI_003, TC_REG_TH_001, TC_REG_TH_002, TC_REG_TH_003, TC_REG_ST_003 | Đủ |
| BR-09 | Phải tick mới bấm được "Xác nhận": tick → enable; bỏ tick → disable | 5 | TC_REG_C01_001, TC_REG_C01_002, TC_REG_C01_003, TC_REG_BM_004, TC_REG_BM_005 | Đủ |
| BR-10 | Bấm "Xác nhận" → chuyển SBOND.REG.APP.02 kèm caseCode, danh sách biểu mẫu + ve… | 4 | TC_REG_C01_003, TC_REG_C01_004, TC_REG_C01_005, TC_REG_C01_006 | Đủ |
| BR-11 | Bấm tên biểu mẫu → màn "Mẫu biểu liên quan" (R2): 2 biểu mẫu → header "Mẫu biể… | 10 | TC_REG_UI_006, TC_REG_UI_007, TC_REG_BM_001, TC_REG_BM_002, TC_REG_BM_003, TC_REG_BM_004, TC_REG_BM_005, TC_REG_BM_006, TC_REG_BM_007, TC_REG_LOI_004 | Đủ |
| BR-12 | TH3 – pop-up C02 (icon ví + chấm than, tiêu đề, nội dung, "Đăng ký", "Đóng"). … | 5 | TC_REG_UI_004, TC_REG_TH_004, TC_REG_C02_001, TC_REG_C02_002, TC_REG_API_004 | Đủ |
| BR-13 | "Đóng" / "Quay lại" / X → đóng pop-up, không gọi API, KH ở lại màn hiện tại, k… | 5 | TC_REG_C02_002, TC_REG_DONG_001, TC_REG_DONG_002, TC_REG_DONG_003, TC_REG_DONG_004 | Đủ |
| BR-14 | Lỗi R1 / R2 / hết phiên → popup lỗi chuẩn SHSmart (AUTH_001 / BND-901 / BND-99… | 7 | TC_REG_LOI_001, TC_REG_LOI_002, TC_REG_LOI_003, TC_REG_LOI_004, TC_REG_LOI_005, TC_REG_LOI_006, TC_REG_API_005 | Đủ |
| BR-15 | Điểm vào (3)(4): button "Đặt mua" ở Danh sách chào bán và Chi tiết TP cũng kíc… | 3 | TC_REG_DM_001, TC_REG_DM_002, TC_REG_DM_003 | Đủ |
| BR-16 | Ghi 5 sự kiện tracking: REG.OPEN.SERVICE, REG.OPEN.BOND, REG.OPEN.ORDER, REG.F… | 3 | TC_REG_EVT_001, TC_REG_EVT_002, TC_REG_EVT_003 | Đủ |
| BR-17 | API R1 GET /api/v1/bond/app/registration/status: tài khoản lấy từ token; trả s… | 7 | TC_REG_BMT_001, TC_REG_API_001, TC_REG_API_002, TC_REG_API_003, TC_REG_API_004, TC_REG_API_005, TC_REG_API_008 | Đủ |
| BR-18 | API R2 GET /api/v1/bond/app/registration/forms?formCode=…: trả forms[] {formCo… | 5 | TC_REG_BM_001, TC_REG_BM_007, TC_REG_BMT_002, TC_REG_API_006, TC_REG_API_007 | Đủ |

### Checklist
| Tiêu chí | Kết quả | Ghi chú |
|---|---|---|
| Mọi BR đều có TC | Đạt | 18/18 BR |
| Mỗi cột decision table có TC | Đạt | TH0–TH5 + ngoài ma trận (API_008) |
| State transition có cả chuyển không hợp lệ | Đạt | C01_003 (Xác nhận khi chưa tick), ST_001–004 |
| Luồng chính / phụ / lỗi | Đạt | C01_004 · C02_001, TH_005, DM_* · LOI_*, ST_* |
| Có case bảo mật | Đạt | BMT_001–002, API_005 |
| 1 TC = 1 mục tiêu, ID không trùng | Đạt | 65 ID duy nhất |
| Test data cụ thể | Đạt | TK-TH0…TH5, TK-X, tên BM, formCode lấy từ R1 |
| Negative kiểm cả báo lỗi và không thực hiện hành động | Đạt | Có dòng 'không có request mới' / 'Portal: không có yêu cầu mới' / 'không hiện C01' |
| Message đúng nguyên văn SRS | Đạt | C01, C02, I01, lỗi chuẩn lấy từ mục 2.2, 2.3, 6; chỗ SRS mâu thuẫn có [GĐ] |
| Sắp xếp UI → Positive → … → Security | Đạt | Theo nhóm; trong nhóm Positive trước |

### Sửa / bổ sung sau review
- Bổ sung B5: TC_REG_BM_007, TC_REG_LOI_006, TC_REG_API_008 (thiếu so sánh version R1–R2, thiếu R1 lỗi lúc tải màn, thiếu cột "ngoài ma trận" của decision table).
- Bỏ: TC "bấm X ở C02" vì mục 2.3 không có nút X trên C02 (chỉ "Đăng ký" / "Đóng").

### Thống kê
| Chỉ số | Giá trị | Mục tiêu |
|---|---|---|
| Tổng TC | 65 | — |
| High / Medium / Low | 22 (34%) / 28 (43%) / 15 (23%) | ≈ 25 / 50 / 25 |
| Positive : Không-positive | 25 : 40 (38% : 62%) | ≈ 30 : 70 |
| Theo Type | Negative 26 · Positive 25 · UI 7 · Integration 4 · Security 3 | — |
| BR được phủ | 18/18 (100%) | 100% |
| Q&A mở | 17 (Blocker 0 · Major 8 · Minor 9) | Blocker = 0 |
| TC có [GĐ] | 24 | — |
| Ghi chú | Positive 38% (cao hơn mục tiêu 30%) vì mỗi trường hợp của ma trận TH0–TH5 là 1 luồng đúng cần chứng minh riêng | — |

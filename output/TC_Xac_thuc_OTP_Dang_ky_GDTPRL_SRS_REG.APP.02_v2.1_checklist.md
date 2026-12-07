# SBOND.REG.APP.02 – Xác thực OTP và ghi nhận yêu cầu đăng ký GDTPRL (App) – Test checklist v2.1

Nguồn: SRS SBOND.REG.APP.02 (export Confluence 05/12/2026) + Figma trong SRS  
Người viết: Nguyễn Sỹ Hà · Ngày: 06/12/2026 · Phiên bản: v2.1 (checklist; v2.1: hạng mục viết dạng "Kiểm tra + vấn đề cần kiểm tra")  
Thay đổi so với v1: bỏ case API / sửa request (Postman, Proxyman); gộp case cùng mục tiêu; mỗi dòng = 1 điểm kiểm tra kèm điều kiện và kết quả cần thấy.  
Ký hiệu: TT mở TK = Trạng thái yêu cầu mở tiểu khoản; TT NĐTCN = Trạng thái yêu cầu NĐTCN; Portal = SBOND.BO.REG_LIST; [GĐ] = giả định chờ Q-xx (giữ mã Q của v1).

**Phạm vi:** màn OTP, gửi yêu cầu, pop-up kết quả, luồng TH3, Case 2/3, Flex mở sub, gửi lặp, lỗi phiên/mạng; kiểm dữ liệu qua Portal và Flex.  
**Ngoài phạm vi:** API R4 (sửa header/body), tracking, pop-up consent/C02 (đã có ở REG.APP.01), bản Web.

## Checklist (40 mục · High 15 · Medium 17 · Low 8)

| # | Nhóm | Hạng mục kiểm tra (điều kiện) | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 1 | Giao diện | **Kiểm tra giao diện màn "Mã xác thực OTP" khi vừa mở**<br>_TK-C1, vừa bấm "Xác nhận" ở pop-up consent_ | Tiêu đề "Mã xác thực OTP"; dòng "Vui lòng lưu mã OTP bên dưới để xác nhận"; bộ đếm 00:30 đếm lùi + icon gửi lại; 4 ô OTP trống; nút "Xác nhận" disable | Low | BR-02 · [GĐ] 4 ô, 30s – Q-01 |
| 2 | Giao diện | **Kiểm tra giao diện pop-up S01 khi gửi yêu cầu thành công**<br>_Gửi yêu cầu thành công (mục 16)_ | Icon tích xanh, nút X; tiêu đề "Gửi yêu cầu thành công"; nội dung "Yêu cầu đăng ký giao dịch trái phiếu của Quý khách đã được ghi nhận và đang chờ xử lý. Liên hệ CSKH để được hỗ trợ về giao dịch Trái phiếu SH Bond"; nút "Liên hệ CSKH" | Low | BR-15 |
| 3 | Giao diện | **Kiểm tra giao diện pop-up E01 khi gửi yêu cầu thất bại**<br>_Flex từ chối mở sub (mục 34)_ | Icon X đỏ, nút X; tiêu đề "Gửi yêu cầu thất bại"; nội dung "Yêu cầu đăng ký giao dịch trái phiếu của Quý khách chưa được ghi nhận. Vui lòng thử lại sau giây lát hoặc Liên hệ CSKH để được hỗ trợ về giao dịch Trái phiếu SH Bond."; nút "Liên hệ CSKH" | Low | BR-14 |
| 4 | Giao diện | **Kiểm tra giao diện pop-up E02 khi trạng thái tài khoản không khớp**<br>_Case 3 (mục 32)_ | Tiêu đề "Gửi yêu cầu thất bại"; nội dung "Trạng thái tài khoản không khớp yêu cầu, vui lòng thử lại"; nút "Đóng" | Low | BR-10 · [GĐ] tiêu đề – Q-14 |
| 5 | Giao diện | **Kiểm tra giao diện pop-up S02 khi đăng ký tiểu khoản 88 thành công**<br>_TK-TH3 bấm "Đăng ký" (mục 28)_ | Tiêu đề "Gửi yêu cầu thành công"; nội dung "Đăng ký tiểu khoản 88 thành công."; nút "Đóng" | Low | BR-16 |
| 6 | Màn OTP | **Kiểm tra bấm "Xác nhận" ở pop-up consent khi đã tick đồng ý**<br>_TK-C1, đã tick đồng ý biểu mẫu_ | Nút khóa ngay khi bấm; KH nhận 1 OTP; mở màn OTP | High | BR-01 |
| 7 | Màn OTP | **Kiểm tra nút "Xác nhận" khi nhập thiếu / đủ số OTP**<br>_Nhập 3 số (123), sau đó nhập đủ 4 số_ | 3 số: "Xác nhận" disable, bấm không có phản hồi · 4 số: "Xác nhận" enable | Medium | BR-02 · [GĐ] Q-01 |
| 8 | Màn OTP | **Kiểm tra ô OTP khi nhập chữ hoặc ký tự đặc biệt**<br>_Nhập "a", "@", dán "12ab"_ | Ô OTP không nhận ký tự khác số; "Xác nhận" vẫn disable | Low | BR-02 · [GĐ] Q-01 |
| 9 | Màn OTP | **Kiểm tra gửi lại OTP khi bộ đếm còn giờ và khi về 00:00**<br>_Bấm gửi lại khi bộ đếm còn giờ, rồi bấm lại khi về 00:00_ | Còn giờ: không gửi OTP · 00:00: nhận OTP mới, bộ đếm đặt lại 00:30 | Medium | BR-03 |
| 10 | Màn OTP | **Kiểm tra xác thực khi nhập OTP cũ sau khi đã gửi lại**<br>_Nhập OTP lần 1 sau khi nhận OTP lần 2_ | Báo lỗi OTP-001, ở lại màn OTP; Portal không có yêu cầu mới | Medium | BR-05 · [GĐ] Q-01 |
| 11 | Màn OTP | **Kiểm tra xác thực khi nhập sai OTP**<br>_OTP = 0000_ | Báo lỗi OTP-001, ở lại màn, nhập lại được; Portal không có yêu cầu mới; tài khoản không được mở sub | High | BR-05, BR-20 |
| 12 | Màn OTP | **Kiểm tra xác thực khi OTP đã hết hạn**<br>_Chờ quá thời gian hiệu lực rồi nhập OTP đã nhận_ | Báo lỗi OTP-002, ở lại màn; Portal không có yêu cầu mới | High | BR-05 · [GĐ] Q-01 |
| 13 | Màn OTP | **Kiểm tra xác thực khi nhập sai OTP vượt số lần cho phép**<br>_Nhập 0000 liên tục đến khi vượt ngưỡng_ | Lần vượt ngưỡng: báo lỗi OTP-003, đóng màn OTP, về màn trước; Portal không có yêu cầu mới | High | BR-05 · [GĐ] Q-01, Q-16 |
| 14 | Màn OTP | **Kiểm tra gửi lại OTP khi vượt số lần cho phép**<br>_Gửi lại mỗi khi hết giờ đến khi vượt ngưỡng_ | Báo lỗi OTP-003, đóng màn OTP, không gửi thêm OTP | Medium | BR-03 · [GĐ] Q-01 |
| 15 | Màn OTP | **Kiểm tra thoát màn OTP khi chưa xác thực**<br>_Bấm Back / vuốt back iOS / phím back Android_ | Về màn trước; Portal không có yêu cầu mới | Medium | BR-05 · [GĐ] Q-16 |
| 16 | Gửi yêu cầu | **Kiểm tra gửi yêu cầu khi KH đăng ký lần đầu, thiếu sub86 + sub88 + NĐTCN**<br>_TK-C1, nhập OTP hợp lệ_ | Pop-up S01 · Portal: 1 yêu cầu mới gồm 3 hạng mục (mở sub86, mở sub88, NĐTCN); TT mở TK = Hoàn thành; TT NĐTCN = Đang xử lý; lưu 2 biểu mẫu kèm version + PDF; kênh APP, điểm vào SERVICE; có Thời gian ghi nhận · Flex: có sub86, sub88, số tiểu khoản khớp Portal | High | BR-08, BR-11, BR-12, BR-13, BR-15, BR-19, BR-20 |
| 17 | Gửi yêu cầu | **Kiểm tra gửi yêu cầu khi KH chỉ thiếu NĐTCN**<br>_TK-TH4 (đã có sub86, sub88)_ | Pop-up S01 · Portal: chỉ hạng mục NĐTCN; TT mở TK trống; TT NĐTCN = Đang xử lý · Không mở thêm sub nào | High | BR-11, BR-12 |
| 18 | Gửi yêu cầu | **Kiểm tra gửi yêu cầu khi KH đã có sub86, thiếu sub88 + NĐTCN**<br>_TK-TH5_ | Pop-up S01 · Chỉ mở sub88, số sub86 cũ giữ nguyên · Portal: hạng mục sub88 + NĐTCN; TT mở TK = Hoàn thành; TT NĐTCN = Đang xử lý | High | BR-11, BR-13 |
| 19 | Gửi yêu cầu | **Kiểm tra gửi yêu cầu lần 2 khi các yêu cầu cũ đều đã kết thúc**<br>_TK-C2 (yêu cầu cũ Thất bại/Từ chối/Hoàn thành, không có Đang xử lý)_ | Pop-up S01 (không hiện I01) · Portal: có yêu cầu mới; yêu cầu cũ giữ nguyên trạng thái | High | BR-09 |
| 20 | Gửi yêu cầu | **Kiểm tra điểm vào được ghi nhận khi đăng ký từ SH Bond**<br>_Vào SH Bond › Danh sách chào bán › "Đăng ký giao dịch" rồi đi hết luồng_ | Pop-up S01 · Portal: điểm vào = BOND | Medium | BR-04, BR-19 |
| 21 | Gửi yêu cầu | **Kiểm tra nội dung file PDF biểu mẫu đã lưu**<br>_Mở 2 file PDF của yêu cầu ở mục 16 trên Portal_ | PDF điền đúng họ tên, Số TKCK, số giấy tờ của KH; version trên PDF khớp version consent; không sửa được nội dung | High | BR-12, BR-19 |
| 22 | Gửi yêu cầu | **Kiểm tra consent đã lưu khi biểu mẫu ra version mới**<br>_Sau mục 16, BO cập nhật version mới cho biểu mẫu_ | Yêu cầu cũ vẫn giữ version và PDF cũ; Portal không có chức năng sửa/xóa consent | Medium | BR-19 |
| 23 | Gửi yêu cầu | **Kiểm tra định dạng và tính duy nhất của mã yêu cầu**<br>_So sánh mã của 2 yêu cầu tạo cùng ngày (mục 16, 19)_ | Dạng DK + yyMMdd + STT (VD DK261206…); 2 mã khác nhau, STT tăng dần | Low | BR-19 · [GĐ] Q-18 |
| 24 | Gửi yêu cầu | **Kiểm tra đóng pop-up S01 và bấm đăng ký lại**<br>_Bấm X trên S01, sau đó bấm lại "Đăng ký giao dịch Trái phiếu"_ | Màn trước được tải lại; bấm đăng ký lại → hiện I01 "Yêu cầu đang được xử lý", không mở pop-up consent | Medium | BR-15, BR-09 |
| 25 | Gửi yêu cầu | **Kiểm tra nút "Liên hệ CSKH" trên pop-up kết quả**<br>_Bấm trên pop-up S01 hoặc E01_ | Mở trình quay số với hotline CSKH theo cấu hình SH Smart | Low | BR-15 · [GĐ] Q-15 |
| 26 | Gửi yêu cầu | **Kiểm tra KH nhận noti + email sau khi gửi thành công**<br>_Sau mục 16, mở thông báo App và hộp thư_ | Nhận 1 noti App và 1 email về yêu cầu đăng ký GDTPRL | Medium | BR-17 · [GĐ] nội dung – Q-10 |
| 27 | Gửi yêu cầu | **Kiểm tra kết quả gửi yêu cầu khi dịch vụ noti/email bị lỗi**<br>_Nhờ BE tắt dịch vụ noti; gửi yêu cầu bằng TK-C1_ | Vẫn hiện S01; Portal vẫn có yêu cầu đúng trạng thái; không nhận noti/email | Medium | BR-17 |
| 28 | TH3 – mở sub88 (không OTP) | **Kiểm tra bấm "Đăng ký" ở pop-up "Đăng ký tiểu khoản" (TH3, không OTP)**<br>_TK-TH3 (có sub86, là NĐTCN, thiếu sub88)_ | Không hiện màn OTP; hiện S02 · Flex: có sub88 · Portal: hạng mục mở sub88; TT mở TK = Hoàn thành; TT NĐTCN trống; không có consent | High | BR-16, BR-13 |
| 29 | TH3 – mở sub88 (không OTP) | **Kiểm tra đóng pop-up S02**<br>_Bấm "Đóng" sau mục 28_ | Màn trước tải lại; button "Đăng ký giao dịch Trái phiếu" bị ẩn (KH đã đủ điều kiện) | Medium | BR-16 |
| 30 | TH3 – mở sub88 (không OTP) | **Kiểm tra luồng TH3 khi Flex từ chối mở sub88**<br>_TK-TH3, Flex cấu hình từ chối_ | Hiện E01 · Portal: TT mở TK = Từ chối, có lý do · Flex không có sub88 | Medium | BR-16, BR-14 · [GĐ] Q-08 |
| 31 | Yêu cầu trùng / lệch trạng thái | **Kiểm tra xác thực OTP khi đang có yêu cầu Đang xử lý (Case 2)**<br>_1 tài khoản TK-C1, 2 máy cùng ở màn OTP; máy B gửi thành công trước, máy A nhập OTP sau_ | Máy A hiện I01 "Yêu cầu đang được xử lý" · Portal: thêm 1 yêu cầu Thất bại (lý do Case 2); chỉ 1 yêu cầu Đang xử lý · Sub không bị mở lần 2 | High | BR-09 · [GĐ] Q-02, Q-03 |
| 32 | Yêu cầu trùng / lệch trạng thái | **Kiểm tra xác thực OTP khi tài khoản đổi trạng thái trong lúc chờ OTP (Case 3)**<br>_TK-C1 đang ở màn OTP; BO mở sub86 offline; sau đó nhập OTP hợp lệ_ | Hiện E02 · Portal: yêu cầu Thất bại (lý do Case 3) · sub88 không được mở | High | BR-08, BR-10 · [GĐ] Q-03, Q-17 |
| 33 | Yêu cầu trùng / lệch trạng thái | **Kiểm tra đóng pop-up E02 và bấm đăng ký lại**<br>_Bấm "Đóng" sau mục 32, rồi bấm lại "Đăng ký giao dịch Trái phiếu"_ | Màn tải lại; pop-up consent chỉ còn 1 biểu mẫu NĐTCKCN (TK đã có sub86) | Medium | BR-10 |
| 34 | Mở sub trên Flex | **Kiểm tra kết quả khi Flex từ chối mở sub86**<br>_TK-FLEX (từ chối sub86)_ | Hiện E01 · Portal: TT mở TK = Từ chối, lý do = mã lỗi Flex; TT NĐTCN = Đang xử lý; consent + PDF vẫn lưu · Không mở sub88 · Không có noti/email thành công | High | BR-14, BR-12 · [GĐ] Q-06, Q-20 |
| 35 | Mở sub trên Flex | **Kiểm tra kết quả khi mở được sub86 nhưng Flex từ chối sub88**<br>_TK-FLEX (chỉ từ chối sub88)_ | Hiện E01 · Flex: có sub86, không có sub88 · Portal: TT mở TK = Từ chối; ghi kết quả từng sub | High | BR-13, BR-14 · [GĐ] Q-06 |
| 36 | Mở sub trên Flex | **Kiểm tra kết quả khi Flex không phản hồi lúc mở sub**<br>_TK-FLEX, Flex stub trả timeout_ | Hiện E01 · Portal: TT mở TK = Từ chối; consent đã lưu; TT NĐTCN = Đang xử lý | Medium | BR-14 · [GĐ] Q-12 |
| 37 | Mở sub trên Flex | **Kiểm tra đăng ký lại sau khi mở sub bị Từ chối**<br>_Tài khoản ở mục 34, Flex đã gỡ cấu hình từ chối; bấm "Đăng ký giao dịch Trái phiếu"_ | Hiện I01 (NĐTCN của yêu cầu trước còn Đang xử lý); không mở pop-up consent | Medium | BR-09, BR-14 · [GĐ] Q-07 |
| 38 | Gửi lặp / lỗi | **Kiểm tra bấm "Xác nhận" ở màn OTP 2 lần liên tiếp**<br>_TK-C1, OTP hợp lệ, bấm thật nhanh_ | Nút khóa + loading sau lần bấm đầu; chỉ 1 pop-up kết quả; Portal chỉ 1 yêu cầu | High | BR-06, BR-18 |
| 39 | Gửi lặp / lỗi | **Kiểm tra xác thực OTP khi phiên đăng nhập hết hạn**<br>_Đăng nhập tài khoản ở máy khác để hủy phiên, rồi bấm "Xác nhận"_ | Popup lỗi chuẩn SHSmart (AUTH_001), yêu cầu đăng nhập lại; Portal không có yêu cầu mới | Medium | BR-21 |
| 40 | Gửi lặp / lỗi | **Kiểm tra xác thực OTP khi mất mạng**<br>_Tắt Wi-Fi + 4G rồi bấm_ | Popup lỗi kết nối chuẩn; ở lại màn OTP; bật mạng lại: Portal không có yêu cầu mới | Medium | BR-21 |

## Dữ liệu chuẩn bị
| Mã | Điều kiện | Dùng cho |
|---|---|---|
| TK-C1 | Chưa sub86, chưa sub88, chưa NĐTCN; chưa từng có yêu cầu đăng ký. Mỗi lần gửi thành công tài khoản không dùng lại được → chuẩn bị ≥ 6 TK (hoặc nhờ BO đóng yêu cầu + gỡ sub) | Mục 1, 2, 4, 6–16, 20–27, 31–33, 38–40 |
| TK-C2 | Như TK-C1 nhưng đã có yêu cầu cũ, tất cả đã kết thúc (không có Đang xử lý) | Mục 19 |
| TK-TH3 | Có sub86, là NĐTCN, chưa sub88 | Mục 5, 28–30 |
| TK-TH4 | Có sub86, sub88, chưa NĐTCN | Mục 17 |
| TK-TH5 | Có sub86, chưa sub88, chưa NĐTCN | Mục 18 |
| TK-FLEX | Như TK-C1; nhờ team Flex cấu hình từ chối mở sub86 / chỉ sub88 / timeout | Mục 3, 34–37 |
| Thiết bị | 2 máy (iOS + Android) đăng nhập cùng 1 tài khoản | Mục 31 |
| OTP | OTP hợp lệ = mã nhận được; OTP sai = 0000; 3 số = 123 | Màn OTP |
| Quyền | Xem Portal SBOND.BO.REG_LIST (tìm theo Số TKCK); BO/Flex UAT để mở sub offline, cập nhật biểu mẫu | Kiểm dữ liệu |

## Câu hỏi còn mở (14)
| Q ID | Câu hỏi | Mức | Đang giả định |
|---|---|---|---|
| Q-01 | OTP: bao nhiêu ký tự (Figma 4 ô, SRS ghi "theo OTP service")? Thời gian hiệu lực, thời gian đếm gửi lại (Figma 00:30), số lần nhập sai / gửi lại tối đa? Nội dung lỗi OTP-001/002/003? | Major | 4 số; đếm 30 giây; số lần và message theo ORDER.APP.05 (dùng chung) |
| Q-02 | V04 (Case 2, BND-241) và V08 (BND-244, "Không có yêu cầu mở sub đang xử lý cho cùng TKCK") đều ra pop-up I01. Khi nào trả mã nào? (bảng mục 5 còn trùng STT 7) | Major | BND-241 khi đã có yêu cầu lưu trên DB; BND-244 khi 2 request song song cùng TKCK |
| Q-03 | Khi vi phạm Case 2/3: bước 4 ghi lưu "consent KH đã gửi", Post-Condition ghi "qua kiểm tra: consent + biểu mẫu luôn được lưu". Yêu cầu Thất bại có lưu consents[] và PDF không? | Major | Lưu formCode + version KH gửi; không sinh PDF |
| Q-06 | Mở sub một phần: sub86 thành công, sub88 lỗi → sub86 giữ hay hủy? sub86 lỗi thì có gọi tiếp sub88 không? | Major | sub86 đã mở giữ nguyên; sub86 lỗi → dừng, không gọi sub88 |
| Q-07 | Sau khi Flex từ chối: TT NĐTCN vẫn Đang xử lý → lần đăng ký sau bị Case 2 (I01). KH mở lại sub bằng cách nào? Nội dung E01 "chưa được ghi nhận" mâu thuẫn với việc consent đã lưu | Major | Làm đúng SRS: lần sau ra I01; text E01 giữ nguyên |
| Q-08 | TH3 không OTP: có áp dụng Case 2/3 không? Flex lỗi hiện pop-up nào? BE dựa vào đâu để bỏ qua x-otp – caseCode do App gửi hay BE tự tính? | Major | BE tự tính case; chỉ bỏ OTP khi BE tính ra TH3 và requestedItems = [OPEN_SUB88]; Flex lỗi → E01 |
| Q-10 | Bước 8 tham chiếu "mục 6.2" cho nội dung noti/email theo hạng mục, nhưng SRS không có mục 6.2 | Major | Chỉ kiểm có nhận noti + email; nội dung đối chiếu khi có tài liệu |
| Q-12 | Flex timeout / không phản hồi: TT mở TK = Từ chối hay giữ Đang xử lý chờ đối soát? | Major | Coi là lỗi → Từ chối, E01 |
| Q-14 | Tiêu đề E02 còn ghi "(Dự thảo BA)". Chốt text? | Minor | "Gửi yêu cầu thất bại" |
| Q-15 | "Liên hệ CSKH" gọi hotline cấu hình chung (Q09) – số nào trên UAT? Gọi xong pop-up có đóng không? | Minor | Mở trình quay số với hotline cấu hình; pop-up vẫn mở |
| Q-16 | Màn OTP có nút Back / đóng không? Back hoặc OTP-003 đóng màn thì KH về đâu? | Minor | Về màn trước (Dịch vụ / DS chào bán), pop-up consent đã đóng |
| Q-17 | Case 3 đọc trạng thái từ "BE SHBond (SUB_OPEN mục 3)" (mục 1.1) hay "đọc lại Flex" (V05)? Bước 4 tham chiếu "mục 1.2" nhưng 3 case nằm ở mục 1.1 | Minor | Đọc realtime từ Flex qua SUB_OPEN |
| Q-18 | Định dạng requestId: STT bao nhiêu chữ số, reset theo ngày? | Minor | DK + yyMMdd + STT tăng dần, không trùng |
| Q-20 | Yêu cầu Thất bại (Case 2/3) hoặc Từ chối (Flex) có gửi noti/email không? | Minor | Không gửi |

## Truy vết BR → mục checklist
| BR | Mục | Ghi chú |
|---|---|---|
| BR-01 | 6 |  |
| BR-02 | 1, 7, 8 |  |
| BR-03 | 9, 14 |  |
| BR-04 | 20 |  |
| BR-05 | 10, 11, 12, 13, 15 |  |
| BR-06 | 38 |  |
| BR-07 | — | Chỉ test được bằng sửa request (V03) – đã bỏ theo yêu cầu |
| BR-08 | 16, 32 |  |
| BR-09 | 19, 24, 31, 37 |  |
| BR-10 | 4, 32, 33 |  |
| BR-11 | 16, 17, 18 |  |
| BR-12 | 16, 17, 21, 34 |  |
| BR-13 | 16, 18, 28, 35 |  |
| BR-14 | 3, 30, 34, 35, 36, 37 |  |
| BR-15 | 2, 16, 24, 25 |  |
| BR-16 | 5, 28, 29, 30 |  |
| BR-17 | 26, 27 |  |
| BR-18 | 38 |  |
| BR-19 | 16, 20, 21, 22, 23 |  |
| BR-20 | 11, 16 |  |
| BR-21 | 39, 40 |  |
| BR-22 | — | Sự kiện tracking/log BE – không test ở checklist |
| BR-23 | — | Bảo mật API R4 (thiếu x-otp, giả TH3, token) – đã bỏ theo yêu cầu |
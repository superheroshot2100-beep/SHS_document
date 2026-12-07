# SBOND.REG.APP.02 – Xác thực OTP và ghi nhận yêu cầu đăng ký GDTPRL (App) – Test design B1→B5

Nguồn: SRS SBOND.REG.APP.02 – Xác thực OTP và ghi nhận yêu cầu đăng ký GDTPRL (export Confluence 05/12/2026) + 2 ảnh trong SRS (Figma 5 màn, flowchart)
Người viết: Nguyễn Sỹ Hà · Ngày: 06/12/2026 · Lệnh: /FULL
Phiên bản: v1
Ký hiệu: [GĐ] = tạm giả định, chờ trả lời câu hỏi Q-xx; PC-xx = điều kiện có sẵn dùng chung; SOP-xx = thao tác dùng chung; S01/S02/E01/E02/I01 = mã pop-up theo mục 5 SRS; TT mở TK = Trạng thái yêu cầu ĐK mở tiểu khoản (subOpenStatus); TT NĐTCN = Trạng thái yêu cầu NĐTCN (proInvestorStatus).
Liên quan: màn trước là SBOND.REG.APP.01 (file `TC_Dang_ky_GDTPRL_SRS_REG.APP.01.md`); tài khoản TK-THx dùng lại định nghĩa của file đó.

## B1. Phân tích yêu cầu
### 1. Tổng quan
- Mục đích: sau pop-up consent (REG.APP.01), KH xác thực OTP → BE (R4) kiểm tra 3 case, tính lại hạng mục còn thiếu, lưu yêu cầu + consent + PDF biểu mẫu, mở sub86/sub88 còn thiếu qua Flex (SBOND.INT.FLEX.SUB_OPEN), gửi noti/email, trả pop-up kết quả. TH3 (chỉ thiếu sub88) gọi R4 **không OTP**.
- Người dùng: KH trên SH Smart App. Hệ thống: BE SHBond (R4, R1), OTP service dùng chung (như ORDER.APP.05), Flex, Noti/Email, Portal SBOND.BO.REG_LIST.
- Điểm vào: nút "Xác nhận" ở pop-up consent (TH2, TH4, TH5) · nút "Đăng ký" ở pop-up "Đăng ký tiểu khoản" (TH3).
- Kết quả: mỗi yêu cầu có **2 trạng thái độc lập** – TT mở TK (theo Flex) và TT NĐTCN (theo Vận hành). Mọi yêu cầu sau OTP hợp lệ (kể cả Thất bại/Từ chối) đều hiện trên Portal; OTP sai → không tạo yêu cầu.
- Viết tắt: sub86 = tiểu khoản TPRL; sub88 = tiểu khoản 88; NĐTCN = nhà đầu tư chứng khoán chuyên nghiệp; GDTPRL = giao dịch TPRL; R4 = API tạo yêu cầu đăng ký; R1 = API trạng thái đăng ký (REG.APP.01).

### 2. Feature
- Gửi OTP · Màn OTP (nhập, đếm giờ, gửi lại) · Xác thực OTP · Kiểm tra Case 1/2/3 · Tính hạng mục còn thiếu · Lưu yêu cầu + consent + PDF · Mở sub86/sub88 qua Flex · Pop-up kết quả S01/S02/E01/E02/I01 · Luồng TH3 không OTP · Noti/Email · Idempotency · Lỗi chuẩn · Sự kiện · API R4

### 3. Business Rule
| BR ID | Mô tả | Nguồn | Loại |
|---|---|---|---|
| BR-01 | Bấm "Xác nhận" ở pop-up consent → khóa nút, gọi API gửi OTP dùng chung, hiện màn "Mã xác thực OTP" | Luồng bước 1; mục 3 (OTP send) | Logic |
| BR-02 | Màn OTP: tiêu đề "Mã xác thực OTP"; ô nhập OTP theo OTP service (Figma 4 ô); bộ đếm mm:ss + gửi lại; nút "Xác nhận" chỉ enable khi nhập đủ OTP | Mục 2.1 | UI/Validation |
| BR-03 | Hết giờ đếm → cho gửi lại OTP; vượt số lần → OTP-003 | Mục 2.1; V01 | Validation |
| BR-04 | Bấm "Xác nhận" ở màn OTP → gọi R4 với header Authorization, X-Channel = MOBILE, X-Request-Id, Idempotency-Key (sinh 1 lần cho mỗi lần mở pop-up), x-otp; body caseCode, entryPoint, requestedItems[] (từ R1 lúc mở pop-up), forms[] {formCode, version}, agreed = true | Luồng bước 2; mục 3 – R4 | Tích hợp |
| BR-05 | OTP sai / hết hạn / vượt số lần → lỗi theo OTP service: OTP-001/002 ở lại màn OTP, OTP-003 đóng màn. Không tạo yêu cầu | Luồng bước 3; V01; Post-Condition | Validation |
| BR-06 | Không gửi lặp khi đang xử lý: khóa nút "Xác nhận" (V02, BND-230) | V02; mục 2.1 | Validation |
| BR-07 | R4 phải có đã tick đồng ý, đủ biểu mẫu + version; vi phạm → pop-up E01, BND-222 | V03 | Validation |
| BR-08 | Case 1 – KH chưa có yêu cầu nào: bỏ qua kiểm tra yêu cầu Đang xử lý, vẫn kiểm tra Case 3 | Mục 1.1 Case 1 | Logic |
| BR-09 | Case 2 – KH đã có ≥ 1 yêu cầu: nếu có yêu cầu TT mở TK hoặc TT NĐTCN = Đang xử lý → ghi yêu cầu, trạng thái áp dụng = Thất bại, pop-up I01, BND-241, không gọi Flex. V08: có yêu cầu mở sub đang xử lý cùng TKCK → I01, BND-244 | Mục 1.1 Case 2; bước 4; V04; V08; BIZ-REG-11 | Validation |
| BR-10 | Case 3 – mọi lần: BE đọc lại sub86, sub88, NĐTCN tại thời điểm OTP; tập dịch vụ đang thiếu phải = requestedItems[]. Không khớp → ghi yêu cầu, trạng thái áp dụng = Thất bại, pop-up E02, BND-242; đóng E02 → gọi lại R1 | Mục 1.1 Case 3; V05; mục 3 – R1 | Validation |
| BR-11 | Hạng mục yêu cầu chỉ gồm dịch vụ còn thiếu, BE tính lại sau OTP: OPEN_SUB86 (chưa sub86), OPEN_SUB88 (chưa sub88), CONSENT_PRO (chưa NĐTCN). Sub đã có không gọi mở | Mục 1.2; BIZ-REG-10; BIZ-REG-11 | Logic |
| BR-12 | Qua kiểm tra → lưu trong 1 transaction, trước khi mở sub: yêu cầu, consent từng biểu mẫu, PDF biểu mẫu đã điền thông tin KH (khóa nội dung). TT mở TK = Đang xử lý nếu có hạng mục mở sub (trống nếu không); TT NĐTCN = Đang xử lý nếu có consent NĐTCN (trống nếu không) | Luồng bước 5; mục 1.3; BIZ-REG-14; BIZ-REG-15 | Logic |
| BR-13 | Thiếu sub → gọi SUB_OPEN chỉ mở sub còn thiếu, thứ tự sub86 → sub88, ghi kết quả từng sub vào items[] (số tiểu khoản, refNo). Thành công tất cả → TT mở TK = Hoàn thành | Luồng bước 6; mục 1.3; BIZ-REG-14 | Tích hợp |
| BR-14 | Flex từ chối / lỗi ở bất kỳ sub nào → TT mở TK = Từ chối (lý do = mã lỗi Flex); consent, biểu mẫu, TT NĐTCN giữ nguyên Đang xử lý; trả BND-243 → pop-up E01 | Luồng bước 6; V06; BIZ-REG-14 | Tích hợp |
| BR-15 | TT mở TK khác Từ chối → pop-up S01 "Gửi yêu cầu thành công" (icon tích xanh, CTA "Liên hệ CSKH" + X); không đổi TT NĐTCN. Đóng pop-up → tải lại màn trước (R1). "Liên hệ CSKH" → gọi hotline CSKH | Luồng bước 7, 9; mục 2.2; mục 5 S01 | UI/Logic |
| BR-16 | TH3 – từ pop-up "Đăng ký tiểu khoản": R4 không OTP; thành công → pop-up S02 "Đăng ký tiểu khoản 88 thành công.", CTA "Đóng" | Description; Pre-Condition; mục 3 – R4; mục 5 S02 | Logic |
| BR-17 | Gửi noti + email theo hạng mục; gửi lỗi không chặn kết quả | Luồng bước 8 | Tích hợp |
| BR-18 | Idempotency: cùng Idempotency-Key → BE trả kết quả lần đầu (BND-230). Lỗi hệ thống / timeout → FE không tự gửi lại; KH bấm lại cùng key → nhận kết quả lần đầu | Luồng bước 10; BIZ-REG-12 | Logic |
| BR-19 | Dữ liệu yêu cầu: requestId (DK + yyMMdd + STT), custodyCd/fullName/idNo từ token, channel = APP, entryPoint (SERVICE/BOND), items[], consents[] (formCode, formName, version, thời điểm, PDF), otpRef (không lưu mã OTP), receivedAt, idempotencyKey. Consent không sửa sau khi lưu | Mục 1.3; BIZ-REG-13 | Dữ liệu |
| BR-20 | Mọi yêu cầu sau OTP hợp lệ (kể cả Thất bại/Từ chối) hiển thị trên SBOND.BO.REG_LIST, cột "Thời gian ghi nhận" = receivedAt; OTP sai → không có bản ghi | Post-Condition; mục 1.3 receivedAt | Tích hợp |
| BR-21 | Mọi API: phiên không hợp lệ / hệ thống lỗi → popup lỗi chuẩn SHSmart (AUTH_001, BND-901, BND-999) | V07 | Lỗi |
| BR-22 | Ghi 5 sự kiện: SBOND.REG.OTP.SEND, SBOND.REG.SUBMIT, SBOND.REG.SUB.OPEN, SBOND.REG.CONSENT.SAVED (trước khi mở sub), SBOND.REG.NOTIFY | Mục 6 | Tích hợp |
| BR-23 | R4 bảo mật: Authorization, Idempotency-Key bắt buộc; x-otp bắt buộc trừ TH3; thông tin KH lấy từ token | Mục 3 – R4; mục 1.3 | Bảo mật |

### 4. Field list
| Màn / API | Trường | Kiểu | Bắt buộc | Quy tắc | Khi lỗi |
|---|---|---|---|---|---|
| Màn OTP | Tiêu đề "Mã xác thực OTP" | Text | Y | Cố định | — |
| Màn OTP | Ô nhập OTP | OTP input | Y | Theo OTP service; Figma 4 ô; chỉ số [GĐ]; map header x-otp | OTP-001 / 002 / 003 |
| Màn OTP | Bộ đếm / Gửi lại | Text + icon | Y | mm:ss (Figma 00:30); hết giờ → cho gửi lại | Vượt số lần → OTP-003 |
| Màn OTP | Button "Xác nhận" | Button | Y | Enable khi nhập đủ OTP; khóa khi đang xử lý (V02) | — |
| Pop-up kết quả | Icon | Image | Y | Tích xanh (thành công) / X đỏ (thất bại) theo data.resultCode | — |
| Pop-up kết quả | Tiêu đề | Text | Y | "Gửi yêu cầu thành công" / "Gửi yêu cầu thất bại" | — |
| Pop-up kết quả | Nội dung | Text | Y | S01 / S02 / E01 / E02 (mục 5) | — |
| Pop-up kết quả | CTA | Button | Y | "Liên hệ CSKH" + X (S01, E01); "Đóng" (S02, E02) | — |
| R4 header | Idempotency-Key | String | Y | Sinh 1 lần / mỗi lần mở pop-up | [GĐ] lỗi 400 – Q-09 |
| R4 header | x-otp | String | Y (trừ TH3) | OTP KH nhập | OTP-001/002/003 |
| R4 body | caseCode | Enum | Y | TH2 / TH3 / TH4 / TH5 (từ R1) | — |
| R4 body | entryPoint | Enum | Y | SERVICE / BOND | — |
| R4 body | requestedItems[] | Array | Y | OPEN_SUB86, OPEN_SUB88, CONSENT_PRO; phải khớp dịch vụ đang thiếu | BND-242 |
| R4 body | forms[] {formCode, version} | Array | Y (trừ TH3) | Đủ biểu mẫu theo case, có version | BND-222 |
| R4 body | agreed | Boolean | Y | = true | BND-222 |

### 5. Q&A
Không có câu Blocker → /FULL chạy tiếp. Tổng 20 câu (Major 12 · Minor 8).

| Q ID | Câu hỏi | Lý do | Mức | Giả định đề xuất | TC liên quan |
|---|---|---|---|---|---|
| Q-01 | OTP: bao nhiêu ký tự (Figma 4 ô, SRS ghi "theo OTP service")? Thời gian hiệu lực, thời gian đếm gửi lại (Figma 00:30), số lần nhập sai / gửi lại tối đa? Nội dung lỗi OTP-001/002/003? | SRS chỉ tham chiếu OTP service, không có số liệu và message | Major | 4 số; đếm 30 giây; số lần và message theo ORDER.APP.05 (dùng chung) | TC_REG02_OTP_002–011 |
| Q-02 | V04 (Case 2, BND-241) và V08 (BND-244, "Không có yêu cầu mở sub đang xử lý cho cùng TKCK") đều ra pop-up I01. Khi nào trả mã nào? (bảng mục 5 còn trùng STT 7) | 2 quy tắc chồng nhau, cùng pop-up | Major | BND-241 khi đã có yêu cầu lưu trên DB; BND-244 khi 2 request song song cùng TKCK | TC_REG02_C2_001, C2_004 |
| Q-03 | Khi vi phạm Case 2/3: bước 4 ghi lưu "consent KH đã gửi", Post-Condition ghi "qua kiểm tra: consent + biểu mẫu luôn được lưu". Yêu cầu Thất bại có lưu consents[] và PDF không? | 2 mục mô tả khác nhau | Major | Lưu formCode + version KH gửi; không sinh PDF | TC_REG02_C2_002, C3_002 |
| Q-04 | V03 (BND-222) kiểm trước hay sau OTP? Vi phạm V03 có ghi nhận yêu cầu Thất bại và hiện trên Portal không? | V03 không nói có ghi yêu cầu; E01 ghi "chưa được ghi nhận" | Major | Kiểm sau OTP hợp lệ; không ghi yêu cầu | TC_REG02_VAL_001–005 |
| Q-05 | Biểu mẫu được BO cập nhật version mới trong lúc KH ở màn OTP: BE trả BND-222 hay chấp nhận version KH đã xem? | Rủi ro pháp lý version consent | Major | Trả BND-222 (E01), KH mở lại pop-up để xem version mới | TC_REG02_VAL_004 |
| Q-06 | Mở sub một phần: sub86 thành công, sub88 lỗi → sub86 giữ hay hủy? sub86 lỗi thì có gọi tiếp sub88 không? | Bước 6 chỉ nói TT mở TK = Từ chối | Major | sub86 đã mở giữ nguyên; sub86 lỗi → dừng, không gọi sub88 | TC_REG02_FLX_001, FLX_003 |
| Q-07 | Sau khi Flex từ chối: TT NĐTCN vẫn Đang xử lý → lần đăng ký sau bị Case 2 (I01). KH mở lại sub bằng cách nào? Nội dung E01 "chưa được ghi nhận" mâu thuẫn với việc consent đã lưu | Có thể khóa KH; text gây hiểu sai | Major | Làm đúng SRS: lần sau ra I01; text E01 giữ nguyên | TC_REG02_FLX_001, FLX_006 |
| Q-08 | TH3 không OTP: có áp dụng Case 2/3 không? Flex lỗi hiện pop-up nào? BE dựa vào đâu để bỏ qua x-otp – caseCode do App gửi hay BE tự tính? | Nếu tin caseCode từ App, client sửa request để ghi consent/mở sub86 không OTP | Major | BE tự tính case; chỉ bỏ OTP khi BE tính ra TH3 và requestedItems = [OPEN_SUB88]; Flex lỗi → E01 | TC_REG02_TH3_004, API_002 |
| Q-09 | R4 thiếu x-otp (không phải TH3) hoặc thiếu Idempotency-Key trả mã lỗi / HTTP status gì? | Mục 5 không có mã | Major | HTTP 400, không tạo yêu cầu | TC_REG02_API_001, API_003 |
| Q-10 | Bước 8 tham chiếu "mục 6.2" cho nội dung noti/email theo hạng mục, nhưng SRS không có mục 6.2 | Không kiểm được nội dung | Major | Chỉ kiểm có nhận noti + email; nội dung đối chiếu khi có tài liệu | TC_REG02_NOTI_001 |
| Q-11 | Timeout (bước 10): App hiện gì? Ở lại màn OTP với nút mở khóa? Bấm lại với OTP đã dùng thì BE có kiểm OTP lại không? | Bước 10 chỉ nói FE không tự gửi lại | Major | Popup lỗi chuẩn, ở lại màn OTP, nút mở khóa; bấm lại cùng key → BE trả kết quả lần đầu, không kiểm OTP lại | TC_REG02_IDEM_003 |
| Q-12 | Flex timeout / không phản hồi: TT mở TK = Từ chối hay giữ Đang xử lý chờ đối soát? | Bước 6 chỉ nói "từ chối / lỗi" | Major | Coi là lỗi → Từ chối, E01 | TC_REG02_FLX_004 |
| Q-13 | BND-230 là mã của response replay (HTTP 200, body như lần đầu) hay mã lỗi? Cùng key nhưng body khác thì sao? | V02 và BIZ-REG-12 dùng chung mã | Minor | HTTP 200, body giống lần đầu, kèm code BND-230; body khác vẫn trả kết quả lần đầu | TC_REG02_IDEM_002, IDEM_005 |
| Q-14 | Tiêu đề E02 còn ghi "(Dự thảo BA)". Chốt text? | Text chưa chốt | Minor | "Gửi yêu cầu thất bại" | TC_REG02_UI_004 |
| Q-15 | "Liên hệ CSKH" gọi hotline cấu hình chung (Q09) – số nào trên UAT? Gọi xong pop-up có đóng không? | Không có số liệu | Minor | Mở trình quay số với hotline cấu hình; pop-up vẫn mở | TC_REG02_POS_008 |
| Q-16 | Màn OTP có nút Back / đóng không? Back hoặc OTP-003 đóng màn thì KH về đâu? | Mục 2.1 không có | Minor | Về màn trước (Dịch vụ / DS chào bán), pop-up consent đã đóng | TC_REG02_OTP_010, OTP_012 |
| Q-17 | Case 3 đọc trạng thái từ "BE SHBond (SUB_OPEN mục 3)" (mục 1.1) hay "đọc lại Flex" (V05)? Bước 4 tham chiếu "mục 1.2" nhưng 3 case nằm ở mục 1.1 | Lệch tham chiếu | Minor | Đọc realtime từ Flex qua SUB_OPEN | TC_REG02_C3_001 |
| Q-18 | Định dạng requestId: STT bao nhiêu chữ số, reset theo ngày? | SRS chỉ ghi "VD" | Minor | DK + yyMMdd + STT tăng dần, không trùng | TC_REG02_DATA_001 |
| Q-19 | Mapping trạng thái hiển thị ↔ enum API: Đang xử lý = PROCESSING, Hoàn thành = COMPLETED, Thất bại = FAILED, Từ chối = REJECTED? | SRS chỉ liệt kê enum | Minor | Như câu hỏi | Tất cả TC kiểm trạng thái |
| Q-20 | Yêu cầu Thất bại (Case 2/3) hoặc Từ chối (Flex) có gửi noti/email không? | Bước 8 chỉ nằm trong nhánh thành công | Minor | Không gửi | TC_REG02_FLX_002 |

### 6. Rủi ro chính
1. Bỏ qua OTP: x-otp không bắt buộc với TH3 → nếu BE tin caseCode từ App, client sửa request để ghi consent NĐTCN / mở sub86 mà không xác thực (rủi ro pháp lý cao nhất).
2. Tạo trùng yêu cầu / mở trùng sub khi bấm 2 lần, timeout rồi bấm lại, hoặc 2 thiết bị cùng tài khoản (Idempotency, Case 2, V08).
3. Mở sub một phần (sub86 OK, sub88 lỗi): TT mở TK = Từ chối nhưng sub86 đã mở; TT NĐTCN vẫn Đang xử lý → KH bị chặn đăng ký lại (Q-06, Q-07).
4. Consent/PDF lưu sai version, sai thông tin KH hoặc sửa được sau khi lưu → hồ sơ pháp lý không đúng.
5. Trạng thái thay đổi giữa lúc mở pop-up và lúc nhập OTP (KH đăng ký offline) → mở thừa/thiếu hạng mục nếu Case 3 không chặn.

## B2. Chiến lược test
- **In-scope:** Gửi/gửi lại OTP; màn OTP; xác thực OTP; R4 (header, body, response); Case 1/2/3; V02, V03, V08; tính hạng mục; lưu yêu cầu + consent + PDF; mở sub86/sub88 qua Flex (thành công, từ chối, một phần, timeout); pop-up S01/S02/E01/E02/I01; luồng TH3 không OTP; noti/email; idempotency; lỗi chuẩn; bảo mật R4; sự kiện; kiểm dữ liệu trên Portal SBOND.BO.REG_LIST.
- **Out-of-scope:** Hiển thị button, ma trận caseCode và pop-up consent/C02 (đã có ở REG.APP.01); bản Web (REG.WEB.02); thao tác duyệt/cập nhật NĐTCN của Vận hành trên Portal; nội dung pháp lý trong PDF; nội dung noti/email (chờ Q-10); hiệu năng OTP service.
- **Loại test:** Chức năng, giao diện, API (Postman), tích hợp App – BE – OTP – Flex – Noti/Email – Portal, bảo mật cơ bản (bỏ OTP, IDOR, lưu OTP), đoán lỗi (bấm 2 lần, timeout, mất mạng, 2 thiết bị, đổi trạng thái giữa chừng).

| BR | Kỹ thuật chính | Kỹ thuật phụ | Priority | Số TC |
|---|---|---|---|---|
| BR-01 | UC | EG | High | 2 |
| BR-02 | BVA | EP | Medium | 4 |
| BR-03 | ST | BVA | Medium | 3 |
| BR-04 | UC | EG | High | 4 |
| BR-05 | EP | EG | High | 5 |
| BR-06 | EG | — | High | 2 |
| BR-07 | EP | EG | Medium | 5 |
| BR-08 | DT | — | High | 2 |
| BR-09 | DT | EG | High | 6 |
| BR-10 | DT | ST | High | 6 |
| BR-11 | DT | EP | High | 4 |
| BR-12 | ST | UC | High | 6 |
| BR-13 | UC | ST | High | 6 |
| BR-14 | ST | EG | High | 7 |
| BR-15 | UC | — | High | 4 |
| BR-16 | UC | EG | High | 6 |
| BR-17 | UC | EG | Medium | 2 |
| BR-18 | EG | UC | High | 3 |
| BR-19 | EP | — | High | 8 |
| BR-20 | UC | — | High | 6 |
| BR-21 | EG | — | Medium | 5 |
| BR-22 | UC | — | Low | 2 |
| BR-23 | EG | EP | High | 6 |

- **Môi trường:** UAT; 2 máy (iOS + Android) đăng nhập cùng tài khoản cho Case 2; Proxyman/Charles; Postman; quyền xem Portal SBOND.BO.REG_LIST + DB SHBond (bảng yêu cầu, consent, log OTP); tài khoản BO/Flex UAT để mở sub offline và cấu hình Flex từ chối; hộp thư email + app nhận noti của tài khoản test; tool xem sự kiện (log BE / Firebase).
- **Exit criteria:** Chạy hết TC High; không còn bug Critical/Major mở; Q-06, Q-07, Q-08, Q-11 đã có trả lời; 100% BR có TC Pass; không có TC bảo mật Fail.

### Dữ liệu cần có trên môi trường
**Lưu ý dữ liệu:** mỗi lần chạy luồng thành công, tài khoản chuyển sang có yêu cầu Đang xử lý (thành TH0) hoặc đủ điều kiện (TH1) → không chạy lại được. Chuẩn bị nhiều tài khoản cùng loại (đánh hậu tố a, b, c…) hoặc nhờ BO đóng yêu cầu + gỡ sub sau mỗi lần chạy.

| Mã | Điều kiện dữ liệu | Dùng cho |
|---|---|---|
| TK-C1 | Chưa sub86, chưa sub88, NĐTCN = Chưa; **chưa từng có yêu cầu nào** trên SHBond (Case 1, TH2). Cần ≥ 6 tài khoản | POS_001–003, C3_001, FLX_*, IDEM_* |
| TK-C2 | Như TK-C1 nhưng đã có ≥ 1 yêu cầu cũ, tất cả ở trạng thái kết thúc (Thất bại / Từ chối / Hoàn thành), không có Đang xử lý (Case 2 hợp lệ) | POS_006 |
| TK-TH3 | Có sub86, NĐTCN = Có; chưa sub88 | TH3_* |
| TK-TH4 | Có sub86, sub88; NĐTCN = Chưa | POS_004, C3_005 |
| TK-TH5 | Có sub86; chưa sub88; NĐTCN = Chưa | POS_005 |
| TK-PEND | Có 1 yêu cầu TT mở TK = Hoàn thành, TT NĐTCN = Đang xử lý (sau khi chạy POS_001) | C2_003, FLX_006 |
| TK-FLEX | Như TK-C1; Flex UAT cấu hình từ chối mở sub86 (hoặc chỉ sub88) cho tài khoản này – nhờ team Flex/stub | FLX_001–005 |
| TK-X | Tài khoản khác bất kỳ, đăng nhập được App UAT | API_005 |
| OTP | OTP hợp lệ = mã nhận qua kênh OTP của tài khoản (SMS/Smart OTP UAT). OTP sai = 0000 (khác mã nhận). OTP 3 số = 123 | OTP_* |
| Công cụ | Proxyman/Charles cài cert trên máy test; Postman; Portal SBOND.BO.REG_LIST; quyền đọc DB SHBond; BO/Flex UAT | Tất cả |

### Precondition / thao tác dùng chung
| Mã | Nội dung |
|---|---|
| PC-01 | KH đăng nhập SH Smart App (UAT) bằng tài khoản ở cột Test Data |
| PC-02 | PC-01 + đã bấm "Đăng ký giao dịch Trái phiếu" ở tab Dịch vụ, đang ở pop-up consent, đã tick đồng ý biểu mẫu |
| PC-03 | PC-02 + đã bấm "Xác nhận", đang ở màn "Mã xác thực OTP", đã nhận OTP |
| PC-04 | PC-01 (TK-TH3) + đã bấm "Đăng ký giao dịch Trái phiếu", đang ở pop-up "Đăng ký tiểu khoản để tiếp tục" |
| SOP-01 | Bật Proxyman, lọc "/registration" và API OTP để xem request/response |
| SOP-02 | Proxyman › Breakpoint / Map Local trên R4 để sửa request, trả lỗi hoặc giữ response |
| SOP-03 | Mở Portal SBOND.BO.REG_LIST, tìm theo Số TKCK, mở chi tiết yêu cầu mới nhất: hạng mục, TT mở TK, TT NĐTCN, lý do, consent, file PDF, Thời gian ghi nhận |
| SOP-04 | Postman gọi POST /api/v1/bond/app/registration, header: Authorization: Bearer <token>, X-Channel: MOBILE, X-Request-Id: <uuid mới>, Idempotency-Key: <uuid mới>, x-otp: <OTP lấy bằng API gửi OTP>; body mặc định theo request App bắt được ở SOP-01 |

## B3. Test condition
### EP / BVA
| Đối tượng | Hợp lệ | Không hợp lệ | Biên |
|---|---|---|---|
| OTP | 4 số đúng, còn hạn (TCO-BR02-1) | Sai (TCO-BR05-1), hết hạn (TCO-BR05-2), OTP cũ sau gửi lại (TCO-BR05-3), chữ / ký tự đặc biệt (TCO-BR02-3) | 3 số / 4 số (TCO-BR02-1, -2); số lần sai = max+1 (TCO-BR05-4) [GĐ Q-01] |
| Gửi lại OTP | Bộ đếm = 00:00 (TCO-BR03-1) | Bộ đếm > 00:00 (TCO-BR03-2) | Số lần gửi lại = max+1 (TCO-BR03-3) |
| forms[] / agreed (V03) | Đủ biểu mẫu, có version hiện hành, agreed = true (TCO-BR07-1) | Rỗng, thiếu version, thiếu 1 biểu mẫu, agreed = false, version cũ (TCO-BR07-2..6) | — |
| requestedItems[] (Case 3) | = dịch vụ đang thiếu (TCO-BR10-1) | Thiếu so với thực tế (TCO-BR10-2); thừa sub đã có (TCO-BR10-3) | — |
| entryPoint | SERVICE (TCO-BR19-1), BOND (TCO-BR19-2) | — | — |
| Header R4 | Đủ header | Thiếu x-otp (TCO-BR23-1), thiếu Idempotency-Key (TCO-BR23-2), không token (TCO-BR23-3) | — |

### Decision table – kiểm tra tại R4 (sau OTP hợp lệ)
| Điều kiện / Rule | R1 | R2 | R3 | R4 | R5 | R6 | R7 |
|---|---|---|---|---|---|---|---|
| V03 đủ biểu mẫu + version | N | Y | Y | Y | Y | Y | Y |
| Đã có yêu cầu trước (Case 2) | – | Y | Y | N | N | N | N |
| Có yêu cầu Đang xử lý | – | Y | N | – | – | – | – |
| Dịch vụ thiếu = requestedItems (Case 3) | – | – | Y | N | Y | Y | Y |
| Có hạng mục mở sub | – | – | Y | – | Y | Y | N |
| Flex mở tất cả sub OK | – | – | Y | – | Y | N | – |
| **Kết quả** | E01, BND-222 | I01, BND-241, Thất bại | S01 | E02, BND-242, Thất bại | S01, TT mở TK Hoàn thành | E01, BND-243, TT mở TK Từ chối | S01, TT mở TK trống |
| TC | VAL_001–005 | C2_001–003 | POS_006 | C3_001–005 | POS_001, POS_005 | FLX_001–004 | POS_004 |

### State transition – trạng thái yêu cầu (TT mở TK / TT NĐTCN)
| Từ \ Sự kiện | OTP hợp lệ, qua kiểm tra | Vi phạm Case 2/3 | Flex mở hết OK | Flex từ chối / lỗi | Vận hành xử lý NĐTCN |
|---|---|---|---|---|---|
| (chưa có) | TT mở TK = Đang xử lý (nếu có sub); TT NĐTCN = Đang xử lý (nếu có consent) | Thất bại (cả 2 trạng thái áp dụng) | ✖ | ✖ | ✖ |
| TT mở TK Đang xử lý | — | ✖ | Hoàn thành (POS_001) | Từ chối (FLX_001, FLX_003) | ✖ không đổi TT mở TK |
| TT NĐTCN Đang xử lý | — | ✖ | Không đổi (POS_001) | Không đổi (FLX_002) | Ngoài phạm vi (Portal) |
| Thất bại / Từ chối | ✖ không chuyển lại (tạo yêu cầu mới) | ✖ | ✖ | ✖ | ✖ |

### State transition – màn OTP
| Trạng thái \ Hành động | Nhập đủ | Bấm Xác nhận | Bộ đếm về 0 | Gửi lại | Sai quá số lần | Back |
|---|---|---|---|---|---|---|
| Chưa đủ OTP | Đủ OTP (OTP_003) | ✖ disable (OTP_002) | Cho gửi lại | ✖ khi còn giờ (OTP_005) | — | Thoát, không R4 (OTP_012) |
| Đủ OTP | — | Đang xử lý, khóa nút (IDEM_001) | Cho gửi lại | OTP mới (OTP_006) | — | Thoát (OTP_012) |
| Đang xử lý | — | ✖ không gửi lặp (IDEM_001) | — | — | — | — |
| Sai OTP | Nhập lại | Lỗi OTP-001 (OTP_008) | — | — | Đóng màn, OTP-003 (OTP_010) | — |

### Use case
- Luồng chính: consent → gửi OTP → nhập OTP → R4 → lưu consent + PDF → mở sub86, sub88 → noti/email → S01 → đóng → R1.
- Luồng phụ: TH4 (chỉ NĐTCN, không mở sub); TH5 (chỉ sub88 + NĐTCN); TH3 (không OTP, S02); Case 2 hợp lệ (yêu cầu cũ đã kết thúc); entryPoint BOND; Liên hệ CSKH.
- Luồng lỗi: OTP sai/hết hạn/vượt số lần; V03; Case 2 (I01); Case 3 (E02); Flex từ chối toàn phần/một phần/timeout (E01); noti lỗi; timeout R4; hết phiên; mất mạng.

### Error guessing áp dụng
- Bấm "Xác nhận" 2 lần · 2 request song song · timeout rồi bấm lại · gửi lại request cũ (replay) · cùng key khác body · 2 thiết bị cùng tài khoản · trạng thái đổi trong lúc chờ OTP · sửa request (bỏ x-otp, giả TH3, đổi custodyCd, đổi requestedItems) · OTP cũ sau gửi lại · Back giữa chừng · mất mạng · biểu mẫu đổi version giữa chừng.

## B4. Test case
Thứ tự: Giao diện → Màn OTP → Luồng chính → Luồng TH3 (không OTP) → Kiểm tra dữ liệu gửi (V03) → Case 2 – yêu cầu đang xử lý → Case 3 – khớp trạng thái → Mở sub trên Flex → Noti / Email → Idempotency / gửi lặp → Dữ liệu & consent → Lỗi hệ thống → Bảo mật & API → Sự kiện. Tổng 74 TC.


### Giao diện (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_UI_001 | BR-02 | Đăng ký GDTPRL OTP – Giao diện | Kiểm tra giao diện màn Mã xác thực OTP khi vừa mở | PC-03 | 1. Quan sát màn OTP | TK-C1 | - Tiêu đề "Mã xác thực OTP"<br>- Dòng "Vui lòng lưu mã OTP bên dưới để xác nhận"<br>- Bộ đếm dạng mm:ss bắt đầu 00:30, đếm lùi; icon gửi lại cạnh bộ đếm<br>- 4 ô nhập OTP trống<br>- Button "Xác nhận" disable | Low | UI | EG | Đối chiếu Figma; [GĐ] 4 ô, 30 giây – Q-01 |
| TC_REG02_UI_002 | BR-15 | Đăng ký GDTPRL OTP – Giao diện | Kiểm tra giao diện pop-up S01 khi gửi yêu cầu thành công | PC-03 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận"<br>3. Quan sát pop-up | TK-C1; OTP hợp lệ | - Icon tích xanh; nút X góc phải<br>- Tiêu đề "Gửi yêu cầu thành công"<br>- Nội dung "Yêu cầu đăng ký giao dịch trái phiếu của Quý khách đã được ghi nhận và đang chờ xử lý. Liên hệ CSKH để được hỗ trợ về giao dịch Trái phiếu SH Bond"<br>- Button "Liên hệ CSKH" | Low | UI | EG |  |
| TC_REG02_UI_003 | BR-14 | Đăng ký GDTPRL OTP – Giao diện | Kiểm tra giao diện pop-up E01 khi Flex từ chối mở sub | PC-03 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận"<br>3. Quan sát pop-up | TK-FLEX; OTP hợp lệ | - Icon X đỏ; nút X góc phải<br>- Tiêu đề "Gửi yêu cầu thất bại"<br>- Nội dung "Yêu cầu đăng ký giao dịch trái phiếu của Quý khách chưa được ghi nhận. Vui lòng thử lại sau giây lát hoặc Liên hệ CSKH để được hỗ trợ về giao dịch Trái phiếu SH Bond."<br>- Button "Liên hệ CSKH" | Low | UI | EG |  |
| TC_REG02_UI_004 | BR-10 | Đăng ký GDTPRL OTP – Giao diện | Kiểm tra giao diện pop-up E02 khi trạng thái tài khoản không khớp | Như TC_REG02_C3_001 đến bước nhập OTP | 1. Bấm "Xác nhận" ở màn OTP<br>2. Quan sát pop-up | TK-C1; sub86 đã được mở offline trong lúc ở màn OTP | - Tiêu đề "Gửi yêu cầu thất bại"<br>- Nội dung "Trạng thái tài khoản không khớp yêu cầu, vui lòng thử lại"<br>- Button "Đóng" | Low | UI | EG | [GĐ] tiêu đề – Q-14 |
| TC_REG02_UI_005 | BR-16 | Đăng ký GDTPRL OTP – Giao diện | Kiểm tra giao diện pop-up S02 khi đăng ký tiểu khoản 88 thành công | PC-04 | 1. Bấm "Đăng ký"<br>2. Quan sát pop-up | TK-TH3 | - Tiêu đề "Gửi yêu cầu thành công"<br>- Nội dung "Đăng ký tiểu khoản 88 thành công."<br>- Button "Đóng" | Low | UI | EG |  |

### Màn OTP (12 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_OTP_001 | BR-01 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra bấm Xác nhận ở pop-up consent khi đã tick đồng ý | PC-02; SOP-01 | 1. Bấm "Xác nhận" ở pop-up consent<br>2. Quan sát | TK-C1 | - Nút "Xác nhận" bị khóa ngay sau khi bấm<br>- Gọi API gửi OTP dùng chung đúng 1 lần<br>- Hiện màn "Mã xác thực OTP"; KH nhận OTP qua kênh OTP hiện tại<br>- Chưa gọi R4 | High | Positive | UC |  |
| TC_REG02_OTP_002 | BR-02 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra button Xác nhận khi nhập thiếu 1 số OTP | PC-03 | 1. Nhập 3 số vào ô OTP | OTP = 123 | - Button "Xác nhận" vẫn disable<br>- Bấm vào button không gọi R4 (Proxyman không có request) | Medium | Boundary | BVA | [GĐ] 4 số – Q-01 |
| TC_REG02_OTP_003 | BR-02 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra button Xác nhận khi nhập đủ 4 số OTP | PC-03 | 1. Nhập 4 số vào ô OTP | OTP hợp lệ (4 số) | - Button "Xác nhận" chuyển enable | Medium | Boundary | BVA | [GĐ] 4 số – Q-01 |
| TC_REG02_OTP_004 | BR-02 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra ô OTP khi nhập chữ và ký tự đặc biệt | PC-03 | 1. Nhập "a" vào ô OTP<br>2. Nhập "@" vào ô OTP<br>3. Dán chuỗi "12ab" | a; @; 12ab | - Ô OTP không nhận chữ, ký tự đặc biệt (bàn phím số hoặc bỏ ký tự không hợp lệ)<br>- Button "Xác nhận" disable | Low | Negative | EP | [GĐ] chỉ nhận số – Q-01 |
| TC_REG02_OTP_005 | BR-03 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra gửi lại OTP khi bộ đếm chưa hết giờ | PC-03 | 1. Khi bộ đếm còn > 00:00, bấm icon gửi lại | TK-C1 | - Không gọi API gửi OTP (Proxyman không có request mới)<br>- Bộ đếm tiếp tục đếm lùi | Medium | Negative | ST | [GĐ] 30 giây – Q-01 |
| TC_REG02_OTP_006 | BR-03 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra gửi lại OTP khi bộ đếm về 00:00 | PC-03; SOP-01 | 1. Chờ bộ đếm về 00:00<br>2. Bấm icon gửi lại | TK-C1 | - Gọi API gửi OTP 1 lần; KH nhận OTP mới<br>- Bộ đếm đặt lại 00:30 và đếm lùi | Medium | Positive | ST |  |
| TC_REG02_OTP_007 | BR-05 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra xác thực bằng OTP cũ sau khi đã gửi lại OTP mới | Đã chạy TC_REG02_OTP_006, ghi lại OTP lần 1 | 1. Nhập OTP lần 1<br>2. Bấm "Xác nhận" | OTP lần 1 (đã bị thay) | - Báo lỗi OTP-001 theo OTP service, ở lại màn OTP<br>- SOP-03: không có yêu cầu mới | Medium | Negative | EG | [GĐ] OTP cũ hết hiệu lực khi gửi lại – Q-01 |
| TC_REG02_OTP_008 | BR-05, BR-20 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra xác thực khi nhập sai OTP | PC-03 | 1. Nhập OTP sai<br>2. Bấm "Xác nhận"<br>3. Thực hiện SOP-03 | TK-C1; OTP = 0000 | - Báo lỗi OTP-001 theo OTP service; ở lại màn OTP, ô OTP cho nhập lại<br>- R4 không tạo yêu cầu: Portal không có bản ghi mới cho Số TKCK<br>- Flex không được gọi; tài khoản vẫn chưa có sub86, sub88 | High | Negative | EP | [GĐ] message – Q-01 |
| TC_REG02_OTP_009 | BR-05 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra xác thực khi OTP đã hết hạn | PC-03 | 1. Chờ quá thời gian hiệu lực OTP<br>2. Nhập OTP đã nhận<br>3. Bấm "Xác nhận" | TK-C1; OTP hợp lệ nhưng hết hạn | - Báo lỗi OTP-002; ở lại màn OTP<br>- SOP-03: không có yêu cầu mới | High | Negative | EP | [GĐ] thời gian hiệu lực – Q-01 |
| TC_REG02_OTP_010 | BR-05 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra xác thực khi nhập sai OTP vượt số lần cho phép | PC-03 | 1. Nhập OTP sai, bấm "Xác nhận"<br>2. Lặp lại đến khi vượt số lần cho phép | TK-C1; OTP = 0000 | - Lần vượt ngưỡng: báo lỗi OTP-003, đóng màn OTP, KH về màn trước<br>- SOP-03: không có yêu cầu mới | High | Negative | BVA | [GĐ] số lần, màn quay về – Q-01, Q-16 |
| TC_REG02_OTP_011 | BR-03 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra gửi lại OTP vượt số lần cho phép | PC-03 | 1. Gửi lại OTP mỗi khi bộ đếm về 00:00<br>2. Lặp lại đến khi vượt số lần gửi lại | TK-C1 | - Lần vượt ngưỡng: báo lỗi OTP-003, đóng màn OTP<br>- Không gửi thêm OTP | Medium | Negative | BVA | [GĐ] số lần – Q-01 |
| TC_REG02_OTP_012 | BR-05 | Đăng ký GDTPRL OTP – Màn OTP | Kiểm tra thoát màn OTP khi chưa xác thực | PC-03 | 1. Bấm Back trên màn OTP (hoặc vuốt back iOS / phím back Android)<br>2. Thực hiện SOP-03 | TK-C1 | - Thoát màn OTP về màn trước<br>- Không gọi R4; Portal không có yêu cầu mới | Medium | Negative | EG | [GĐ] Q-16 |

### Luồng chính (10 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_POS_001 | BR-08, BR-12, BR-13, BR-15 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra gửi yêu cầu khi KH đăng ký lần đầu, thiếu sub86, sub88, NĐTCN | PC-03; SOP-01 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận" | TK-C1; OTP hợp lệ | - Hiện pop-up S01<br>- R4 HTTP 200: resultCode = SUCCESS; requestId có giá trị; subOpenStatus = COMPLETED; proInvestorStatus = PROCESSING<br>- items[]: OPEN_SUB86 và OPEN_SUB88 có subAccountNo; CONSENT_PRO | High | Positive | UC | [GĐ] enum – Q-19 |
| TC_REG02_POS_002 | BR-12, BR-19, BR-20 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra dữ liệu yêu cầu trên Portal sau khi gửi thành công lần đầu | Đã chạy TC_REG02_POS_001 | 1. Thực hiện SOP-03 | TK-C1 đã dùng ở POS_001 | - Có đúng 1 yêu cầu mới: 3 hạng mục OPEN_SUB86, OPEN_SUB88, CONSENT_PRO<br>- TT mở TK = Hoàn thành; TT NĐTCN = Đang xử lý<br>- Consent 2 biểu mẫu (formCode, formName, version khớp R1 lúc mở pop-up, thời điểm đồng ý) + 2 file PDF<br>- Kênh = APP; điểm vào = SERVICE<br>- Thời gian ghi nhận = thời điểm bấm Xác nhận OTP (lệch ≤ 1 phút) | High | Positive | UC |  |
| TC_REG02_POS_003 | BR-13 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra tiểu khoản được mở trên Flex sau khi gửi thành công | Đã chạy TC_REG02_POS_001 | 1. Tra cứu tài khoản trên Flex/BO<br>2. Mở App, vào màn có danh sách tiểu khoản | TK-C1 đã dùng ở POS_001 | - Flex có sub86 và sub88 cho Số TKCK<br>- Số tiểu khoản khớp items[].subAccountNo trong response R4 và trên Portal | High | Integration | UC |  |
| TC_REG02_POS_004 | BR-11, BR-12 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra gửi yêu cầu khi KH chỉ thiếu NĐTCN | PC-03 (TK-TH4); SOP-01 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận"<br>3. Thực hiện SOP-03 | TK-TH4; OTP hợp lệ | - Hiện pop-up S01<br>- R4: subOpenStatus = null; proInvestorStatus = PROCESSING; items[] chỉ có CONSENT_PRO<br>- Không có lời gọi SUB_OPEN (log BE / không có sự kiện SBOND.REG.SUB.OPEN)<br>- Portal: TT mở TK trống; TT NĐTCN = Đang xử lý | High | Positive | DT |  |
| TC_REG02_POS_005 | BR-11, BR-13 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra gửi yêu cầu khi KH đã có sub86, thiếu sub88 và NĐTCN | PC-03 (TK-TH5); SOP-01 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận"<br>3. Thực hiện SOP-03 | TK-TH5; OTP hợp lệ | - Hiện pop-up S01<br>- items[]: OPEN_SUB88 (có subAccountNo) và CONSENT_PRO; không có OPEN_SUB86<br>- SUB_OPEN chỉ được gọi cho sub88; sub86 cũ không đổi số<br>- Portal: TT mở TK = Hoàn thành; TT NĐTCN = Đang xử lý | High | Positive | DT |  |
| TC_REG02_POS_006 | BR-09 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra gửi yêu cầu lần 2 khi các yêu cầu cũ đều đã kết thúc | PC-03 (TK-C2) | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận"<br>3. Thực hiện SOP-03 | TK-C2; OTP hợp lệ | - Hiện pop-up S01 (không hiện I01)<br>- Portal: có yêu cầu mới TT mở TK = Hoàn thành, TT NĐTCN = Đang xử lý; các yêu cầu cũ giữ nguyên trạng thái | High | Positive | DT |  |
| TC_REG02_POS_007 | BR-15 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra đóng pop-up S01 bằng nút X | Đang ở pop-up S01 sau TC_REG02_POS_001; SOP-01 | 1. Bấm X trên pop-up S01<br>2. Bấm "Đăng ký giao dịch Trái phiếu" (nếu còn hiện) | TK-C1 đã dùng ở POS_001 | - Pop-up đóng; màn Dịch vụ được tải lại, gọi R1<br>- R1 trả caseCode = TH0 (có yêu cầu NĐTCN Đang xử lý)<br>- Bấm button → hiện I01, không mở pop-up consent | Medium | Positive | UC |  |
| TC_REG02_POS_008 | BR-15 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra nút Liên hệ CSKH trên pop-up S01 | Đang ở pop-up S01 | 1. Bấm "Liên hệ CSKH" | TK đang ở S01 | - Mở trình quay số với số hotline CSKH theo cấu hình chung SH Smart | Low | Positive | UC | [GĐ] số hotline UAT – Q-15 |
| TC_REG02_POS_009 | BR-04, BR-19 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra entryPoint khi đăng ký từ SH Bond | PC-01; SOP-01 | 1. Vào SH Bond › Danh sách chào bán › "Đăng ký giao dịch"<br>2. Tick đồng ý, bấm "Xác nhận"<br>3. Nhập OTP hợp lệ, bấm "Xác nhận"<br>4. Thực hiện SOP-03 | TK-C1 (tài khoản mới) | - Body R4 có entryPoint = BOND<br>- Portal: điểm vào = BOND (SH Bond) | Medium | Positive | EP |  |
| TC_REG02_POS_010 | BR-04 | Đăng ký GDTPRL OTP – Luồng chính | Kiểm tra header và body R4 khi KH xác thực OTP | PC-03; SOP-01 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận"<br>3. Mở request R4 trên Proxyman | TK-C1; OTP hợp lệ | - POST /api/v1/bond/app/registration<br>- Header: Authorization, X-Channel = MOBILE, X-Request-Id, Idempotency-Key, x-otp = OTP vừa nhập<br>- Body: caseCode = TH2; entryPoint = SERVICE; requestedItems = [OPEN_SUB86, OPEN_SUB88, CONSENT_PRO]; forms 2 phần tử {formCode, version} khớp R1; agreed = true | High | Integration | UC |  |

### Luồng TH3 (không OTP) (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_TH3_001 | BR-16, BR-13 | Đăng ký GDTPRL OTP – TH3 – mở sub88 | Kiểm tra bấm Đăng ký ở pop-up Đăng ký tiểu khoản khi KH chỉ thiếu sub88 | PC-04; SOP-01 | 1. Bấm "Đăng ký" | TK-TH3 | - Không hiện màn OTP; không gọi API gửi OTP<br>- R4 không có header x-otp; caseCode = TH3; requestedItems = [OPEN_SUB88]<br>- Hiện pop-up S02<br>- Flex có sub88 cho Số TKCK | High | Positive | UC |  |
| TC_REG02_TH3_002 | BR-16, BR-20 | Đăng ký GDTPRL OTP – TH3 – mở sub88 | Kiểm tra dữ liệu yêu cầu TH3 trên Portal | Đã chạy TC_REG02_TH3_001 | 1. Thực hiện SOP-03 | TK-TH3 đã dùng | - Có yêu cầu mới: hạng mục OPEN_SUB88; TT mở TK = Hoàn thành; TT NĐTCN trống<br>- Không có consent, không có PDF<br>- otpRef trống | Medium | Positive | UC |  |
| TC_REG02_TH3_003 | BR-16 | Đăng ký GDTPRL OTP – TH3 – mở sub88 | Kiểm tra đóng pop-up S02 | Đang ở pop-up S02 sau TC_REG02_TH3_001; SOP-01 | 1. Bấm "Đóng" | TK-TH3 đã dùng | - Pop-up đóng; màn trước tải lại, gọi R1<br>- R1 trả caseCode = TH1; button "Đăng ký giao dịch Trái phiếu" bị ẩn | Medium | Positive | UC |  |
| TC_REG02_TH3_004 | BR-16, BR-14 | Đăng ký GDTPRL OTP – TH3 – mở sub88 | Kiểm tra luồng TH3 khi Flex từ chối mở sub88 | PC-04 (tài khoản TK-TH3 được cấu hình Flex từ chối) | 1. Bấm "Đăng ký"<br>2. Thực hiện SOP-03 | TK-TH3 + Flex từ chối | - Hiện pop-up E01; R4 trả BND-243<br>- Portal: TT mở TK = Từ chối, lý do = mã lỗi Flex<br>- Flex không có sub88 | Medium | Negative | EG | [GĐ] Q-08 |

### Kiểm tra dữ liệu gửi (V03) (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_VAL_001 | BR-07 | Đăng ký GDTPRL OTP – Kiểm tra V03 | Kiểm tra R4 khi agreed = false | PC-03; SOP-02 (breakpoint request R4) | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Sửa body agreed = false, cho request đi<br>3. Thực hiện SOP-03 | TK-C1 | - R4 trả BND-222; App hiện pop-up E01<br>- Không gọi Flex; Portal không có yêu cầu mới | Medium | Negative | EP | [GĐ] không ghi yêu cầu – Q-04 |
| TC_REG02_VAL_002 | BR-07 | Đăng ký GDTPRL OTP – Kiểm tra V03 | Kiểm tra R4 khi forms rỗng | PC-03; SOP-02 | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Sửa body forms = [], cho request đi | TK-C1 | - R4 trả BND-222; pop-up E01<br>- Không lưu consent; không gọi Flex | Medium | Negative | EP | [GĐ] Q-04 |
| TC_REG02_VAL_003 | BR-07 | Đăng ký GDTPRL OTP – Kiểm tra V03 | Kiểm tra R4 khi biểu mẫu thiếu version | PC-03; SOP-02 | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Xóa trường version của phần tử forms[0], cho request đi | TK-C1 | - R4 trả BND-222; pop-up E01<br>- Không lưu consent; không gọi Flex | Medium | Negative | EP | [GĐ] Q-04 |
| TC_REG02_VAL_004 | BR-07, BR-19 | Đăng ký GDTPRL OTP – Kiểm tra V03 | Kiểm tra R4 khi version biểu mẫu khác version hiện hành | PC-03; quyền BO cập nhật biểu mẫu | 1. Ở màn OTP, nhờ BO cập nhật version mới cho biểu mẫu GDTPRL<br>2. Nhập OTP hợp lệ, bấm "Xác nhận" | TK-C1 | - R4 trả BND-222; pop-up E01<br>- Không lưu consent version cũ; không gọi Flex | Medium | Negative | EG | [GĐ] Q-05 |
| TC_REG02_VAL_005 | BR-07 | Đăng ký GDTPRL OTP – Kiểm tra V03 | Kiểm tra R4 TH2 khi chỉ gửi 1 biểu mẫu | PC-03; SOP-02 | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Xóa phần tử biểu mẫu GDTPRL khỏi forms[], cho request đi | TK-C1 | - R4 trả BND-222; pop-up E01<br>- Không lưu consent; không gọi Flex | Medium | Negative | EP | [GĐ] Q-04 |

### Case 2 – yêu cầu đang xử lý (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_C2_001 | BR-09 | Đăng ký GDTPRL OTP – Case 2 | Kiểm tra xác thực OTP khi có yêu cầu Đang xử lý được tạo từ thiết bị khác | Máy A: PC-03 (TK-C1). Máy B: cùng tài khoản, PC-03 | 1. Máy B: nhập OTP, bấm "Xác nhận" → S01<br>2. Máy A: nhập OTP của máy A, bấm "Xác nhận" | TK-C1 (1 tài khoản, 2 máy) | - Máy A hiện popup I01 "Yêu cầu đang được xử lý"<br>- R4 máy A trả BND-241<br>- Không có lời gọi SUB_OPEN cho request của máy A | High | Negative | DT | [GĐ] mã lỗi – Q-02 |
| TC_REG02_C2_002 | BR-09, BR-20 | Đăng ký GDTPRL OTP – Case 2 | Kiểm tra dữ liệu Portal sau khi bị chặn Case 2 | Đã chạy TC_REG02_C2_001 | 1. Thực hiện SOP-03 | TK-C1 đã dùng ở C2_001 | - Có 2 yêu cầu: yêu cầu của máy B (TT mở TK = Hoàn thành, TT NĐTCN = Đang xử lý) và yêu cầu của máy A (TT áp dụng = Thất bại, lý do Case 2)<br>- Chỉ 1 yêu cầu có trạng thái Đang xử lý<br>- Yêu cầu Thất bại có Thời gian ghi nhận | High | Negative | DT | [GĐ] consent lưu – Q-03 |
| TC_REG02_C2_003 | BR-09 | Đăng ký GDTPRL OTP – Case 2 | Kiểm tra R4 khi yêu cầu cũ chỉ còn TT NĐTCN Đang xử lý | SOP-04 | 1. Gọi R4 với caseCode = TH4, requestedItems = [CONSENT_PRO], forms biểu mẫu NĐTCKCN | Token TK-PEND | - R4 trả BND-241<br>- Portal: yêu cầu mới TT NĐTCN = Thất bại; yêu cầu cũ giữ Đang xử lý | Medium | Negative | DT |  |
| TC_REG02_C2_004 | BR-09, BR-06 | Đăng ký GDTPRL OTP – Case 2 | Kiểm tra 2 request R4 gửi đồng thời cho cùng tài khoản | SOP-04; 2 tab Postman, mỗi tab 1 Idempotency-Key khác nhau, OTP hợp lệ riêng | 1. Gửi 2 request cùng lúc (Postman Runner / 2 tab bấm Send liên tiếp) | Token TK-C1 | - Chỉ 1 request thành công (HTTP 200)<br>- Request còn lại trả BND-244 hoặc BND-241<br>- Flex chỉ mở sub86, sub88 một lần; Portal chỉ 1 yêu cầu Đang xử lý | High | Negative | EG | [GĐ] Q-02 |

### Case 3 – khớp trạng thái (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_C3_001 | BR-08, BR-10 | Đăng ký GDTPRL OTP – Case 3 | Kiểm tra xác thực OTP lần đầu khi sub86 được mở offline trong lúc chờ OTP | PC-03 (TK-C1); SOP-01 | 1. Ở màn OTP, nhờ BO mở sub86 trên Flex cho tài khoản<br>2. Nhập OTP hợp lệ, bấm "Xác nhận" | TK-C1; OTP hợp lệ | - Hiện pop-up E02; R4 trả BND-242<br>- Không gọi SUB_OPEN (sub88 không được mở)<br>- Chứng minh Case 1 vẫn kiểm Case 3 | High | Negative | DT | [GĐ] nguồn đọc trạng thái – Q-17 |
| TC_REG02_C3_002 | BR-10, BR-20 | Đăng ký GDTPRL OTP – Case 3 | Kiểm tra dữ liệu Portal sau khi bị chặn Case 3 | Đã chạy TC_REG02_C3_001 | 1. Thực hiện SOP-03 | TK-C1 đã dùng ở C3_001 | - Có yêu cầu mới: TT mở TK = Thất bại; TT NĐTCN = Thất bại; lý do Case 3<br>- Có Thời gian ghi nhận | Medium | Negative | DT | [GĐ] Q-03 |
| TC_REG02_C3_003 | BR-10 | Đăng ký GDTPRL OTP – Case 3 | Kiểm tra đóng pop-up E02 | Đang ở pop-up E02 sau TC_REG02_C3_001; SOP-01 | 1. Bấm "Đóng"<br>2. Bấm "Đăng ký giao dịch Trái phiếu" | TK-C1 (đã có sub86) | - Pop-up đóng, gọi R1; R1 trả caseCode = TH5<br>- Bấm button → pop-up consent 1 biểu mẫu NĐTCKCN | Medium | Positive | ST |  |
| TC_REG02_C3_004 | BR-10, BR-11 | Đăng ký GDTPRL OTP – Case 3 | Kiểm tra R4 khi requestedItems thiếu so với dịch vụ đang thiếu | SOP-04 | 1. Gọi R4 với caseCode = TH2, requestedItems = [OPEN_SUB88] | Token TK-C1 (thiếu sub86, sub88, NĐTCN) | - R4 trả BND-242<br>- Không gọi SUB_OPEN; Portal: yêu cầu Thất bại | Medium | Negative | DT |  |
| TC_REG02_C3_005 | BR-10, BR-11 | Đăng ký GDTPRL OTP – Case 3 | Kiểm tra R4 khi requestedItems có sub KH đã có | SOP-04 | 1. Gọi R4 với caseCode = TH4, requestedItems = [OPEN_SUB86, CONSENT_PRO] | Token TK-TH4 (đã có sub86, sub88) | - R4 trả BND-242<br>- Không gọi SUB_OPEN; sub86 hiện tại không đổi | High | Negative | DT | Bổ sung B5 |

### Mở sub trên Flex (6 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_FLX_001 | BR-14 | Đăng ký GDTPRL OTP – Mở sub – Flex | Kiểm tra kết quả khi Flex từ chối mở sub86 | PC-03 (TK-FLEX từ chối sub86); SOP-01 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận" | TK-FLEX; OTP hợp lệ | - Hiện pop-up E01<br>- R4 trả BND-243; subOpenStatus = REJECTED; proInvestorStatus = PROCESSING<br>- Không gọi SUB_OPEN cho sub88 | High | Negative | ST | [GĐ] dừng sau sub86 lỗi – Q-06 |
| TC_REG02_FLX_002 | BR-12, BR-14, BR-20 | Đăng ký GDTPRL OTP – Mở sub – Flex | Kiểm tra dữ liệu Portal khi Flex từ chối mở sub | Đã chạy TC_REG02_FLX_001 | 1. Thực hiện SOP-03<br>2. Kiểm tra hộp thư email và noti App | TK-FLEX đã dùng | - TT mở TK = Từ chối, lý do = mã lỗi Flex<br>- TT NĐTCN = Đang xử lý<br>- Consent 2 biểu mẫu + PDF vẫn được lưu<br>- Không nhận noti/email thành công | High | Negative | ST | [GĐ] noti – Q-20 |
| TC_REG02_FLX_003 | BR-13, BR-14 | Đăng ký GDTPRL OTP – Mở sub – Flex | Kiểm tra kết quả khi sub86 mở được nhưng Flex từ chối sub88 | PC-03 (TK-FLEX từ chối sub88); SOP-01 | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Thực hiện SOP-03<br>3. Tra Flex | TK-FLEX (chỉ lỗi sub88) | - Pop-up E01; R4 BND-243<br>- items[]: OPEN_SUB86 thành công có subAccountNo; OPEN_SUB88 lỗi<br>- Portal: TT mở TK = Từ chối; Flex có sub86, không có sub88 | High | Negative | ST | [GĐ] giữ sub86 – Q-06 |
| TC_REG02_FLX_004 | BR-14 | Đăng ký GDTPRL OTP – Mở sub – Flex | Kiểm tra kết quả khi Flex không phản hồi lúc mở sub | PC-03 (TK-FLEX, Flex stub trả timeout) | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Thực hiện SOP-03 | TK-FLEX + Flex timeout | - Pop-up E01; R4 BND-243<br>- Portal: TT mở TK = Từ chối; consent đã lưu; TT NĐTCN = Đang xử lý | Medium | Negative | EG | [GĐ] Q-12 |
| TC_REG02_FLX_005 | BR-13 | Đăng ký GDTPRL OTP – Mở sub – Flex | Kiểm tra thứ tự gọi mở sub86 trước sub88 | PC-03 (TK-C1); quyền xem log BE | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Xem log SUB_OPEN theo requestId | TK-C1 | - Có 2 lời gọi SUB_OPEN: sub86 trước, sub88 sau (timestamp tăng dần)<br>- Mỗi lời gọi có refNo ghi vào items[] | Medium | Integration | UC |  |
| TC_REG02_FLX_006 | BR-09, BR-14 | Đăng ký GDTPRL OTP – Mở sub – Flex | Kiểm tra đăng ký lại sau khi mở sub bị Từ chối | Đã chạy TC_REG02_FLX_001; Flex đã gỡ cấu hình từ chối | 1. Bấm "Đăng ký giao dịch Trái phiếu" | TK-FLEX đã dùng | - R1 trả TH0; hiện popup I01 (TT NĐTCN yêu cầu trước còn Đang xử lý)<br>- Không mở được pop-up consent | Medium | Negative | ST | Bổ sung B5; [GĐ] Q-07 |

### Noti / Email (2 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_NOTI_001 | BR-17 | Đăng ký GDTPRL OTP – Noti / Email | Kiểm tra noti và email sau khi gửi yêu cầu thành công | Đã chạy TC_REG02_POS_001 | 1. Mở danh sách thông báo trên App<br>2. Mở hộp thư email của tài khoản | TK-C1 đã dùng | - Có 1 noti App và 1 email về yêu cầu đăng ký GDTPRL, gửi sau thời điểm S01<br>- Sự kiện SBOND.REG.NOTIFY được ghi | Medium | Integration | UC | [GĐ] nội dung – Q-10 |
| TC_REG02_NOTI_002 | BR-17 | Đăng ký GDTPRL OTP – Noti / Email | Kiểm tra kết quả khi dịch vụ Noti/Email lỗi | PC-03 (TK-C1); nhờ BE tắt/stub lỗi Noti service | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Thực hiện SOP-03 | TK-C1 | - Vẫn hiện pop-up S01<br>- Portal: yêu cầu lưu với TT mở TK = Hoàn thành, TT NĐTCN = Đang xử lý<br>- Không nhận noti/email; log BE ghi lỗi gửi | Medium | Negative | EG |  |

### Idempotency / gửi lặp (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_IDEM_001 | BR-06 | Đăng ký GDTPRL OTP – Idempotency | Kiểm tra bấm Xác nhận ở màn OTP 2 lần liên tiếp | PC-03; SOP-01 | 1. Nhập OTP hợp lệ<br>2. Bấm "Xác nhận" 2 lần thật nhanh | TK-C1 | - Nút khóa sau lần bấm đầu, hiện loading<br>- Proxyman chỉ có 1 request R4<br>- Portal chỉ 1 yêu cầu mới | High | Negative | EG |  |
| TC_REG02_IDEM_002 | BR-18 | Đăng ký GDTPRL OTP – Idempotency | Kiểm tra gửi lại R4 cùng Idempotency-Key sau khi đã thành công | Đã chạy TC_REG02_POS_001; lưu request R4 (Proxyman › Copy as cURL) | 1. Gửi lại đúng request R4 (cùng Idempotency-Key, cùng x-otp) bằng Postman<br>2. Thực hiện SOP-03 | Token TK-C1 đã dùng | - Response giống lần đầu (cùng requestId, trạng thái), có code BND-230<br>- Portal không có yêu cầu mới<br>- Không gọi SUB_OPEN lần 2 | High | Negative | EG | [GĐ] Q-13 |
| TC_REG02_IDEM_003 | BR-18 | Đăng ký GDTPRL OTP – Idempotency | Kiểm tra bấm lại Xác nhận sau khi R4 bị timeout | PC-03; SOP-02 (giữ response R4 quá thời gian timeout của App) | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Chờ App báo lỗi; nhả response<br>3. Bấm "Xác nhận" lại<br>4. Thực hiện SOP-03 | TK-C1 | - Bước 2: popup lỗi; App không tự gửi lại R4<br>- Bước 3: request mới dùng cùng Idempotency-Key; App hiện S01<br>- Portal chỉ 1 yêu cầu; Flex mở sub 1 lần | High | Negative | EG | [GĐ] Q-11 |
| TC_REG02_IDEM_004 | BR-04 | Đăng ký GDTPRL OTP – Idempotency | Kiểm tra Idempotency-Key khi mở lại pop-up consent | PC-01; SOP-01 | 1. Mở pop-up consent, tick, Xác nhận, nhập OTP sai, bấm Xác nhận (ghi lại key)<br>2. Back khỏi màn OTP<br>3. Mở lại pop-up consent, tick, Xác nhận, nhập OTP hợp lệ, bấm Xác nhận | TK-C1; OTP sai = 0000 | - Idempotency-Key ở bước 3 khác bước 1<br>- Bước 3 hiện S01, tạo 1 yêu cầu | Medium | Positive | EG |  |
| TC_REG02_IDEM_005 | BR-18 | Đăng ký GDTPRL OTP – Idempotency | Kiểm tra R4 cùng Idempotency-Key nhưng body khác | Đã chạy TC_REG02_POS_004; lưu request R4 | 1. Gửi lại request với cùng Idempotency-Key, đổi requestedItems = [OPEN_SUB88] | Token TK-TH4 đã dùng | - Trả kết quả lần đầu (BND-230), không xử lý body mới<br>- Không gọi SUB_OPEN; Portal không có yêu cầu mới | Low | Negative | EG | Bổ sung B5; [GĐ] Q-13 |

### Dữ liệu & consent (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_DATA_001 | BR-19 | Đăng ký GDTPRL OTP – Dữ liệu & consent | Kiểm tra mã yêu cầu và thời gian ghi nhận | Đã chạy TC_REG02_POS_001 và TC_REG02_POS_006 cùng ngày | 1. Thực hiện SOP-03 cho 2 tài khoản<br>2. So sánh requestId | TK-C1, TK-C2 đã dùng | - requestId dạng DK + yyMMdd ngày test + STT (VD DK261206…)<br>- 2 requestId khác nhau, STT tăng dần<br>- requestId trên Portal khớp response R4 | Medium | Positive | EP | [GĐ] Q-18 |
| TC_REG02_DATA_002 | BR-19, BR-23 | Đăng ký GDTPRL OTP – Dữ liệu & consent | Kiểm tra hệ thống không lưu mã OTP | Đã chạy TC_REG02_POS_001; quyền đọc DB, log BE | 1. Tra bản ghi yêu cầu trên DB theo requestId<br>2. Tìm mã OTP đã nhập trong DB và log BE | OTP đã dùng ở POS_001 | - Bản ghi có otpRef<br>- Không có trường/giá trị nào chứa mã OTP; log BE che header x-otp | High | Security | EG |  |
| TC_REG02_DATA_003 | BR-12, BR-19 | Đăng ký GDTPRL OTP – Dữ liệu & consent | Kiểm tra nội dung file PDF consent đã lưu | Đã chạy TC_REG02_POS_001 | 1. Thực hiện SOP-03<br>2. Mở 2 file PDF consent | TK-C1 đã dùng | - PDF điền đúng họ tên, Số TKCK, số giấy tờ của KH (khớp thông tin tài khoản)<br>- Version trên PDF khớp version trong consent<br>- PDF không cho sửa (khóa nội dung) | High | Positive | EP |  |
| TC_REG02_DATA_004 | BR-19 | Đăng ký GDTPRL OTP – Dữ liệu & consent | Kiểm tra consent cũ khi biểu mẫu được cập nhật version mới | Đã chạy TC_REG02_POS_001; quyền BO cập nhật biểu mẫu | 1. BO cập nhật version mới cho biểu mẫu NĐTCKCN<br>2. Thực hiện SOP-03 cho yêu cầu của POS_001 | TK-C1 đã dùng | - Consent giữ version cũ và file PDF cũ<br>- Portal không có chức năng sửa/xóa consent | Medium | Negative | ST | Bổ sung B5 |

### Lỗi hệ thống (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_ERR_001 | BR-21 | Đăng ký GDTPRL OTP – Lỗi | Kiểm tra xác thực OTP khi phiên đăng nhập hết hạn | PC-03; phiên bị hủy (đăng nhập tài khoản trên máy khác hoặc chờ hết phiên) | 1. Nhập OTP hợp lệ, bấm "Xác nhận"<br>2. Thực hiện SOP-03 | TK-C1 | - R4 trả AUTH_001; popup lỗi chuẩn SHSmart, yêu cầu đăng nhập lại<br>- Portal không có yêu cầu mới | Medium | Negative | EG |  |
| TC_REG02_ERR_002 | BR-21 | Đăng ký GDTPRL OTP – Lỗi | Kiểm tra màn OTP khi R4 trả BND-901 | PC-03; SOP-02 (Map Local R4 trả BND-901) | 1. Nhập OTP hợp lệ, bấm "Xác nhận" | TK-C1 | - Popup lỗi chuẩn SHSmart<br>- Đóng popup: ở lại màn OTP, nút "Xác nhận" mở khóa | Medium | Negative | EG | [GĐ] Q-11 |
| TC_REG02_ERR_003 | BR-21 | Đăng ký GDTPRL OTP – Lỗi | Kiểm tra xác thực OTP khi mất mạng | PC-03 | 1. Nhập OTP hợp lệ<br>2. Tắt Wi-Fi và 4G<br>3. Bấm "Xác nhận"<br>4. Bật mạng, thực hiện SOP-03 | TK-C1 | - Popup lỗi kết nối chuẩn SHSmart; ở lại màn OTP<br>- Portal không có yêu cầu mới | Medium | Negative | EG |  |
| TC_REG02_ERR_004 | BR-01, BR-21 | Đăng ký GDTPRL OTP – Lỗi | Kiểm tra bấm Xác nhận ở pop-up consent khi API gửi OTP lỗi | PC-02; SOP-02 (Map Local API gửi OTP trả BND-999) | 1. Bấm "Xác nhận" ở pop-up consent | TK-C1 | - Popup lỗi chuẩn SHSmart<br>- Không hiện màn OTP; nút "Xác nhận" ở pop-up consent mở khóa | Medium | Negative | EG | [GĐ] Q-11 |

### Bảo mật & API (6 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_API_001 | BR-23 | Đăng ký GDTPRL OTP – API R4 | Kiểm tra R4 khi thiếu header x-otp với caseCode TH2 | SOP-04, bỏ header x-otp | 1. POST /api/v1/bond/app/registration, caseCode = TH2 | Token TK-C1 | - Request bị từ chối (HTTP 4xx)<br>- Không tạo yêu cầu, không lưu consent, không gọi SUB_OPEN | High | Security | EP | [GĐ] mã lỗi – Q-09 |
| TC_REG02_API_002 | BR-23, BR-16 | Đăng ký GDTPRL OTP – API R4 | Kiểm tra R4 giả TH3 để bỏ OTP khi KH không thuộc TH3 | SOP-04, bỏ header x-otp | 1. POST R4 với caseCode = TH3, requestedItems = [OPEN_SUB86, OPEN_SUB88, CONSENT_PRO], forms 2 biểu mẫu | Token TK-C1 (thực tế là TH2) | - Request bị từ chối (thiếu OTP hoặc BND-242)<br>- Không mở sub86/sub88; không lưu consent NĐTCN | High | Security | EG | [GĐ] Q-08 |
| TC_REG02_API_003 | BR-23 | Đăng ký GDTPRL OTP – API R4 | Kiểm tra R4 khi thiếu header Idempotency-Key | SOP-04, bỏ header Idempotency-Key | 1. POST /api/v1/bond/app/registration | Token TK-C1 | - Request bị từ chối (HTTP 400)<br>- Không tạo yêu cầu | Medium | Negative | EP | [GĐ] Q-09 |
| TC_REG02_API_004 | BR-23, BR-21 | Đăng ký GDTPRL OTP – API R4 | Kiểm tra R4 khi không có token | SOP-04, bỏ header Authorization | 1. POST /api/v1/bond/app/registration | — | - R4 trả AUTH_001 (HTTP 401)<br>- Không tạo yêu cầu | Medium | Security | EP |  |
| TC_REG02_API_005 | BR-19, BR-23 | Đăng ký GDTPRL OTP – API R4 | Kiểm tra R4 khi body chứa Số TKCK của tài khoản khác | SOP-04 | 1. Thêm vào body custodyCd = Số TKCK của TK-X<br>2. Gửi request<br>3. Thực hiện SOP-03 cho TK-C1 và TK-X | Token TK-C1; custodyCd TK-X | - Yêu cầu (nếu tạo) ghi cho Số TKCK của TK-C1 (chủ token)<br>- TK-X không có yêu cầu mới, không bị mở sub | High | Security | EG |  |
| TC_REG02_API_006 | BR-04 | Đăng ký GDTPRL OTP – API R4 | Kiểm tra cấu trúc response R4 khi thành công | SOP-04 | 1. POST R4 với body hợp lệ cho TH4 | Token TK-TH4 (tài khoản mới); OTP hợp lệ | - HTTP 200<br>- Có requestId, subOpenStatus (null), proInvestorStatus (PROCESSING), resultCode = SUCCESS, items[] {itemCode, status, subAccountNo} | Medium | Positive | EP |  |

### Sự kiện (2 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_REG02_EVT_001 | BR-22 | Đăng ký GDTPRL OTP – Sự kiện | Kiểm tra sự kiện gửi OTP | PC-02; tool xem sự kiện | 1. Bấm "Xác nhận" ở pop-up consent<br>2. Chờ hết giờ, bấm gửi lại OTP | TK-C1 | - Ghi 2 sự kiện SBOND.REG.OTP.SEND (gửi và gửi lại) | Low | Integration | UC |  |
| TC_REG02_EVT_002 | BR-22, BR-12 | Đăng ký GDTPRL OTP – Sự kiện | Kiểm tra thứ tự sự kiện khi gửi yêu cầu thành công | Đã chạy TC_REG02_POS_001; tool xem sự kiện / log BE | 1. Lọc sự kiện theo requestId | TK-C1 đã dùng | - Có SBOND.REG.SUBMIT, SBOND.REG.CONSENT.SAVED, SBOND.REG.SUB.OPEN, SBOND.REG.NOTIFY<br>- CONSENT.SAVED có thời gian trước SUB.OPEN | Medium | Integration | UC |  |

## B5. Tự review + RTM
### RTM
| BR ID | Mô tả ngắn | Số TC | TC IDs | Phủ |
|---|---|---|---|---|
| BR-01 | Bấm "Xác nhận" ở pop-up consent → khóa nút, gọi API gửi OTP dùng chung, hiện mà… | 2 | TC_REG02_OTP_001, TC_REG02_ERR_004 | Đủ |
| BR-02 | Màn OTP: tiêu đề "Mã xác thực OTP"; ô nhập OTP theo OTP service (Figma 4 ô); bộ… | 4 | TC_REG02_UI_001, TC_REG02_OTP_002, TC_REG02_OTP_003, TC_REG02_OTP_004 | Đủ |
| BR-03 | Hết giờ đếm → cho gửi lại OTP; vượt số lần → OTP-003 | 3 | TC_REG02_OTP_005, TC_REG02_OTP_006, TC_REG02_OTP_011 | Đủ |
| BR-04 | Bấm "Xác nhận" ở màn OTP → gọi R4 với header Authorization, X-Channel = MOBILE,… | 4 | TC_REG02_POS_009, TC_REG02_POS_010, TC_REG02_IDEM_004, TC_REG02_API_006 | Đủ |
| BR-05 | OTP sai / hết hạn / vượt số lần → lỗi theo OTP service: OTP-001/002 ở lại màn O… | 5 | TC_REG02_OTP_007, TC_REG02_OTP_008, TC_REG02_OTP_009, TC_REG02_OTP_010, TC_REG02_OTP_012 | Đủ |
| BR-06 | Không gửi lặp khi đang xử lý: khóa nút "Xác nhận" (V02, BND-230) | 2 | TC_REG02_C2_004, TC_REG02_IDEM_001 | Đủ |
| BR-07 | R4 phải có đã tick đồng ý, đủ biểu mẫu + version; vi phạm → pop-up E01, BND-222 | 5 | TC_REG02_VAL_001, TC_REG02_VAL_002, TC_REG02_VAL_003, TC_REG02_VAL_004, TC_REG02_VAL_005 | Đủ |
| BR-08 | Case 1 – KH chưa có yêu cầu nào: bỏ qua kiểm tra yêu cầu Đang xử lý, vẫn kiểm t… | 2 | TC_REG02_POS_001, TC_REG02_C3_001 | Đủ |
| BR-09 | Case 2 – KH đã có ≥ 1 yêu cầu: nếu có yêu cầu TT mở TK hoặc TT NĐTCN = Đang xử … | 6 | TC_REG02_POS_006, TC_REG02_C2_001, TC_REG02_C2_002, TC_REG02_C2_003, TC_REG02_C2_004, TC_REG02_FLX_006 | Đủ |
| BR-10 | Case 3 – mọi lần: BE đọc lại sub86, sub88, NĐTCN tại thời điểm OTP; tập dịch vụ… | 6 | TC_REG02_UI_004, TC_REG02_C3_001, TC_REG02_C3_002, TC_REG02_C3_003, TC_REG02_C3_004, TC_REG02_C3_005 | Đủ |
| BR-11 | Hạng mục yêu cầu chỉ gồm dịch vụ còn thiếu, BE tính lại sau OTP: OPEN_SUB86 (ch… | 4 | TC_REG02_POS_004, TC_REG02_POS_005, TC_REG02_C3_004, TC_REG02_C3_005 | Đủ |
| BR-12 | Qua kiểm tra → lưu trong 1 transaction, trước khi mở sub: yêu cầu, consent từng… | 6 | TC_REG02_POS_001, TC_REG02_POS_002, TC_REG02_POS_004, TC_REG02_FLX_002, TC_REG02_DATA_003, TC_REG02_EVT_002 | Đủ |
| BR-13 | Thiếu sub → gọi SUB_OPEN chỉ mở sub còn thiếu, thứ tự sub86 → sub88, ghi kết qu… | 6 | TC_REG02_POS_001, TC_REG02_POS_003, TC_REG02_POS_005, TC_REG02_TH3_001, TC_REG02_FLX_003, TC_REG02_FLX_005 | Đủ |
| BR-14 | Flex từ chối / lỗi ở bất kỳ sub nào → TT mở TK = Từ chối (lý do = mã lỗi Flex);… | 7 | TC_REG02_UI_003, TC_REG02_TH3_004, TC_REG02_FLX_001, TC_REG02_FLX_002, TC_REG02_FLX_003, TC_REG02_FLX_004, TC_REG02_FLX_006 | Đủ |
| BR-15 | TT mở TK khác Từ chối → pop-up S01 "Gửi yêu cầu thành công" (icon tích xanh, CT… | 4 | TC_REG02_UI_002, TC_REG02_POS_001, TC_REG02_POS_007, TC_REG02_POS_008 | Đủ |
| BR-16 | TH3 – từ pop-up "Đăng ký tiểu khoản": R4 không OTP; thành công → pop-up S02 "Đă… | 6 | TC_REG02_UI_005, TC_REG02_TH3_001, TC_REG02_TH3_002, TC_REG02_TH3_003, TC_REG02_TH3_004, TC_REG02_API_002 | Đủ |
| BR-17 | Gửi noti + email theo hạng mục; gửi lỗi không chặn kết quả | 2 | TC_REG02_NOTI_001, TC_REG02_NOTI_002 | Đủ |
| BR-18 | Idempotency: cùng Idempotency-Key → BE trả kết quả lần đầu (BND-230). Lỗi hệ th… | 3 | TC_REG02_IDEM_002, TC_REG02_IDEM_003, TC_REG02_IDEM_005 | Đủ |
| BR-19 | Dữ liệu yêu cầu: requestId (DK + yyMMdd + STT), custodyCd/fullName/idNo từ toke… | 8 | TC_REG02_POS_002, TC_REG02_POS_009, TC_REG02_VAL_004, TC_REG02_DATA_001, TC_REG02_DATA_002, TC_REG02_DATA_003, TC_REG02_DATA_004, TC_REG02_API_005 | Đủ |
| BR-20 | Mọi yêu cầu sau OTP hợp lệ (kể cả Thất bại/Từ chối) hiển thị trên SBOND.BO.REG_… | 6 | TC_REG02_OTP_008, TC_REG02_POS_002, TC_REG02_TH3_002, TC_REG02_C2_002, TC_REG02_C3_002, TC_REG02_FLX_002 | Đủ |
| BR-21 | Mọi API: phiên không hợp lệ / hệ thống lỗi → popup lỗi chuẩn SHSmart (AUTH_001,… | 5 | TC_REG02_ERR_001, TC_REG02_ERR_002, TC_REG02_ERR_003, TC_REG02_ERR_004, TC_REG02_API_004 | Đủ |
| BR-22 | Ghi 5 sự kiện: SBOND.REG.OTP.SEND, SBOND.REG.SUBMIT, SBOND.REG.SUB.OPEN, SBOND.… | 2 | TC_REG02_EVT_001, TC_REG02_EVT_002 | Đủ |
| BR-23 | R4 bảo mật: Authorization, Idempotency-Key bắt buộc; x-otp bắt buộc trừ TH3; th… | 6 | TC_REG02_DATA_002, TC_REG02_API_001, TC_REG02_API_002, TC_REG02_API_003, TC_REG02_API_004, TC_REG02_API_005 | Đủ |

### Checklist
| Tiêu chí | Kết quả | Ghi chú |
|---|---|---|
| Mọi BR đều có TC | Đạt | 23/23 BR |
| Mỗi cột decision table có TC | Đạt | R1–R7 đều có TC (bảng B3) |
| State transition có cả chuyển không hợp lệ | Đạt | OTP_002, OTP_005, IDEM_001 (✖ ở màn OTP); FLX_006, C3_003 (sau Thất bại/Từ chối) |
| Luồng chính / phụ / lỗi | Đạt | POS_001 · POS_004–006, TH3_*, POS_009 · OTP_008–012, C2_*, C3_*, FLX_*, ERR_* |
| Có case bảo mật | Đạt | API_001, API_002, API_004, API_005, DATA_002 |
| 1 TC = 1 mục tiêu, ID không trùng | Đạt | 74 ID duy nhất; luồng chính tách UI / dữ liệu / Flex |
| Test data cụ thể | Đạt | TK-C1, TK-C2, TK-TH3/4/5, TK-PEND, TK-FLEX, TK-X; OTP sai = 0000 |
| Negative kiểm cả báo lỗi và không thực hiện hành động | Đạt | Có dòng "Portal không có yêu cầu mới" / "không gọi SUB_OPEN" / "không lưu consent" |
| Message đúng nguyên văn SRS | Đạt có điều kiện | S01, S02, E01, E02, I01 nguyên văn mục 5; OTP-001/002/003 SRS không có text → chỉ kiểm mã (Q-01) |
| Sắp xếp UI → Positive → … → Security | Đạt | Theo nhóm; trong nhóm Positive trước |

### Sửa / bổ sung sau review
- Bổ sung B5: TC_REG02_C3_005 (thiếu nhánh requestedItems thừa sub đã có – BIZ-REG-11 "không mở trùng"), TC_REG02_FLX_006 (thiếu hệ quả sau Từ chối, liên quan Q-07), TC_REG02_IDEM_005 (thiếu cùng key khác body), TC_REG02_DATA_004 (thiếu "không sửa sau khi lưu" của BIZ-REG-13).
- Sửa: tách TC kiểm pop-up S01 và TC kiểm dữ liệu Portal của luồng chính (POS_001 / POS_002 / POS_003) cho đúng 1 TC = 1 mục tiêu.
- Không viết TC cho nội dung noti/email và text OTP-001/002/003 vì SRS không có nguyên văn (Q-01, Q-10); TC hiện tại chỉ kiểm có/không và mã lỗi.
- Phân tách với REG.APP.01: popup I01 và pop-up consent/C02 đã có TC giao diện ở file REG.APP.01, file này chỉ kiểm I01 xuất hiện đúng lúc (C2_001, FLX_006).

### Thống kê
| Chỉ số | Giá trị | Mục tiêu |
|---|---|---|
| Tổng TC | 74 | — |
| High / Medium / Low | 28 (38%) / 37 (50%) / 9 (12%) | ≈ 25 / 50 / 25 |
| Positive : Không-positive | 18 : 56 (24% : 76%) | ≈ 30 : 70 |
| Theo Type | Negative 38 · Positive 18 · Integration 6 · UI 5 · Security 5 · Boundary 2 | — |
| BR được phủ | 23/23 (100%) | 100% |
| Q&A mở | 20 (Blocker 0 · Major 12 · Minor 8) | Blocker = 0 |
| TC có [GĐ] | 40 | — |
| TC bổ sung B5 | 4 | — |
| Ghi chú | High cao hơn mục tiêu, Low thấp hơn vì chức năng là xác thực OTP + ghi consent pháp lý + mở tiểu khoản: phần lớn case chạm dữ liệu pháp lý/bảo mật. TC có [GĐ] nhiều do SRS thiếu số liệu OTP, mã lỗi API và luồng Flex lỗi một phần (Q-01, Q-06, Q-08, Q-09) | — |

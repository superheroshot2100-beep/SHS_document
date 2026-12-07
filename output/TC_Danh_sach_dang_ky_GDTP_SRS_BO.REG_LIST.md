# SBOND.BO.REG_LIST – Danh sách đăng ký giao dịch Trái phiếu (Portal) – Test design B1→B5

Nguồn: SRS_PORTAL_Danh sách đăng ký giao dịch Trái phiếu — SBOND.BO.REG_LIST (export Confluence 05/12/2026) + 2 ảnh mock-up trong SRS (màn danh sách, popup Chỉnh sửa)  
Người viết: Nguyễn Sỹ Hà · Ngày: 06/12/2026 · Lệnh: /FULL  
Phiên bản: v1  
Ký hiệu: [GĐ] = tạm giả định, chờ trả lời câu hỏi Q-xx; PC-xx = điều kiện có sẵn dùng chung; SOP-xx = thao tác dùng chung; REQ-x = bộ dữ liệu yêu cầu (mục Test Data); E0x/I01/S01/C01 = mã thông báo SBOND.REGLIST.* theo A9; RL1–RL5 = API mục D.

## B1. Phân tích yêu cầu
### 1. Tổng quan
- Mục đích: màn back-office cho Nghiệp vụ Vận hành tra cứu các yêu cầu đăng ký GDTPRL / NĐTCN mà KH gửi từ App/Web (sau OTP), xem/in biểu mẫu KH đã đồng ý, xuất Excel, theo dõi và cập nhật thủ công 2 trạng thái độc lập: Trạng thái yêu cầu ĐK mở tiểu khoản và Trạng thái yêu cầu NĐTCN.
- Người dùng: Đơn vị Nghiệp vụ Vận hành trên SHBond Portal. Quyền: Xem (danh sách, Xem/In, Xuất Excel), Cập nhật (Chỉnh sửa). Không có bước phê duyệt.
- Hệ thống liên quan: SBOND.REG.APP.02 / WEB.02 (tạo yêu cầu), Flex (kết quả mở sub86/sub88, NĐTCN), kênh noti/email KH, log sự kiện.
- Menu: Quản lý Khách hàng › Danh sách đăng ký GD Trái phiếu. User story ĐKTPRL-04; BRD mục 4.
- Viết tắt: sub86 = tiểu khoản TPRL; sub88 = tiểu khoản 88; NĐTCN = nhà đầu tư chứng khoán chuyên nghiệp; BM1 = Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ; BM2 = Biểu mẫu Đăng ký dịch vụ GDTPRL.

### 2. Feature
- Bộ lọc + Tìm kiếm / Làm mới · Kiểm tra ngày (V01, V02) · Bảng kết quả + badge + Lý do · Biểu mẫu Xem/In · Phân trang · Xuất Excel · Popup Chi tiết · Popup Chỉnh sửa (V03, V04, C01, S01) · Lịch sử trạng thái · Noti/email KH · Cập nhật tự động từ Flex · Phân quyền · Log sự kiện · API RL1–RL5

### 3. Business Rule
| BR ID | Mô tả | Nguồn | Loại |
|---|---|---|---|
| BR-01 | Mở màn: bộ lọc trống; Từ ngày = hôm nay − 30, Đến ngày = hôm nay; 3 droplist = "Tất cả"; tải trang 1; sắp xếp Thời gian ghi nhận mới → cũ | A4 bước 1; B1 #3–#6 | UI/Logic |
| BR-02 | Bấm "Tìm kiếm": lọc AND tất cả điều kiện; quay về trang 1 | A4 bước 2 | Logic |
| BR-03 | Số tài khoản: Textbox 10 ký tự, lọc chứa chuỗi, không phân biệt hoa thường | B1 #1 | Validation |
| BR-04 | Họ tên: Textbox 200 ký tự, lọc chứa chuỗi, không phân biệt hoa thường | B1 #2 | Validation |
| BR-05 | Lọc ngày theo Thời gian ghi nhận: ≥ 00:00:00 Từ ngày và ≤ 23:59:59 Đến ngày | B1 #3–#4; BIZ-RL-03 | Logic |
| BR-06 | V01: Từ ngày ≤ Đến ngày; sai → inline SBOND.REGLIST.E01 "Từ ngày không được lớn hơn Đến ngày", không tìm kiếm | V01; A6.2; A9 | Validation |
| BR-07 | V02: khoảng ngày ≤ 90 ngày; sai → inline SBOND.REGLIST.E02 "Khoảng thời gian tìm kiếm tối đa 90 ngày", không tìm kiếm | V02; A6.3; A9 | Validation |
| BR-08 | Lọc Trạng thái yêu cầu ĐK mở tiểu khoản / Trạng thái yêu cầu NĐTCN: Tất cả / Đang xử lý / Thất bại / Hoàn thành / Từ chối | B1 #5, #5a | Logic |
| BR-09 | Lọc Loại đăng ký: Tất cả / Đăng ký NĐTCN / Đăng ký GD TP | B1 #6 | Logic |
| BR-10 | "Làm mới": xóa điều kiện lọc, tải lại như lúc mở màn | A5.1 | Logic |
| BR-11 | Danh sách gồm mọi yêu cầu KH gửi sau khi xác thực OTP thành công, kể cả Thất bại (SHBond từ chối), Từ chối (Flex từ chối) và yêu cầu chỉ mở sub88 (TH3); mỗi dòng = 1 yêu cầu | BIZ-RL-01; BIZ-RL-02; A2 | Logic/Tích hợp |
| BR-12 | Cột kết quả: STT liên tục theo trang; Số TK là link; Thời gian ghi nhận dd/mm/yyyy HH:mm:ss (= lúc OTP thành công); Loại đăng ký "Đăng ký NĐTCN", "Đăng ký GD TP" cách dấu phẩy; Mở tiểu khoản "Sub86, Sub88" / "Sub88" / "–"; Kênh App / Web; Người cập nhật, Thời điểm cập nhật | B2 #1–#7, #10; BIZ-RL-03 | UI |
| BR-13 | Biểu mẫu: Biểu mẫu 1 = BM Đăng ký rà soát, xác nhận NĐTCKCN định kỳ; Biểu mẫu 2 = BM Đăng ký dịch vụ GDTPRL; mỗi BM có [Xem] [In]; tooltip tên đầy đủ; không có BM → ô trống, không có Xem/In | BIZ-RL-02; B2 #8 | UI/Logic |
| BR-14 | Xem biểu mẫu: mở PDF bản KH đã đồng ý (đúng version, thông tin tại thời điểm OTP), không sinh lại (RL3) | A4 bước 3; BIZ-RL-06; D – RL3 | Logic/Pháp lý |
| BR-15 | In biểu mẫu: mở hộp thoại in của trình duyệt với bản PDF | A4 bước 4 | Logic |
| BR-16 | Không tải được / không có file biểu mẫu → toast SBOND.REGLIST.E03 "Không tải được biểu mẫu. Vui lòng thử lại." | A6.4; A9 | Lỗi |
| BR-17 | Badge trạng thái: Đang xử lý (Vàng), Thất bại (Xám), Hoàn thành (Xanh lá), Từ chối (Đỏ); không có hạng mục → "–" | A11; B2 #9, #9b | UI |
| BR-18 | Lý do theo trạng thái: Thất bại → lý do SHBond; Từ chối mở TK → mã lỗi Flex; Từ chối NĐTCN → ghi chú Vận hành | BIZ-RL-07; B2 #9a | Logic |
| BR-19 | Phân trang: footer "Tổng bản ghi", "Trang x / y"; 10 / 20 / 50 bản ghi/trang | B2 footer | UI/Logic |
| BR-20 | Không có dữ liệu → bảng hiện SBOND.REGLIST.I01 "Không có dữ liệu"; disable "Xuất Excel" | A6.1; A9 | Logic |
| BR-21 | Xuất Excel: file DanhSachDangKyGDTP_<yyyyMMdd_HHmmss>.xlsx, 14 cột theo mục C, toàn bộ bản ghi theo điều kiện lọc đã áp dụng (RL4) | A4 bước 5; mục C; D – RL4 | Logic/Dữ liệu |
| BR-22 | Bấm "Chi tiết" hoặc bấm Số tài khoản → popup chi tiết: hạng mục, kết quả mở sub, kênh, lịch sử trạng thái (RL2) | A5.2; B2 #2; D – RL2 | Logic |
| BR-23 | Nút "Chỉnh sửa" hiện khi ít nhất 1 trong 2 trạng thái = Đang xử lý; cả 2 khác Đang xử lý (trống / Thất bại / Hoàn thành / Từ chối) → ẩn | B2 #11; A5.3 | Logic |
| BR-24 | Popup Chỉnh sửa: droplist mặc định = giá trị hiện tại; hiện tại = Đang xử lý → chọn Đang xử lý / Hoàn thành / Từ chối; hiện tại khác → readonly; không có hạng mục → "–" readonly | B3 | UI/Logic |
| BR-25 | Chỉ sửa trường đang Đang xử lý sang Hoàn thành / Từ chối; Thất bại, Hoàn thành, Từ chối là trạng thái cuối, không sửa lại (kể cả qua API) | A11; B3 quy tắc sửa; BIZ-RL-04; A5.4 | Logic |
| BR-26 | V03: phải có ít nhất 1 trường đổi (E06 "Không có thông tin nào thay đổi"); trường đổi sang Từ chối → Ghi chú bắt buộc (E05 "Vui lòng nhập Ghi chú khi Từ chối"), ≤ 500 ký tự | V03; A9; B3 | Validation |
| BR-27 | Lưu → V03, V04 → popup xác nhận C01 (chỉ liệt kê trường đổi) → toast S01 "Cập nhật thông tin thành công" → cập nhật dòng; Hủy → đóng, không lưu | A4 bước 6; A9; B3 | Logic |
| BR-28 | Lưu người cập nhật, thời điểm, ghi chú; lịch sử ghi riêng từng trường (loại trạng thái, cũ/mới, người, thời điểm, ghi chú); 1 lần lưu có thể đổi 1 hoặc 2 trường | A3; A10 STATUS.UPDATE; B3 | Dữ liệu/Audit |
| BR-29 | V04: trường được đổi phải vẫn Đang xử lý lúc lưu (chống ghi đè bằng version) → toast SBOND.REGLIST.E04 "Yêu cầu đã được cập nhật bởi người dùng khác. Vui lòng tải lại.", tải lại dòng | V04; A6.5; D – RL5 | Logic |
| BR-30 | Sau khi lưu: gửi noti/email cho KH | A4 bước 6 | Tích hợp |
| BR-31 | Phân quyền: quyền Xem → xem danh sách, Xem/In, Xuất Excel; quyền Cập nhật → Chỉnh sửa; người không có quyền chức năng không dùng được màn | A12; A2 | Phân quyền |
| BR-32 | Log sự kiện: FORM.VIEW / PRINT (người dùng, thời điểm, requestId); EXPORT (điều kiện lọc, số bản ghi); STATUS.UPDATE (theo từng trường) | A10 | Audit |
| BR-33 | API RL1 GET /api/v1/bond/portal/registrations: tham số custodyCd, fullName, fromDate, toDate, subOpenStatus, proInvestorStatus, type, page, size | D – RL1 | Tích hợp |
| BR-34 | API RL5 PUT /api/v1/bond/portal/registrations/{id}/status: body subOpenStatus, proInvestorStatus (tùy chọn, chỉ gửi trường đổi), note, version | D – RL5 | Tích hợp |
| BR-35 | Hệ thống tự cập nhật trạng thái theo kết quả Flex: mở TK Hoàn thành khi mở thành công tất cả sub cần mở (86 và 88 nếu mở cả 2); Từ chối khi Flex từ chối/lỗi ở bất kỳ sub; NĐTCN theo kết quả Flex | A11; BIZ-RL-04; BIZ-RL-05 | Tích hợp |

### 4. Field list
| Field | Kiểu | Bắt buộc | Ràng buộc | Mặc định | Message lỗi |
|---|---|---|---|---|---|
| Số tài khoản (lọc) | Textbox | Không | ≤ 10 ký tự; chứa chuỗi; không phân biệt hoa thường | Trống | — |
| Họ tên (lọc) | Textbox | Không | ≤ 200 ký tự; chứa chuỗi; không phân biệt hoa thường | Trống | — |
| Từ ngày | Date dd/mm/yyyy | [GĐ] Có – Q-03 | ≤ Đến ngày; khoảng ≤ 90 ngày; so ≥ 00:00:00 | Hôm nay − 30 (Dự thảo BA) | E01, E02 |
| Đến ngày | Date dd/mm/yyyy | [GĐ] Có – Q-03 | ≥ Từ ngày; so ≤ 23:59:59 | Hôm nay | E01, E02 |
| Trạng thái yêu cầu ĐK mở tiểu khoản (lọc) | Droplist | Không | Tất cả / Đang xử lý / Thất bại / Hoàn thành / Từ chối | Tất cả | — |
| Trạng thái yêu cầu NĐTCN (lọc) | Droplist | Không | Tất cả / Đang xử lý / Thất bại / Hoàn thành / Từ chối | Tất cả | — |
| Loại đăng ký (lọc) | Droplist | Không | Tất cả / Đăng ký NĐTCN / Đăng ký GD TP | Tất cả | — |
| Trạng thái yêu cầu ĐK mở tiểu khoản (popup) | Droplist | C | Sửa khi hiện tại = Đang xử lý: Đang xử lý / Hoàn thành / Từ chối; khác → readonly; không có hạng mục → "–" | Giá trị hiện tại | E04, E06 |
| Trạng thái yêu cầu NĐTCN (popup) | Droplist | C | Như trên | Giá trị hiện tại | E04, E06 |
| Ghi chú (popup) | Textarea | C – bắt buộc khi có trường đổi sang Từ chối | ≤ 500 ký tự | Trống | E05 |
| Số bản ghi/trang | Droplist | — | 10 / 20 / 50 | [GĐ] 10 (Figma) | — |

Thông báo (A9, nguyên văn): I01 "Không có dữ liệu" · E01 "Từ ngày không được lớn hơn Đến ngày" · E02 "Khoảng thời gian tìm kiếm tối đa 90 ngày" · E03 "Không tải được biểu mẫu. Vui lòng thử lại." · E04 "Yêu cầu đã được cập nhật bởi người dùng khác. Vui lòng tải lại." · E05 "Vui lòng nhập Ghi chú khi Từ chối" · E06 "Không có thông tin nào thay đổi" · S01 "Cập nhật thông tin thành công" · C01 "Xác nhận cập nhật trạng thái yêu cầu của TK {Số TK}: Trạng thái mở TK "{giá trị mới}", Trạng thái NĐTCN "{giá trị mới}"?" (chỉ liệt kê trường thay đổi).

### 5. Q&A
Không có câu Blocker → /FULL chạy tiếp. Tổng 18 câu (Major 7 · Minor 11).

| Q ID | Câu hỏi | Lý do | Mức | Giả định đề xuất | TC liên quan |
|---|---|---|---|---|---|
| Q-01 | Từ ngày mặc định "Hôm nay – 30 ngày (Dự thảo BA)": là hôm nay − 30 (06/11 khi hôm nay 06/12) hay hôm nay − 29? Đã chốt chưa? | SRS ghi "Dự thảo BA"; Figma 04/11–04/12 | Minor | Hôm nay − 30 | TC_RL_UI_002 |
| Q-02 | Giới hạn 90 ngày (SRS dẫn tới Q07 nhưng không có bảng Q&A): tính Đến ngày − Từ ngày ≤ 90, hay tổng số ngày tính cả 2 đầu ≤ 90? | Quyết định giá trị biên | Major | Đến ngày − Từ ngày ≤ 90 (07/09 → 06/12 hợp lệ; 06/09 → 06/12 lỗi) | TC_RL_NGAY_003–005, TC_RL_API_002 |
| Q-03 | Từ ngày / Đến ngày có cho để trống? Nhập tay sai định dạng hoặc ngày không tồn tại (31/04) thì báo gì? | SRS không có quy tắc và message | Minor | Bắt buộc; không gọi RL1; message chưa có – chỉ kiểm có báo lỗi | TC_RL_NGAY_006–007 |
| Q-04 | Textbox lọc và Ghi chú: quá độ dài thì chặn nhập hay báo lỗi? Có trim khoảng trắng đầu/cuối? Tìm Họ tên không dấu có khớp tên có dấu không? | B1, B3 chỉ ghi độ dài | Minor | Chặn nhập ở max; trim; so khớp có dấu | TC_RL_LOC_006, 008, 012, TC_RL_VAL_005 |
| Q-05 | BIZ-RL-01 câu "Yêu cầu chỉ mở sub88 (TH3)" bị cụt. Yêu cầu TH3 có trong danh sách không? Cột Loại đăng ký hiển thị gì (items không có CONSENT_*)? Lọc Loại đăng ký nào ra được TH3? | Câu SRS cụt; B2 #5 không có giá trị cho TH3 | Major | Có trong danh sách; Loại đăng ký "–"; chỉ ra khi Loại đăng ký = Tất cả | TC_RL_KQ_004, TC_RL_LOC_020 |
| Q-06 | Lọc Loại đăng ký với yêu cầu có 2 loại: khớp "chứa" hay "đúng bằng"? Giá trị tham số type gửi lên RL1? | B1 #6 không nói | Major | Khớp chứa; type = CONSENT_PRO / CONSENT_GDTP | TC_RL_LOC_001, 019–020 |
| Q-07 | Cột Lý do khi cả 2 trường đều có lý do: hiển thị thế nào? Figma có tiền tố "Mở TK:" / "NĐTCN:", riêng Thất bại không tiền tố – đúng chuẩn không? | B2 #9a chỉ có ví dụ "Mở TK: FLX-ACC-NOT-FOUND" | Minor | Mỗi lý do 1 dòng, có tiền tố theo trường; Thất bại không tiền tố | TC_RL_KQ_008–011 |
| Q-08 | SRS ghi nút "Làm mới", Figma ghi "Đặt lại"; SRS droplist mặc định "Tất cả", Figma placeholder "Chọn loại đăng ký" / "Chọn trạng thái"; SRS menu "Quản lý Khách hàng", Figma "Khách hàng". Lấy theo bên nào? | SRS và Figma khác nhau | Minor | Text theo SRS; bố cục theo Figma | TC_RL_UI_001–002, TC_RL_LOC_021 |
| Q-09 | Popup C01: tên 2 nút? Khi chỉ đổi 1 trường, câu hiển thị ra sao? Bấm Hủy ở C01 thì quay lại popup Chỉnh sửa (giữ lựa chọn) hay đóng hẳn? | A9 chỉ có mẫu nội dung | Minor | Nút "Xác nhận" / "Hủy"; chỉ liệt kê trường đổi; Hủy → quay lại popup Chỉnh sửa giữ lựa chọn | TC_RL_UPD_001–003, 006 |
| Q-10 | Gửi noti/email KH (A4 bước 6): kênh, nội dung, gửi khi nào (mọi lần lưu hay chỉ khi về trạng thái cuối), đổi 2 trường thì gửi 1 hay 2 thông báo? A9/A10 không có. | Có side effect nhưng không đặc tả | Major | Mỗi lần lưu thành công gửi 1 noti App + 1 email; chỉ kiểm có gửi, chưa kiểm nội dung | TC_RL_UPD_010, TC_RL_DT_001 |
| Q-11 | A5.4: Vận hành đổi Trạng thái mở TK → Hoàn thành "đủ sub". Portal có đối chiếu Flex xem sub đã mở thật không? Sau đó SHBond có cập nhật sub86/sub88 của KH (để App hết hiện nút đăng ký) không? | Ảnh hưởng dữ liệu KH và App | Major | Không đối chiếu Flex; chỉ đổi trạng thái yêu cầu + lịch sử | TC_RL_UPD_001 |
| Q-12 | V04 ghi "trường được đổi vẫn Đang xử lý", nhưng RL5 dùng version cho cả bản ghi. Người khác vừa sửa trường còn lại thì lần lưu này được hay báo E04? | V04 và RL5 có thể cho kết quả khác | Major | Báo E04 (version đã đổi) | TC_RL_DT_003 |
| Q-13 | API: HTTP status và mã lỗi khi vi phạm V01–V04, đổi trạng thái không hợp lệ, không có quyền, size ngoài 10/20/50? Path param RL2/RL3/RL5 bị mất khi export Confluence (đang thấy "registrations//status"). | Mục D không có response lỗi | Major | 400 cho V01–V03 và chuyển trạng thái sai; 409 cho V04; 401/403 cho token/quyền; path /registrations/{id}, /forms/{formCode} | TC_RL_ST_*, TC_RL_API_*, TC_RL_PQ_* |
| Q-14 | User chỉ có quyền Xem: nút Chỉnh sửa ẩn hay disable? User không có quyền chức năng mở URL trực tiếp thì thấy gì? | A12 chỉ có bảng quyền | Minor | Ẩn nút; URL trực tiếp → màn báo không có quyền, không tải dữ liệu | TC_RL_PQ_001, 003 |
| Q-15 | Popup Chi tiết khác popup Chỉnh sửa thế nào (B3 gộp chung)? Chi tiết có nút Lưu / droplist sửa không? | B3 gộp 2 popup | Minor | Chi tiết chỉ đọc, không có Lưu | TC_RL_CT_003 |
| Q-16 | Người cập nhật / Thời điểm cập nhật trên dòng khi Flex tự cập nhật: để trống hay "Hệ thống" (Figma: dòng để trống nhưng Lịch sử ghi "Hệ thống")? Cột "Ghi chú" trong Excel lấy ghi chú lần gần nhất? | B2 #10, mục C không nói | Minor | Dòng để trống; Lịch sử ghi "Hệ thống"; Excel lấy ghi chú gần nhất | TC_RL_FLEX_001, TC_RL_XLS_004 |
| Q-17 | BIZ-RL-05 "Trạng thái NĐTCN thực tế của KH lấy từ Flex" hiển thị ở đâu trên màn? | Không có field tương ứng ở B2/B3 | Minor | Chỉ dùng để cập nhật Trạng thái NĐTCN (BR-35) | TC_RL_FLEX_004 |
| Q-18 | Xem biểu mẫu mở tab mới hay modal? In có tải file về không? Xuất Excel có giới hạn số dòng? | A4 ghi "tab mới / modal" | Minor | Chấp nhận cả 2 cách mở; chỉ kiểm nội dung; Excel không giới hạn trong 90 ngày | TC_RL_BM_001–005, TC_RL_XLS_003 |

### 6. Rủi ro chính
| # | Rủi ro | TC kiểm soát |
|---|---|---|
| R1 | Ghi đè trạng thái khi 2 Vận hành hoặc Vận hành + Flex cùng cập nhật (V04/version không chặn) → sai trạng thái, gửi noti KH sai | DT_001–003, API_006, UPD_011 |
| R2 | UI khóa trạng thái cuối nhưng BE vẫn nhận PUT đổi Hoàn thành/Từ chối/Thất bại → mất tính toàn vẹn, sai dữ liệu sang App | ST_001–005, PQ_002 |
| R3 | Biểu mẫu Xem/In bị sinh lại theo dữ liệu/version mới → mất bằng chứng consent pháp lý | BM_003, API_009 |
| R4 | Lọc/xuất Excel sai (AND, biên giờ 00:00:00/23:59:59, 90 ngày, lọc chưa áp dụng) → báo cáo sai; Excel chứa dữ liệu cá nhân KH | LOC_*, NGAY_*, XLS_*, LOG_003 |
| R5 | Phân quyền: user chỉ Xem/không quyền gọi được API; noti/email KH không gửi hoặc gửi trùng | PQ_*, UPD_010–011 |

## B2. Chiến lược test
- **In-scope:** bộ lọc, Tìm kiếm, Làm mới, V01/V02; bảng kết quả, badge, Lý do, biểu mẫu Xem/In, phân trang; Xuất Excel; popup Chi tiết; popup Chỉnh sửa (V03, V04, C01, S01, Hủy); lịch sử; noti/email KH (mức có gửi); cập nhật tự động từ Flex; phân quyền; log; API RL1–RL5.
- **Out-of-scope:** tạo yêu cầu, OTP, consent (REG.APP.01/02, WEB.01/02 – chỉ dùng để sinh dữ liệu); nội dung pháp lý từng ô trong PDF; nội dung noti/email (chờ Q-10); hiệu năng/tải; màn Danh sách đăng ký NĐTCN (menu khác).
- **Loại test:** Chức năng, giao diện, API, tích hợp (Portal – BE – Flex – App/Web – noti), phân quyền, bảo mật cơ bản (SQLi, XSS, token), đoán lỗi (2 người cùng sửa, bấm lặp, lỗi tải file).

| BR | Kỹ thuật chính | Kỹ thuật phụ | Priority | Số TC |
|---|---|---|---|---|
| BR-01 | EP | EG | Medium | 3 |
| BR-02 | DT | EG | High | 4 |
| BR-03 | EP | BVA | Medium | 6 |
| BR-04 | EP | BVA | Medium | 5 |
| BR-05 | BVA | EP | Medium | 3 |
| BR-06 | BVA | EG | Medium | 6 |
| BR-07 | BVA | — | Medium | 4 |
| BR-08 | EP | — | Medium | 6 |
| BR-09 | EP | EG | Medium | 3 |
| BR-10 | UC | — | Medium | 1 |
| BR-11 | UC | EP | High | 6 |
| BR-12 | EP | — | Medium | 4 |
| BR-13 | EP | — | Medium | 4 |
| BR-14 | UC | EG | High | 4 |
| BR-15 | UC | — | Medium | 1 |
| BR-16 | EG | — | Medium | 3 |
| BR-17 | EP | — | Low | 4 |
| BR-18 | EP | EG | Medium | 7 |
| BR-19 | EP | BVA | Medium | 6 |
| BR-20 | EP | — | Medium | 2 |
| BR-21 | UC | EG | High | 7 |
| BR-22 | UC | — | Medium | 4 |
| BR-23 | DT | — | High | 9 |
| BR-24 | EP | ST | High | 6 |
| BR-25 | ST | EG | High | 10 |
| BR-26 | EP | BVA | High | 13 |
| BR-27 | UC | EG | High | 7 |
| BR-28 | UC | — | High | 6 |
| BR-29 | EG | ST | High | 4 |
| BR-30 | UC | — | Medium | 1 |
| BR-31 | DT | EG | High | 6 |
| BR-32 | UC | — | Medium | 3 |
| BR-33 | EP | EG | High | 5 |
| BR-34 | DT | EG | High | 10 |
| BR-35 | DT | ST | High | 5 |

- **Môi trường:** Portal UAT, Chrome bản mới nhất (DevTools); Postman; 2 trình duyệt/2 user cho test đồng thời; SH Smart App + Web UAT để tạo yêu cầu; liên hệ team Flex UAT để trả kết quả; quyền xem log sự kiện.
- **Exit criteria:** chạy hết TC High; không còn bug Critical/Major mở; Q&A Major đã có trả lời (ưu tiên Q-02, Q-05, Q-10, Q-12, Q-13); 100% BR có TC Pass.

### Dữ liệu cần có trên môi trường
| Mã | Điều kiện dữ liệu | Dùng cho |
|---|---|---|
| U-CN / U-CN2 | vh.qa01 / vh.qa04 – quyền Xem + Cập nhật | Hầu hết TC; DT_001, DT_003 |
| U-XEM | vh.qa02 – chỉ quyền Xem | PQ_001–002 |
| U-KQ | vh.qa03 – không có quyền chức năng SBOND.BO.REG_LIST | PQ_003–004 |
| REQ-A | 069C100201 · Nguyễn Văn An · App · 04/12/2026 09:12:05 · NĐTCN + GD TP · Sub86, Sub88 · BM1 + BM2 · mở TK Đang xử lý · NĐTCN Đang xử lý (TH2) | UI_003–006, BM_*, CT_001–002, XLS_004 |
| REQ-A2, A3 | Cùng điều kiện REQ-A, mỗi bản dùng 1 lần (TC làm đổi trạng thái) | UPD_005, UPD_011 |
| REQ-B | 069C100422 · Lê Hoàng Cường · App · 03/12/2026 16:20:33 · chỉ Đăng ký NĐTCN · mở TK "–" · BM1 · NĐTCN Đang xử lý (TH4) | KQ_006, BM_004, CS_003, POP_003, UPD_002, ST_005, API_009 |
| REQ-C | 069C100845 · Đặng Thị Lan · Web · 02/12/2026 14:33:41 · NĐTCN · Sub88 · BM1 · mở TK Đang xử lý · NĐTCN Đang xử lý (TH5) | LOC_001, UI_007, CS_001, POP_001, UPD_003, UPD_007–009, VAL_* |
| REQ-C2…C8 | Cùng điều kiện REQ-C (2 trạng thái Đang xử lý), mỗi bản dùng 1 lần | UPD_006, VAL_004, VAL_006, ST_004, DT_001, DT_003, API_005–008 |
| REQ-D | 069C100990 · chỉ mở sub88 (TH3) · mở TK Đang xử lý · NĐTCN "–" · không có biểu mẫu | KQ_004, CS_004, UPD_001 |
| REQ-E | 069C100507 · Phạm Minh Đức · Web · NĐTCN + GD TP · cả 2 Thất bại · lý do "Trạng thái tài khoản không khớp yêu cầu" | KQ_005, KQ_007, CS_006, ST_002 |
| REQ-F | 069C100318 · Trần Thị Bình · Web · 04/12/2026 08:47:51 · NĐTCN · Sub88 · mở TK Từ chối (Flex FLX-OUT-OF-TIME) · NĐTCN Đang xử lý | LOC_014, KQ_008, CS_002, POP_002 |
| REQ-G | 069C100734 · Vũ Quốc Khánh · App · cả 2 Hoàn thành (người cập nhật vh.ngoclan) | LOC_015, KQ_011, CS_005, ST_001 |
| REQ-H | 069C100611 · Hoàng Thu Hà · App · mở TK "–" · NĐTCN Từ chối, vh.minhtuan 03/12/2026 17:05:40, ghi chú "VSD từ chối – thiếu hồ sơ" | KQ_009, CT_004, CS_007, ST_003, XLS_004 |
| REQ-I | 069C101178 · Đỗ Văn Phúc · Web · mở TK Hoàn thành · NĐTCN Đang xử lý | LOC_010, POP_004, UPD_004 |
| REQ-J | 069C100956 · Bùi Văn Minh · App · mở TK "–" · NĐTCN Thất bại, lý do "Đang có yêu cầu Đang xử lý" | LOC_016, KQ_007, CS_008 |
| REQ-K / REQ-L | Yêu cầu có receivedAt 03/12/2026 00:00:05 / 02/12/2026 23:59:58 (seed DB UAT hoặc chọn yêu cầu thật có giờ sát biên) | LOC_022–024 |
| REQ-M | Mở TK Từ chối (FLX-ACC-NOT-FOUND) + NĐTCN Từ chối (ghi chú "Thiếu hồ sơ") | KQ_010 |
| TK-NEW…NEW5 | TK test chưa có sub86/sub88/NĐTCN, chưa có yêu cầu – dùng SOP-03 để tạo yêu cầu mới | KQ_001–003, BM_003, UPD_010, DT_002, FLEX_* |
| DS-NHIEU | ≥ 128 yêu cầu trong 30 ngày gần nhất (seed hoặc dữ liệu UAT) | LOC_002, PT_*, XLS_003 |

### Precondition / thao tác dùng chung
| Mã | Nội dung |
|---|---|
| PC-01 | User U-CN (vh.qa01, quyền Xem + Cập nhật SBOND.BO.REG_LIST) đăng nhập SHBond Portal UAT trên Chrome bản mới nhất |
| PC-02 | PC-01 + đang ở Quản lý Khách hàng › Danh sách đăng ký GD Trái phiếu (vừa mở menu, bộ lọc mặc định) |
| PC-03 | PC-02 + đặt Từ ngày 01/12/2026, Đến ngày 06/12/2026 (khoảng chứa bộ dữ liệu REQ-*), click "Tìm kiếm" |
| SOP-01 | Mở DevTools (F12) › Network, lọc "registrations" để xem request/response RL1–RL5 |
| SOP-02 | Postman: base URL Portal UAT; header Authorization: Bearer <token Portal của user ghi ở Precondition, mặc định U-CN>; {id} lấy từ response RL1 của dòng ghi ở Test Data |
| SOP-03 | Tạo yêu cầu mới: KH đăng nhập SH Smart App/Web UAT → Đăng ký giao dịch Trái phiếu → tick consent → Xác nhận → nhập OTP đúng (REG.APP.01/02); ghi lại giờ OTP thành công |
| SOP-04 | Nhờ team Flex/Core UAT trả kết quả mở sub86/sub88 hoặc ghi nhận NĐTCN cho TK test (hoặc dùng tool giả lập callback Flex nếu có) |

## B3. Test condition
### EP / BVA
| Field | Hợp lệ | Không hợp lệ | Biên |
|---|---|---|---|
| Số tài khoản | "100201", "069c100201", "069C100201" | "069C999999" (không tồn tại), " 069C100201 " (khoảng trắng) | 10 ký tự (nhận), 11 ký tự (chặn) |
| Họ tên | "Văn", "đặng thị lan" | ' OR 1=1 -- | 200 (nhận), 201 (chặn) |
| Từ ngày / Đến ngày | Từ < Đến; Từ = Đến | Từ > Đến; 31/04/2026; trống | Chênh 89 / 90 (hợp lệ), 91 (lỗi); giờ 00:00:05 và 23:59:58 |
| Droplist trạng thái (lọc) | Tất cả, Đang xử lý, Thất bại, Hoàn thành, Từ chối | — | Dòng "–" không khớp giá trị nào ngoài Tất cả |
| Loại đăng ký (lọc) | Tất cả, Đăng ký NĐTCN, Đăng ký GD TP | — | Yêu cầu có 2 loại; yêu cầu TH3 không có loại |
| Số bản ghi/trang | 10, 20, 50 | size=10000 qua API | Trang 1, trang giữa, trang cuối (8 bản ghi) |
| Ghi chú (popup) | Trống khi không Từ chối; có nội dung khi Từ chối | Trống / chỉ khoảng trắng khi Từ chối; <script> | 500 (nhận), 501 (chặn) |

### Decision table – hiển thị nút Chỉnh sửa (BR-23)
| Rule | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|---|---|---|---|---|---|---|---|---|
| Trạng thái mở TK | Đang xử lý | Từ chối | – | Đang xử lý | Hoàn thành | Thất bại | – | – |
| Trạng thái NĐTCN | Đang xử lý | Đang xử lý | Đang xử lý | – | Hoàn thành | Thất bại | Từ chối | Thất bại |
| **Nút Chỉnh sửa** | Hiện | Hiện | Hiện | Hiện | Ẩn | Ẩn | Ẩn | Ẩn |
| TC | CS_001 | CS_002 | CS_003 | CS_004 | CS_005 | CS_006 | CS_007 | CS_008 |

### Decision table – Lưu popup Chỉnh sửa (BR-26, BR-27, BR-29)
| Rule | R1 | R2 | R3 | R4 | R5 | R6 |
|---|---|---|---|---|---|---|
| Có trường thay đổi | N | Y | Y | Y | Y | Y |
| Có trường đổi sang Từ chối | — | Y | Y | N | N | Y |
| Ghi chú hợp lệ (có nội dung, ≤ 500) | — | N | Y | — | — | Y |
| Trường đổi vẫn Đang xử lý / version còn đúng | — | — | Y | Y | N | Y |
| **Kết quả** | E06 | E05 | C01 → S01 | C01 → S01 | E04 | C01 → Hủy: không lưu |
| TC | VAL_001, VAL_007 | VAL_002, VAL_003 | UPD_002, UPD_003 | UPD_001, UPD_004 | DT_001–003 | UPD_008 |

### Decision table – cập nhật tự động từ Flex (BR-35)
| Rule | R1 | R2 | R3 |
|---|---|---|---|
| Sub86 | Thành công | Thành công | Thành công |
| Sub88 | Thành công | Lỗi | Chưa trả |
| **Trạng thái mở TK** | Hoàn thành | Từ chối + mã lỗi Flex | Đang xử lý |
| TC | FLEX_001 | FLEX_002 | FLEX_003 |

### State transition – Trạng thái mở TK / NĐTCN (BR-25)
| Từ \ Sang | Đang xử lý | Hoàn thành | Từ chối | Thất bại |
|---|---|---|---|---|
| (tạo yêu cầu) | Hệ thống – KQ_001 | ✖ | ✖ | Hệ thống (SHBond từ chối) – KQ_005 |
| Đang xử lý | Giữ nguyên – UPD_005 | Vận hành / Flex – UPD_001, FLEX_001 | Vận hành / Flex – UPD_002, FLEX_002 | ✖ – ST_004 |
| Hoàn thành | ✖ | ✖ | ✖ – ST_001, POP_004 | ✖ |
| Từ chối | ✖ – ST_003 | ✖ | ✖ | ✖ – POP_002 |
| Thất bại | ✖ | ✖ – ST_002 | ✖ | ✖ |
| – (không có hạng mục) | ✖ | ✖ – ST_005, POP_003 | ✖ | ✖ |

### Use case
- Luồng chính: mở màn → lọc → Xem/In biểu mẫu → Xuất Excel → Chỉnh sửa → C01 → S01 (UI_002, LOC_001, BM_001, BM_005, XLS_001, UPD_001–003).
- Luồng thay thế: Làm mới (LOC_021); Chi tiết / bấm Số TK (CT_001–002); ẩn Chỉnh sửa (CS_005–008); tra soát kẹt Đang xử lý (UPD_001); Hủy / X (UPD_007–009).
- Luồng ngoại lệ: không có dữ liệu (LOC_007, XLS_006); E01/E02 (NGAY_001, 004); E03 (BM_006–008); E04 (DT_001–003).

### Error guessing áp dụng
- Bấm lặp (UPD_011, XLS_007) · 2 tab/2 user cùng sửa (DT_*) · Flex cập nhật giữa chừng (DT_002) · lỗi mạng khi tải file (BM_006–007) · SQLi/XSS (LOC_013, VAL_006) · gọi API vượt UI (ST_*, PQ_002, PQ_004, API_*) · hết phiên (PQ_005) · giá trị lọc chưa áp dụng (LOC_003, XLS_005) · khoảng trắng / độ dài (LOC_008, LOC_012, VAL_003, VAL_005).

## B4. Test case
Tổng 134 TC. Precondition và dữ liệu tham chiếu mục B2 (PC-xx, SOP-xx, REQ-x).

### Giao diện (7 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_UI_001 | BR-01 | DS đăng ký GD TP – Giao diện | Kiểm tra bố cục màn khi mở menu | PC-01 | 1. Click menu Quản lý Khách hàng › Danh sách đăng ký GD Trái phiếu | U-CN | - Tiêu đề "Danh sách đăng ký giao dịch Trái phiếu"<br>- Bộ lọc: Số tài khoản (placeholder "Nhập số tài khoản"), Họ tên ("Nhập họ tên"), Từ ngày, Đến ngày (dd/mm/yyyy), Trạng thái ĐK mở TK, Trạng thái NĐTCN, Loại đăng ký<br>- Nút "Tìm kiếm" (primary), "Làm mới"; nút "Xuất Excel" trên bảng<br>- Bảng có cột: STT, Số tài khoản, Họ tên, Thời gian ghi nhận, Loại đăng ký, Mở tiểu khoản, Kênh, Biểu mẫu, Trạng thái ĐK mở TK, Trạng thái NĐTCN, Lý do, Người cập nhật, Thời điểm cập nhật, Thao tác | Low | UI | EG | Đối chiếu Figma; [GĐ] tên nút/menu – Q-08 |
| TC_RL_UI_002 | BR-01 | DS đăng ký GD TP – Giao diện | Kiểm tra giá trị mặc định của bộ lọc khi mở màn | PC-01; SOP-01 | 1. Click menu Danh sách đăng ký GD Trái phiếu<br>2. Quan sát bộ lọc và request RL1 | Hôm nay = 06/12/2026 | - Số tài khoản, Họ tên trống<br>- Từ ngày = 06/11/2026; Đến ngày = 06/12/2026<br>- 3 droplist = "Tất cả"<br>- RL1 tự gọi 1 lần với fromDate = 06/11/2026, toDate = 06/12/2026, page = 1; không gửi custodyCd, fullName | Medium | Positive | EP | [GĐ] Q-01, Q-08 |
| TC_RL_UI_003 | BR-01 | DS đăng ký GD TP – Giao diện | Kiểm tra sắp xếp mặc định khi mở màn | PC-02 | 1. Quan sát 3 dòng đầu của bảng | REQ-A (04/12/2026 09:12:05), REQ-F (04/12/2026 08:47:51), REQ-B (03/12/2026 16:20:33); không có yêu cầu nào mới hơn | - Thứ tự: 069C100201 → 069C100318 → 069C100422<br>- STT 1, 2, 3<br>- Đang ở trang 1 | Medium | Positive | EP |  |
| TC_RL_UI_004 | BR-12, BR-13 | DS đăng ký GD TP – Giao diện | Kiểm tra hiển thị các cột của yêu cầu đủ thông tin | PC-03 | 1. Tìm dòng Số tài khoản 069C100201<br>2. Đọc từng cột | REQ-A | - Số tài khoản 069C100201 hiển thị dạng link<br>- Họ tên "Nguyễn Văn An"; Thời gian ghi nhận "04/12/2026 09:12:05"<br>- Loại đăng ký "Đăng ký NĐTCN, Đăng ký GD TP"; Mở tiểu khoản "Sub86, Sub88"; Kênh "App"<br>- Biểu mẫu: "Biểu mẫu 1 Xem In" và "Biểu mẫu 2 Xem In"<br>- 2 badge "Đang xử lý"; Lý do, Người cập nhật, Thời điểm cập nhật trống<br>- Thao tác: nút Chi tiết và Chỉnh sửa | Medium | Positive | EP |  |
| TC_RL_UI_005 | BR-17 | DS đăng ký GD TP – Giao diện | Kiểm tra màu badge theo từng trạng thái | PC-03 | 1. Quan sát badge của 4 dòng ở Test Data | REQ-A (Đang xử lý), REQ-E (Thất bại), REQ-G (Hoàn thành), REQ-F (mở TK Từ chối) | - Đang xử lý: badge vàng<br>- Thất bại: badge xám<br>- Hoàn thành: badge xanh lá<br>- Từ chối: badge đỏ | Low | UI | EP | Màu ở A11 là "Dự thảo" – đối chiếu Figma |
| TC_RL_UI_006 | BR-13 | DS đăng ký GD TP – Giao diện | Kiểm tra tooltip tên đầy đủ biểu mẫu khi rê chuột | PC-03 | 1. Rê chuột vào "Biểu mẫu 1" của 069C100201<br>2. Rê chuột vào "Biểu mẫu 2" của 069C100201 | REQ-A | - Bước 1: tooltip "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ"<br>- Bước 2: tooltip "Biểu mẫu Đăng ký dịch vụ GDTPRL" | Low | UI | EP |  |
| TC_RL_UI_007 | BR-24 | DS đăng ký GD TP – Giao diện | Kiểm tra bố cục popup Chỉnh sửa | PC-03 | 1. Click "Chỉnh sửa" tại dòng 069C100845 | REQ-C | - Tiêu đề "Chỉnh sửa trạng thái yêu cầu", nút X<br>- Khối chỉ đọc: Số tài khoản 069C100845, Họ tên Đặng Thị Lan, Thời gian ghi nhận, Kênh Web, hạng mục, kết quả mở sub<br>- 2 droplist Trạng thái ĐK mở TK, Trạng thái NĐTCN = "Đang xử lý"<br>- Textarea Ghi chú (bộ đếm 0 / 500); bảng Lịch sử: Loại trạng thái, Cũ → Mới, Người, Thời điểm, Ghi chú<br>- Nút "Hủy", "Lưu" | Low | UI | EG | Đối chiếu Figma |

### Bộ lọc (24 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_LOC_001 | BR-02, BR-03, BR-08, BR-09 | DS đăng ký GD TP – Bộ lọc | Kiểm tra tìm kiếm khi kết hợp nhiều điều kiện | PC-02; SOP-01 | 1. Nhập Số tài khoản<br>2. Chọn Trạng thái ĐK mở TK<br>3. Chọn Loại đăng ký<br>4. Đặt Từ ngày 01/12/2026, Đến ngày 06/12/2026<br>5. Click "Tìm kiếm" | Số TK = 100845; Trạng thái ĐK mở TK = Đang xử lý; Loại đăng ký = Đăng ký NĐTCN | - Bảng chỉ có 069C100845 (REQ-C); Tổng 1 bản ghi<br>- RL1 gửi custodyCd=100845, subOpenStatus=PROCESSING, type=CONSENT_PRO, page=1 | High | Positive | DT | [GĐ] giá trị type – Q-06 |
| TC_RL_LOC_002 | BR-02 | DS đăng ký GD TP – Bộ lọc | Kiểm tra tìm kiếm quay về trang 1 khi đang ở trang sau | PC-02; DS-NHIEU | 1. Chọn 10 bản ghi/trang, chuyển sang trang 3<br>2. Nhập Họ tên<br>3. Click "Tìm kiếm" | Họ tên = "Nguyễn" | - Pager chọn trang 1; STT bắt đầu từ 1<br>- RL1 gửi page=1 | Medium | Positive | EG |  |
| TC_RL_LOC_003 | BR-02 | DS đăng ký GD TP – Bộ lọc | Kiểm tra không lọc theo giá trị đang gõ khi chưa bấm Tìm kiếm | PC-03 | 1. Nhập Số tài khoản, không bấm Tìm kiếm<br>2. Chuyển sang trang 2 | Số TK = 069C100201 | - Trang 2 vẫn theo điều kiện lần Tìm kiếm trước (không lọc theo 069C100201) | Low | Negative | EG | [GĐ] phân trang dùng điều kiện đã áp dụng |
| TC_RL_LOC_004 | BR-03 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Số tài khoản theo một phần chuỗi | PC-03 | 1. Nhập Số tài khoản<br>2. Click "Tìm kiếm" | Số TK = 100201 | - Có dòng 069C100201<br>- Mọi dòng có Số TK chứa "100201" | Medium | Positive | EP |  |
| TC_RL_LOC_005 | BR-03 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Số tài khoản không phân biệt hoa thường | PC-03 | 1. Nhập Số tài khoản<br>2. Click "Tìm kiếm" | Số TK = 069c100201 | - Trả dòng 069C100201 | Medium | Positive | EP |  |
| TC_RL_LOC_006 | BR-03 | DS đăng ký GD TP – Bộ lọc | Kiểm tra nhập Số tài khoản 11 ký tự | PC-03 | 1. Gõ chuỗi vào ô Số tài khoản<br>2. Click "Tìm kiếm" | 069C1002011 (11 ký tự) | - Ô chỉ nhận 10 ký tự "069C100201"<br>- Trả dòng 069C100201 | Medium | Boundary | BVA | [GĐ] chặn nhập – Q-04 |
| TC_RL_LOC_007 | BR-03, BR-20 | DS đăng ký GD TP – Bộ lọc | Kiểm tra tìm Số tài khoản không tồn tại | PC-03 | 1. Nhập Số tài khoản<br>2. Click "Tìm kiếm" | Số TK = 069C999999 | - Bảng 1 dòng "Không có dữ liệu"<br>- Footer Tổng 0 bản ghi | Medium | Negative | EP |  |
| TC_RL_LOC_008 | BR-03 | DS đăng ký GD TP – Bộ lọc | Kiểm tra Số tài khoản có khoảng trắng đầu/cuối | PC-03 | 1. Nhập Số tài khoản<br>2. Click "Tìm kiếm" | " 069C100201 " (1 khoảng trắng đầu, 1 cuối) | - Trả dòng 069C100201 (đã trim) | Low | Negative | EG | [GĐ] Q-04 |
| TC_RL_LOC_009 | BR-04 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Họ tên không phân biệt hoa thường | PC-03 | 1. Nhập Họ tên<br>2. Click "Tìm kiếm" | Họ tên = "đặng thị lan" | - Trả dòng 069C100845 – Đặng Thị Lan | Medium | Positive | EP |  |
| TC_RL_LOC_010 | BR-04 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Họ tên theo một phần chuỗi | PC-03 | 1. Nhập Họ tên<br>2. Click "Tìm kiếm" | Họ tên = "Văn" | - Có 069C100201 (Nguyễn Văn An), 069C100956 (Bùi Văn Minh), 069C101178 (Đỗ Văn Phúc)<br>- Không có dòng nào Họ tên không chứa "Văn" | Medium | Positive | EP |  |
| TC_RL_LOC_011 | BR-04 | DS đăng ký GD TP – Bộ lọc | Kiểm tra nhập Họ tên đủ 200 ký tự | PC-03 | 1. Dán chuỗi vào ô Họ tên<br>2. Click "Tìm kiếm" | Chuỗi 200 ký tự "Nguyễn" lặp + "A" cho đủ 200 | - Ô nhận đủ 200 ký tự<br>- Tìm kiếm chạy, bảng "Không có dữ liệu"; không lỗi hệ thống | Low | Boundary | BVA |  |
| TC_RL_LOC_012 | BR-04 | DS đăng ký GD TP – Bộ lọc | Kiểm tra nhập Họ tên 201 ký tự | PC-03 | 1. Dán chuỗi vào ô Họ tên | Chuỗi 201 ký tự | - Ô chỉ giữ 200 ký tự đầu | Low | Boundary | BVA | [GĐ] Q-04 |
| TC_RL_LOC_013 | BR-04 | DS đăng ký GD TP – Bộ lọc | Kiểm tra Họ tên chứa chuỗi SQL injection | PC-03; SOP-01 | 1. Nhập Họ tên<br>2. Click "Tìm kiếm" | Họ tên = ' OR 1=1 -- | - Bảng "Không có dữ liệu"<br>- RL1 trả 200, không trả toàn bộ danh sách, không lỗi 500 | Medium | Security | EG |  |
| TC_RL_LOC_014 | BR-08 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Trạng thái ĐK mở TK = Từ chối | PC-03; SOP-01 | 1. Chọn Trạng thái ĐK mở TK<br>2. Click "Tìm kiếm" | Từ chối | - Có 069C100318 (REQ-F)<br>- Mọi dòng có badge mở TK "Từ chối"<br>- RL1 gửi subOpenStatus=REJECTED | Medium | Positive | EP |  |
| TC_RL_LOC_015 | BR-08 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Trạng thái NĐTCN = Hoàn thành | PC-03 | 1. Chọn Trạng thái NĐTCN<br>2. Click "Tìm kiếm" | Hoàn thành | - Có 069C100734 (REQ-G); không có 069C101178 (REQ-I, NĐTCN Đang xử lý)<br>- Mọi dòng có badge NĐTCN "Hoàn thành" | Medium | Positive | EP |  |
| TC_RL_LOC_016 | BR-08 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Trạng thái NĐTCN = Thất bại | PC-03 | 1. Chọn Trạng thái NĐTCN<br>2. Click "Tìm kiếm" | Thất bại | - Có 069C100507 (REQ-E) và 069C100956 (REQ-J)<br>- Mọi dòng có badge NĐTCN "Thất bại" | Medium | Positive | EP |  |
| TC_RL_LOC_017 | BR-08, BR-17 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc trạng thái loại trừ dòng không có hạng mục ("–") | PC-03 | 1. Chọn Trạng thái ĐK mở TK<br>2. Click "Tìm kiếm" | Đang xử lý | - Không có 069C100422 (REQ-B) và 069C100611 (REQ-H) – 2 dòng có mở TK "–"<br>- Có 069C100845 (REQ-C) | Medium | Negative | EP |  |
| TC_RL_LOC_018 | BR-02, BR-08 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc kết hợp 2 trạng thái không có bản ghi thỏa | PC-03 | 1. Chọn Trạng thái ĐK mở TK<br>2. Chọn Trạng thái NĐTCN<br>3. Click "Tìm kiếm" | Mở TK = Thất bại; NĐTCN = Hoàn thành (không có yêu cầu nào thỏa) | - Bảng "Không có dữ liệu" (chứng minh lọc AND, không phải OR) | Medium | Negative | DT |  |
| TC_RL_LOC_019 | BR-09 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Loại đăng ký = Đăng ký GD TP với yêu cầu có nhiều loại | PC-03 | 1. Chọn Loại đăng ký<br>2. Click "Tìm kiếm" | Đăng ký GD TP | - Có 069C100201 (REQ-A: "Đăng ký NĐTCN, Đăng ký GD TP")<br>- Không có 069C100422 (REQ-B: chỉ "Đăng ký NĐTCN") | Medium | Positive | EP | [GĐ] khớp "chứa" – Q-06 |
| TC_RL_LOC_020 | BR-09, BR-11 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc Loại đăng ký = Đăng ký NĐTCN | PC-03 | 1. Chọn Loại đăng ký<br>2. Click "Tìm kiếm" | Đăng ký NĐTCN | - Mọi dòng có "Đăng ký NĐTCN" trong cột Loại đăng ký (gồm REQ-A, REQ-B, REQ-C)<br>- Không có REQ-D (chỉ mở sub88) | Medium | Positive | EP | [GĐ] Q-05, Q-06 |
| TC_RL_LOC_021 | BR-10 | DS đăng ký GD TP – Bộ lọc | Kiểm tra "Làm mới" xóa điều kiện và tải lại | PC-03; SOP-01 | 1. Nhập Số TK, Họ tên, chọn 3 droplist, đổi Từ ngày 01/12/2026<br>2. Click "Tìm kiếm"<br>3. Click "Làm mới" | Số TK = 100845; Họ tên = Lan; Mở TK = Đang xử lý; NĐTCN = Đang xử lý; Loại = Đăng ký NĐTCN; hôm nay 06/12/2026 | - Số TK, Họ tên trống; 3 droplist "Tất cả"; Từ ngày 06/11/2026, Đến ngày 06/12/2026<br>- RL1 gọi lại với page=1, không gửi điều kiện cũ<br>- Bảng sắp mới → cũ, trang 1 | Medium | Positive | UC | [GĐ] tên nút – Q-08 |
| TC_RL_LOC_022 | BR-05 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc theo Từ ngày với yêu cầu ghi nhận 00:00:05 | PC-02 | 1. Đặt Từ ngày = Đến ngày<br>2. Click "Tìm kiếm" | REQ-K (receivedAt 03/12/2026 00:00:05); Từ ngày = Đến ngày = 03/12/2026 | - Có REQ-K trong kết quả | Medium | Boundary | BVA |  |
| TC_RL_LOC_023 | BR-05 | DS đăng ký GD TP – Bộ lọc | Kiểm tra lọc theo Đến ngày với yêu cầu ghi nhận 23:59:58 | PC-02 | 1. Đặt Từ ngày = Đến ngày<br>2. Click "Tìm kiếm" | REQ-L (receivedAt 02/12/2026 23:59:58); Từ ngày = Đến ngày = 02/12/2026 | - Có REQ-L trong kết quả | Medium | Boundary | BVA |  |
| TC_RL_LOC_024 | BR-05 | DS đăng ký GD TP – Bộ lọc | Kiểm tra yêu cầu ngày trước không lọt vào khoảng ngày sau | PC-02 | 1. Đặt Từ ngày = Đến ngày<br>2. Click "Tìm kiếm" | REQ-L (02/12/2026 23:59:58); Từ ngày = Đến ngày = 03/12/2026 | - Không có REQ-L trong kết quả | Medium | Boundary | BVA |  |

### Kiểm tra ngày (8 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_NGAY_001 | BR-06 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra tìm kiếm khi Từ ngày lớn hơn Đến ngày | PC-03; SOP-01 | 1. Đặt Từ ngày, Đến ngày<br>2. Click "Tìm kiếm" | Từ ngày 05/12/2026; Đến ngày 04/12/2026 | - Inline "Từ ngày không được lớn hơn Đến ngày"<br>- Không gọi RL1; bảng giữ kết quả trước | Medium | Negative | BVA |  |
| TC_RL_NGAY_002 | BR-06 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra tìm kiếm khi Từ ngày bằng Đến ngày | PC-02 | 1. Đặt Từ ngày, Đến ngày<br>2. Click "Tìm kiếm" | Từ ngày = Đến ngày = 04/12/2026 | - Không có lỗi inline<br>- Chỉ hiện yêu cầu có Thời gian ghi nhận ngày 04/12/2026 (REQ-A, REQ-F) | Medium | Boundary | BVA |  |
| TC_RL_NGAY_003 | BR-07 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra khoảng ngày đúng 90 ngày | PC-02; SOP-01 | 1. Đặt Từ ngày, Đến ngày<br>2. Click "Tìm kiếm" | Từ ngày 07/09/2026; Đến ngày 06/12/2026 (chênh 90 ngày) | - Không có lỗi<br>- RL1 gọi với fromDate 07/09/2026, toDate 06/12/2026 | Medium | Boundary | BVA | [GĐ] cách tính – Q-02 |
| TC_RL_NGAY_004 | BR-07 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra khoảng ngày 91 ngày | PC-03; SOP-01 | 1. Đặt Từ ngày, Đến ngày<br>2. Click "Tìm kiếm" | Từ ngày 06/09/2026; Đến ngày 06/12/2026 (chênh 91 ngày) | - Inline "Khoảng thời gian tìm kiếm tối đa 90 ngày"<br>- Không gọi RL1; bảng giữ kết quả trước | Medium | Boundary | BVA | [GĐ] Q-02 |
| TC_RL_NGAY_005 | BR-07 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra khoảng ngày 89 ngày | PC-02 | 1. Đặt Từ ngày, Đến ngày<br>2. Click "Tìm kiếm" | Từ ngày 08/09/2026; Đến ngày 06/12/2026 | - Không có lỗi; bảng tải kết quả | Low | Boundary | BVA | [GĐ] Q-02 |
| TC_RL_NGAY_006 | BR-06 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra nhập tay ngày không tồn tại | PC-02 | 1. Gõ tay vào ô Từ ngày<br>2. Click "Tìm kiếm" | Từ ngày = 31/04/2026 | - Không chấp nhận giá trị (báo lỗi hoặc không cho nhập)<br>- Không gọi RL1 | Low | Negative | EG | [GĐ] message – Q-03 |
| TC_RL_NGAY_007 | BR-06 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra tìm kiếm khi xóa trống Từ ngày | PC-02; SOP-01 | 1. Xóa giá trị ô Từ ngày<br>2. Click "Tìm kiếm" | Từ ngày = trống | - Báo lỗi bắt buộc tại Từ ngày<br>- Không gọi RL1 | Low | Negative | EG | [GĐ] Q-03 |
| TC_RL_NGAY_008 | BR-06 | DS đăng ký GD TP – Kiểm tra ngày | Kiểm tra lỗi inline mất sau khi sửa ngày hợp lệ | PC-02 | 1. Đặt Từ ngày 05/12/2026, Đến ngày 04/12/2026, click "Tìm kiếm"<br>2. Sửa Từ ngày = 01/12/2026<br>3. Click "Tìm kiếm" | Như Steps | - Bước 1: hiện E01<br>- Bước 3: E01 biến mất; bảng tải kết quả 01/12–04/12/2026 | Low | Positive | EG |  |

### Kết quả danh sách (11 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_KQ_001 | BR-11, BR-12 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra yêu cầu mới gửi từ App xuất hiện trên danh sách | PC-02; SOP-03 | 1. Thực hiện SOP-03 cho TK test, ghi lại giờ OTP thành công (T)<br>2. Trên Portal click "Tìm kiếm" | TK-NEW (TH2: chưa sub86, sub88, NĐTCN), kênh App | - Dòng mới ở đầu bảng, Số TK = TK-NEW<br>- Thời gian ghi nhận = T (lệch ≤ 1 giây)<br>- Loại "Đăng ký NĐTCN, Đăng ký GD TP"; Mở tiểu khoản "Sub86, Sub88"; Kênh "App"; có Biểu mẫu 1, 2<br>- 2 badge theo kết quả tạo yêu cầu (Đang xử lý nếu SHBond nhận) | High | Positive | UC | Tích hợp REG.APP.02 |
| TC_RL_KQ_002 | BR-11 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra yêu cầu gửi từ Web hiển thị Kênh Web | PC-02; SOP-03 | 1. Thực hiện SOP-03 trên SH Smart Web (REG.WEB.02)<br>2. Click "Tìm kiếm" trên Portal | TK-NEW2 (TH4) | - Dòng mới có Kênh "Web"; Loại "Đăng ký NĐTCN"; Mở tiểu khoản "–"; chỉ Biểu mẫu 1 | Medium | Positive | EP |  |
| TC_RL_KQ_003 | BR-11 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra yêu cầu chưa xác thực OTP không có trên danh sách | PC-02 | 1. Trên App: bấm đăng ký, xác nhận consent, đến màn OTP<br>2. Nhập OTP sai 1 lần rồi thoát<br>3. Trên Portal click "Tìm kiếm" với Số TK của TK test | TK-NEW3; OTP = 000000 | - Bảng "Không có dữ liệu" cho TK-NEW3 | High | Negative | UC |  |
| TC_RL_KQ_004 | BR-11, BR-13 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra hiển thị yêu cầu chỉ mở sub88 (TH3) | PC-03 | 1. Tìm dòng 069C100990 | REQ-D | - Có dòng 069C100990; Mở tiểu khoản "Sub88"<br>- Cột Biểu mẫu trống, không có Xem/In<br>- Trạng thái NĐTCN "–"; Trạng thái ĐK mở TK "Đang xử lý"<br>- Loại đăng ký "–" | Medium | Positive | EP | [GĐ] Loại đăng ký – Q-05 |
| TC_RL_KQ_005 | BR-11, BR-17 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra yêu cầu Thất bại vẫn có trên danh sách | PC-03 | 1. Tìm dòng 069C100507 | REQ-E | - Có dòng 069C100507; 2 badge xám "Thất bại"<br>- Không có nút Chỉnh sửa | High | Positive | EP |  |
| TC_RL_KQ_006 | BR-12, BR-17 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra yêu cầu chỉ đăng ký NĐTCN | PC-03 | 1. Tìm dòng 069C100422 | REQ-B | - Loại "Đăng ký NĐTCN"; Mở tiểu khoản "–"<br>- Trạng thái ĐK mở TK "–"; Trạng thái NĐTCN badge "Đang xử lý" | Medium | Positive | EP |  |
| TC_RL_KQ_007 | BR-18 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra Lý do khi trạng thái Thất bại | PC-03 | 1. Đọc cột Lý do của 2 dòng | REQ-E; REQ-J | - 069C100507: "Trạng thái tài khoản không khớp yêu cầu"<br>- 069C100956: "Đang có yêu cầu Đang xử lý" | Medium | Positive | EP | [GĐ] định dạng – Q-07 |
| TC_RL_KQ_008 | BR-18 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra Lý do khi mở TK bị Flex từ chối | PC-03 | 1. Đọc cột Lý do dòng 069C100318 | REQ-F (Flex trả FLX-OUT-OF-TIME) | - Lý do "Mở TK: FLX-OUT-OF-TIME" | Medium | Positive | EP |  |
| TC_RL_KQ_009 | BR-18 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra Lý do khi NĐTCN bị Vận hành từ chối | PC-03 | 1. Đọc cột Lý do dòng 069C100611 | REQ-H (ghi chú "VSD từ chối – thiếu hồ sơ") | - Lý do "NĐTCN: VSD từ chối – thiếu hồ sơ" | Medium | Positive | EP | [GĐ] tiền tố – Q-07 |
| TC_RL_KQ_010 | BR-18 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra Lý do khi cả 2 trạng thái đều Từ chối | PC-03 | 1. Đọc cột Lý do dòng REQ-M | REQ-M: mở TK Từ chối (FLX-ACC-NOT-FOUND), NĐTCN Từ chối (ghi chú "Thiếu hồ sơ") | - Hiện đủ 2 lý do: "Mở TK: FLX-ACC-NOT-FOUND" và "NĐTCN: Thiếu hồ sơ" | Low | Negative | EG | [GĐ] Q-07 |
| TC_RL_KQ_011 | BR-18 | DS đăng ký GD TP – Kết quả danh sách | Kiểm tra Lý do để trống khi Hoàn thành | PC-03 | 1. Đọc cột Lý do dòng 069C100734 | REQ-G | - Lý do trống | Low | Positive | EP |  |

### Biểu mẫu (8 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_BM_001 | BR-14 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra Xem Biểu mẫu 1 | PC-03; SOP-01 | 1. Click "Xem" cạnh Biểu mẫu 1 dòng 069C100201 | REQ-A | - Mở PDF (tab mới hoặc modal) "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ" với thông tin KH Nguyễn Văn An, 069C100201<br>- RL3 trả 200, Content-Type application/pdf | High | Positive | UC | [GĐ] cách mở – Q-18 |
| TC_RL_BM_002 | BR-14 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra Xem Biểu mẫu 2 | PC-03 | 1. Click "Xem" cạnh Biểu mẫu 2 dòng 069C100201 | REQ-A | - Mở PDF "Biểu mẫu Đăng ký dịch vụ GDTPRL" của KH 069C100201 | High | Positive | UC |  |
| TC_RL_BM_003 | BR-14 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra biểu mẫu là bản KH đã đồng ý, không sinh lại | PC-03 | 1. Click "Xem" Biểu mẫu 1 của TK-NEW (KQ_001), lưu file F1<br>2. Đổi SĐT của KH trên Flex/Core; tăng version Biểu mẫu 1 trên Portal (nếu được)<br>3. Click "Xem" lại Biểu mẫu 1, lưu file F2 | TK-NEW; SĐT cũ 0912345678 → mới 0987654321 | - F2 vẫn ghi SĐT 0912345678 và version cũ<br>- F1 và F2 giống hệt (cùng kích thước, cùng nội dung) | High | Integration | EG | Bằng chứng consent – rủi ro R3 |
| TC_RL_BM_004 | BR-13 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra yêu cầu chỉ có 1 biểu mẫu | PC-03 | 1. Đọc cột Biểu mẫu dòng 069C100422 | REQ-B | - Chỉ có "Biểu mẫu 1 Xem In"; không có Biểu mẫu 2 | Medium | Positive | EP |  |
| TC_RL_BM_005 | BR-15 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra In Biểu mẫu 1 | PC-03 | 1. Click "In" cạnh Biểu mẫu 1 dòng 069C100201 | REQ-A | - Hộp thoại in của trình duyệt mở, xem trước đúng nội dung PDF Biểu mẫu 1 của 069C100201 | Medium | Positive | UC |  |
| TC_RL_BM_006 | BR-16 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra Xem biểu mẫu khi mất kết nối tải file | PC-03; SOP-01 | 1. DevTools › Network › Block request URL "/forms/"<br>2. Click "Xem" Biểu mẫu 1 dòng 069C100201 | REQ-A | - Toast "Không tải được biểu mẫu. Vui lòng thử lại."<br>- Không mở tab/modal trống | Medium | Negative | EG |  |
| TC_RL_BM_007 | BR-16 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra In biểu mẫu khi lỗi tải file | PC-03; SOP-01 | 1. Block request "/forms/" như BM_006<br>2. Click "In" Biểu mẫu 1 dòng 069C100201 | REQ-A | - Toast "Không tải được biểu mẫu. Vui lòng thử lại."<br>- Không mở hộp thoại in | Medium | Negative | EG |  |
| TC_RL_BM_008 | BR-16 | DS đăng ký GD TP – Biểu mẫu | Kiểm tra Xem khi file biểu mẫu không tồn tại | PC-03; SOP-01 | 1. DevTools › Override response RL3 trả 404<br>2. Click "Xem" Biểu mẫu 2 dòng 069C100201 | REQ-A | - Toast "Không tải được biểu mẫu. Vui lòng thử lại."; không mở PDF | Medium | Negative | EG |  |

### Phân trang (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_PT_001 | BR-19 | DS đăng ký GD TP – Phân trang | Kiểm tra phân trang mặc định | PC-02; DS-NHIEU | 1. Quan sát bảng và footer | DS-NHIEU: 128 yêu cầu trong 30 ngày | - 10 dòng, STT 1–10<br>- Footer "Tổng bản ghi" = 128; trang 1 / 13; "10 bản ghi / trang" | Medium | Positive | EP | [GĐ] mặc định 10 theo Figma |
| TC_RL_PT_002 | BR-19 | DS đăng ký GD TP – Phân trang | Kiểm tra chọn 20 bản ghi/trang | PC-02; DS-NHIEU; SOP-01 | 1. Chọn "20 bản ghi / trang" | 128 yêu cầu | - 20 dòng, STT 1–20; 7 trang<br>- RL1 gửi size=20, page=1 | Medium | Positive | EP |  |
| TC_RL_PT_003 | BR-19 | DS đăng ký GD TP – Phân trang | Kiểm tra chọn 50 bản ghi/trang | PC-02; DS-NHIEU | 1. Chọn "50 bản ghi / trang" | 128 yêu cầu | - 50 dòng, STT 1–50; 3 trang | Low | Positive | EP |  |
| TC_RL_PT_004 | BR-19, BR-12 | DS đăng ký GD TP – Phân trang | Kiểm tra STT liên tục khi sang trang 2 | PC-02; DS-NHIEU | 1. Chọn 10 bản ghi/trang<br>2. Click trang 2 | 128 yêu cầu | - STT 11–20<br>- Dòng 11 là bản ghi kế tiếp dòng 10 trang 1 (theo thời gian giảm dần) | Medium | Positive | EP |  |
| TC_RL_PT_005 | BR-19 | DS đăng ký GD TP – Phân trang | Kiểm tra trang cuối | PC-02; DS-NHIEU | 1. Chọn 10 bản ghi/trang<br>2. Click trang 13 | 128 yêu cầu | - 8 dòng, STT 121–128; nút trang sau disable | Low | Boundary | BVA |  |

### Xuất Excel (7 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_XLS_001 | BR-21 | DS đăng ký GD TP – Xuất Excel | Kiểm tra Xuất Excel theo điều kiện lọc | PC-03; SOP-01 | 1. Chọn Trạng thái NĐTCN = Đang xử lý, click "Tìm kiếm", ghi số Tổng bản ghi (N)<br>2. Click "Xuất Excel" | Từ 01/12/2026 – Đến 06/12/2026; NĐTCN = Đang xử lý | - Tải về file DanhSachDangKyGDTP_<yyyyMMdd_HHmmss>.xlsx (thời điểm xuất)<br>- File có N dòng dữ liệu, mọi dòng Trạng thái NĐTCN = Đang xử lý<br>- RL4 gửi cùng tham số lọc với RL1 | High | Positive | UC |  |
| TC_RL_XLS_002 | BR-21 | DS đăng ký GD TP – Xuất Excel | Kiểm tra danh sách cột của file Excel | PC-03 | 1. Click "Xuất Excel"<br>2. Mở file | Bộ lọc mặc định | - Đúng 14 cột theo thứ tự: STT, Số tài khoản, Họ tên, Thời gian ghi nhận, Loại đăng ký, Mở tiểu khoản, Kênh, Biểu mẫu đã đồng ý (tên), Trạng thái yêu cầu ĐK mở tiểu khoản, Trạng thái yêu cầu NĐTCN, Lý do, Người cập nhật, Thời điểm cập nhật, Ghi chú | Medium | Positive | EP |  |
| TC_RL_XLS_003 | BR-21 | DS đăng ký GD TP – Xuất Excel | Kiểm tra Xuất Excel lấy toàn bộ bản ghi, không chỉ trang hiện tại | PC-02; DS-NHIEU | 1. Chọn 10 bản ghi/trang, đang ở trang 2<br>2. Click "Xuất Excel" | 128 yêu cầu | - File có 128 dòng dữ liệu, STT 1–128 | High | Positive | EP |  |
| TC_RL_XLS_004 | BR-21 | DS đăng ký GD TP – Xuất Excel | Kiểm tra dữ liệu từng dòng Excel khớp màn hình | PC-03 | 1. Click "Xuất Excel"<br>2. So 3 dòng với màn hình | REQ-A, REQ-F, REQ-H | - Giá trị 11 cột đầu khớp màn hình<br>- "Biểu mẫu đã đồng ý" ghi tên đầy đủ (VD REQ-A: "Biểu mẫu Đăng ký rà soát, xác nhận NĐTCKCN định kỳ", "Biểu mẫu Đăng ký dịch vụ GDTPRL")<br>- REQ-H: Người cập nhật vh.minhtuan, Thời điểm 03/12/2026 17:05:40, Ghi chú "VSD từ chối – thiếu hồ sơ" | Medium | Positive | EP | [GĐ] cột Ghi chú – Q-16 |
| TC_RL_XLS_005 | BR-21 | DS đăng ký GD TP – Xuất Excel | Kiểm tra Xuất Excel không dùng giá trị lọc chưa áp dụng | PC-03 | 1. Chọn NĐTCN = Hoàn thành, click "Tìm kiếm"<br>2. Đổi NĐTCN = Đang xử lý, không bấm Tìm kiếm<br>3. Click "Xuất Excel" | Như Steps | - File chỉ có dòng NĐTCN = Hoàn thành (điều kiện đã áp dụng ở bước 1) | Medium | Negative | EG | Bổ sung B5 |
| TC_RL_XLS_006 | BR-20 | DS đăng ký GD TP – Xuất Excel | Kiểm tra nút Xuất Excel khi không có dữ liệu | PC-03 | 1. Nhập Số TK, click "Tìm kiếm"<br>2. Click "Xuất Excel" | Số TK = 069C999999 | - Nút "Xuất Excel" disable<br>- Không tải file, không gọi RL4 | Medium | Negative | EP |  |
| TC_RL_XLS_007 | BR-21 | DS đăng ký GD TP – Xuất Excel | Kiểm tra double-click Xuất Excel | PC-03; SOP-01 | 1. Double-click "Xuất Excel" | Bộ lọc mặc định | - Chỉ 1 request RL4, 1 file tải về | Low | Negative | EG | [GĐ] chống bấm lặp |

### Chi tiết (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_CT_001 | BR-22 | DS đăng ký GD TP – Chi tiết | Kiểm tra mở popup chi tiết bằng nút Chi tiết | PC-03; SOP-01 | 1. Click nút Chi tiết dòng 069C100201 | REQ-A | - Popup có: Số TK, Họ tên, Thời gian ghi nhận, Kênh App, hạng mục (NĐTCN, GD TP, Sub86, Sub88), kết quả mở sub, Lịch sử trạng thái<br>- RL2 GET /registrations/{id} trả 200 | Medium | Positive | UC |  |
| TC_RL_CT_002 | BR-22 | DS đăng ký GD TP – Chi tiết | Kiểm tra mở popup chi tiết bằng link Số tài khoản | PC-03 | 1. Click link 069C100201 | REQ-A | - Mở cùng popup chi tiết như CT_001, cùng dữ liệu | Medium | Positive | UC |  |
| TC_RL_CT_003 | BR-22 | DS đăng ký GD TP – Chi tiết | Kiểm tra popup chi tiết không cho sửa | PC-03 | 1. Click nút Chi tiết dòng 069C100845 | REQ-C (2 trạng thái Đang xử lý) | - Không có droplist sửa, ô Ghi chú, nút Lưu<br>- Chỉ đóng được bằng X / Đóng | Low | Negative | EG | [GĐ] Q-15 |
| TC_RL_CT_004 | BR-22, BR-28 | DS đăng ký GD TP – Chi tiết | Kiểm tra lịch sử trạng thái trên popup chi tiết | PC-03 | 1. Click nút Chi tiết dòng 069C100611 | REQ-H | - Dòng 1: NĐTCN, – → Đang xử lý, Hệ thống, thời điểm tạo<br>- Dòng 2: NĐTCN, Đang xử lý → Từ chối, vh.minhtuan, 03/12/2026 17:05:40, "VSD từ chối – thiếu hồ sơ" | Medium | Positive | UC |  |

### Nút Chỉnh sửa (8 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_CS_001 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi cả 2 trạng thái Đang xử lý | PC-03 | 1. Quan sát cột Thao tác dòng 069C100845 | REQ-C | - Có nút Chỉnh sửa | Medium | Positive | DT |  |
| TC_RL_CS_002 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi mở TK Từ chối, NĐTCN Đang xử lý | PC-03 | 1. Quan sát cột Thao tác dòng 069C100318 | REQ-F | - Có nút Chỉnh sửa | Medium | Positive | DT |  |
| TC_RL_CS_003 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi mở TK "–", NĐTCN Đang xử lý | PC-03 | 1. Quan sát cột Thao tác dòng 069C100422 | REQ-B | - Có nút Chỉnh sửa | Medium | Positive | DT |  |
| TC_RL_CS_004 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi mở TK Đang xử lý, NĐTCN "–" | PC-03 | 1. Quan sát cột Thao tác dòng 069C100990 | REQ-D | - Có nút Chỉnh sửa | Medium | Positive | DT |  |
| TC_RL_CS_005 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi cả 2 Hoàn thành | PC-03 | 1. Quan sát cột Thao tác dòng 069C100734 | REQ-G | - Không có nút Chỉnh sửa; chỉ có Chi tiết | Medium | Negative | DT |  |
| TC_RL_CS_006 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi cả 2 Thất bại | PC-03 | 1. Quan sát cột Thao tác dòng 069C100507 | REQ-E | - Không có nút Chỉnh sửa | Medium | Negative | DT |  |
| TC_RL_CS_007 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi mở TK "–", NĐTCN Từ chối | PC-03 | 1. Quan sát cột Thao tác dòng 069C100611 | REQ-H | - Không có nút Chỉnh sửa | Medium | Negative | DT |  |
| TC_RL_CS_008 | BR-23 | DS đăng ký GD TP – Nút Chỉnh sửa | Kiểm tra nút Chỉnh sửa khi mở TK "–", NĐTCN Thất bại | PC-03 | 1. Quan sát cột Thao tác dòng 069C100956 | REQ-J | - Không có nút Chỉnh sửa | Low | Negative | DT |  |

### Popup Chỉnh sửa (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_POP_001 | BR-24 | DS đăng ký GD TP – Popup Chỉnh sửa | Kiểm tra giá trị droplist trạng thái khi đang Đang xử lý | PC-03 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Mở droplist Trạng thái ĐK mở TK | REQ-C | - Mặc định "Đang xử lý"<br>- Có đúng 3 lựa chọn: Đang xử lý, Hoàn thành, Từ chối (không có Thất bại) | Medium | Positive | EP |  |
| TC_RL_POP_002 | BR-24, BR-25 | DS đăng ký GD TP – Popup Chỉnh sửa | Kiểm tra droplist readonly khi trạng thái đã Từ chối | PC-03 | 1. Click "Chỉnh sửa" dòng 069C100318<br>2. Click droplist Trạng thái ĐK mở TK | REQ-F | - Droplist mở TK hiển thị "Từ chối", không mở được (readonly)<br>- Droplist NĐTCN sửa được | High | Negative | ST |  |
| TC_RL_POP_003 | BR-24 | DS đăng ký GD TP – Popup Chỉnh sửa | Kiểm tra droplist khi yêu cầu không có hạng mục mở sub | PC-03 | 1. Click "Chỉnh sửa" dòng 069C100422<br>2. Click droplist Trạng thái ĐK mở TK | REQ-B | - Droplist mở TK hiển thị "–", readonly | Medium | Negative | EP |  |
| TC_RL_POP_004 | BR-24, BR-25 | DS đăng ký GD TP – Popup Chỉnh sửa | Kiểm tra droplist readonly khi trạng thái đã Hoàn thành | PC-03 | 1. Click "Chỉnh sửa" dòng 069C101178<br>2. Click droplist Trạng thái ĐK mở TK | REQ-I | - Droplist mở TK hiển thị "Hoàn thành", readonly; droplist NĐTCN sửa được | Medium | Negative | ST |  |

### Cập nhật trạng thái (11 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_UPD_001 | BR-25, BR-27, BR-28 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra đổi Trạng thái mở TK sang Hoàn thành (tra soát kẹt Đang xử lý) | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng 069C100990<br>2. Chọn Trạng thái ĐK mở TK = Hoàn thành<br>3. Click "Lưu"<br>4. Click "Xác nhận" ở popup C01 | REQ-D; user vh.qa01 | - C01: "Xác nhận cập nhật trạng thái yêu cầu của TK 069C100990: Trạng thái mở TK "Hoàn thành"?"<br>- Toast "Cập nhật thông tin thành công"; popup đóng<br>- Dòng: badge mở TK xanh "Hoàn thành"; Người cập nhật vh.qa01; Thời điểm cập nhật = lúc lưu; nút Chỉnh sửa ẩn<br>- RL5 body chỉ có subOpenStatus=COMPLETED, version; không có proInvestorStatus | High | Positive | ST | [GĐ] nút C01 – Q-09; Q-11 |
| TC_RL_UPD_002 | BR-25, BR-26, BR-27, BR-18 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra đổi Trạng thái NĐTCN sang Từ chối có Ghi chú | PC-03 | 1. Click "Chỉnh sửa" dòng 069C100422<br>2. Chọn Trạng thái NĐTCN = Từ chối<br>3. Nhập Ghi chú<br>4. Click "Lưu", click "Xác nhận" | REQ-B; Ghi chú = "VSD từ chối ghi nhận NĐTCN – thiếu hồ sơ chứng minh" | - Toast "Cập nhật thông tin thành công"<br>- Badge NĐTCN đỏ "Từ chối"; Lý do "NĐTCN: VSD từ chối ghi nhận NĐTCN – thiếu hồ sơ chứng minh"; nút Chỉnh sửa ẩn<br>- Chi tiết › Lịch sử thêm dòng: NĐTCN, Đang xử lý → Từ chối, vh.qa01, thời điểm lưu, ghi chú trên | High | Positive | ST |  |
| TC_RL_UPD_003 | BR-27, BR-28 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra đổi cả 2 trạng thái trong 1 lần lưu | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn mở TK = Hoàn thành; NĐTCN = Từ chối<br>3. Nhập Ghi chú<br>4. Click "Lưu", click "Xác nhận" | REQ-C; Ghi chú = "VSD từ chối ghi nhận NĐTCN – thiếu hồ sơ chứng minh" (49 ký tự) | - C01 liệt kê: Trạng thái mở TK "Hoàn thành", Trạng thái NĐTCN "Từ chối"<br>- Toast S01; 2 badge cập nhật; RL5 gửi 1 request có cả 2 trường<br>- Lịch sử thêm 2 dòng riêng (ĐK mở TK: Đang xử lý → Hoàn thành; NĐTCN: Đang xử lý → Từ chối), cùng người, cùng thời điểm | High | Positive | ST |  |
| TC_RL_UPD_004 | BR-25, BR-26 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra đổi NĐTCN sang Hoàn thành không nhập Ghi chú | PC-03 | 1. Click "Chỉnh sửa" dòng 069C101178<br>2. Chọn NĐTCN = Hoàn thành, để trống Ghi chú<br>3. Click "Lưu", click "Xác nhận" | REQ-I | - Không có lỗi E05; lưu được, toast S01<br>- Badge NĐTCN "Hoàn thành"; nút Chỉnh sửa ẩn (mở TK đã Hoàn thành) | Medium | Positive | DT |  |
| TC_RL_UPD_005 | BR-25, BR-23 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra chỉ đổi 1 trường, trường còn lại giữ Đang xử lý | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng REQ-A2<br>2. Giữ mở TK = Đang xử lý; chọn NĐTCN = Hoàn thành<br>3. Click "Lưu", click "Xác nhận" | REQ-A2 (bản sao REQ-A, 2 trạng thái Đang xử lý) | - RL5 chỉ gửi proInvestorStatus=COMPLETED<br>- Mở TK vẫn "Đang xử lý"; nút Chỉnh sửa vẫn hiện<br>- Lịch sử chỉ thêm 1 dòng NĐTCN | Medium | Positive | ST |  |
| TC_RL_UPD_006 | BR-26 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra lưu Ghi chú khi đổi sang Hoàn thành | PC-03 | 1. Click "Chỉnh sửa" dòng REQ-C2<br>2. Chọn mở TK = Hoàn thành<br>3. Nhập Ghi chú<br>4. Click "Lưu", click "Xác nhận" | REQ-C2; Ghi chú = "Đã tra soát Flex – mở đủ Sub88" | - Toast S01; Lịch sử dòng ĐK mở TK có ghi chú "Đã tra soát Flex – mở đủ Sub88" | Low | Positive | EP |  |
| TC_RL_UPD_007 | BR-27 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra Hủy ở popup Chỉnh sửa | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn mở TK = Hoàn thành<br>3. Click "Hủy" | REQ-C | - Popup đóng; dòng giữ 2 badge "Đang xử lý"<br>- Không gọi RL5; Lịch sử không thêm dòng | Medium | Negative | UC |  |
| TC_RL_UPD_008 | BR-27 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra Hủy ở popup xác nhận C01 | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn mở TK = Hoàn thành, click "Lưu"<br>3. Click "Hủy" ở C01 | REQ-C | - C01 đóng, quay lại popup Chỉnh sửa, mở TK vẫn chọn "Hoàn thành"<br>- Không gọi RL5; dòng không đổi | Medium | Negative | UC | [GĐ] Q-09 |
| TC_RL_UPD_009 | BR-27 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra đóng popup Chỉnh sửa bằng nút X | PC-03 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn NĐTCN = Hoàn thành<br>3. Click X | REQ-C | - Popup đóng; không gọi RL5; dòng không đổi | Low | Negative | UC |  |
| TC_RL_UPD_010 | BR-30 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra gửi noti/email KH sau khi cập nhật | PC-03 | 1. Thực hiện như UPD_002 với TK test có email, cài App<br>2. Kiểm tra App và hộp mail của KH | TK-NEW2 (NĐTCN Đang xử lý); email qa.shbond01@gmail.com | - KH nhận 1 noti App và 1 email về kết quả yêu cầu đăng ký NĐTCN (Từ chối)<br>- Không nhận thông báo khi chỉ bấm Hủy | Medium | Integration | UC | [GĐ] kênh, nội dung – Q-10 |
| TC_RL_UPD_011 | BR-27, BR-28 | DS đăng ký GD TP – Cập nhật trạng thái | Kiểm tra double-click Xác nhận ở C01 | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng REQ-A3, chọn NĐTCN = Hoàn thành, click "Lưu"<br>2. Double-click "Xác nhận" | REQ-A3 (2 trạng thái Đang xử lý) | - Chỉ 1 request RL5 thành công (request thứ 2 không gửi hoặc bị E04)<br>- Lịch sử chỉ 1 dòng NĐTCN; KH chỉ nhận 1 thông báo | Medium | Negative | EG |  |

### Validation popup (7 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_VAL_001 | BR-26 | DS đăng ký GD TP – Validation popup | Kiểm tra Lưu khi không đổi trạng thái nào | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Click "Lưu" | REQ-C | - Inline "Không có thông tin nào thay đổi"<br>- Không hiện C01; không gọi RL5 | Medium | Negative | EP |  |
| TC_RL_VAL_002 | BR-26 | DS đăng ký GD TP – Validation popup | Kiểm tra Lưu khi đổi sang Từ chối mà để trống Ghi chú | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn NĐTCN = Từ chối, để trống Ghi chú<br>3. Click "Lưu" | REQ-C | - Inline "Vui lòng nhập Ghi chú khi Từ chối" tại Ghi chú<br>- Không hiện C01; không gọi RL5; trạng thái không đổi | High | Negative | EP |  |
| TC_RL_VAL_003 | BR-26 | DS đăng ký GD TP – Validation popup | Kiểm tra Ghi chú chỉ có khoảng trắng khi Từ chối | PC-03; SOP-01 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn mở TK = Từ chối<br>3. Nhập Ghi chú, click "Lưu" | REQ-C; Ghi chú = 5 dấu cách | - Inline "Vui lòng nhập Ghi chú khi Từ chối"<br>- Không gọi RL5 | Medium | Negative | EG | [GĐ] trim – Q-04 |
| TC_RL_VAL_004 | BR-26 | DS đăng ký GD TP – Validation popup | Kiểm tra Ghi chú đủ 500 ký tự | PC-03 | 1. Click "Chỉnh sửa" dòng REQ-C3<br>2. Chọn NĐTCN = Từ chối<br>3. Dán Ghi chú<br>4. Click "Lưu", click "Xác nhận" | REQ-C3; Ghi chú 500 ký tự (chuỗi "Thiếu hồ sơ " lặp, cắt đủ 500) | - Bộ đếm "500 / 500"; lưu được, toast S01<br>- Lịch sử lưu đủ 500 ký tự, không bị cắt | Medium | Boundary | BVA |  |
| TC_RL_VAL_005 | BR-26 | DS đăng ký GD TP – Validation popup | Kiểm tra Ghi chú 501 ký tự | PC-03 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn NĐTCN = Từ chối<br>3. Dán Ghi chú 501 ký tự | REQ-C; chuỗi 501 ký tự | - Ô chỉ nhận 500 ký tự; bộ đếm "500 / 500" | Medium | Boundary | BVA | [GĐ] chặn nhập – Q-04 |
| TC_RL_VAL_006 | BR-26, BR-28 | DS đăng ký GD TP – Validation popup | Kiểm tra Ghi chú chứa mã script | PC-03 | 1. Click "Chỉnh sửa" dòng REQ-C4<br>2. Chọn NĐTCN = Từ chối<br>3. Nhập Ghi chú, click "Lưu", "Xác nhận"<br>4. Mở Chi tiết | REQ-C4; Ghi chú = <script>alert(1)</script> | - Không bật hộp thoại alert ở popup, bảng, Chi tiết<br>- Cột Lý do và Lịch sử hiển thị nguyên văn chuỗi dạng text | High | Security | EG |  |
| TC_RL_VAL_007 | BR-26 | DS đăng ký GD TP – Validation popup | Kiểm tra đổi Từ chối rồi đổi về Đang xử lý ở cả 2 trường | PC-03 | 1. Click "Chỉnh sửa" dòng 069C100845<br>2. Chọn mở TK = Từ chối, rồi chọn lại Đang xử lý<br>3. Click "Lưu" | REQ-C | - Inline "Không có thông tin nào thay đổi"; không gọi RL5 | Low | Negative | EG |  |

### Chuyển trạng thái không hợp lệ (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_ST_001 | BR-25, BR-34 | DS đăng ký GD TP – Chuyển trạng thái không hợp lệ | Kiểm tra API đổi trạng thái đã Hoàn thành | SOP-02 | 1. Gọi PUT /api/v1/bond/portal/registrations/{id}/status | REQ-G; body {"subOpenStatus":"REJECTED","note":"test","version":<hiện tại>} | - HTTP 400, báo chuyển trạng thái không hợp lệ<br>- Mở TK vẫn "Hoàn thành"; Lịch sử không thêm dòng | High | Negative | ST | [GĐ] mã lỗi – Q-13 |
| TC_RL_ST_002 | BR-25, BR-34 | DS đăng ký GD TP – Chuyển trạng thái không hợp lệ | Kiểm tra API đổi trạng thái Thất bại sang Hoàn thành | SOP-02 | 1. Gọi PUT …/registrations/{id}/status | REQ-E; body {"proInvestorStatus":"COMPLETED","version":<hiện tại>} | - HTTP 400; NĐTCN vẫn "Thất bại"; không ghi lịch sử, không gửi noti | High | Negative | ST | [GĐ] Q-13 |
| TC_RL_ST_003 | BR-25, BR-34 | DS đăng ký GD TP – Chuyển trạng thái không hợp lệ | Kiểm tra API đổi Từ chối về Đang xử lý | SOP-02 | 1. Gọi PUT …/registrations/{id}/status | REQ-H; body {"proInvestorStatus":"PROCESSING","version":<hiện tại>} | - HTTP 400; NĐTCN vẫn "Từ chối" | Medium | Negative | ST | [GĐ] Q-13 |
| TC_RL_ST_004 | BR-25, BR-34 | DS đăng ký GD TP – Chuyển trạng thái không hợp lệ | Kiểm tra API đổi Đang xử lý sang Thất bại | SOP-02 | 1. Gọi PUT …/registrations/{id}/status | REQ-C5 (Đang xử lý); body {"subOpenStatus":"FAILED","version":<hiện tại>} | - HTTP 400; mở TK vẫn "Đang xử lý" (Thất bại chỉ do SHBond gán khi tạo) | Medium | Negative | ST | [GĐ] Q-13 |
| TC_RL_ST_005 | BR-24, BR-34 | DS đăng ký GD TP – Chuyển trạng thái không hợp lệ | Kiểm tra API đổi trường không có hạng mục | SOP-02 | 1. Gọi PUT …/registrations/{id}/status | REQ-B (mở TK "–"); body {"subOpenStatus":"COMPLETED","version":<hiện tại>} | - HTTP 400; mở TK vẫn "–" | Medium | Negative | ST | [GĐ] Q-13 |

### Cập nhật đồng thời (3 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_DT_001 | BR-29 | DS đăng ký GD TP – Cập nhật đồng thời | Kiểm tra 2 người cùng sửa một trạng thái | U-CN và U-CN2 cùng đăng nhập Portal trên 2 trình duyệt; PC-03 | 1. U-CN và U-CN2 cùng mở "Chỉnh sửa" dòng REQ-C6<br>2. U-CN2 chọn NĐTCN = Hoàn thành, Lưu, Xác nhận<br>3. U-CN chọn NĐTCN = Từ chối, nhập Ghi chú "Thiếu hồ sơ", Lưu, Xác nhận | REQ-C6 (2 trạng thái Đang xử lý) | - U-CN thấy toast "Yêu cầu đã được cập nhật bởi người dùng khác. Vui lòng tải lại."; dòng tải lại, NĐTCN = "Hoàn thành"<br>- Lịch sử chỉ có dòng của U-CN2; KH chỉ nhận 1 thông báo | High | Negative | EG |  |
| TC_RL_DT_002 | BR-29, BR-35 | DS đăng ký GD TP – Cập nhật đồng thời | Kiểm tra lưu khi Flex vừa cập nhật trạng thái | PC-03; SOP-04 | 1. U-CN mở "Chỉnh sửa" dòng TK-NEW (mở TK Đang xử lý)<br>2. Flex trả mở sub86, sub88 thành công (SOP-04); đợi trạng thái đổi<br>3. U-CN chọn mở TK = Từ chối, nhập Ghi chú, Lưu, Xác nhận | TK-NEW; Ghi chú = "Sai thông tin" | - Toast E04; mở TK vẫn "Hoàn thành"<br>- Không ghi lịch sử của U-CN | High | Negative | EG |  |
| TC_RL_DT_003 | BR-29 | DS đăng ký GD TP – Cập nhật đồng thời | Kiểm tra lưu khi người khác vừa sửa trường còn lại | U-CN, U-CN2 như DT_001 | 1. U-CN và U-CN2 cùng mở "Chỉnh sửa" dòng REQ-C7<br>2. U-CN2 đổi mở TK = Hoàn thành, Lưu, Xác nhận<br>3. U-CN đổi NĐTCN = Hoàn thành, Lưu, Xác nhận | REQ-C7 (2 trạng thái Đang xử lý) | - Toast E04, dòng tải lại (mở TK Hoàn thành, NĐTCN Đang xử lý) | Medium | Negative | EG | Bổ sung B5; [GĐ] Q-12 |

### Tích hợp Flex (4 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_FLEX_001 | BR-35, BR-28 | DS đăng ký GD TP – Tích hợp Flex | Kiểm tra mở TK tự chuyển Hoàn thành khi Flex mở đủ sub | PC-03; SOP-04 | 1. Flex trả kết quả mở sub86 và sub88 thành công cho TK-NEW<br>2. Click "Tìm kiếm" trên Portal | TK-NEW (TH2) | - Mở TK "Hoàn thành"; Lý do trống<br>- Chi tiết: kết quả mở sub có Sub86, Sub88; Lịch sử: ĐK mở TK, Đang xử lý → Hoàn thành, Hệ thống | High | Integration | DT | [GĐ] Người cập nhật – Q-16 |
| TC_RL_FLEX_002 | BR-35, BR-18 | DS đăng ký GD TP – Tích hợp Flex | Kiểm tra mở TK Từ chối khi Flex lỗi 1 sub | PC-03; SOP-04 | 1. Flex mở sub86 thành công, sub88 trả lỗi<br>2. Click "Tìm kiếm" | TK-NEW4 (TH2); mã lỗi Flex = FLX-ACC-NOT-FOUND | - Mở TK "Từ chối"; Lý do "Mở TK: FLX-ACC-NOT-FOUND"<br>- Nút Chỉnh sửa vẫn hiện nếu NĐTCN còn Đang xử lý | High | Integration | DT |  |
| TC_RL_FLEX_003 | BR-35 | DS đăng ký GD TP – Tích hợp Flex | Kiểm tra mở TK giữ Đang xử lý khi Flex mới trả 1 sub | PC-03; SOP-04 | 1. Flex trả sub86 thành công, chưa trả sub88<br>2. Click "Tìm kiếm" | TK-NEW5 (TH2) | - Mở TK vẫn "Đang xử lý"; Lịch sử chưa có dòng đổi trạng thái | Medium | Integration | DT |  |
| TC_RL_FLEX_004 | BR-35 | DS đăng ký GD TP – Tích hợp Flex | Kiểm tra NĐTCN tự cập nhật theo kết quả Flex | PC-03; SOP-04 | 1. Flex ghi nhận NĐTCN thành công cho TK-NEW2<br>2. Click "Tìm kiếm" | TK-NEW2 (NĐTCN Đang xử lý) | - NĐTCN "Hoàn thành"; Lịch sử: NĐTCN, Đang xử lý → Hoàn thành, Hệ thống | Medium | Integration | DT | [GĐ] Q-17 |

### Phân quyền (5 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_PQ_001 | BR-31 | DS đăng ký GD TP – Phân quyền | Kiểm tra user chỉ có quyền Xem | User U-XEM đăng nhập Portal | 1. Mở màn Danh sách đăng ký GD Trái phiếu<br>2. Đặt Từ 01/12/2026, click "Tìm kiếm"<br>3. Click Xem Biểu mẫu 1 dòng 069C100201; click "Xuất Excel" | U-XEM (vh.qa02) | - Xem danh sách, Xem biểu mẫu, Xuất Excel được<br>- Không có nút Chỉnh sửa ở mọi dòng, kể cả 069C100845 (2 trạng thái Đang xử lý) | High | Permission | DT | [GĐ] ẩn nút – Q-14 |
| TC_RL_PQ_002 | BR-31, BR-34 | DS đăng ký GD TP – Phân quyền | Kiểm tra user chỉ có quyền Xem gọi API cập nhật | SOP-02 với token U-XEM | 1. Gọi PUT …/registrations/{id}/status | REQ-C; body {"proInvestorStatus":"COMPLETED","version":<hiện tại>} | - HTTP 403; NĐTCN vẫn "Đang xử lý"; không ghi lịch sử | High | Security | EG | [GĐ] Q-13 |
| TC_RL_PQ_003 | BR-31 | DS đăng ký GD TP – Phân quyền | Kiểm tra user không có quyền chức năng | User U-KQ đăng nhập Portal | 1. Quan sát menu Quản lý Khách hàng<br>2. Dán URL màn Danh sách đăng ký GD Trái phiếu vào trình duyệt | U-KQ (vh.qa03) | - Không có menu Danh sách đăng ký GD Trái phiếu<br>- Mở URL: báo không có quyền, không hiện dữ liệu KH | High | Permission | EG | [GĐ] Q-14 |
| TC_RL_PQ_004 | BR-31, BR-33 | DS đăng ký GD TP – Phân quyền | Kiểm tra user không có quyền gọi API danh sách | SOP-02 với token U-KQ | 1. Gọi GET /api/v1/bond/portal/registrations?fromDate=01/12/2026&toDate=06/12/2026&page=1&size=10 | U-KQ | - HTTP 403; không trả dữ liệu KH | High | Security | EG | [GĐ] Q-13 |
| TC_RL_PQ_005 | BR-31 | DS đăng ký GD TP – Phân quyền | Kiểm tra thao tác khi phiên đăng nhập hết hạn | PC-03 | 1. Để phiên hết hạn (hoặc xóa token trong Local Storage)<br>2. Click "Tìm kiếm" | U-CN | - Chuyển về màn đăng nhập Portal; không hiện dữ liệu | Medium | Security | EG | [GĐ] theo chuẩn Portal |

### Log sự kiện (3 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_LOG_001 | BR-32 | DS đăng ký GD TP – Log sự kiện | Kiểm tra log khi Xem biểu mẫu | PC-03 | 1. Click "Xem" Biểu mẫu 1 dòng 069C100201<br>2. Tra log sự kiện SBOND.REGLIST.FORM.VIEW | REQ-A; U-CN | - Có 1 bản ghi FORM.VIEW: user vh.qa01, thời điểm click, requestId của REQ-A | Medium | Integration | UC | Cần quyền xem log |
| TC_RL_LOG_002 | BR-32 | DS đăng ký GD TP – Log sự kiện | Kiểm tra log khi In biểu mẫu | PC-03 | 1. Click "In" Biểu mẫu 2 dòng 069C100201<br>2. Tra log SBOND.REGLIST.FORM.PRINT | REQ-A; U-CN | - Có 1 bản ghi FORM.PRINT: user vh.qa01, thời điểm, requestId của REQ-A | Medium | Integration | UC |  |
| TC_RL_LOG_003 | BR-32 | DS đăng ký GD TP – Log sự kiện | Kiểm tra log khi Xuất Excel | PC-03 | 1. Chọn NĐTCN = Đang xử lý, click "Tìm kiếm" (N bản ghi)<br>2. Click "Xuất Excel"<br>3. Tra log SBOND.REGLIST.EXPORT | U-CN | - Bản ghi EXPORT có điều kiện lọc (Từ/Đến ngày, NĐTCN = Đang xử lý) và số bản ghi = N | Medium | Integration | UC |  |

### API (10 TC)
| TC ID | Req ID | Module | Title | Precondition | Steps | Test Data | Expected Result | Priority | Type | Technique | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TC_RL_API_001 | BR-33 | DS đăng ký GD TP – API | Kiểm tra API danh sách với đủ tham số | SOP-02 với token U-CN | 1. Gọi GET /api/v1/bond/portal/registrations?custodyCd=069C100845&fromDate=01/12/2026&toDate=06/12/2026&subOpenStatus=PROCESSING&proInvestorStatus=PROCESSING&page=1&size=10 | REQ-C | - HTTP 200; 1 phần tử custodyCd 069C100845, fullName, receivedAt, items, channel WEB, consents, subOpenStatus PROCESSING, proInvestorStatus PROCESSING; tổng = 1 | High | Positive | EP |  |
| TC_RL_API_002 | BR-33, BR-07 | DS đăng ký GD TP – API | Kiểm tra API danh sách với khoảng ngày quá 90 ngày | SOP-02 | 1. Gọi GET …/registrations?fromDate=06/09/2026&toDate=06/12/2026&page=1&size=10 | Chênh 91 ngày | - HTTP 400, mã SBOND.REGLIST.E02 (BE cũng chặn, không chỉ FE) | High | Negative | BVA | [GĐ] Q-02, Q-13 |
| TC_RL_API_003 | BR-33, BR-06 | DS đăng ký GD TP – API | Kiểm tra API danh sách khi fromDate lớn hơn toDate | SOP-02 | 1. Gọi GET …/registrations?fromDate=05/12/2026&toDate=04/12/2026&page=1&size=10 | — | - HTTP 400, mã SBOND.REGLIST.E01 | Medium | Negative | BVA | [GĐ] Q-13 |
| TC_RL_API_004 | BR-33, BR-19 | DS đăng ký GD TP – API | Kiểm tra API danh sách với size ngoài 10/20/50 | SOP-02 | 1. Gọi GET …/registrations?fromDate=06/11/2026&toDate=06/12/2026&page=1&size=10000 | — | - HTTP 400 hoặc trả tối đa 50 bản ghi; không trả 10.000 bản ghi | Low | Negative | EG | [GĐ] Q-13 |
| TC_RL_API_005 | BR-34, BR-26 | DS đăng ký GD TP – API | Kiểm tra API Từ chối thiếu note | SOP-02 | 1. Gọi PUT …/registrations/{id}/status | REQ-C8; body {"proInvestorStatus":"REJECTED","version":<hiện tại>} | - HTTP 400, mã SBOND.REGLIST.E05; trạng thái không đổi | High | Negative | DT | [GĐ] Q-13 |
| TC_RL_API_006 | BR-34, BR-29 | DS đăng ký GD TP – API | Kiểm tra API cập nhật với version cũ | SOP-02 | 1. Gọi GET /registrations/{id} lấy version V<br>2. Cập nhật dòng REQ-C8 trên UI (version đổi)<br>3. Gọi PUT …/status với version V | REQ-C8; body {"subOpenStatus":"COMPLETED","version":V} | - HTTP 409, mã SBOND.REGLIST.E04; không ghi đè | High | Negative | EG | [GĐ] Q-13 |
| TC_RL_API_007 | BR-34, BR-26 | DS đăng ký GD TP – API | Kiểm tra API cập nhật không có trường trạng thái | SOP-02 | 1. Gọi PUT …/registrations/{id}/status | REQ-C8; body {"note":"abc","version":<hiện tại>} | - HTTP 400, mã SBOND.REGLIST.E06 | Medium | Negative | DT | [GĐ] Q-13 |
| TC_RL_API_008 | BR-34, BR-26 | DS đăng ký GD TP – API | Kiểm tra API note 501 ký tự | SOP-02 | 1. Gọi PUT …/registrations/{id}/status | REQ-C8; body {"proInvestorStatus":"REJECTED","note":<501 ký tự>,"version":<hiện tại>} | - HTTP 400; trạng thái không đổi | Medium | Boundary | BVA | [GĐ] Q-13 |
| TC_RL_API_009 | BR-14 | DS đăng ký GD TP – API | Kiểm tra API biểu mẫu với formCode không thuộc yêu cầu | SOP-02 | 1. Gọi GET /registrations/{id REQ-B}/forms/{formCode Biểu mẫu 2} | REQ-B (chỉ có Biểu mẫu 1) | - HTTP 404; không trả file PDF | Medium | Negative | EG | Bổ sung B5; [GĐ] Q-13 |
| TC_RL_API_010 | BR-21, BR-31 | DS đăng ký GD TP – API | Kiểm tra API xuất Excel không có token | — | 1. Gọi GET /api/v1/bond/portal/registrations/export?fromDate=01/12/2026&toDate=06/12/2026 không có header Authorization | — | - HTTP 401; không trả file | High | Security | EG | [GĐ] Q-13 |

## B5. Tự review + RTM
### RTM
| BR ID | Mô tả ngắn | Số TC | TC IDs | Phủ |
|---|---|---|---|---|
| BR-01 | Mở màn: bộ lọc trống; Từ ngày = hôm nay − 30, Đến ngày = hôm nay; 3 droplist =… | 3 | TC_RL_UI_001, TC_RL_UI_002, TC_RL_UI_003 | Đủ |
| BR-02 | Bấm "Tìm kiếm": lọc AND tất cả điều kiện; quay về trang 1 | 4 | TC_RL_LOC_001, TC_RL_LOC_002, TC_RL_LOC_003, TC_RL_LOC_018 | Đủ |
| BR-03 | Số tài khoản: Textbox 10 ký tự, lọc chứa chuỗi, không phân biệt hoa thường | 6 | TC_RL_LOC_001, TC_RL_LOC_004, TC_RL_LOC_005, TC_RL_LOC_006, TC_RL_LOC_007, TC_RL_LOC_008 | Đủ |
| BR-04 | Họ tên: Textbox 200 ký tự, lọc chứa chuỗi, không phân biệt hoa thường | 5 | TC_RL_LOC_009, TC_RL_LOC_010, TC_RL_LOC_011, TC_RL_LOC_012, TC_RL_LOC_013 | Đủ |
| BR-05 | Lọc ngày theo Thời gian ghi nhận: ≥ 00:00:00 Từ ngày và ≤ 23:59:59 Đến ngày | 3 | TC_RL_LOC_022, TC_RL_LOC_023, TC_RL_LOC_024 | Đủ |
| BR-06 | V01: Từ ngày ≤ Đến ngày; sai → inline SBOND.REGLIST.E01 "Từ ngày không được lớ… | 6 | TC_RL_NGAY_001, TC_RL_NGAY_002, TC_RL_NGAY_006, TC_RL_NGAY_007, TC_RL_NGAY_008, TC_RL_API_003 | Đủ |
| BR-07 | V02: khoảng ngày ≤ 90 ngày; sai → inline SBOND.REGLIST.E02 "Khoảng thời gian t… | 4 | TC_RL_NGAY_003, TC_RL_NGAY_004, TC_RL_NGAY_005, TC_RL_API_002 | Đủ |
| BR-08 | Lọc Trạng thái yêu cầu ĐK mở tiểu khoản / Trạng thái yêu cầu NĐTCN: Tất cả / Đ… | 6 | TC_RL_LOC_001, TC_RL_LOC_014, TC_RL_LOC_015, TC_RL_LOC_016, TC_RL_LOC_017, TC_RL_LOC_018 | Đủ |
| BR-09 | Lọc Loại đăng ký: Tất cả / Đăng ký NĐTCN / Đăng ký GD TP | 3 | TC_RL_LOC_001, TC_RL_LOC_019, TC_RL_LOC_020 | Đủ |
| BR-10 | "Làm mới": xóa điều kiện lọc, tải lại như lúc mở màn | 1 | TC_RL_LOC_021 | Đủ |
| BR-11 | Danh sách gồm mọi yêu cầu KH gửi sau khi xác thực OTP thành công, kể cả Thất b… | 6 | TC_RL_LOC_020, TC_RL_KQ_001, TC_RL_KQ_002, TC_RL_KQ_003, TC_RL_KQ_004, TC_RL_KQ_005 | Đủ |
| BR-12 | Cột kết quả: STT liên tục theo trang; Số TK là link; Thời gian ghi nhận dd/mm/… | 4 | TC_RL_UI_004, TC_RL_KQ_001, TC_RL_KQ_006, TC_RL_PT_004 | Đủ |
| BR-13 | Biểu mẫu: Biểu mẫu 1 = BM Đăng ký rà soát, xác nhận NĐTCKCN định kỳ; Biểu mẫu … | 4 | TC_RL_UI_004, TC_RL_UI_006, TC_RL_KQ_004, TC_RL_BM_004 | Đủ |
| BR-14 | Xem biểu mẫu: mở PDF bản KH đã đồng ý (đúng version, thông tin tại thời điểm O… | 4 | TC_RL_BM_001, TC_RL_BM_002, TC_RL_BM_003, TC_RL_API_009 | Đủ |
| BR-15 | In biểu mẫu: mở hộp thoại in của trình duyệt với bản PDF | 1 | TC_RL_BM_005 | Đủ |
| BR-16 | Không tải được / không có file biểu mẫu → toast SBOND.REGLIST.E03 "Không tải đ… | 3 | TC_RL_BM_006, TC_RL_BM_007, TC_RL_BM_008 | Đủ |
| BR-17 | Badge trạng thái: Đang xử lý (Vàng), Thất bại (Xám), Hoàn thành (Xanh lá), Từ … | 4 | TC_RL_UI_005, TC_RL_LOC_017, TC_RL_KQ_005, TC_RL_KQ_006 | Đủ |
| BR-18 | Lý do theo trạng thái: Thất bại → lý do SHBond; Từ chối mở TK → mã lỗi Flex; T… | 7 | TC_RL_KQ_007, TC_RL_KQ_008, TC_RL_KQ_009, TC_RL_KQ_010, TC_RL_KQ_011, TC_RL_UPD_002, TC_RL_FLEX_002 | Đủ |
| BR-19 | Phân trang: footer "Tổng bản ghi", "Trang x / y"; 10 / 20 / 50 bản ghi/trang | 6 | TC_RL_PT_001, TC_RL_PT_002, TC_RL_PT_003, TC_RL_PT_004, TC_RL_PT_005, TC_RL_API_004 | Đủ |
| BR-20 | Không có dữ liệu → bảng hiện SBOND.REGLIST.I01 "Không có dữ liệu"; disable "Xu… | 2 | TC_RL_LOC_007, TC_RL_XLS_006 | Đủ |
| BR-21 | Xuất Excel: file DanhSachDangKyGDTP_<yyyyMMdd_HHmmss>.xlsx, 14 cột theo mục C,… | 7 | TC_RL_XLS_001, TC_RL_XLS_002, TC_RL_XLS_003, TC_RL_XLS_004, TC_RL_XLS_005, TC_RL_XLS_007, TC_RL_API_010 | Đủ |
| BR-22 | Bấm "Chi tiết" hoặc bấm Số tài khoản → popup chi tiết: hạng mục, kết quả mở su… | 4 | TC_RL_CT_001, TC_RL_CT_002, TC_RL_CT_003, TC_RL_CT_004 | Đủ |
| BR-23 | Nút "Chỉnh sửa" hiện khi ít nhất 1 trong 2 trạng thái = Đang xử lý; cả 2 khác … | 9 | TC_RL_CS_001, TC_RL_CS_002, TC_RL_CS_003, TC_RL_CS_004, TC_RL_CS_005, TC_RL_CS_006, TC_RL_CS_007, TC_RL_CS_008, TC_RL_UPD_005 | Đủ |
| BR-24 | Popup Chỉnh sửa: droplist mặc định = giá trị hiện tại; hiện tại = Đang xử lý →… | 6 | TC_RL_UI_007, TC_RL_POP_001, TC_RL_POP_002, TC_RL_POP_003, TC_RL_POP_004, TC_RL_ST_005 | Đủ |
| BR-25 | Chỉ sửa trường đang Đang xử lý sang Hoàn thành / Từ chối; Thất bại, Hoàn thành… | 10 | TC_RL_POP_002, TC_RL_POP_004, TC_RL_UPD_001, TC_RL_UPD_002, TC_RL_UPD_004, TC_RL_UPD_005, TC_RL_ST_001, TC_RL_ST_002, TC_RL_ST_003, TC_RL_ST_004 | Đủ |
| BR-26 | V03: phải có ít nhất 1 trường đổi (E06 "Không có thông tin nào thay đổi"); trư… | 13 | TC_RL_UPD_002, TC_RL_UPD_004, TC_RL_UPD_006, TC_RL_VAL_001, TC_RL_VAL_002, TC_RL_VAL_003, TC_RL_VAL_004, TC_RL_VAL_005, TC_RL_VAL_006, TC_RL_VAL_007, TC_RL_API_005, TC_RL_API_007, TC_RL_API_008 | Đủ |
| BR-27 | Lưu → V03, V04 → popup xác nhận C01 (chỉ liệt kê trường đổi) → toast S01 "Cập … | 7 | TC_RL_UPD_001, TC_RL_UPD_002, TC_RL_UPD_003, TC_RL_UPD_007, TC_RL_UPD_008, TC_RL_UPD_009, TC_RL_UPD_011 | Đủ |
| BR-28 | Lưu người cập nhật, thời điểm, ghi chú; lịch sử ghi riêng từng trường (loại tr… | 6 | TC_RL_CT_004, TC_RL_UPD_001, TC_RL_UPD_003, TC_RL_UPD_011, TC_RL_VAL_006, TC_RL_FLEX_001 | Đủ |
| BR-29 | V04: trường được đổi phải vẫn Đang xử lý lúc lưu (chống ghi đè bằng version) →… | 4 | TC_RL_DT_001, TC_RL_DT_002, TC_RL_DT_003, TC_RL_API_006 | Đủ |
| BR-30 | Sau khi lưu: gửi noti/email cho KH | 1 | TC_RL_UPD_010 | Đủ |
| BR-31 | Phân quyền: quyền Xem → xem danh sách, Xem/In, Xuất Excel; quyền Cập nhật → Ch… | 6 | TC_RL_PQ_001, TC_RL_PQ_002, TC_RL_PQ_003, TC_RL_PQ_004, TC_RL_PQ_005, TC_RL_API_010 | Đủ |
| BR-32 | Log sự kiện: FORM.VIEW / PRINT (người dùng, thời điểm, requestId); EXPORT (điề… | 3 | TC_RL_LOG_001, TC_RL_LOG_002, TC_RL_LOG_003 | Đủ |
| BR-33 | API RL1 GET /api/v1/bond/portal/registrations: tham số custodyCd, fullName, fr… | 5 | TC_RL_PQ_004, TC_RL_API_001, TC_RL_API_002, TC_RL_API_003, TC_RL_API_004 | Đủ |
| BR-34 | API RL5 PUT /api/v1/bond/portal/registrations/{id}/status: body subOpenStatus,… | 10 | TC_RL_ST_001, TC_RL_ST_002, TC_RL_ST_003, TC_RL_ST_004, TC_RL_ST_005, TC_RL_PQ_002, TC_RL_API_005, TC_RL_API_006, TC_RL_API_007, TC_RL_API_008 | Đủ |
| BR-35 | Hệ thống tự cập nhật trạng thái theo kết quả Flex: mở TK Hoàn thành khi mở thà… | 5 | TC_RL_DT_002, TC_RL_FLEX_001, TC_RL_FLEX_002, TC_RL_FLEX_003, TC_RL_FLEX_004 | Đủ |

### Checklist
| Tiêu chí | Kết quả | Ghi chú |
|---|---|---|
| Mọi BR đều có TC | Đạt | 35/35 BR |
| Mỗi field có rỗng / hợp lệ / không hợp lệ / biên | Đạt | Số TK, Họ tên, ngày, Ghi chú; droplist theo EP |
| Mỗi cột decision table có TC | Đạt | Nút Chỉnh sửa R1–R8; Lưu R1–R6; Flex R1–R3 |
| State transition có chuyển không hợp lệ | Đạt | ST_001–005, POP_002–004 |
| Luồng chính / phụ / ngoại lệ | Đạt | Xem mục Use case B3 |
| Phân quyền từng role | Đạt | U-CN, U-XEM, U-KQ, không token |
| 1 TC = 1 mục tiêu, ID không trùng | Đạt | 134 ID duy nhất |
| Test data cụ thể | Đạt | REQ-*, số TK, ngày, chuỗi ghi chú cụ thể; REQ-* cần điền số TK thực tế UAT ở sheet Test Data |
| Negative kiểm cả báo lỗi và không thực hiện hành động | Đạt | "không gọi RL1/RL5", "trạng thái không đổi", "không ghi lịch sử" |
| Message đúng nguyên văn SRS | Đạt | E01–E06, I01, S01, C01 theo A9; message SRS không có → [GĐ] |
| Sắp xếp UI → Positive → … → Security | Đạt | Theo nhóm chức năng; trong nhóm Positive trước |

### Sửa / bổ sung sau review
- Bổ sung B5: TC_RL_XLS_005, TC_RL_DT_003, TC_RL_API_009 (thiếu: Excel dùng điều kiện chưa áp dụng; người khác sửa trường còn lại – Q-12; formCode không thuộc yêu cầu).
- Sửa: tách TC biên ngày giờ thành 3 TC (LOC_022–024) cho 1 mục tiêu/TC; LOC_007 chỉ kiểm message, nút Xuất Excel disable chuyển sang XLS_006.
- Dữ liệu: các TC làm đổi trạng thái dùng bản sao riêng (REQ-A2/A3, REQ-C2…C8) để chạy độc lập, không phụ thuộc thứ tự.

### Thống kê
| Chỉ số | Giá trị | Mục tiêu |
|---|---|---|
| Tổng TC | 134 | — |
| High / Medium / Low | 30 (22%) / 81 (60%) / 23 (17%) | ≈ 25 / 50 / 25 |
| Positive : Không-positive | 52 : 82 (39% : 61%) | ≈ 30 : 70 |
| Theo Type | Positive 52 · Negative 47 · Boundary 14 · Integration 9 · Security 6 · UI 4 · Permission 2 | — |
| BR được phủ | 35/35 (100%) | 100% |
| Q&A mở | 18 (Blocker 0 · Major 7 · Minor 11) | Blocker = 0 |
| TC có [GĐ] | 51 | — |
| Ghi chú | Medium cao hơn mục tiêu vì phần lớn TC là lọc / hiển thị / validation; Positive 39% vì mỗi tổ hợp trạng thái (bảng nút Chỉnh sửa, Flex) và mỗi giá trị lọc cần chứng minh riêng | — |

# SBOND.BO.REG_LIST – Danh sách đăng ký giao dịch Trái phiếu (Portal) – Test checklist v2.2

Nguồn: SRS SBOND.BO.REG_LIST (export Confluence 05/12/2026) + 2 ảnh mock-up trong SRS  
Người viết: Nguyễn Sỹ Hà · Ngày: 06/12/2026 · Phiên bản: v2.2 (hạng mục chỉ ghi "Kiểm tra + vấn đề", thêm cột Các bước; dạng checklist, rút gọn từ v1 134 TC; bỏ case API)  
Ký hiệu: [GĐ] = giả định chờ trả lời Q-xx; REQ-x = bộ dữ liệu ở mục 3; ĐXL = Đang xử lý, HT = Hoàn thành, TB = Thất bại; C01/S01/E0x = thông báo SBOND.REGLIST.* theo A9.

## 1. Phạm vi
- **Kiểm:** bộ lọc, kiểm tra ngày, kết quả danh sách, biểu mẫu Xem/In, Xuất Excel, Chi tiết, Chỉnh sửa trạng thái (validation, xác nhận, lịch sử, đồng thời), cập nhật tự động từ Flex, phân quyền trên UI, log.
- **Không kiểm:** gọi API trực tiếp (RL1–RL5 qua Postman), tạo yêu cầu/OTP trên App/Web (chỉ dùng để sinh dữ liệu), nội dung pháp lý PDF, nội dung noti/email, hiệu năng.

## 2. Checklist
### Giao diện (4)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 1 | Kiểm tra màn hiển thị đủ trường lọc, nút và 14 cột theo Figma | 1. Mở menu Quản lý Khách hàng › Danh sách đăng ký GD Trái phiếu<br>2. Đối chiếu bộ lọc, nút, cột bảng với Figma | - Đủ 7 trường lọc + placeholder ("Nhập số tài khoản", "Nhập họ tên", dd/mm/yyyy)<br>- Nút Tìm kiếm (primary), Làm mới, Xuất Excel<br>- Bảng 14 cột: STT → Thao tác, khớp Figma | Low | Dữ liệu: Mở menu Quản lý Khách hàng › Danh sách đăng ký GD Trái phiếu<br>TC_RL_UI_001 · BR-01 · [GĐ] tên nút/menu – Q-08 |
| 2 | Kiểm tra bộ lọc mặc định 30 ngày gần nhất và sắp xếp mới → cũ khi mở màn | 1. Mở menu Danh sách đăng ký GD Trái phiếu<br>2. Xem giá trị các ô lọc và thứ tự dòng | - Số TK, Họ tên trống; 3 droplist "Tất cả"<br>- Từ ngày 06/11/2026, Đến ngày 06/12/2026<br>- Tự tải trang 1, sắp xếp Thời gian ghi nhận mới → cũ | Medium | Dữ liệu: Hôm nay 06/12/2026<br>TC_RL_UI_002 · BR-01 · [GĐ] Q-01 |
| 3 | Kiểm tra màu badge đúng từng trạng thái và tooltip hiện tên đầy đủ biểu mẫu | 1. Tìm kiếm khoảng 01/12–06/12/2026<br>2. Xem màu badge từng dòng REQ-A, E, G, F, B<br>3. Rê chuột vào "Biểu mẫu 1", "Biểu mẫu 2" dòng REQ-A | - Đang xử lý vàng · Thất bại xám · Hoàn thành xanh lá · Từ chối đỏ · "–" khi không có hạng mục<br>- Rê chuột "Biểu mẫu 1/2" → tooltip tên đầy đủ BM1/BM2 | Low | Dữ liệu: REQ-A, REQ-E, REQ-G, REQ-F, REQ-B<br>TC_RL_UI_003 · BR-17, BR-13 |
| 4 | Kiểm tra popup Chỉnh sửa hiển thị đủ thông tin yêu cầu, 2 droplist, Ghi chú, Lịch sử | 1. Bấm Chỉnh sửa dòng REQ-C<br>2. Xem các phần trong popup | - Tiêu đề "Chỉnh sửa trạng thái yêu cầu", nút X<br>- Khối chỉ đọc: Số TK, Họ tên, Thời gian ghi nhận, Kênh, hạng mục, kết quả mở sub<br>- 2 droplist mặc định giá trị hiện tại; Ghi chú bộ đếm 0 / 500; bảng Lịch sử; Hủy / Lưu | Low | Dữ liệu: Bấm Chỉnh sửa dòng REQ-C<br>TC_RL_UI_004 · BR-24 |

### Bộ lọc (11)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 5 | Kiểm tra lọc Số tài khoản theo chuỗi con, không phân biệt hoa thường | 1. Nhập Số TK "100201", bấm Tìm kiếm<br>2. Nhập Số TK "069c100201", bấm Tìm kiếm | - Cả 2 giá trị đều ra 069C100201 (chứa chuỗi, không phân biệt hoa thường) | Medium | Dữ liệu: "100201" · "069c100201"<br>TC_RL_LOC_001 · BR-03 |
| 6 | Kiểm tra ô Số tài khoản chặn quá 10 ký tự và bỏ khoảng trắng đầu/cuối | 1. Gõ "069C1002011" vào ô Số TK<br>2. Xóa, nhập " 069C100201 ", bấm Tìm kiếm | - Ô chỉ nhận 10 ký tự<br>- Khoảng trắng đầu/cuối được bỏ, vẫn ra 069C100201 | Low | Dữ liệu: Gõ "069C1002011" (11 ký tự) · " 069C100201 "<br>TC_RL_LOC_002 · BR-03 · [GĐ] Q-04 |
| 7 | Kiểm tra lọc Họ tên theo chuỗi con, không phân biệt hoa thường | 1. Nhập Họ tên "đặng thị lan", bấm Tìm kiếm<br>2. Nhập Họ tên "Văn", bấm Tìm kiếm | - "đặng thị lan" → Đặng Thị Lan<br>- "Văn" → Nguyễn Văn An, Bùi Văn Minh, Đỗ Văn Phúc; không có dòng khác | Medium | Dữ liệu: "đặng thị lan" · "Văn"<br>TC_RL_LOC_003 · BR-04 |
| 8 | Kiểm tra ô Họ tên nhận tối đa 200 ký tự | 1. Dán chuỗi 200 ký tự vào ô Họ tên, bấm Tìm kiếm<br>2. Dán chuỗi 201 ký tự, xem số ký tự còn lại | - 200 ký tự: nhận đủ, tìm kiếm chạy bình thường<br>- 201 ký tự: chỉ giữ 200 | Low | Dữ liệu: Chuỗi 200 và 201 ký tự<br>TC_RL_LOC_004 · BR-04 · [GĐ] Q-04 |
| 9 | Kiểm tra ô Họ tên không bị lợi dụng bằng chuỗi SQL injection | 1. Nhập Họ tên ' OR 1=1 --<br>2. Bấm Tìm kiếm | - Bảng "Không có dữ liệu"; không trả toàn bộ danh sách, không lỗi hệ thống | Medium | Dữ liệu: ' OR 1=1 --<br>TC_RL_LOC_005 · BR-04 |
| 10 | Kiểm tra lọc trạng thái chỉ ra đúng trạng thái đã chọn, loại dòng "–" | 1. Chọn Trạng thái ĐK mở TK = Từ chối, bấm Tìm kiếm<br>2. Lần lượt chọn NĐTCN = Hoàn thành, rồi Thất bại, bấm Tìm kiếm<br>3. Chọn Mở TK = Đang xử lý, bấm Tìm kiếm | - Chỉ ra dòng đúng trạng thái đã chọn (Từ chối → REQ-F; Hoàn thành → REQ-G; Thất bại → REQ-E, REQ-J)<br>- Dòng có trạng thái "–" không ra khi chọn giá trị cụ thể (Mở TK = Đang xử lý không có REQ-B, REQ-H) | Medium | Dữ liệu: Mở TK = Từ chối · NĐTCN = Hoàn thành · NĐTCN = Thất bại · Mở TK = Đang xử lý<br>TC_RL_LOC_006 · BR-08 |
| 11 | Kiểm tra lọc Loại đăng ký khớp yêu cầu có nhiều loại, loại yêu cầu chỉ mở sub88 | 1. Chọn Loại đăng ký = Đăng ký GD TP, bấm Tìm kiếm<br>2. Chọn Loại đăng ký = Đăng ký NĐTCN, bấm Tìm kiếm | - GD TP → có REQ-A (2 loại), không có REQ-B<br>- NĐTCN → mọi dòng có "Đăng ký NĐTCN"; không có REQ-D (chỉ mở sub88) | Medium | Dữ liệu: Đăng ký GD TP · Đăng ký NĐTCN<br>TC_RL_LOC_007 · BR-09 · [GĐ] Q-05, Q-06 |
| 12 | Kiểm tra nhiều điều kiện lọc kết hợp theo AND và luôn về trang 1 | 1. Nhập Số TK 100845, chọn Mở TK = Đang xử lý, Loại = Đăng ký NĐTCN, bấm Tìm kiếm<br>2. Chọn Mở TK = Thất bại, NĐTCN = Hoàn thành, bấm Tìm kiếm<br>3. Sang trang 3, nhập Họ tên "Nguyễn", bấm Tìm kiếm | - Tổ hợp 1 chỉ ra REQ-C (lọc AND)<br>- Tổ hợp 2 "Không có dữ liệu"<br>- Tìm kiếm luôn quay về trang 1 | High | Dữ liệu: Số TK 100845 + Mở TK Đang xử lý + Loại NĐTCN · Mở TK Thất bại + NĐTCN Hoàn thành · đang ở trang 3 rồi Tìm kiếm<br>TC_RL_LOC_008 · BR-02 |
| 13 | Kiểm tra Làm mới đưa bộ lọc về mặc định và tải lại danh sách | 1. Nhập đủ điều kiện lọc, bấm Tìm kiếm<br>2. Bấm Làm mới | - Mọi trường về mặc định như lúc mở màn<br>- Bảng tải lại trang 1, sắp xếp mới → cũ | Medium | Dữ liệu: Đã nhập đủ điều kiện và tìm kiếm<br>TC_RL_LOC_009 · BR-10 · [GĐ] tên nút – Q-08 |
| 14 | Kiểm tra không có kết quả thì hiện "Không có dữ liệu" và khóa Xuất Excel | 1. Nhập Số TK 069C999999<br>2. Bấm Tìm kiếm | - Bảng hiện "Không có dữ liệu", Tổng 0 bản ghi<br>- Nút Xuất Excel disable | Medium | Dữ liệu: Số TK 069C999999<br>TC_RL_LOC_010 · BR-20 |
| 15 | Kiểm tra phân trang 10/20/50, Tổng bản ghi và STT liên tục giữa các trang | 1. Mở màn với dữ liệu DS-NHIEU<br>2. Chọn 20, rồi 50 bản ghi/trang<br>3. Về 10/trang, bấm trang 2, rồi trang cuối | - Mặc định 10/trang: Tổng 128, 13 trang<br>- Chọn 20 / 50 → đúng số dòng/trang<br>- Trang 2: STT 11–20; trang cuối: STT 121–128 | Medium | Dữ liệu: DS-NHIEU (128 yêu cầu)<br>TC_RL_LOC_011 · BR-19, BR-12 |

### Kiểm tra ngày (4)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 16 | Kiểm tra lọc ngày lấy đủ từ 00:00:00 Từ ngày đến 23:59:59 Đến ngày | 1. Chọn Từ = Đến = 03/12/2026, bấm Tìm kiếm<br>2. Chọn Từ = Đến = 02/12/2026, bấm Tìm kiếm | - Từ = Đến = 03/12 → có REQ-K, không có REQ-L<br>- Từ = Đến = 02/12 → có REQ-L | Medium | Dữ liệu: REQ-K (03/12 00:00:05) · REQ-L (02/12 23:59:58)<br>TC_RL_NGAY_001 · BR-05 |
| 17 | Kiểm tra chặn tìm kiếm khi Từ ngày lớn hơn Đến ngày (E01) | 1. Chọn Từ 05/12/2026, Đến 04/12/2026, bấm Tìm kiếm<br>2. Sửa Từ = 01/12/2026, bấm Tìm kiếm | - Inline "Từ ngày không được lớn hơn Đến ngày"<br>- Không tìm kiếm, bảng giữ kết quả cũ<br>- Sửa lại hợp lệ (hoặc Từ = Đến) → lỗi mất, tìm kiếm chạy | Medium | Dữ liệu: Từ 05/12/2026, Đến 04/12/2026<br>TC_RL_NGAY_002 · BR-06 |
| 18 | Kiểm tra chặn tìm kiếm khi khoảng ngày vượt 90 ngày (E02) | 1. Chọn Từ 07/09/2026, Đến 06/12/2026, bấm Tìm kiếm<br>2. Sửa Từ = 06/09/2026, bấm Tìm kiếm | - 90 ngày: tìm kiếm chạy<br>- 91 ngày: inline "Khoảng thời gian tìm kiếm tối đa 90 ngày", không tìm kiếm | Medium | Dữ liệu: 07/09 → 06/12/2026 (90 ngày) · 06/09 → 06/12/2026 (91 ngày)<br>TC_RL_NGAY_003 · BR-07 · [GĐ] cách tính – Q-02 |
| 19 | Kiểm tra chặn tìm kiếm khi ngày để trống hoặc không tồn tại | 1. Xóa trống Từ ngày, bấm Tìm kiếm<br>2. Gõ tay Từ ngày 31/04/2026, bấm Tìm kiếm | - Báo lỗi tại ô ngày, không tìm kiếm | Low | Dữ liệu: Xóa trống Từ ngày · gõ 31/04/2026<br>TC_RL_NGAY_004 · BR-06 · [GĐ] Q-03 |

### Kết quả danh sách (5)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 20 | Kiểm tra yêu cầu KH gửi sau OTP lên danh sách với đúng thời gian ghi nhận và thông tin | 1. Trên App: KH TK-NEW đăng ký giao dịch TP, nhập OTP đúng, ghi lại giờ<br>2. Trên Portal: bấm Tìm kiếm<br>3. Xem dòng đầu danh sách | - Dòng mới ở đầu danh sách<br>- Thời gian ghi nhận = giờ OTP (lệch ≤ 1 giây)<br>- Loại "Đăng ký NĐTCN, Đăng ký GD TP"; Mở tiểu khoản "Sub86, Sub88"; Kênh "App"; có Biểu mẫu 1, 2 | High | Dữ liệu: SOP-03 cho TK-NEW (TH2), ghi giờ OTP thành công<br>TC_RL_KQ_001 · BR-11, BR-12 |
| 21 | Kiểm tra yêu cầu chưa xác thực OTP không lên danh sách | 1. Trên App: KH TK-NEW3 đăng ký, nhập OTP sai rồi thoát<br>2. Trên Portal: tìm Số TK của TK-NEW3 | - Không có dòng của TK-NEW3 trên danh sách | High | Dữ liệu: TK-NEW3: nhập OTP sai rồi thoát<br>TC_RL_KQ_002 · BR-11 |
| 22 | Kiểm tra cột Loại đăng ký, Mở tiểu khoản, Kênh, Biểu mẫu hiển thị đúng theo từng loại yêu cầu | 1. Tìm kiếm khoảng 01/12–06/12/2026<br>2. Xem các cột của dòng REQ-A, B, C, D | - REQ-A: NĐTCN + GD TP · Sub86, Sub88 · BM1 + BM2<br>- REQ-B: chỉ NĐTCN · Mở tiểu khoản "–" · chỉ BM1 · mở TK "–"<br>- REQ-C: Kênh "Web"<br>- REQ-D (chỉ mở sub88): Sub88 · không có biểu mẫu/Xem/In · NĐTCN "–" · Loại "–" | Medium | Dữ liệu: REQ-A, REQ-B, REQ-C, REQ-D<br>TC_RL_KQ_003 · BR-12, BR-13, BR-11 · [GĐ] Loại của TH3 – Q-05 |
| 23 | Kiểm tra yêu cầu bị SHBond từ chối (Thất bại) vẫn hiển thị trên danh sách | 1. Tìm kiếm khoảng 01/12–06/12/2026<br>2. Xem dòng 069C100507 | - Có dòng 069C100507 với 2 badge "Thất bại"<br>- Không có nút Chỉnh sửa | High | Dữ liệu: REQ-E<br>TC_RL_KQ_004 · BR-11 |
| 24 | Kiểm tra cột Lý do hiển thị đúng nguồn theo từng trạng thái | 1. Tìm kiếm khoảng 01/12–06/12/2026<br>2. Đọc cột Lý do của REQ-E, F, H, M, G | - Thất bại → lý do SHBond ("Trạng thái tài khoản không khớp yêu cầu")<br>- Từ chối mở TK → "Mở TK: FLX-OUT-OF-TIME"<br>- Từ chối NĐTCN → "NĐTCN: VSD từ chối – thiếu hồ sơ"<br>- Cả 2 Từ chối → hiện đủ 2 lý do; Hoàn thành → trống | Medium | Dữ liệu: REQ-E, REQ-F, REQ-H, REQ-M, REQ-G<br>TC_RL_KQ_005 · BR-18 · [GĐ] định dạng – Q-07 |

### Biểu mẫu Xem/In (4)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 25 | Kiểm tra Xem mở đúng PDF biểu mẫu của đúng KH | 1. Bấm Xem cạnh Biểu mẫu 1 dòng REQ-A<br>2. Bấm Xem cạnh Biểu mẫu 2 dòng REQ-A | - Mở đúng PDF từng biểu mẫu (BM1 NĐTCKCN, BM2 GDTPRL)<br>- PDF ghi đúng thông tin KH 069C100201 | High | Dữ liệu: REQ-A: Xem Biểu mẫu 1 và Biểu mẫu 2<br>TC_RL_BM_001 · BR-14 · [GĐ] tab mới/modal – Q-18 |
| 26 | Kiểm tra biểu mẫu Xem/In là bản KH đã đồng ý lúc OTP, không bị sinh lại | 1. Bấm Xem Biểu mẫu 1 của TK-NEW, lưu file<br>2. Đổi SĐT KH trên Core, tăng version BM1<br>3. Bấm Xem lại, so với file đã lưu | - Xem lại vẫn SĐT 0912345678 và version cũ<br>- File giống hệt lần xem đầu | High | Dữ liệu: Sau khi KH gửi: đổi SĐT KH 0912345678 → 0987654321, tăng version BM1<br>TC_RL_BM_002 · BR-14 · Bằng chứng consent |
| 27 | Kiểm tra In mở hộp thoại in với đúng nội dung biểu mẫu | 1. Bấm In cạnh Biểu mẫu 1 dòng REQ-A | - Mở hộp thoại in của trình duyệt, xem trước đúng nội dung BM1 | Medium | Dữ liệu: REQ-A: In Biểu mẫu 1<br>TC_RL_BM_003 · BR-15 |
| 28 | Kiểm tra báo lỗi E03 khi không tải được biểu mẫu | 1. DevTools › Network: chặn request biểu mẫu<br>2. Bấm Xem, rồi bấm In Biểu mẫu 1 dòng REQ-A | - Toast "Không tải được biểu mẫu. Vui lòng thử lại."<br>- Không mở tab/modal trống, không mở hộp thoại in | Medium | Dữ liệu: Chặn mạng request biểu mẫu hoặc file không tồn tại; bấm Xem và In<br>TC_RL_BM_004 · BR-16 |

### Xuất Excel (3)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 29 | Kiểm tra Xuất Excel lấy toàn bộ bản ghi theo điều kiện lọc đã áp dụng | 1. Chọn NĐTCN = Đang xử lý, bấm Tìm kiếm, sang trang 2<br>2. Đổi NĐTCN = Hoàn thành nhưng không bấm Tìm kiếm<br>3. Bấm Xuất Excel, mở file | - File DanhSachDangKyGDTP_<yyyyMMdd_HHmmss>.xlsx<br>- Số dòng = Tổng bản ghi trên màn (toàn bộ, không chỉ trang hiện tại)<br>- Đổi điều kiện nhưng chưa bấm Tìm kiếm → file vẫn theo điều kiện đã áp dụng | High | Dữ liệu: Lọc NĐTCN = Đang xử lý, đang ở trang 2<br>TC_RL_XLS_001 · BR-21 |
| 30 | Kiểm tra file Excel đúng tên file, 14 cột và dữ liệu khớp màn hình | 1. Bấm Xuất Excel<br>2. Mở file, so cột và dòng REQ-A, F, H với màn hình | - 14 cột đúng thứ tự mục C SRS<br>- Dữ liệu khớp màn hình; Biểu mẫu ghi tên đầy đủ<br>- Người cập nhật, Thời điểm cập nhật, Ghi chú khớp lịch sử (REQ-H: vh.minhtuan, 03/12/2026 17:05:40) | Medium | Dữ liệu: REQ-A, REQ-F, REQ-H<br>TC_RL_XLS_002 · BR-21 · [GĐ] cột Ghi chú – Q-16 |
| 31 | Kiểm tra bấm Xuất Excel nhiều lần không tạo nhiều file | 1. Double-click Xuất Excel | - Chỉ tải 1 file | Low | Dữ liệu: Double-click Xuất Excel<br>TC_RL_XLS_003 · BR-21 |

### Popup Chi tiết (2)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 32 | Kiểm tra mở popup Chi tiết bằng nút Chi tiết và link Số TK, popup chỉ đọc | 1. Bấm nút Chi tiết dòng REQ-A, đóng popup<br>2. Bấm link Số TK 069C100201 | - 2 cách mở cùng 1 popup: thông tin yêu cầu, hạng mục, kết quả mở sub, lịch sử trạng thái<br>- Popup chỉ đọc, không có Lưu | Medium | Dữ liệu: Bấm nút Chi tiết hoặc link Số TK dòng REQ-A<br>TC_RL_CT_001 · BR-22 · [GĐ] Q-15 |
| 33 | Kiểm tra Lịch sử trên popup Chi tiết ghi đủ từng lần đổi trạng thái | 1. Bấm Chi tiết dòng REQ-H<br>2. Xem bảng Lịch sử | - Dòng 1: NĐTCN, – → Đang xử lý, Hệ thống<br>- Dòng 2: NĐTCN, Đang xử lý → Từ chối, vh.minhtuan, 03/12/2026 17:05:40, ghi chú | Medium | Dữ liệu: REQ-H<br>TC_RL_CT_002 · BR-22, BR-28 |

### Nút Chỉnh sửa (2)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 34 | Kiểm tra nút Chỉnh sửa hiện khi có ít nhất 1 trạng thái Đang xử lý | 1. Tìm kiếm khoảng 01/12–06/12/2026<br>2. Xem cột Thao tác dòng REQ-C, F, B, D | - Cả 4 dòng có nút Chỉnh sửa (ít nhất 1 trạng thái Đang xử lý) | Medium | Dữ liệu: (Mở TK, NĐTCN) = (ĐXL, ĐXL) REQ-C · (Từ chối, ĐXL) REQ-F · (–, ĐXL) REQ-B · (ĐXL, –) REQ-D<br>TC_RL_CS_001 · BR-23 |
| 35 | Kiểm tra nút Chỉnh sửa ẩn khi cả 2 trạng thái không còn Đang xử lý | 1. Tìm kiếm khoảng 01/12–06/12/2026<br>2. Xem cột Thao tác dòng REQ-G, E, H, J | - Cả 4 dòng không có nút Chỉnh sửa, chỉ có Chi tiết | High | Dữ liệu: (HT, HT) REQ-G · (TB, TB) REQ-E · (–, Từ chối) REQ-H · (–, TB) REQ-J<br>TC_RL_CS_002 · BR-23 |

### Popup Chỉnh sửa (2)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 36 | Kiểm tra droplist trạng thái chỉ cho chọn Đang xử lý / Hoàn thành / Từ chối | 1. Bấm Chỉnh sửa dòng REQ-C<br>2. Mở droplist Trạng thái ĐK mở TK | - Mặc định "Đang xử lý"<br>- Chỉ có 3 lựa chọn: Đang xử lý, Hoàn thành, Từ chối (không có Thất bại) | Medium | Dữ liệu: REQ-C<br>TC_RL_POP_001 · BR-24 |
| 37 | Kiểm tra khóa sửa trường đã ở trạng thái cuối hoặc không có hạng mục | 1. Bấm Chỉnh sửa dòng REQ-F, bấm droplist mở TK và NĐTCN<br>2. Lặp lại với REQ-I, REQ-B | - Droplist mở TK hiển thị giá trị hiện tại, không sửa được<br>- Droplist NĐTCN (đang Đang xử lý) vẫn sửa được | High | Dữ liệu: REQ-F (mở TK Từ chối) · REQ-I (mở TK Hoàn thành) · REQ-B (mở TK "–")<br>TC_RL_POP_002 · BR-24, BR-25 |

### Cập nhật trạng thái (8)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 38 | Kiểm tra Vận hành chuyển Trạng thái mở TK từ Đang xử lý sang Hoàn thành | 1. Bấm Chỉnh sửa dòng REQ-D<br>2. Chọn Trạng thái ĐK mở TK = Hoàn thành<br>3. Bấm Lưu, bấm Xác nhận | - C01 chỉ liệt kê "Trạng thái mở TK "Hoàn thành""<br>- Xác nhận → toast "Cập nhật thông tin thành công"<br>- Badge xanh "Hoàn thành"; Người cập nhật vh.qa01 + thời điểm lưu; nút Chỉnh sửa ẩn | High | Dữ liệu: REQ-D; user vh.qa01<br>TC_RL_UPD_001 · BR-25, BR-27, BR-28 · [GĐ] nút C01 – Q-09; Q-11 |
| 39 | Kiểm tra Vận hành chuyển Trạng thái NĐTCN từ Đang xử lý sang Từ chối kèm ghi chú | 1. Bấm Chỉnh sửa dòng REQ-B<br>2. Chọn NĐTCN = Từ chối, nhập Ghi chú<br>3. Bấm Lưu, bấm Xác nhận<br>4. Mở Chi tiết xem Lịch sử | - Toast S01; badge đỏ "Từ chối"<br>- Lý do "NĐTCN: <ghi chú>"; nút Chỉnh sửa ẩn<br>- Lịch sử thêm 1 dòng: Đang xử lý → Từ chối, vh.qa01, thời điểm, ghi chú | High | Dữ liệu: REQ-B; Ghi chú "VSD từ chối ghi nhận NĐTCN – thiếu hồ sơ chứng minh"<br>TC_RL_UPD_002 · BR-25, BR-26, BR-27, BR-28, BR-18 |
| 40 | Kiểm tra lưu đổi cả 2 trạng thái 1 lần, lịch sử ghi riêng từng trường | 1. Bấm Chỉnh sửa dòng REQ-C<br>2. Chọn mở TK = Hoàn thành, NĐTCN = Từ chối, nhập Ghi chú<br>3. Bấm Lưu, bấm Xác nhận | - C01 liệt kê cả 2 trường<br>- 2 badge cập nhật<br>- Lịch sử 2 dòng riêng, cùng người, cùng thời điểm | High | Dữ liệu: REQ-C: mở TK → Hoàn thành, NĐTCN → Từ chối + ghi chú<br>TC_RL_UPD_003 · BR-27, BR-28 |
| 41 | Kiểm tra chỉ đổi 1 trường thì trường còn lại giữ nguyên Đang xử lý | 1. Bấm Chỉnh sửa dòng REQ-A2<br>2. Giữ mở TK, chọn NĐTCN = Hoàn thành<br>3. Bấm Lưu, bấm Xác nhận | - Chỉ NĐTCN đổi và ghi lịch sử<br>- Mở TK vẫn Đang xử lý, nút Chỉnh sửa vẫn hiện | Medium | Dữ liệu: REQ-A2: mở TK giữ Đang xử lý, NĐTCN → Hoàn thành<br>TC_RL_UPD_004 · BR-25, BR-23 |
| 42 | Kiểm tra Ghi chú không bắt buộc khi đổi sang Hoàn thành | 1. Bấm Chỉnh sửa REQ-I, chọn NĐTCN = Hoàn thành, để trống Ghi chú, Lưu, Xác nhận<br>2. Bấm Chỉnh sửa REQ-C2, chọn mở TK = Hoàn thành, nhập Ghi chú, Lưu, Xác nhận | - Bỏ trống: lưu được, không báo E05<br>- Có nhập: ghi chú lưu vào Lịch sử | Medium | Dữ liệu: REQ-I: NĐTCN → Hoàn thành, bỏ trống Ghi chú · REQ-C2: có Ghi chú "Đã tra soát Flex"<br>TC_RL_UPD_005 · BR-26 |
| 43 | Kiểm tra Hủy / X / Hủy ở popup xác nhận không lưu thay đổi | 1. Bấm Chỉnh sửa REQ-C, chọn trạng thái mới, bấm Hủy (lặp lại với X)<br>2. Mở lại, chọn trạng thái mới, bấm Lưu, bấm Hủy ở popup xác nhận | - Hủy / X ở popup Chỉnh sửa: đóng, dòng không đổi, không ghi lịch sử<br>- Hủy ở C01: quay lại popup, giữ lựa chọn, chưa lưu | Medium | Dữ liệu: Đã chọn trạng thái mới rồi bấm Hủy hoặc X; hoặc bấm Hủy ở C01<br>TC_RL_UPD_006 · BR-27 · [GĐ] Q-09 |
| 44 | Kiểm tra bấm Xác nhận nhiều lần chỉ cập nhật 1 lần | 1. Bấm Chỉnh sửa REQ-A3, chọn NĐTCN = Hoàn thành, bấm Lưu<br>2. Double-click Xác nhận | - Chỉ cập nhật 1 lần; lịch sử 1 dòng; KH nhận 1 thông báo | Medium | Dữ liệu: Double-click Xác nhận ở C01 (REQ-A3)<br>TC_RL_UPD_007 · BR-27, BR-28 |
| 45 | Kiểm tra KH nhận noti/email sau khi Vận hành cập nhật trạng thái | 1. Cập nhật trạng thái cho TK-NEW2 trên Portal<br>2. Kiểm tra App và email của KH | - KH nhận 1 noti App + 1 email về kết quả yêu cầu<br>- Bấm Hủy thì không gửi | Medium | Dữ liệu: Lưu thành công cho TK-NEW2 (có email, cài App)<br>TC_RL_UPD_008 · BR-30 · [GĐ] kênh, nội dung – Q-10 |

### Validation popup (4)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 46 | Kiểm tra chặn Lưu khi không có trạng thái nào thay đổi (E06) | 1. Bấm Chỉnh sửa REQ-C, không đổi gì, bấm Lưu<br>2. Đổi mở TK = Từ chối rồi chọn lại Đang xử lý, bấm Lưu | - Inline "Không có thông tin nào thay đổi"<br>- Không hiện C01, không lưu | Medium | Dữ liệu: REQ-C: không đổi gì; hoặc đổi rồi chọn lại Đang xử lý<br>TC_RL_VAL_001 · BR-26 |
| 47 | Kiểm tra bắt buộc Ghi chú khi đổi sang Từ chối (E05) | 1. Bấm Chỉnh sửa REQ-C, chọn NĐTCN = Từ chối<br>2. Để trống Ghi chú, bấm Lưu<br>3. Nhập 5 dấu cách vào Ghi chú, bấm Lưu | - Inline "Vui lòng nhập Ghi chú khi Từ chối"<br>- Không hiện C01, trạng thái không đổi | High | Dữ liệu: REQ-C: NĐTCN → Từ chối, Ghi chú trống / chỉ khoảng trắng<br>TC_RL_VAL_002 · BR-26 · [GĐ] khoảng trắng – Q-04 |
| 48 | Kiểm tra Ghi chú nhận tối đa 500 ký tự | 1. Bấm Chỉnh sửa REQ-C3, chọn NĐTCN = Từ chối<br>2. Dán Ghi chú 500 ký tự, bấm Lưu, Xác nhận<br>3. Mở lại dòng khác, dán Ghi chú 501 ký tự | - 500: lưu được, bộ đếm 500 / 500, lịch sử đủ 500 ký tự<br>- 501: ô chỉ nhận 500 | Medium | Dữ liệu: Chuỗi 500 và 501 ký tự<br>TC_RL_VAL_003 · BR-26 · [GĐ] Q-04 |
| 49 | Kiểm tra Ghi chú chứa mã script không bị thực thi khi hiển thị | 1. Bấm Chỉnh sửa REQ-C4, chọn NĐTCN = Từ chối<br>2. Nhập Ghi chú <script>alert(1)</script>, Lưu, Xác nhận<br>3. Xem cột Lý do và popup Chi tiết | - Không bật alert ở popup, bảng, Chi tiết<br>- Lý do và Lịch sử hiển thị nguyên văn dạng text | High | Dữ liệu: <script>alert(1)</script><br>TC_RL_VAL_004 · BR-26, BR-28 |

### Cập nhật đồng thời (3)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 50 | Kiểm tra chặn ghi đè khi 2 Vận hành cùng sửa 1 yêu cầu (E04) | 1. U-CN và U-CN2 cùng mở Chỉnh sửa REQ-C6<br>2. U-CN2 đổi NĐTCN = Hoàn thành, Lưu, Xác nhận<br>3. U-CN đổi NĐTCN = Từ chối + ghi chú, Lưu, Xác nhận | - Người lưu sau nhận toast "Yêu cầu đã được cập nhật bởi người dùng khác. Vui lòng tải lại."<br>- Dòng tải lại theo kết quả người trước; không ghi đè, không ghi lịch sử, không gửi thêm thông báo | High | Dữ liệu: U-CN, U-CN2 cùng mở REQ-C6; U-CN2 lưu trước<br>TC_RL_DT_001 · BR-29 |
| 51 | Kiểm tra chặn ghi đè khi Flex vừa cập nhật trạng thái lúc đang mở popup (E04) | 1. U-CN mở Chỉnh sửa dòng TK-NEW<br>2. Flex trả mở sub thành công<br>3. U-CN chọn mở TK = Từ chối + ghi chú, Lưu, Xác nhận | - Toast E04; mở TK giữ "Hoàn thành" theo Flex | High | Dữ liệu: Mở popup TK-NEW, Flex trả mở sub thành công, rồi lưu Từ chối<br>TC_RL_DT_002 · BR-29, BR-35 |
| 52 | Kiểm tra xử lý khi người khác vừa sửa trường còn lại của cùng yêu cầu | 1. U-CN và U-CN2 cùng mở Chỉnh sửa REQ-C7<br>2. U-CN2 đổi mở TK = Hoàn thành, Lưu, Xác nhận<br>3. U-CN đổi NĐTCN = Hoàn thành, Lưu, Xác nhận | - Toast E04, dòng tải lại | Medium | Dữ liệu: U-CN2 đổi mở TK; U-CN (mở trước) đổi NĐTCN<br>TC_RL_DT_003 · BR-29 · [GĐ] Q-12 |

### Tích hợp Flex (2)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 53 | Kiểm tra Trạng thái mở TK tự cập nhật theo kết quả mở sub từ Flex | 1. Nhờ Flex trả kết quả mở sub cho TK-NEW (đủ 2 sub / 1 sub lỗi / mới 1 sub)<br>2. Trên Portal bấm Tìm kiếm, xem trạng thái và Lịch sử | - Mở đủ 2 sub → "Hoàn thành", Lịch sử ghi "Hệ thống"<br>- 1 sub lỗi → "Từ chối", Lý do "Mở TK: <mã lỗi Flex>"<br>- Mới trả 1 sub → vẫn "Đang xử lý" | High | Dữ liệu: TK-NEW (mở Sub86 + Sub88)<br>TC_RL_FLEX_001 · BR-35 · [GĐ] Người cập nhật – Q-16 |
| 54 | Kiểm tra Trạng thái NĐTCN tự cập nhật theo kết quả từ Flex | 1. Nhờ Flex ghi nhận NĐTCN cho TK-NEW2<br>2. Trên Portal bấm Tìm kiếm, xem trạng thái và Lịch sử | - NĐTCN → "Hoàn thành"; Lịch sử ghi "Hệ thống" | Medium | Dữ liệu: TK-NEW2: Flex ghi nhận NĐTCN thành công<br>TC_RL_FLEX_002 · BR-35 · [GĐ] Q-17 |

### Phân quyền (3)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 55 | Kiểm tra user chỉ có quyền Xem không thấy nút Chỉnh sửa | 1. Đăng nhập U-XEM, mở màn, bấm Tìm kiếm<br>2. Bấm Xem biểu mẫu, Xuất Excel<br>3. Xem cột Thao tác | - Xem danh sách, Xem/In biểu mẫu, Xuất Excel được<br>- Không có nút Chỉnh sửa ở mọi dòng (kể cả REQ-C) | High | Dữ liệu: U-XEM (vh.qa02)<br>TC_RL_PQ_001 · BR-31 · [GĐ] Q-14 |
| 56 | Kiểm tra user không có quyền chức năng không vào được màn | 1. Đăng nhập U-KQ, xem menu Quản lý Khách hàng<br>2. Dán URL màn vào trình duyệt | - Không thấy menu<br>- Mở URL: báo không có quyền, không hiện dữ liệu KH | High | Dữ liệu: U-KQ (vh.qa03): xem menu, dán URL màn<br>TC_RL_PQ_002 · BR-31 · [GĐ] Q-14 |
| 57 | Kiểm tra hết phiên đăng nhập thì chuyển về màn đăng nhập | 1. Để phiên đăng nhập hết hạn<br>2. Bấm Tìm kiếm | - Chuyển về màn đăng nhập Portal, không hiện dữ liệu | Medium | Dữ liệu: Phiên hết hạn, bấm Tìm kiếm<br>TC_RL_PQ_003 · BR-31 |

### Log sự kiện (1)
| STT | Hạng mục kiểm tra | Các bước | Kết quả mong đợi | Ưu tiên | Ghi chú |
|---|---|---|---|---|---|
| 58 | Kiểm tra ghi log khi Xem/In biểu mẫu và Xuất Excel | 1. Bấm Xem Biểu mẫu 1, In Biểu mẫu 2 dòng REQ-A<br>2. Bấm Xuất Excel<br>3. Tra log sự kiện | - FORM.VIEW / FORM.PRINT: user, thời điểm, requestId<br>- EXPORT: điều kiện lọc, số bản ghi | Medium | Dữ liệu: U-CN: Xem BM1, In BM2, Xuất Excel REQ-A<br>TC_RL_LOG_001 · BR-32 · Cần quyền xem log |

## 3. Dữ liệu chuẩn bị
| Mã | Nhóm | Điều kiện dữ liệu | Dùng cho |
|---|---|---|---|
| U-CN / U-CN2 | User | vh.qa01 / vh.qa04 – quyền Xem + Cập nhật | Hầu hết mục; DT |
| U-XEM | User | vh.qa02 – chỉ quyền Xem | PQ_001 |
| U-KQ | User | vh.qa03 – không có quyền chức năng | PQ_002 |
| REQ-A (A2, A3) | Yêu cầu | 069C100201 · Nguyễn Văn An · App · NĐTCN + GD TP · Sub86, Sub88 · BM1 + BM2 · 2 trạng thái Đang xử lý (bản A2, A3 dùng cho TC làm đổi trạng thái) | UI, KQ, BM, XLS, CT, UPD |
| REQ-B | Yêu cầu | 069C100422 · Lê Hoàng Cường · chỉ NĐTCN · mở TK "–" · BM1 · NĐTCN Đang xử lý | KQ, CS, POP, UPD |
| REQ-C (C2…C6) | Yêu cầu | 069C100845 · Đặng Thị Lan · Web · NĐTCN · Sub88 · BM1 · 2 trạng thái Đang xử lý (mỗi bản dùng 1 lần) | LOC, POP, UPD, VAL, DT |
| REQ-D | Yêu cầu | 069C100990 · chỉ mở sub88 (TH3) · mở TK Đang xử lý · NĐTCN "–" · không biểu mẫu | KQ, CS, UPD |
| REQ-E | Yêu cầu | 069C100507 · cả 2 Thất bại · lý do "Trạng thái tài khoản không khớp yêu cầu" | KQ, CS |
| REQ-F | Yêu cầu | 069C100318 · mở TK Từ chối (FLX-OUT-OF-TIME) · NĐTCN Đang xử lý | LOC, KQ, CS, POP |
| REQ-G | Yêu cầu | 069C100734 · cả 2 Hoàn thành | LOC, KQ, CS |
| REQ-H | Yêu cầu | 069C100611 · mở TK "–" · NĐTCN Từ chối bởi vh.minhtuan 03/12/2026 17:05:40, ghi chú "VSD từ chối – thiếu hồ sơ" | KQ, CT, CS, XLS |
| REQ-I | Yêu cầu | 069C101178 · Đỗ Văn Phúc · mở TK Hoàn thành · NĐTCN Đang xử lý | POP, UPD |
| REQ-J | Yêu cầu | 069C100956 · Bùi Văn Minh · mở TK "–" · NĐTCN Thất bại "Đang có yêu cầu Đang xử lý" | LOC, CS |
| REQ-K / L / M | Yêu cầu | K: ghi nhận 03/12/2026 00:00:05 · L: 02/12/2026 23:59:58 · M: cả 2 Từ chối | NGAY, KQ |
| TK-NEW…NEW3 | TK KH | TK test chưa có sub86/sub88/NĐTCN; tạo yêu cầu bằng App/Web UAT (SOP-03) | KQ, UPD, DT, FLEX |
| DS-NHIEU | Dữ liệu | ≥ 128 yêu cầu trong 30 ngày gần nhất | LOC (phân trang), XLS |
| SOP-03 | Thao tác | KH đăng nhập App/Web UAT → Đăng ký giao dịch Trái phiếu → tick consent → Xác nhận → nhập OTP đúng; ghi giờ OTP | KQ, FLEX |
| SOP-04 | Thao tác | Nhờ team Flex UAT trả kết quả mở sub86/sub88, NĐTCN | DT, FLEX |

## 4. Q&A mở
Tổng 17 câu (Major 6 · Minor 11), không có Blocker.

| Q ID | Câu hỏi | Mức | Giả định đang dùng | Mục liên quan |
|---|---|---|---|---|
| Q-01 | Từ ngày mặc định "Hôm nay – 30 ngày (Dự thảo BA)": là hôm nay − 30 (06/11 khi hôm nay 06/12) hay hôm nay − 29? Đã chốt chưa? | Minor | Hôm nay − 30 | TC_RL_UI_002 |
| Q-02 | Giới hạn 90 ngày (SRS dẫn tới Q07 nhưng không có bảng Q&A): tính Đến ngày − Từ ngày ≤ 90, hay tổng số ngày tính cả 2 đầu ≤ 90? | Major | Đến ngày − Từ ngày ≤ 90 (07/09 → 06/12 hợp lệ; 06/09 → 06/12 lỗi) | TC_RL_NGAY_003 |
| Q-03 | Từ ngày / Đến ngày có cho để trống? Nhập tay sai định dạng hoặc ngày không tồn tại (31/04) thì báo gì? | Minor | Bắt buộc; không gọi RL1; message chưa có – chỉ kiểm có báo lỗi | TC_RL_NGAY_004 |
| Q-04 | Textbox lọc và Ghi chú: quá độ dài thì chặn nhập hay báo lỗi? Có trim khoảng trắng đầu/cuối? Tìm Họ tên không dấu có khớp tên có dấu không? | Minor | Chặn nhập ở max; trim; so khớp có dấu | TC_RL_LOC_002, TC_RL_LOC_004, TC_RL_VAL_002, TC_RL_VAL_003 |
| Q-05 | BIZ-RL-01 câu "Yêu cầu chỉ mở sub88 (TH3)" bị cụt. Yêu cầu TH3 có trong danh sách không? Cột Loại đăng ký hiển thị gì (items không có CONSENT_*)? Lọc Loại đăng ký nào ra được TH3? | Major | Có trong danh sách; Loại đăng ký "–"; chỉ ra khi Loại đăng ký = Tất cả | TC_RL_LOC_007, TC_RL_KQ_003 |
| Q-06 | Lọc Loại đăng ký với yêu cầu có 2 loại: khớp "chứa" hay "đúng bằng"? Giá trị tham số type gửi lên RL1? | Major | Khớp chứa; type = CONSENT_PRO / CONSENT_GDTP | TC_RL_LOC_007 |
| Q-07 | Cột Lý do khi cả 2 trường đều có lý do: hiển thị thế nào? Figma có tiền tố "Mở TK:" / "NĐTCN:", riêng Thất bại không tiền tố – đúng chuẩn không? | Minor | Mỗi lý do 1 dòng, có tiền tố theo trường; Thất bại không tiền tố | TC_RL_KQ_005 |
| Q-08 | SRS ghi nút "Làm mới", Figma ghi "Đặt lại"; SRS droplist mặc định "Tất cả", Figma placeholder "Chọn loại đăng ký" / "Chọn trạng thái"; SRS menu "Quản lý Khách hàng", Figma "Khách hàng". Lấy theo bên nào? | Minor | Text theo SRS; bố cục theo Figma | TC_RL_UI_001, TC_RL_LOC_009 |
| Q-09 | Popup C01: tên 2 nút? Khi chỉ đổi 1 trường, câu hiển thị ra sao? Bấm Hủy ở C01 thì quay lại popup Chỉnh sửa (giữ lựa chọn) hay đóng hẳn? | Minor | Nút "Xác nhận" / "Hủy"; chỉ liệt kê trường đổi; Hủy → quay lại popup Chỉnh sửa giữ lựa chọn | TC_RL_UPD_001, TC_RL_UPD_006 |
| Q-10 | Gửi noti/email KH (A4 bước 6): kênh, nội dung, gửi khi nào (mọi lần lưu hay chỉ khi về trạng thái cuối), đổi 2 trường thì gửi 1 hay 2 thông báo? A9/A10 không có. | Major | Mỗi lần lưu thành công gửi 1 noti App + 1 email; chỉ kiểm có gửi, chưa kiểm nội dung | TC_RL_UPD_008 |
| Q-11 | A5.4: Vận hành đổi Trạng thái mở TK → Hoàn thành "đủ sub". Portal có đối chiếu Flex xem sub đã mở thật không? Sau đó SHBond có cập nhật sub86/sub88 của KH (để App hết hiện nút đăng ký) không? | Major | Không đối chiếu Flex; chỉ đổi trạng thái yêu cầu + lịch sử | TC_RL_UPD_001 |
| Q-12 | V04 ghi "trường được đổi vẫn Đang xử lý", nhưng RL5 dùng version cho cả bản ghi. Người khác vừa sửa trường còn lại thì lần lưu này được hay báo E04? | Major | Báo E04 (version đã đổi) | TC_RL_DT_003 |
| Q-14 | User chỉ có quyền Xem: nút Chỉnh sửa ẩn hay disable? User không có quyền chức năng mở URL trực tiếp thì thấy gì? | Minor | Ẩn nút; URL trực tiếp → màn báo không có quyền, không tải dữ liệu | TC_RL_PQ_001, TC_RL_PQ_002 |
| Q-15 | Popup Chi tiết khác popup Chỉnh sửa thế nào (B3 gộp chung)? Chi tiết có nút Lưu / droplist sửa không? | Minor | Chi tiết chỉ đọc, không có Lưu | TC_RL_CT_001 |
| Q-16 | Người cập nhật / Thời điểm cập nhật trên dòng khi Flex tự cập nhật: để trống hay "Hệ thống" (Figma: dòng để trống nhưng Lịch sử ghi "Hệ thống")? Cột "Ghi chú" trong Excel lấy ghi chú lần gần nhất? | Minor | Dòng để trống; Lịch sử ghi "Hệ thống"; Excel lấy ghi chú gần nhất | TC_RL_XLS_002, TC_RL_FLEX_001 |
| Q-17 | BIZ-RL-05 "Trạng thái NĐTCN thực tế của KH lấy từ Flex" hiển thị ở đâu trên màn? | Minor | Chỉ dùng để cập nhật Trạng thái NĐTCN (BR-35) | TC_RL_FLEX_002 |
| Q-18 | Xem biểu mẫu mở tab mới hay modal? In có tải file về không? Xuất Excel có giới hạn số dòng? | Minor | Chấp nhận cả 2 cách mở; chỉ kiểm nội dung; Excel không giới hạn trong 90 ngày | TC_RL_BM_001 |

## 5. RTM
| BR ID | Mô tả ngắn | Số mục | Mục checklist | Phủ |
|---|---|---|---|---|
| BR-01 | Mở màn: bộ lọc trống; Từ ngày = hôm nay − 30, Đến ngày = hôm nay; 3 … | 2 | TC_RL_UI_001, TC_RL_UI_002 | Đủ |
| BR-02 | Bấm "Tìm kiếm": lọc AND tất cả điều kiện; quay về trang 1 | 1 | TC_RL_LOC_008 | Đủ |
| BR-03 | Số tài khoản: Textbox 10 ký tự, lọc chứa chuỗi, không phân biệt hoa … | 2 | TC_RL_LOC_001, TC_RL_LOC_002 | Đủ |
| BR-04 | Họ tên: Textbox 200 ký tự, lọc chứa chuỗi, không phân biệt hoa thường | 3 | TC_RL_LOC_003, TC_RL_LOC_004, TC_RL_LOC_005 | Đủ |
| BR-05 | Lọc ngày theo Thời gian ghi nhận: ≥ 00:00:00 Từ ngày và ≤ 23:59:59 Đ… | 1 | TC_RL_NGAY_001 | Đủ |
| BR-06 | V01: Từ ngày ≤ Đến ngày; sai → inline SBOND.REGLIST.E01 "Từ ngày khô… | 2 | TC_RL_NGAY_002, TC_RL_NGAY_004 | Đủ |
| BR-07 | V02: khoảng ngày ≤ 90 ngày; sai → inline SBOND.REGLIST.E02 "Khoảng t… | 1 | TC_RL_NGAY_003 | Đủ |
| BR-08 | Lọc Trạng thái yêu cầu ĐK mở tiểu khoản / Trạng thái yêu cầu NĐTCN: … | 1 | TC_RL_LOC_006 | Đủ |
| BR-09 | Lọc Loại đăng ký: Tất cả / Đăng ký NĐTCN / Đăng ký GD TP | 1 | TC_RL_LOC_007 | Đủ |
| BR-10 | "Làm mới": xóa điều kiện lọc, tải lại như lúc mở màn | 1 | TC_RL_LOC_009 | Đủ |
| BR-11 | Danh sách gồm mọi yêu cầu KH gửi sau khi xác thực OTP thành công, kể… | 4 | TC_RL_KQ_001, TC_RL_KQ_002, TC_RL_KQ_003, TC_RL_KQ_004 | Đủ |
| BR-12 | Cột kết quả: STT liên tục theo trang; Số TK là link; Thời gian ghi n… | 3 | TC_RL_LOC_011, TC_RL_KQ_001, TC_RL_KQ_003 | Đủ |
| BR-13 | Biểu mẫu: Biểu mẫu 1 = BM Đăng ký rà soát, xác nhận NĐTCKCN định kỳ;… | 2 | TC_RL_UI_003, TC_RL_KQ_003 | Đủ |
| BR-14 | Xem biểu mẫu: mở PDF bản KH đã đồng ý (đúng version, thông tin tại t… | 2 | TC_RL_BM_001, TC_RL_BM_002 | Đủ |
| BR-15 | In biểu mẫu: mở hộp thoại in của trình duyệt với bản PDF | 1 | TC_RL_BM_003 | Đủ |
| BR-16 | Không tải được / không có file biểu mẫu → toast SBOND.REGLIST.E03 "K… | 1 | TC_RL_BM_004 | Đủ |
| BR-17 | Badge trạng thái: Đang xử lý (Vàng), Thất bại (Xám), Hoàn thành (Xan… | 1 | TC_RL_UI_003 | Đủ |
| BR-18 | Lý do theo trạng thái: Thất bại → lý do SHBond; Từ chối mở TK → mã l… | 2 | TC_RL_KQ_005, TC_RL_UPD_002 | Đủ |
| BR-19 | Phân trang: footer "Tổng bản ghi", "Trang x / y"; 10 / 20 / 50 bản g… | 1 | TC_RL_LOC_011 | Đủ |
| BR-20 | Không có dữ liệu → bảng hiện SBOND.REGLIST.I01 "Không có dữ liệu"; d… | 1 | TC_RL_LOC_010 | Đủ |
| BR-21 | Xuất Excel: file DanhSachDangKyGDTP_<yyyyMMdd_HHmmss>.xlsx, 14 cột t… | 3 | TC_RL_XLS_001, TC_RL_XLS_002, TC_RL_XLS_003 | Đủ |
| BR-22 | Bấm "Chi tiết" hoặc bấm Số tài khoản → popup chi tiết: hạng mục, kết… | 2 | TC_RL_CT_001, TC_RL_CT_002 | Đủ |
| BR-23 | Nút "Chỉnh sửa" hiện khi ít nhất 1 trong 2 trạng thái = Đang xử lý; … | 3 | TC_RL_CS_001, TC_RL_CS_002, TC_RL_UPD_004 | Đủ |
| BR-24 | Popup Chỉnh sửa: droplist mặc định = giá trị hiện tại; hiện tại = Đa… | 3 | TC_RL_UI_004, TC_RL_POP_001, TC_RL_POP_002 | Đủ |
| BR-25 | Chỉ sửa trường đang Đang xử lý sang Hoàn thành / Từ chối; Thất bại, … | 4 | TC_RL_POP_002, TC_RL_UPD_001, TC_RL_UPD_002, TC_RL_UPD_004 | Đủ |
| BR-26 | V03: phải có ít nhất 1 trường đổi (E06 "Không có thông tin nào thay … | 6 | TC_RL_UPD_002, TC_RL_UPD_005, TC_RL_VAL_001, TC_RL_VAL_002, TC_RL_VAL_003, TC_RL_VAL_004 | Đủ |
| BR-27 | Lưu → V03, V04 → popup xác nhận C01 (chỉ liệt kê trường đổi) → toast… | 5 | TC_RL_UPD_001, TC_RL_UPD_002, TC_RL_UPD_003, TC_RL_UPD_006, TC_RL_UPD_007 | Đủ |
| BR-28 | Lưu người cập nhật, thời điểm, ghi chú; lịch sử ghi riêng từng trườn… | 6 | TC_RL_CT_002, TC_RL_UPD_001, TC_RL_UPD_002, TC_RL_UPD_003, TC_RL_UPD_007, TC_RL_VAL_004 | Đủ |
| BR-29 | V04: trường được đổi phải vẫn Đang xử lý lúc lưu (chống ghi đè bằng … | 3 | TC_RL_DT_001, TC_RL_DT_002, TC_RL_DT_003 | Đủ |
| BR-30 | Sau khi lưu: gửi noti/email cho KH | 1 | TC_RL_UPD_008 | Đủ |
| BR-31 | Phân quyền: quyền Xem → xem danh sách, Xem/In, Xuất Excel; quyền Cập… | 3 | TC_RL_PQ_001, TC_RL_PQ_002, TC_RL_PQ_003 | Đủ |
| BR-32 | Log sự kiện: FORM.VIEW / PRINT (người dùng, thời điểm, requestId); E… | 1 | TC_RL_LOG_001 | Đủ |
| BR-35 | Hệ thống tự cập nhật trạng thái theo kết quả Flex: mở TK Hoàn thành … | 3 | TC_RL_DT_002, TC_RL_FLEX_001, TC_RL_FLEX_002 | Đủ |

## 6. Thống kê
| Chỉ số | Giá trị |
|---|---|
| Tổng mục checklist | 58 (v1: 134 TC) |
| High / Medium / Low | 19 (33%) / 32 (55%) / 7 (12%) |
| BR được phủ | 33/33 (BR-33, BR-34 là API – ngoài phạm vi v2) |
| Mục có [GĐ] | 23 |
| Đã bỏ so với v1 | 10 TC API, 5 TC đổi trạng thái qua API, 2 TC phân quyền qua API; gộp các TC cùng mục tiêu (ví dụ 8 TC hiện/ẩn nút Chỉnh sửa → 2 mục) |
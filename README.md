# nyxcoctool
AutoQua Hub 3.0 – Clash of Critter

Một cửa sổ duy nhất cho: Kết nối thiết bị · Hôm nay · Quà MVP · Câu cá · Mã quà tặng · Lịch sự kiện · Kiến thức game · Cài đặt.

Cài đặt (Windows)
Cài Python 3.10+ (tick "Add to PATH").
Bấm đúp Cai_dat.bat (một lần), rồi Chay_AutoQua.bat.
Tab Kết nối: Tự tìm ADB (hoặc Tải ADB) → Quét thiết bị → chọn thiết bị → Dùng thiết bị đã chọn.
Phạm vi truy cập của tool

Không cần quyền Administrator trên Windows. Tool chỉ đọc/ghi trong thư mục chứa nó (data/, logs/, assets/) để lưu cài đặt, UID, Key, ảnh lỗi. Câu cá chỉ chụp đúng cửa sổ giả lập hoặc scrcpy bạn chọn, không chụp toàn màn hình hay cửa sổ khác.

Trên thiết bị Android, tool điều khiển qua ADB: chụp màn hình thiết bị, giả lập chạm/vuốt/gõ phím, mở đúng app Clash of Critter, đổi độ phân giải màn hình. ADB không đọc được dữ liệu riêng của app khác (tin nhắn, ảnh, mật khẩu…) trừ khi máy đã root — tool không làm và không cần việc đó. Điện thoại thật: bạn tự bật Gỡ lỗi USB và tự bấm "Cho phép" mỗi lần cắm máy mới, đây là quyền chuẩn của Android chứ không phải tool tự xin thêm.

Qua mạng, tool gọi tới GitHub để tải danh sách khoá (chỉ tải về, không gửi gì lên) và tải dữ liệu đội hình từ một repo công khai; nếu máy chưa có ADB thì tải về từ trang chính thức của Google. Tool không gửi UID hay bất cứ thông tin gì của bạn lên mạng.

Thiết bị hỗ trợ
Loại	Cách kết nối
LDPlayer, BlueStacks, MuMu, Nox, MEmu	Bật ADB trong cài đặt giả lập → "Quét thiết bị" hoặc "Tìm giả lập"
Điện thoại Android (USB)	Bật Gỡ lỗi USB, cắm cáp, chấp nhận trên máy
Điện thoại Android (Wi-Fi)	Gỡ lỗi không dây → "Kết nối Wi-Fi…" (có ghép nối bằng mã cho Android 11+)

Mọi kiểu màn hình đều dùng được: màn dọc / bị xoay, viền đen, 20:9, 21:9, máy tính bảng 4:3, mọi độ phân giải. Tool tự chuẩn hoá về khung 1920×1080 (xem autoqua/khung.py). Nếu nhận diện kém: tab Kết nối → đổi "Chế độ khung" / "Xoay hình", hoặc bấm "Đặt 1920×1080" (điện thoại thật; có nút trả lại).

Câu cá cần độ trễ thấp nên đọc hình từ cửa sổ trên PC (giả lập, hoặc scrcpy cho điện thoại thật). Chỉ Windows.

Quà MVP: dò liên tục

Quà MVP chỉ phát khi chủ nhà đã đăng nhập, nên "chưa có quà" chỉ nghĩa là chờ. Tool chạy theo vòng: UID nhận được quà thì loại ra, UID chưa có quà được dò lại ngay ở vòng sau (không nghỉ), cho tới khi nhận hết hoặc tới giờ tự dừng (tự gợi ý = hết khung giờ trong events.json). Mỗi tài khoản chỉ nhận được số quà giới hạn (mặc định 20): tool dừng khi nhận đủ, có cộng cả quà đã ghi trong log hôm nay. Giờ tự dừng chỉ là tuỳ chọn. UID "không tìm thấy" bị bỏ sau 3 lần. Dòng lệnh: python main.py --mvp-file data/uids.txt --nghi-vong 30 (thêm --muc-tieu 20 để đặt số quà, --mot-vong để chỉ dò một vòng).

Khi đang chạy, ô "Nạp thêm UID (dò trước)" nhận UID mới (dán nhiều UID cũng được): chúng được dò ngay sau UID đang xử lý, trước cả các UID cũ. Hết UID mà chưa đủ quà thì tool chờ bạn nạp thêm thay vì thoát. Muốn chạy hết danh sách rồi thoát, đặt mục tiêu 0.

Đi ải tự động (không xếp đội thông minh)

Tool theo dõi trận và quyết định khi nào cần xếp lại đội hình: ván đầu, sau khi thua, sau mỗi N ải thắng (mặc định 4) và ở ải trùm (mỗi 10 ải, hoặc khi thấy dấu hiệu ải trùm bạn đã dạy). Xếp bằng Triển Khai Nhanh của game (dùng đúng Tatari và cấp tiến hoá của bạn), hoặc báo để bạn tự xếp (có âm báo + nút "Đã xếp xong, tiếp tục"), hoặc giữ nguyên. Thua: tự Triển Khai Nhanh thử lại số lần bạn chọn, hết lần thì đợi bạn xếp hoặc dừng; thua liên tiếp quá giới hạn thì dừng. Cần dạy tool một lần (tab Đi ải → "Dạy tool nhận diện màn hình…"): màn THẮNG và màn THUA là bắt buộc, các nút (đi tiếp, thoát ra xếp lại, thử lại…) là tuỳ chọn. Nút Chiến Đấu / Triển Khai Nhanh đã có sẵn.

Thư mục
data/ UID, lịch sự kiện (events.json), danh sách mã (codes.json), cài đặt – chép dữ liệu cũ của bạn vào đây.
logs/ nhật ký log_YYYY-MM-DD.csv (cùng định dạng cũ), ảnh lỗi loi_<uid>.png, ảnh kết quả nhập mã.
assets/templates/ ảnh mẫu nhận diện nút (trích từ auto_qua.py cũ).
Dòng lệnh (không cần giao diện, chạy cả trên máy không có Windows)
python main.py --thiet-bi
python main.py --mvp 38734995 43099351 --toc-do vua
Thêm tool mới

Tạo lớp kế thừa Worker (autoqua/common.py), viết main(), thêm một trang vào NAV trong gui.py.

Kiểm thử
pip install pytest && python -m pytest tests -q

# Ghi chú vận hành

Repo của phiên "1% better" (cloud). Chủ nhắn việc qua bot Telegram bocachua. Các bot chạy trên Mac mini qua Remote Control:
- **Táo Newton**: chỉ lo bán hàng (Marketplace, khách).
- **Tổng quản bocachua**: bot Telegram, thẻ việc.
- **1% better (trên Mac)**: plugin, skill, việc lặt vặt trên máy.

## Sự cố đã gặp, đừng để lặp lại

| Ngày | Chuyện gì | Nguyên nhân |
|---|---|---|
| 11/11 ~11:40 | App Claude đóng hết tab Terminal, mọi bot tắt | App khởi động lại |
| 13/11 ~03:06 | Mọi phiên trên Mac mất kết nối, Tổng quản bị lưu trữ, cả sáng không ai biết | Remote Control trên Mac tắt; không có gì canh và báo |
| 14/11 ~13:22 → 15/11 | Táo Newton và 1% better (Mac) mất kết nối, 20 phút sau khi cài giam_sat | Chưa rõ (app Claude khởi động lại hoặc mất mạng). giam_sat chỉ mở app khi app đã tắt, nên không phải thủ phạm. Lỗ hổng: giam_sat canh bot nhưng không canh các phiên Claude. 15/11 thấy lỗi thật: **Claude Code trên Mac bị đăng xuất** ("needs to sign in again") |
| 31/12 ~14:50 → 23:30 | Mac mất kết nối khi chủ đi vắng; sau khi app Claude được mở lại, Táo Newton vẫn không lên | Thật ra: **kernel panic lúc 23:28** do Zalo Helper (Renderer), máy tự khởi động lại. Các phiên tự lên lại lúc 23:34 nhờ login item → giam_sat → `bat_phien_claude.sh` (chạy trong `screen`). |
| 01/01 ~14:00 → 15:50 | Táo Newton "đơ" | Nó gọi skill computer-use (chủ đòi "cho quyền điều khiển máy"), chờ cấp quyền trên màn hình Mac mãi. Cloud đã interrupt và dặn không dùng computer-use. RAM Mac gần hết (Chrome). Sau đó vẫn chậm vì **macOS chặn đọc ~/Downloads** (hộp thoại quyền Tệp và Thư mục chờ người bấm trên màn hình sau khi máy khởi động lại) → mỗi lần đọc file kẹt >10 phút. |

## Khi bot trên Mac mất kết nối

1. Phiên cloud không tự bật lại được Mac. Kiểm tra bằng `list_environments`: không thấy máy Mac nghĩa là Remote Control đã tắt.
2. Báo chủ ngay, đừng đợi chủ hỏi. Chủ làm trên Mac: Cmd+Q app Claude rồi mở lại; còn mất thì bấm **+** cạnh "Máy tính này" để mở phiên mới và bật lại các bot.
3. **Các phiên chạy trong `screen`**, không chết theo app Claude. Lệnh bật lại chuẩn: `zsh ~/Downloads/Điều\ phối/bat_phien_claude.sh` (bỏ qua phiên đang sống). **Đừng** mở thêm Táo Newton trong Terminal: sẽ thành 2 tiến trình cùng một phiên.
4. **Phiên Mac đơ** (`REQUIRES_ACTION` lâu): xem `list_events`; nếu kẹt chờ quyền (vd. computer-use) thì `interrupt_session` rồi nhắn nó làm tiếp cách cũ.
5. **Mac về nhưng Táo Newton chưa lên** (cách đã dùng 31/12): tạo phiên mới trên Mac bằng `create_session` với môi trường bridge của Mac (vd. "192.168.1.11:Điều phối", `env_013FdcvuKEHFtAsBgo1kdBcs`; tên máy có thể đổi .5 ↔ .11 khi router cấp lại IP). Giao nó: tìm lệnh từng chạy Táo Newton (`~/.zsh_history`, script giam_sat ở `~/Downloads/Project- Edit Photo/giam_sat.py`, `~/Library/LaunchAgents`) rồi mở lại trong cửa sổ Terminal mới bằng osascript, resume đúng phiên cũ, giữ Remote Control. Báo chủ mở phiên đó trên iPhone và bấm **Cho phép** khi nó hỏi. Kiểm tra lại bằng `get_session` Táo Newton (`connection_status`).
6. `send_later`/lịch hẹn **không chạy được** trong phiên cloud này (phiên chỉ thiết bị tin cậy dùng). Đừng hứa "30 phút nữa em kiểm tra"; dặn chủ nhắn "ok" khi Mac về.
7. **Sau mỗi lần Mac khởi động lại**: có thể phải cấp lại quyền Tệp và Thư mục (Downloads) cho Terminal/claude. Chỉ người ngồi ở máy bấm được. Dấu hiệu: lệnh đọc file treo, "Interrupted system call".
8. Khi Mac về: chạy `bash mac/giu-may-thuc.sh` (chống ngủ, không cần sudo; gỡ bằng `bash mac/giu-may-thuc.sh go`).

## Bài học, đừng lặp lại

- **Lỗi "Claude Code on the computer ... needs to sign in again"**: Claude Code trên Mac bị đăng xuất. Chỉ sửa được trên Mac: Terminal → `claude` → `/login` → đăng nhập trên trình duyệt → Cmd+Q app Claude, mở lại.

- **Chủ hỏi "cho quyền điều khiển máy" thì trả lời thẳng:** tài khoản chưa có tính năng chia sẻ thư mục cho cloud (11/11 chủ đã tìm, không có nút Add folder). Kiểm tra `list_computer_folders` một lần; trống thì nói không làm được. Đừng bắt chủ đi tìm lại trong Settings.
- **Phiên cloud không bấm chuột, không gõ phím, không bật app trên Mac được.** Chỉ nhắn được vào phiên Mac đang kết nối (quyền đã cấp 11/11). Mac mất kết nối thì chỉ chủ sửa được: Cmd+Q app Claude rồi mở lại.
- **Báo trạng thái thật ngay từ đầu:** nói rõ đã làm được gì, chưa làm được gì. Đừng nói "đang làm" khi tin nhắn chỉ nằm chờ.
- **Táo Newton đầy context** (31/12: ~785k/1M token) làm tốn token và dễ chậm. Khi nó lên lại, nhắc `/compact`.
- **Lỗi kéo dài là do không ai canh.** Việc ưu tiên số 1 khi Mac về là cài con canh có báo Telegram (xem mục dưới).

## Còn phải làm (cần làm trên Mac)

- [x] Chống ngủ: LaunchAgent com.chung.nosleep đã chạy (13/11).
- [x] Con canh `giam_sat` (Táo Newton làm 14/11): mỗi 5 phút canh bot, bocachua, app Claude; báo Telegram khi bật lại thất bại hoặc chết quá 2 lần/giờ.
- [ ] **Máy tự lên sau panic/cúp điện** (cần chủ gõ mật khẩu admin): `sudo pmset -a autorestart 1`, `sudo systemsetup -setrestartfreeze on`. FileVault đang bật → sau khởi động lại máy dừng ở màn hình mật khẩu, bot không lên. Tắt FileVault + tự đăng nhập là đánh đổi bảo mật (máy có dữ liệu khách, token Telegram, tài chính) — chủ tự quyết.
- [ ] Giảm panic: cập nhật Zalo hoặc dùng Zalo web trong Chrome; Zalo đang nằm trong login item.
- [ ] ~~Ưu tiên 1~~ (đã có `bat_phien_claude.sh` + screen): giam_sat tự mở lại Táo Newton khi phiên mất Remote Control hoặc tab Terminal bị đóng (mở Terminal mới bằng osascript, resume phiên cũ), rồi báo Telegram. Lưu lệnh khởi động Táo Newton thành script cố định, vd. `~/bin/mo_tao_newton.sh`, để không phải đi tìm lại.
- [ ] Bật cho phiên cloud dùng thư mục trên Mac: `list_computer_folders` 31/12 thấy 3 thư mục (Vieo POV, Điều phối, Project- Edit Photo) nhưng "not_available" → cập nhật app Claude trên Mac và bật quyền cho cloud chạy lệnh (Settings → Claude Code → Remote Control).
- [ ] giam_sat kiểm tra Claude Code còn đăng nhập (vd. `claude -p ok` lỗi auth) → nhắn Telegram báo chủ đăng nhập lại.
- [ ] Lệnh Telegram `/molai` trong bocachua: khởi động lại app Claude và các phiên từ điện thoại.
- [ ] Chrome mở lại đủ tab cũ: bật Chrome > Cài đặt > Khi khởi động > "Tiếp tục từ chỗ bạn đã dừng"; sau mỗi lần khởi động lại (máy hoặc /molai) thì `open -a "Google Chrome"` để tab cũ hiện lại. Không được đóng Chrome khi chỉ cần khởi động lại app Claude.
- [ ] Bật **Chia sẻ màn hình** (Cài đặt → Chung → Chia sẻ) hoặc cài Chrome Remote Desktop: 01/01 xác nhận SSH và chia sẻ màn hình đều tắt.
- [ ] Cài Chrome Remote Desktop trên Mac (chủ phải ngồi ở máy ~5 phút) để chủ tự sửa từ iPhone khi Mac mất Remote Control. Nhắc chủ lần tới chủ ở cạnh Mac.

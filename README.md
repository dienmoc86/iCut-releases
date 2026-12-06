# iCut

Phần mềm **chỉnh sửa video như CapCut, có AI** cho **Windows**. Miễn phí, làm cho người Việt — kích hoạt một lần bằng key miễn phí
qua Telegram.

Chọn video quay sẵn, iCut nghe lời nói ngay trên máy, gắn phụ đề tiếng Việt, cắt chỗ hỏng, chỗ ngập ngừng, chèn nhạc nền tự nhỏ khi
có giọng nói — rồi bạn chỉnh tiếp bằng tay như CapCut: kéo thả trên dòng thời gian, chuyển cảnh, bộ lọc, chữ, sticker, mặt nạ,
keyframe, video dọc / ngang / vuông. Xuất MP4 đúng chuẩn TikTok, Reels, Shorts, YouTube, Facebook.

![Trình chỉnh sửa của iCut](anh/chinh-sua.jpg)

## ⬇️ Tải về

| Máy của bạn | Tải bộ cài |
|---|---|
| 🪟 **Windows 10 / 11** (64-bit) | [**⬇️ Tải iCut cho Windows**](https://github.com/dienmoc86/iCut-releases/releases/latest/download/iCut-Setup.exe) · iCut-Setup.exe · khoảng 230 MB |
| 🍎 Mac | Đang chuẩn bị. |

Mọi phiên bản và ghi chú thay đổi: mục [Releases](https://github.com/dienmoc86/iCut-releases/releases).

**Bản hiện có:** Windows **2.9.0** (06/12/2026) — **bản dùng thử**. iCut đã chạy ổn trên máy tác giả nhưng mới đến tay số
ít người dùng: gặp chỗ nào chưa đúng, nhắn tác giả (cuối trang) kèm ảnh chụp màn hình là giúp iCut tốt lên rất nhiều.

**Máy cần có:** Windows 10/11 64-bit; trình duyệt [Google Chrome](https://www.google.com/chrome/) hoặc Edge (Windows có sẵn) — iCut
mở trong một cửa sổ riêng của trình duyệt này; RAM 8 GB trở lên (16 GB dựng video dài mượt hơn); ổ đĩa còn trống khoảng 4 GB.

### Cài đặt

1. Chạy file `iCut-Setup.exe`, bấm **Tiếp tục** qua các trang rồi bấm **Cài đặt**. Cài cho riêng tài khoản Windows đang dùng, không
   cần quyền quản trị. Không cần cài thêm Python, Node, git hay ffmpeg.
2. Nếu Windows hiện bảng xanh *"Windows đã bảo vệ máy tính của bạn"*: bấm **Thông tin bổ sung** → **Vẫn chạy**.
3. Mở **iCut** ở màn hình nền hoặc menu Start. Cửa sổ iCut mở toàn màn hình, vài giây là vào được.
4. **Kích hoạt (một lần, miễn phí):** lần đầu mở, iCut hiện màn **Kích hoạt iCut** với *mã máy*.
   - Bấm **Mở bot @Kichhoatkey_bot**: Telegram mở bot [@Kichhoatkey_bot](https://t.me/Kichhoatkey_bot) với mã máy điền sẵn.
   - Bấm **📨 Yêu cầu kích hoạt**, trả lời câu hỏi của bot: thành viên nhóm *Hội cận nghèo xây kênh* gõ tên của mình trong nhóm; chưa
     vào nhóm thì bình luận ở bài Facebook bot đưa rồi gửi ảnh chụp bình luận.
   - Bot gửi key (thường vài giây). Chép key, dán vào ô **Dán key kích hoạt** → **Kích hoạt**. Xong — từ đó dùng được cả khi không có mạng.
   - Key dùng 1 năm, mỗi tài khoản Telegram kích hoạt được 2 máy. Cài lại hay cập nhật iCut trên cùng máy không cần key mới. Xem hạn,
     gia hạn: *Cài đặt → Kích hoạt iCut*. Máy không có Telegram: bấm **Chép** mã máy rồi nhắn tác giả (cuối trang).
5. **Tắt hẳn:** menu Start → **Tắt iCut**.

**Cập nhật:** iCut tự báo khi có bản mới (*Cài đặt → Phiên bản & cập nhật*, hoặc nút *Có bản mới* trên thanh trên cùng). Bấm **Tải bộ
cài mới**, mở file vừa tải rồi cài đè lên bản cũ — dự án, giọng đọc, nhạc nền và cài đặt giữ nguyên. Đang dùng bản 2.8.x thì sau khi
lên 2.9.0 kích hoạt một lần như bước 4 ở trên.

## Bắt đầu

1. Bấm **Chỉnh sửa video** ở thanh bên trái → **Nhập** video, ảnh, nhạc của bạn → kéo xuống dòng thời gian là bắt đầu chỉnh. Hoặc bấm
   **AI tự dựng video**, chọn video quay sẵn, iCut làm phần thô (cắt, phụ đề, nhạc) rồi mở vào trình chỉnh sửa để bạn sửa tiếp.
2. Lần đầu tạo phụ đề, iCut tải bộ nghe lời nói (khoảng 1,6 GB, một lần — cần mạng). Từ đó nghe lời nói chạy ngay trên máy, không gửi
   video của bạn đi đâu.
3. Xong thì bấm **Xuất video** (góc trên bên phải). Video nằm ở thư mục *Videos\iCut* và trang *Video đã xuất*.

**Khoá AI (không bắt buộc):** chỉnh sửa, phụ đề, nghe lời nói, xuất video đều dùng được ngay, không cần khoá. Các việc AI viết và chọn
— *Ý tưởng & kịch bản*, AI chọn cảnh hay, đặt tiêu đề, trợ lý — dùng khoá Claude của riêng bạn: *Cài đặt* → ô *Khóa AI Claude*, lấy khoá ở
[console.anthropic.com](https://console.anthropic.com/settings/keys). Tiền dùng AI (nếu có) trả thẳng cho Anthropic, iCut không thu gì.

## iCut làm được gì

![Tổng quan iCut](anh/tong-quan.jpg)

- **Chỉnh sửa như CapCut:** rãnh chính tự dồn cảnh, thả vào đâu chèn vào đó; cắt, tách, nhân bản, tốc độ, tua ngược, đóng băng khung,
  chuyển cảnh, bộ lọc, chỉnh màu, cắt khung, xoay, lật, mặt nạ, keyframe — kéo ngay trên khung hình. Mỗi lần kéo là một lần Ctrl+Z.
- **Phụ đề tiếng Việt tự động:** karaoke từng từ, nhiều kiểu chữ, kéo đặt chỗ nào cũng được, sửa chữ ngay trên dòng thời gian.
- **Âm thanh:** nhạc nền tự lặp vừa video và tự nhỏ khi có giọng nói; kéo vạch âm lượng, hiện dần / nhỏ dần ngay trên cảnh; giọng đọc
  máy tiếng Việt.
- **AI tự dựng video, Làm vlog hôm nay, Cắt video dài thành clip, Video quảng bá từ ảnh:** các trang làm nhanh — chọn file là iCut làm,
  xong mở vào trình chỉnh sửa để sửa tiếp.
- **Thiết kế thumbnail, Đăng lên kênh** (YouTube, TikTok, Facebook, Instagram — hẹn giờ đăng).
- **Dự án tự lưu:** mỗi thay đổi tự lưu; iCut sao thêm một bản vào thư mục dữ liệu trên máy, trình duyệt có dọn dữ liệu thì dự án vẫn
  mở lại được ở *Dự án đã làm*. Lưu dự án ra tệp (kèm video, ảnh, nhạc) để chuyển sang máy khác.

## Lưu ý ở bản dùng thử

- **Đăng lên kênh** cần cài thêm [Git for Windows](https://git-scm.com/download/win) (lần đầu bấm *Cài công cụ đăng video*, iCut sẽ
  nhắc nếu thiếu).
- **Nhân bản giọng nói** (*Giọng của tôi*) hiện chỉ chạy trên Mac.
- Dữ liệu của bạn (cài đặt, khoá AI, dự án lưu trên máy, giọng đọc, nhạc nền, nhật ký) nằm ở `%LOCALAPPDATA%\iCut` — menu Start →
  **Thư mục dữ liệu iCut**. Gỡ cài đặt không xoá thư mục này.
- Thanh **Nhật ký** ở đáy ghi mọi việc iCut đang làm — bấm *Sao chép* khi cần báo lỗi. Nhật ký máy chủ:
  `%LOCALAPPDATA%\iCut\logs\server.log`.

## Tác giả

**Mr. Điện** — góp ý, báo lỗi, muốn thêm tính năng: nhắn qua [Facebook](https://www.facebook.com/dienmoc86) ·
Kênh [YouTube](https://www.youtube.com/@aiconnhangheo)

iCut miễn phí. Thấy hữu ích thì bấm **Mời cà phê** ở thanh bên trái trong app để ủng hộ tác giả. Ai thu tiền bạn để cài hay kích hoạt
iCut thì đó không phải là tác giả.

---

Repo này chỉ chứa bộ cài và hướng dẫn, không có mã nguồn. iCut là phần mềm độc lập, không liên kết với CapCut hay ByteDance. Trình
chỉnh sửa dựa trên [OpenReel](https://github.com/Augani/openreel-video) (giấy phép MIT). iCut có kèm [FFmpeg](https://ffmpeg.org)
(giấy phép GPL), dùng [faster-whisper](https://github.com/SYSTRAN/faster-whisper) với mô hình Whisper của OpenAI để nghe lời nói và
[edge-tts](https://github.com/rany2/edge-tts) cho giọng đọc. Danh sách đầy đủ: file `THIRD-PARTY.txt` trong thư mục cài.

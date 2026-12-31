# iCut

Phần mềm **chỉnh sửa video như CapCut, có AI** cho **Windows và Mac**. Miễn phí, làm cho người Việt — kích hoạt một lần bằng key
miễn phí qua Telegram.

Chọn video quay sẵn, iCut nghe lời nói ngay trên máy, gắn phụ đề tiếng Việt, cắt chỗ hỏng, chỗ ngập ngừng, chèn nhạc nền tự nhỏ khi
có giọng nói — rồi bạn chỉnh tiếp bằng tay như CapCut: kéo thả trên dòng thời gian, chuyển cảnh, bộ lọc, chữ, sticker, mặt nạ,
keyframe, video dọc / ngang / vuông. Xuất MP4 đúng chuẩn TikTok, Reels, Shorts, YouTube, Facebook.

![Trình chỉnh sửa của iCut](anh/chinh-sua.jpg)

## ⬇️ Tải về

| Máy của bạn | Tải bộ cài |
|---|---|
| 🪟 **Windows 10 / 11** (64-bit) | [**⬇️ Tải iCut cho Windows**](https://github.com/dienmoc86/iCut-releases/releases/latest/download/iCut-Setup.exe) · iCut-Setup.exe · khoảng 250 MB |
| 🍎 **Mac chip Apple** (M1 trở lên), macOS 14 trở lên | [**⬇️ Tải iCut cho Mac**](https://github.com/dienmoc86/iCut-releases/releases/download/v3.0.1/iCut-Mac.dmg) · iCut-Mac.dmg · khoảng 250 MB |

Mọi phiên bản và ghi chú thay đổi: mục [Releases](https://github.com/dienmoc86/iCut-releases/releases).

**Bản hiện có:** **3.1.0** cho Windows (31/12/2026), **3.0.1** cho Mac (13/12/2026) — bản ổn định. iCut đã chạy ổn trên máy tác giả nhưng mới đến tay
số ít người dùng (bản Mac mới ra): gặp chỗ nào chưa đúng, nhắn tác giả (cuối trang) kèm ảnh chụp màn hình là giúp iCut tốt
lên rất nhiều.

**Máy cần có:**

- **Windows:** Windows 10/11 64-bit; trình duyệt [Google Chrome](https://www.google.com/chrome/) hoặc Edge (Windows có sẵn).
- **Mac:** máy Mac chip Apple (M1, M2, M3, M4… — bấm quả táo ở góc trên bên trái → *Giới thiệu về máy Mac
  này*, xem dòng *Chip*), macOS 14 Sonoma trở lên;
  trình duyệt [Google Chrome](https://www.google.com/chrome/) (hoặc Microsoft Edge, Brave, Cốc Cốc). Mac chip Intel chưa có bản cài.
- iCut mở trong một cửa sổ riêng của trình duyệt này. RAM 8 GB trở lên (16 GB dựng video dài mượt hơn); ổ đĩa còn trống khoảng 5 GB.

### Cài đặt trên Windows

1. Chạy file `iCut-Setup.exe`, bấm **Tiếp tục** qua các trang rồi bấm **Cài đặt**. Cài cho riêng tài khoản Windows đang dùng, không
   cần quyền quản trị. Không cần cài thêm Python, Node, git hay ffmpeg.
2. Nếu Windows hiện bảng xanh *"Windows đã bảo vệ máy tính của bạn"*: bấm **Thông tin bổ sung** → **Vẫn chạy**.
3. Mở **iCut** ở màn hình nền hoặc menu Start. Cửa sổ iCut mở toàn màn hình, vài giây là vào được.
4. **Kích hoạt** một lần — xem mục [Kích hoạt](#kích-hoạt-một-lần-miễn-phí) bên dưới.
5. **Tắt hẳn:** menu Start → **Tắt iCut**.

### Cài đặt trên Mac

1. Mở file `iCut-Mac.dmg` vừa tải, kéo biểu tượng **iCut** vào thư mục **Applications** (Ứng dụng) ở bên cạnh. Không cần cài thêm
   Python, Homebrew hay ffmpeg.
2. **Mở lần đầu (chỉ làm một lần):** iCut chưa được Apple công chứng nên lần đầu macOS không cho mở. Làm như sau:
   - Mở **iCut** trong thư mục Applications. macOS báo *"Apple không thể xác minh «iCut»…"* → bấm **Xong**.
   - Mở **Cài đặt hệ thống** → **Quyền riêng tư & Bảo mật**, kéo xuống dưới cùng, thấy dòng *"«iCut» đã bị chặn…"* → bấm
     **Vẫn mở** → nhập mật khẩu máy → bấm **Vẫn mở** lần nữa.
   - Từ lần sau bấm iCut là chạy. (Quen dùng Terminal thì dán lệnh `xattr -dr com.apple.quarantine /Applications/iCut.app` rồi mở
     iCut cũng được.)
3. iCut mở trong một cửa sổ Chrome riêng, vài giây là vào được. Máy chưa có Chrome, Edge, Brave hay Cốc Cốc thì iCut nhắc tải Chrome.
4. **Kích hoạt** một lần — xem mục [Kích hoạt](#kích-hoạt-một-lần-miễn-phí) ngay dưới đây.
5. **Tắt hẳn:** bấm **⌘Q** trong cửa sổ iCut — iCut tự tắt theo, không chạy ngầm.

### Kích hoạt (một lần, miễn phí)

Lần đầu mở, iCut hiện màn **Kích hoạt iCut** với *mã máy*.

- Bấm **Mở bot @Kichhoatkey_bot**: Telegram mở bot [@Kichhoatkey_bot](https://t.me/Kichhoatkey_bot) với mã máy điền sẵn.
- Bấm **📨 Yêu cầu kích hoạt**, trả lời câu hỏi của bot: thành viên nhóm *Hội cận nghèo xây kênh* gõ tên của mình trong nhóm; chưa
  vào nhóm thì bình luận ở bài Facebook bot đưa rồi gửi ảnh chụp bình luận.
- Bot gửi key (thường vài giây). Chép key, dán vào ô **Dán key kích hoạt** → **Kích hoạt**. Xong — từ đó dùng được cả khi không có mạng.
- Key dùng 1 năm, mỗi tài khoản Telegram kích hoạt được 2 máy. Cài lại hay cập nhật iCut trên cùng máy không cần key mới. Xem hạn,
  gia hạn: *Cài đặt → Kích hoạt iCut*. Máy không có Telegram: bấm **Chép** mã máy rồi nhắn tác giả (cuối trang).

### Cập nhật

iCut tự báo khi có bản mới (*Cài đặt → Phiên bản & cập nhật*, hoặc nút *Có bản mới* trên thanh trên cùng). Bấm **Tải bộ cài mới**:

- **Windows:** mở file vừa tải rồi cài đè lên bản cũ.
- **Mac:** thoát iCut (⌘Q), mở file `.dmg` vừa tải, kéo iCut vào Applications, chọn **Thay thế**. Mở bản mới lần đầu có thể phải bấm
  **Vẫn mở** một lần nữa như bước 2 ở trên.

Dự án, giọng đọc, nhạc nền, cài đặt và key giữ nguyên. Lên bản 2.9.2 từ bản cũ hơn: dự án đã làm nằm trong trang *Dự án đã làm*, bấm là mở lại (vài lựa chọn như giao diện sáng /
tối về mặc định). Đang dùng bản Windows 2.8.x thì sau khi lên 2.9.2 kích hoạt một lần như mục
[Kích hoạt](#kích-hoạt-một-lần-miễn-phí) ở trên.

## Bắt đầu

1. Bấm **Chỉnh sửa video** ở thanh bên trái → **Nhập** video, ảnh, nhạc của bạn → kéo xuống dòng thời gian là bắt đầu chỉnh. Hoặc bấm
   **AI tự dựng video**, chọn video quay sẵn, iCut làm phần thô (cắt, phụ đề, nhạc) rồi mở vào trình chỉnh sửa để bạn sửa tiếp.
2. Lần đầu tạo phụ đề, iCut tải bộ nghe lời nói (khoảng 1,6 GB, một lần — cần mạng). Từ đó nghe lời nói chạy ngay trên máy, không gửi
   video của bạn đi đâu.
3. Xong thì bấm **Xuất video** (góc trên bên phải). Video nằm ở thư mục *Videos\iCut* (Mac: *Phim/iCut*) và trang *Video đã xuất*.

**Khoá AI (không bắt buộc):** chỉnh sửa, phụ đề, nghe lời nói, xuất video đều dùng được ngay, không cần khoá. Các việc AI viết và chọn
— *Ý tưởng & kịch bản*, AI chọn cảnh hay, đặt tiêu đề, trợ lý — dùng khoá AI của riêng bạn: *Cài đặt* → *AI*, chọn **Gemini** (miễn phí — lấy khoá ở
[aistudio.google.com](https://aistudio.google.com/apikey)), Claude, ChatGPT, OpenRouter (có mô hình miễn phí, cả Meta Muse),
DeepSeek, Groq hoặc AI chạy ngay trên máy (Ollama, LM Studio), dán khoá rồi bấm **Kiểm tra**. Tiền dùng AI (nếu có) trả thẳng cho
nhà cung cấp, iCut không thu gì.

## iCut làm được gì

![Tổng quan iCut](anh/tong-quan.jpg)

- **Chỉnh sửa như CapCut:** rãnh chính tự dồn cảnh, thả vào đâu chèn vào đó; cắt, tách, nhân bản, tốc độ, tua ngược, đóng băng khung,
  chuyển cảnh, bộ lọc, chỉnh màu, cắt khung, xoay, lật, mặt nạ, keyframe — kéo ngay trên khung hình. Mỗi lần kéo là một lần Ctrl+Z
  (Mac: ⌘Z).
- **Phụ đề tiếng Việt tự động:** mỗi câu một đoạn như CapCut, chữ đổi màu theo từng từ đang đọc (karaoke), nhiều kiểu chữ, kéo đặt
  chỗ nào cũng được, sửa chữ ngay trên dòng thời gian.
- **Âm thanh:** nhạc nền tự lặp vừa video và tự nhỏ khi có giọng nói; kéo vạch âm lượng, hiện dần / nhỏ dần ngay trên cảnh; sóng
  nhạc nhảy theo nhạc, nền chuyển động; thả lời bình mp3 vào là có phụ đề theo lời.
- **Giọng đọc tiếng Việt:** 25 giọng VieNeu Bắc, Trung, Nam đọc ngay trên máy, không cần mạng; nhân bản giọng của bạn từ vài giây ghi
  âm.
- **Chữ:** nhiều kiểu chữ, 20 phông có dấu tiếng Việt, tải phông riêng; lưu mẫu chữ ưng ý để dùng lại ở mọi dự án.
- **AI tự dựng video, Làm vlog hôm nay, Cắt video dài thành clip, Video quảng bá từ ảnh:** các trang làm nhanh — chọn file là iCut làm,
  xong mở vào trình chỉnh sửa để sửa tiếp.
- **Ảnh bìa từ câu nói nổi bật** (từ bản 3.1.0): bấm *Ảnh bìa*, iCut chọn câu hay nhất in lên đúng khung hình lúc nói câu đó; gắn vào
  đầu video để TikTok / Facebook lấy làm ảnh bìa.
- **Mẫu video** (từ bản 3.1.0): lưu một video đã dựng làm mẫu, lần sau thả một hay nhiều video vào — mỗi video ra một dự án đã có
  phụ đề, chữ, sticker, nhạc nền, màu đúng kiểu đó.
- **Thiết kế thumbnail, Đăng lên kênh** (YouTube, TikTok, Facebook, Instagram — hẹn giờ đăng).
- **Dự án tự lưu:** mỗi thay đổi tự lưu; iCut sao thêm một bản vào thư mục dữ liệu trên máy, trình duyệt có dọn dữ liệu thì dự án vẫn
  mở lại được ở *Dự án đã làm*. Lưu dự án ra tệp (kèm video, ảnh, nhạc) để chuyển sang máy khác.

## Lưu ý ở bản dùng thử

- **Cài iCut rồi không mở được iContent** (báo cổng 8765 đang bị chương trình khác dùng — lỗi của bản Windows 2.9.1 trở về
  trước): vào menu Start bấm **Tắt iCut** là mở được iContent, không cần khởi động lại máy. Bản 2.9.2 đã sửa: iCut dùng cổng
  riêng, cổng bận thì tự chọn cổng trống, đóng cửa sổ iCut là tự tắt hẳn.
- **Bấm biểu tượng mà iCut đứng mãi ở màn chờ** *«Lần đầu mở có thể mất vài chục giây…»* (lỗi của bản Windows 2.8.1–2.9.0 và
  bản Mac 2.9.0): bấm biểu tượng iCut thêm lần nữa là vào (Windows: cửa sổ chờ cũ tự tắt; Mac: đóng cửa sổ chờ cũ đi). Đã sửa
  từ bản Windows 2.9.1 và Mac 2.9.2 — tải và cài đè lên là hết.
- **Đăng lên kênh** cần git. Windows: cài thêm [Git for Windows](https://git-scm.com/download/win) (lần đầu bấm *Cài công cụ đăng
  video*, iCut sẽ nhắc nếu thiếu). Mac: nếu macOS hỏi cài *công cụ dòng lệnh dành cho nhà phát triển* thì bấm **Cài đặt**, cài xong
  bấm lại *Cài công cụ đăng video*.
- **Nhân bản giọng nói** (*Giọng của tôi*): từ bản 3.0.0 (Windows và Mac) nhân bản ngay trên máy bằng VieNeu (lần đầu tải mô hình khoảng
  1,2 GB, máy đã dùng iCast thì không phải tải lại).
- Dữ liệu của bạn (cài đặt, khoá AI, key kích hoạt, dự án lưu trên máy, giọng đọc, nhạc nền, nhật ký) nằm ở:
  - Windows: `%LOCALAPPDATA%\iCut` — menu Start → **Thư mục dữ liệu iCut**. Gỡ cài đặt không xoá thư mục này.
  - Mac: `~/Library/Application Support/iCut` — trong Finder bấm *Đi → Đi tới thư mục…* rồi dán đường dẫn này. Xoá iCut.app không
    xoá thư mục này.
- Thanh **Nhật ký** ở đáy ghi mọi việc iCut đang làm — bấm *Sao chép* khi cần báo lỗi. Nhật ký máy chủ: file `logs/server.log` trong
  thư mục dữ liệu ở trên.

## Tác giả

**Mr. Điện** — góp ý, báo lỗi, muốn thêm tính năng: nhắn qua [Facebook](https://www.facebook.com/dienmoc86) ·
Kênh [YouTube](https://www.youtube.com/@aiconnhangheo)

iCut miễn phí. Thấy hữu ích thì bấm **Mời cà phê** ở thanh bên trái trong app để ủng hộ tác giả. Ai thu tiền bạn để cài hay kích hoạt
iCut thì đó không phải là tác giả.

---

Repo này chỉ chứa bộ cài và hướng dẫn, không có mã nguồn. iCut là phần mềm độc lập, không liên kết với CapCut hay ByteDance. Trình
chỉnh sửa dựa trên [OpenReel](https://github.com/Augani/openreel-video) (giấy phép MIT). iCut có kèm [FFmpeg](https://ffmpeg.org)
(giấy phép GPL), dùng [faster-whisper](https://github.com/SYSTRAN/faster-whisper) với mô hình Whisper của OpenAI để nghe lời nói và
[edge-tts](https://github.com/rany2/edge-tts), [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) (Apache 2.0) cho giọng đọc. Danh sách đầy đủ: file `THIRD-PARTY.txt` trong thư mục cài (Mac: bên
trong iCut.app → *Contents/Resources/app*).

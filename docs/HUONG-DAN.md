# SUB VIP PRO — Hướng dẫn

## 1. Lấy video

- Từ DaVinci: mở timeline, rồi trong app bấm **Lấy từ timeline DaVinci** (cần bản Studio). Hoặc trong DaVinci vào Workspace › Scripts › **SUB VIP PRO - Timeline**.
- Từ ổ cứng: kéo video vào cửa sổ app.

## 2. Chọn nguồn cần dịch

- App hiện hình của từng đoạn. Bấm từng ô, hoặc giữ chuột quét qua nhiều ô để chọn cả dãy; quét lại từ một ô đã chọn để bỏ chọn.
- Giữ Shift rồi bấm để chọn từ ô vừa bấm tới ô đó. Chuột phải để chọn mọi đoạn của cùng một tệp.
- Đoạn nào đang chọn sẵn trong DaVinci thì app tích sẵn. Chỉ đoạn được chọn mới được nghe và dịch.
- Làm xong muốn đổi: bấm **Chọn lại nguồn**.

## 3. Nghe và dịch

- Lời nói để **Tự nhận**, chọn tiếng ở ô **Dịch sang**, rồi bấm **Dịch … đoạn**.
- Lời gốc và bản dịch đều sửa được ngay trong danh sách.
- **Chỉ dịch lại**: đổi sang tiếng khác mà không phải nghe lại. **Xuất nhiều thứ tiếng**: mỗi tiếng một tệp .srt.

## 4. Đưa phụ đề vào phim

- **Ghép vào timeline**: app tạo một bản sao timeline có sẵn phụ đề đúng giờ, timeline gốc giữ nguyên. Phụ đề có sẵn trên bản gốc không được chép sang, nên hãy chọn đủ các đoạn cần dịch trong một lần. Cần DaVinci Resolve **Studio**.
- **Đưa vào Media Pool** rồi tự kéo xuống ĐẦU timeline. Cũng cần bản Studio.
- **Lưu tệp .srt**, nhập vào DaVinci hay phần mềm dựng khác rồi kéo xuống ĐẦU timeline: dùng được với mọi bản.
- Đổi phông, cỡ chữ: trong DaVinci bấm một câu phụ đề, mở Inspector › Video › Track, chỉnh một lần là đổi cả timeline.

## 5. Ghi tên người nói

- Bật **Ghi tên người nói**, bấm **Làm lại**, rồi đặt tên ở cột trái. Con mắt xanh nghĩa là giọng khớp với gương mặt đang nói. Nếu app gộp hai người làm một, chọn đúng Số người nói rồi làm lại.

## 6. Dịch hay hơn bằng AI trên máy

- Mặc định app dùng bộ dịch của Apple. Muốn dịch sát nghĩa hơn, cài Ollama (ollama.com) rồi chạy lệnh `ollama pull qwen3.5:9b` (tải vài GB). App tự nhận ra và bật ô **Dịch bằng AI**. Máy nên có từ 16 GB bộ nhớ.

## 7. Nhớ soát lại

- Máy có thể nghe hoặc dịch sai, nhất là tên riêng và chỗ ồn. Hãy đọc lại trước khi giao phim.

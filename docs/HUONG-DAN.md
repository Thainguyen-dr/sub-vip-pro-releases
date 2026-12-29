# SUB VIP PRO — Hướng dẫn

## 1. Lấy video

- Từ DaVinci: mở timeline, rồi trong app bấm **Lấy từ timeline DaVinci** (cần bản Studio). Hoặc trong DaVinci vào Workspace › Scripts › **SUB VIP PRO (số phiên bản) - Timeline**.
- Từ ổ cứng: kéo video vào cửa sổ app.
- Lần đầu dùng, bấm **Tải bộ nghe** (574 MB). Trên Windows bấm thêm **Tải bộ dịch**: bản đầy đủ 5,7 GB cho máy từ 16 GB RAM, bản nhẹ 2,7 GB cho máy yếu hơn. Mỗi thứ chỉ tải một lần, đứt mạng thì bấm lại để tải tiếp.

## 2. Chọn nguồn cần dịch

- App hiện hình của từng đoạn. Bấm từng ô, hoặc giữ chuột quét qua nhiều ô để chọn cả dãy; quét lại từ một ô đã chọn để bỏ chọn.
- Giữ Shift rồi bấm để chọn từ ô vừa bấm tới ô đó. Chuột phải để chọn mọi đoạn của cùng một tệp.
- Đoạn nào đang chọn sẵn trong DaVinci thì app tích sẵn. Chỉ đoạn được chọn mới được nghe và dịch.
- Làm xong muốn đổi: bấm **Chọn lại nguồn**.

## 3. Nghe và dịch

- Lời nói để **Tự nhận**, chọn tiếng ở ô **Dịch sang**, rồi bấm **Dịch … đoạn**.
- Lời gốc và bản dịch đều sửa được ngay trong danh sách.
- **Chỉ dịch lại**: đổi sang tiếng khác mà không phải nghe lại. **Nhiều thứ tiếng**: mỗi tiếng một tệp .srt.

## 4. Đưa phụ đề vào phim

- **Đặt lên timeline đang dựng**: phụ đề nằm ngay trên timeline bạn đang mở, đúng từng khung, không tạo timeline mới. Đoạn vừa dịch đã có phụ đề thì app hỏi trước khi thay; phụ đề ở đoạn khác giữ nguyên, nên bạn dịch dần từng phần được. Mỗi lần đặt app lưu một bản dự phòng. Cần DaVinci Resolve **Studio**.
- Khi đặt, **agent AI** hiện trên DaVinci: gõ từng câu, thả xuống timeline, soát lại. Đừng sửa timeline trong lúc đó (khoảng 10–25 giây). Bấm **Làm nhanh** để đặt nốt ngay, hoặc bỏ chọn **Xem AI thao tác** để không hiện agent.
- Sau khi đặt Phụ đề thường, app bật sẵn in chữ vào hình khi xuất (Deliver › Video › Subtitle Settings › Export Subtitle, Burn into video). Muốn xuất phụ đề thành tệp rời thì đổi lại ở đó.
- Phim xuất ra mất lời nói dù timeline vẫn có tiếng: vào Fairlight › Mixer, xem dòng Track FX của track lời. **Dial Sep** (Dialogue Separator) sáng vàng thì bấm để tắt.
- Ô **Kiểu chữ** mặc định là Phụ đề thường. Muốn chữ chuyển động thì chọn hiệu ứng: Mờ dần nhẹ, Trượt lên, Hiện từng chữ, Nảy nhẹ. Mỗi câu nằm trên track hình tên SUB VIP PRO; bấm vào câu, mở Inspector › Video › Title để đổi chữ, phông, cỡ, màu, vị trí, hiệu ứng, thời gian hiệu ứng. Kéo dài hay cắt ngắn câu trên timeline thì hiệu ứng tự khớp theo.
- Chọn **Phụ đề thường** nếu cần bật tắt phụ đề, hoặc xuất phụ đề rời khi giao phim. Với kiểu này, phông và cỡ chữ theo track phụ đề đang có trên timeline. Timeline chưa có phụ đề thì lần đầu dùng kiểu mặc định của DaVinci: chỉnh một lần, các lần sau tự giữ.
- **Media Pool**: đưa vào rồi tự kéo xuống ĐẦU timeline. Cũng cần bản Studio.
- **Lưu .srt**, nhập vào DaVinci hay phần mềm dựng khác rồi kéo xuống ĐẦU timeline: dùng được với mọi bản.
- Đổi phông, cỡ chữ: trong DaVinci bấm một câu phụ đề, mở Inspector › Video › Track, chỉnh một lần là đổi cả timeline.

## 5. Ghi tên người nói

- Bật **Ghi tên người nói**, bấm **Làm lại**, rồi đặt tên ở cột trái. Trên Mac, con mắt xanh nghĩa là giọng khớp với gương mặt đang nói; bản Windows chỉ dựa vào giọng. Nếu app gộp hai người làm một, chọn đúng Số người nói rồi làm lại.

## 6. Dịch hay hơn bằng AI trên máy

- Windows: bộ dịch AI tải ngay trong app. Máy có card màn hình thì dịch nhanh, máy không có card vẫn dịch được nhưng chậm hơn nhiều.
- Mac: mặc định app dùng bộ dịch của Apple. Muốn dịch sát nghĩa hơn, cài Ollama (ollama.com) rồi chạy lệnh `ollama pull qwen3.5:9b` (tải vài GB). App tự nhận ra và bật ô **Dịch bằng AI**. Máy nên có từ 16 GB bộ nhớ.

## 7. Cập nhật app

- Có bản mới thì app tự báo; bấm **Cập nhật ngay**, app tự cài rồi mở lại. Tự kiểm bằng tay: **Hướng dẫn · Có gì mới · Pháp lý** › **Tác giả** › **Kiểm tra bản mới**. Tắt việc tự kiểm tra cũng ở đó.

## 8. Nhớ soát lại

- Máy có thể nghe hoặc dịch sai, nhất là tên riêng và chỗ ồn. Hãy đọc lại trước khi giao phim.

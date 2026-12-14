# Ghi chú cá nhân về MarkItDown

## Công dụng
Chuyển file (PDF, Word, Excel, PowerPoint, HTML, email Outlook,
ảnh, âm thanh, YouTube) sang văn bản Markdown để đọc, tìm kiếm
hoặc đưa vào AI.

## Nguồn gốc
Fork từ github.com/microsoft/markitdown (giấy phép MIT).

## Kiểm tra an toàn
- Đã quét mã nguồn ngày 14/12/2026 ở commit 3ad018d.
- Không thấy đoạn lấy cắp dữ liệu hay chạy lệnh đáng ngờ.
- Lưu ý: không chạy MCP server nếu không cần; không đưa file
  hoặc URL lạ vào khi chạy ngoài môi trường cách ly.

## Cách dùng nhanh
markitdown file.pdf -o file.md

## Khi muốn cập nhật bản mới của Microsoft
1. Bấm Sync fork, rồi Compare để xem thay đổi.
2. Nhờ Claude quét lại bản mới.
3. Sạch thì mới Update branch.

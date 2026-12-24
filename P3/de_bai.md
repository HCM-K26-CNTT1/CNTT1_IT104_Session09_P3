## P3. Đoán rồi đo: căn chỉnh và co giãn trong mười hộp thử của trường lái xe

- Mức: Phân tích (nâng cao, tùy chọn)
- Mức AI: AI-0
- Kiến thức: `justify-content`, `align-items`, `align-content`, `flex-grow`, `flex-shrink`, `flex` (Lesson 03)

**Bối cảnh.** Trường dạy lái xe Bánh Lăn thử mười hộp ô xe tập. Mỗi hộp có ba (hộp 10 có bốn) ô vuông nhỏ; mỗi ô rộng 5rem, cao 3rem; hộp rộng 20rem (320 px) trừ hộp 8, 9 rộng 12.5rem (200 px) và hộp 10 rộng 10rem (160 px). Đọc CSS là tính được vị trí từng ô.

**Yêu cầu.** Đọc `lai-xe.html` và `css/style.css`, chưa mở trình duyệt:

1. Hộp 1, 2, 3: tính mép trái (so với mép trái hộp) của ô thứ hai. Hộp 4, 5: tính mép trên của các ô. Hộp 6, 7, 8, 9: tính bề rộng từng ô. Hộp 10: tính mép trên của ô thứ ba.
2. Đo bằng DevTools hoặc `getBoundingClientRect`, ở 390 px; đánh dấu dự đoán sai và giải thích.
3. Hộp 5 không đặt `align-items`. Ô cao bao nhiêu, nằm ở đâu? Vì sao `stretch` không làm ô cao hơn?
4. Nói bằng một câu vì sao ba ô của hộp 7 rộng bằng nhau, còn ô thứ hai của hộp 6 rộng gấp đôi hai ô kia dù cả hai hộp đều dùng hệ số giãn 1.

Tệp phát: `P3.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `lai-xe.html`, `css/style.css`.

**Đầu ra.** `tra_loi.md` gồm bảng (dòng đầu là mẫu, đã đo) và câu trả lời ý 3, 4.

| Hộp | Điều cần đoán | Dự đoán (px) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1 (`space-between`) | Mép trái ô thứ hai | 120 | 120 | Đúng |
| 2 đến 10 | ... | ... | ... | ... |

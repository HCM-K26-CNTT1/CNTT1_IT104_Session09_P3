## **1. Bảng dự đoán và kiểm tra**


| Hộp                                 | Điều cần đoán      | Dự đoán (px) | Đo được (px) | Đúng/Sai |
| ----------------------------------- | ------------------ | ------------ | ------------ | -------- |
| 1 (`space-between`)                 | Mép trái ô thứ hai | 120          | 120          | Đúng     |
| 2 (`space-around`)                  | Mép trái ô thứ hai | 115          | 120          | Sai      |
| 3 (`space-evenly`)                  | Mép trái ô thứ hai | 120          | 120          | Đúng     |
| 4 (`align-items: center`)           | Mép trên các ô     | 20           | 24           | Sai      |
| 5 (mặc định `stretch`)              | Mép trên các ô     | 0            | 0            | Đúng     |
| 6 (`flex-grow: 1`)                  | Bề rộng ô 1        | 80           | 80           | Đúng     |
| 6 (`flex-grow: 1`)                  | Bề rộng ô 2        | 120          | 160          | Sai      |
| 6 (`flex-grow: 1`)                  | Bề rộng ô 3        | 80           | 80           | Đúng     |
| 7 (`flex: 1`)                       | Bề rộng mỗi ô      | 100          | 106,67       | Sai      |
| 8 (`flex-shrink`)                   | Bề rộng mỗi ô      | 60           | 66,67        | Sai      |
| 9 (`flex-shrink`, `flex-shrink: 0`) | Bề rộng ô 1        | 60           | 60           | Đúng     |
| 9 (`flex-shrink`, `flex-shrink: 0`) | Bề rộng ô 2        | 60           | 60           | Đúng     |
| 9 (`flex-shrink`, `flex-shrink: 0`) | Bề rộng ô 3        | 80           | 80           | Đúng     |
| 10 (`flex-wrap`, `align-content`)   | Mép trên ô thứ ba  | 120          | 144          | Sai      |


## **2. Nguyên nhân dự đoán sai**

- **Hộp 2:** Nhầm cách phân phối khoảng trống của `space-around`, chưa tính đúng khoảng cách hai bên mỗi ô.
- **Hộp 4:** Tính sai khoảng trống theo chiều dọc. Hộp cao 96px, ô cao 48px nên khoảng trống phía trên là 24px.
- **Hộp 6:** Chưa tính hết phần chiều rộng dư được phân bổ cho ô có `flex-grow: 1`. Ô thứ hai nhận thêm 80px.
- **Hộp 7:** Nhầm `flex: 1` với việc mỗi ô giữ nguyên chiều rộng 100px. Thực tế ba ô chia đều 320px.
- **Hộp 8:** Chưa tính đúng phần chiều rộng bị thu nhỏ khi tổng chiều rộng ban đầu lớn hơn hộp.
- **Hộp 10:** Chưa tính đúng khoảng cách giữa các dòng do `align-content: space-between`.

## **3. Giải thích hộp 5**

Hộp 5 có chiều cao 6rem = 96px. Mỗi ô có chiều cao cố định 3rem = 48px.

- Các ô nằm sát mép trên hộp, có mép trên bằng 0px.
- Chiều cao mỗi ô vẫn là 48px.
- `align-items` mặc định là `stretch`, nhưng không làm ô cao thêm vì các ô đã được khai báo `height: 3rem`.

`stretch` chỉ kéo giãn kích thước theo trục phụ khi kích thước tương ứng của phần tử là `auto`, không phải khi đã có chiều cao cố định.

## **4. Giải thích vì sao chiều rộng ô ở hộp 6 và hộp 7 khác nhau**

Hộp 7 có ba ô rộng bằng nhau vì `flex: 1` đặt `flex-basis: 0%`, khiến cả ba ô chia đều chiều rộng 320px, mỗi ô khoảng 106,67px; còn hộp 6 giữ chiều rộng ban đầu 80px của từng ô và chỉ ô thứ hai có `flex-grow: 1` nên nhận toàn bộ 80px dư, thành 160px, gấp đôi hai ô còn lại.
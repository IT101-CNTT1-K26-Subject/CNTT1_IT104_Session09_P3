# Tra loi P3

| Hộp | Điều cần đoán | Dự đoán (px) | Đo được (px) | Đúng/Sai |
|---|---|---:|---:|---|
| 1 (`space-between`) | Mép trái ô thứ hai | 120 | 120 | Đúng |
| 2 (`space-around`) | Mép trái ô thứ hai | 120 | 120 | Đúng |
| 3 (`space-evenly`) | Mép trái ô thứ hai | 120 | 120 | Đúng |
| 4 (`align-items: center`) | Mép trên các ô | 24 | 24 | Đúng |
| 5 (không đặt `align-items`) | Mép trên các ô | 0 | 0 | Đúng |
| 6 (`.grow`) | Bề rộng ô 1, 2, 3 | 80 / 160 / 80 | 80 / 160 / 80 | Đúng |
| 7 (`flex: 1`) | Bề rộng ba ô | 106.67 / 106.67 / 106.67 | 106.66 / 106.67 / 106.66 | Đúng (làm tròn) |
| 8 (trục chính rộng 200 px) | Bề rộng ba ô | 66.67 / 66.67 / 66.67 | 66.67 / 66.66 / 66.66 | Đúng (làm tròn) |
| 9 (`flex-shrink: 0` ở ô 3) | Bề rộng ô 1, 2, 3 | 60 / 60 / 80 | 60 / 60 / 80 | Đúng |
| 10 (`align-content: space-between`) | Mép trên ô thứ ba | 144 | 144 | Đúng |

## Câu trả lời

1. Hộp 5 không đặt `align-items`: mỗi ô cao 48 px và nằm sát mép trên của hộp (mép trên 0 px), vì mặc định là `align-items: stretch` nhưng mỗi ô có `height: 3rem` (48 px) cố định nên `stretch` không thay đổi chiều cao.

2. Ba ô của hộp 7 rộng bằng nhau vì `flex: 1` đặt cùng hệ số giãn cho cả ba, nên phần không gian còn lại được chia đều; ô thứ hai của hộp 6 chỉ rộng gấp đôi hai ô kia vì nó có `flex-grow: 1` nhưng hai ô còn lại không giãn, do đó ô thứ hai nhận toàn bộ 160 px phần không gian dư sau khi hai ô 80 px được giữ nguyên.

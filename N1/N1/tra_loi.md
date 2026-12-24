# Trả lời

1. Số dòng của danh sách điều hướng và danh sách nhãn, đo theo tọa độ `y` của từng mục bằng DevTools:
   - Tại 390 px:
     - Danh sách điều hướng: 2 dòng (3 liên kết ở dòng 1, 1 liên kết ở dòng 2).
       - Danh sách nhãn: 7 dòng.
   - Tại 1280 px:
     - Danh sách điều hướng: 1 dòng.
       - Danh sách nhãn: 2 dòng.

2. Danh sách nhãn lúc đầu làm trang cuộn ngang vì các nhãn dùng `margin-right` và `margin-bottom` nhưng hộp cha không bật `flex-wrap`/`gap`, nên các mục vẫn giữ trên cùng một hàng và vượt quá chiều rộng vùng chứa.

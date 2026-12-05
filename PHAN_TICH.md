# Phân tích lỗi - Lịch trực tài xế GrabBike

## 1. Lỗi make_board

Mã cũ: `return [[]] * days`

Biểu thức `[]` chỉ được tạo một lần, sau đó phép nhân sao chép tham chiếu tới nó. Với make_board(3), list ngoài có 3 ô, cả 3 ô trỏ tới cùng 1 list con:

```
board
+-----+
| ô 0 |----\
+-----+     \
| ô 1 |------> [ ]   (một list con duy nhất)
+-----+     /
| ô 2 |----/
+-----+
```

Kiểm chứng: board[0] is board[1] cho True. Vì vậy assign(board, 0, "An") thêm An vào list con dùng chung, và cả ba ngày đều thấy An. Tương tự với Bình, count_shifts của An ra 3.

Mã mới: `return [[] for _ in range(days)]`

Mỗi lượt của biểu thức tạo một list rỗng mới, nên list ngoài có 3 ô trỏ tới 3 list con khác nhau:

```
board
+-----+
| ô 0 |------> [ ]
+-----+
| ô 1 |------> [ ]
+-----+
| ô 2 |------> [ ]
+-----+
```

Kiểm chứng: board[0] is board[1], board[1] is board[2], board[0] is board[2] đều cho False. Sau khi xếp An ngày 0 và Bình ngày 1, lịch là [['An'], ['Bình'], []] và An có 1 ca.

## 2. Lỗi remove_absent

Mã cũ:

```
for name in drivers:
    if name in absent:
        drivers.remove(name)
```

Vòng for duyệt theo chỉ số tăng dần, trong khi remove làm các phần tử phía sau dồn trái một ô.

Chạy tay remove_absent(["An", "Bình", "Chi", "Dũng", "Em"], ["Bình", "Chi"]):

| Lượt | Chỉ số đang xét | Phần tử | Hành động | List sau lượt |
|---|---|---|---|---|
| 1 | 0 | An | không vắng | [An, Bình, Chi, Dũng, Em] |
| 2 | 1 | Bình | vắng, xóa | [An, Chi, Dũng, Em] |
| 3 | 2 | Dũng | không vắng | [An, Chi, Dũng, Em] |
| 4 | 3 | Em | không vắng | [An, Chi, Dũng, Em] |
| 5 | 4 | hết list | dừng | [An, Chi, Dũng, Em] |

Sau khi xóa Bình ở chỉ số 1, Chi dồn xuống chỉ số 1, nhưng vòng lặp tiến tới chỉ số 2 và gặp Dũng. Chi nằm đúng ô vừa bị bỏ qua nên không bao giờ được kiểm tra và vẫn còn trong danh sách trực.

Với ["An", "An", "Bình", "An"] và vắng An, mã cũ cho kết quả ['Bình', 'An'], vẫn còn một An:
- Chỉ số 0: An, vắng, remove xóa lần khớp đầu, list thành [An, Bình, An].
- Chỉ số 1: Bình, không vắng.
- Chỉ số 2: An, vắng, remove xóa lần khớp đầu (chỉ số 0), list thành [Bình, An].
- Chỉ số 3: hết list, dừng. An cuối cùng còn lại.

Mã mới:

```
absent_set = set(absent)
drivers[:] = [name for name in drivers if name not in absent_set]
```

Danh sách mới được lập hoàn chỉnh trước, không sửa list trong lúc duyệt. Phép gán `drivers[:] = ...` thay toàn bộ nội dung của chính list drivers, nên mọi nơi đang giữ list này (như màn hình điều phối) đều thấy nội dung mới, và hàm không trả về list mới.

Kiểm chứng: lấy id(drivers) trước và sau khi gọi thì bằng nhau, tức vẫn là cùng một đối tượng list.

Big-O: với n là số tài xế trong drivers, m là số tên trong absent, bản sửa là O(n + m) (đổi absent thành set tốn O(m), mỗi lần tra cứu O(1) trung bình, duyệt n phần tử). Bản cũ là O(n * m) cho phần kiểm tra thành viên, cộng thêm mỗi lần remove tốn O(n), nên có thể thành O(n²).

## 3. Bốn bộ dữ liệu thử

| Bộ | drivers | absent | Kết quả mong đợi |
|---|---|---|---|
| Vắng hai người liền nhau | ["An", "Bình", "Chi", "Dũng", "Em"] | ["Bình", "Chi"] | ["An", "Dũng", "Em"] |
| Tên trùng nhiều lần | ["An", "An", "Bình", "An"] | ["An"] | ["Bình"] |
| Không ai vắng | ["An", "Bình"] | [] | ["An", "Bình"] |
| Cả danh sách vắng | ["An", "Bình"] | ["An", "Bình"] | [] |

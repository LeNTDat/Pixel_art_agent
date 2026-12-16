# Black Knight · Chiến binh giáp đen
**Đặc tả mỹ thuật v1.0** · Mã `BlackKnight` · Sprite nhân vật tĩnh, một khung hình · 64 × 64 px

## 1. Yêu cầu gốc và tư liệu

> Spawn the art_compiler custom subagent and require it to use the pixel-art-compiler skill.
>
> Process my request using the complete knowledge base.
>
> My idea:
>
> Vẽ một nhân vật chiến binh mặc giáp đen, cầm một thanh đại kiếm. Nhân vật có cảm giác nặng nề, mạnh mẽ, phong cách RPG cổ điển, góc nhìn 3/4.
>
> Canvas: 64x64 pixels.
>
> Required outputs:
>
> - Intent analysis
> - Art direction
> - Shape decomposition
> - Spatial blueprint
> - Color palette
> - Layer structure
> - Art specification
> - Drawing plan
> - Visual acceptance criteria
>
> Save the generated specification under specifications/.
>
> Then use the existing Aseprite integration to construct a silhouette-only preview.
>
> Do not apply colors, shading, or decorative details yet.
>
> Inspect the actual silhouette preview and compare it against the original user intent.
>
> Report all identified structural mismatches before proceeding to the next drawing stage.

Không có ảnh tham chiếu hoặc tài sản gốc. Kích thước các khối, tư thế và bảng màu dưới đây là đề xuất thiết kế, chưa có kết quả kiểm tra bản dựng.

## 2. Phân tích ý đồ

- **Bắt buộc giữ** một chiến binh mặc giáp đen, một đại kiếm, vóc dáng nặng và khỏe, chất RPG cổ điển, góc ¾, khung vuông 64 px. Giai đoạn này dừng ở bóng dáng đơn sắc trên nền trong.
- **Suy ra từ ý đồ** vai rộng, mũ kín, tay chân dày, hai chân trụ cách xa, lưỡi rộng và dài hơn thân trên. Đường bao phải cho thấy lực ngay khi chưa có nét bên trong.
- **Giả định** toàn thân quay sang phải màn hình, tay xa cầm kiếm chéo lên, tay gần hạ thấp, bàn tay nắm lại. Không áo choàng, khiên hoặc cảnh nền để giữ khe trống.
- **Còn mở** sắc độ giáp, vị trí đường ghép tấm và chi tiết mũ. Chỉ quyết định sau khi kiểm tra dáng và báo cáo sai lệch.

## 3. Khung hình và hướng mỹ thuật

Tọa độ nguyên tại tâm pixel, gốc trên trái, x sang phải và y xuống dưới, mỗi trục 0–63. Hộp ghi **x,y,rộng,cao**, tính cả hai đầu. Toàn hình (2,2,60,60), lề mỗi cạnh 2 px. Thân người không tính kiếm cao 57 px, từ y=5 đến 61. Trọng tâm thị giác dự kiến gần (24,31). Bàn chân gần đặt tại (12,61), chân xa (32,59), chênh 2 px theo chiều sâu. Trục mũ (23,12) → ngực (23,26) → hông (21,37) đổ xuống giữa hai đế.

Chọn RPG 16-bit, kỳ ảo u tối, nhịp tĩnh và chắc. Ưu tiên khối mũ–vai, tiếp theo là đường chéo của đại kiếm rồi thế chân. Vai gần phía trái màn hình nhô cao và lớn hơn vai xa. Mặt mũ và cả hai mũi giày hướng phải. Dùng khối hộp vát góc, đường chéo thành bậc đều và cụm pixel liền. Độ phức tạp vừa, ít vân. Bản bóng chỉ có một mặt nạ đặc, mép cứng, không viền phụ, khử răng cưa, bóng đổ hoặc trang trí.

## 4. Phân rã khối và bản thiết kế không gian

**Khối chính** gồm mũ cao 16 px (28% chiều cao người), giáp thân thu ở eo, hai chân trụ, dải vai rộng 37 px (gần hai bề ngang mũ) và kiếm từ (61,2) đến khoảng (42,48), dài gần 50 px. **Khối phụ** gồm vai giáp, tay, găng, vạt giáp, chắn kiếm và chuôi. Chỉ lấy phần tạo đường bao. **Chi tiết cấp ba** gồm khe mũ, đinh tán, đường ghép và vết xước đều hoãn.

Mỗi hàng là đa giác đặc trên lớp `Silhouette`, cùng giá trị mặt nạ. Thứ tự từ sau ra trước. Cột hộp nêu kích thước tương đối trực tiếp bằng pixel. Điểm neo là chỗ gắn vào khối cha hoặc điểm tựa.

| z | ID | Cha | Hộp | Neo | Dạng, hướng và che khuất | Vai trò |
|---|---|---|---|---|---|---|
| 1 | legFar | skirt | 23,38,18,22 | 27,40 | Trụ xiên phải, đầu đùi sau vạt | Chân xa |
| 2 | armFar | chest | 29,22,16,21 | 30,24 | Gập qua (35,33) sang phải, khuỷu lộ dưới vai | Đỡ kiếm |
| 3 | pauldronFar | chest | 25,18,14,11 | 29,22 | Chỏm thấp che bắp tay, gốc sau ngực | Chiều sâu |
| 4 | legNear | skirt | 5,39,18,23 | 17,41 | Trụ chếch trái, đùi sau vạt, mũi giày sang phải | Chân chịu lực |
| 5 | chest | — | 13,18,20,19 | 23,26 | Thang ngược, che gốc vai xa | Khối chính |
| 6 | skirt | chest | 12,34,21,11 | 21,35 | Thang xòe chồng eo và hai đùi | Hạ trọng tâm |
| 7 | helm | chest | 14,5,19,16 | 24,19 | Vòm vát, mép nhô (32,11), che cổ | Hướng mặt |
| 8 | armNear | pauldronNear | 2,23,12,20 | 9,25 | Trụ gãy tại (6,32), găng liền khối | Tay thả |
| 9 | pauldronNear | chest | 2,15,19,14 | 16,22 | Vòm rộng, che gốc tay, mép mũ và ngực trái | Sức nặng |
| 10 | grip | fist | 40,29,11,20 | 45,38 | Thanh chéo lên phải, bị găng che giữa | Nối kiếm |
| 11 | blade | grip | 44,2,18,31 | 48,30 | Bản thẳng vát nhọn, gốc sau chắn | Nhận diện đại kiếm |
| 12 | guard | grip | 40,25,18,10 | 48,30 | Thanh ngang chếch xuống phải, đè gốc lưỡi | Tách chuôi |
| 13 | fist | armFar | 39,34,10,10 | 41,38 | Hộp vát bọc chuôi và cổ tay | Thể hiện lực nắm |

**Biên chính xác theo thiết kế.** Nối từng cặp đỉnh liên tiếp, đóng về đỉnh đầu, tô kín cả biên và lấy hợp các vùng. Cấm nối giữa các đa giác bằng đoạn thẳng. Giữ nền xuyên qua khe tay gần–hông, khoảng giữa chuôi và chân xa, khe hai chân và khoảng từ mũ đến lưỡi.

```json
[
  {"name":"legFar","points":[[23,38],[31,38],[34,43],[34,46],[33,48],[35,49],[35,54],[39,56],[40,58],[40,59],[26,59],[26,54],[25,50],[26,47],[24,45]]},
  {"name":"armFar","points":[[29,22],[35,22],[37,28],[38,32],[41,34],[44,35],[43,42],[39,42],[35,39],[33,36]]},
  {"name":"pauldronFar","points":[[25,21],[33,18],[36,20],[38,24],[37,26],[32,28],[25,24]]},
  {"name":"legNear","points":[[12,39],[22,40],[19,46],[19,50],[17,52],[16,56],[20,58],[21,61],[5,61],[5,58],[7,55],[8,51],[7,48],[9,45]]},
  {"name":"chest","points":[[14,19],[26,18],[30,21],[32,25],[31,29],[28,32],[28,36],[15,36],[13,29]]},
  {"name":"skirt","points":[[15,34],[28,34],[32,42],[28,43],[23,42],[20,44],[12,43]]},
  {"name":"helm","points":[[14,16],[14,10],[17,6],[20,5],[26,5],[29,8],[29,10],[32,11],[30,13],[30,15],[27,20],[20,19]]},
  {"name":"armNear","points":[[6,23],[13,24],[10,30],[9,33],[10,36],[9,40],[7,42],[3,41],[2,38],[2,34],[3,32],[3,30]]},
  {"name":"pauldronNear","points":[[2,25],[4,19],[9,15],[15,15],[20,19],[19,25],[14,28],[7,28]]},
  {"name":"grip","points":[[47,29],[50,30],[43,48],[40,47]]},
  {"name":"blade","points":[[44,28],[54,6],[61,2],[61,10],[52,32]]},
  {"name":"guard","points":[[41,25],[57,31],[56,34],[40,28]]},
  {"name":"fist","points":[[41,35],[44,34],[48,36],[48,40],[45,43],[41,42],[39,39]]}
]
```

## 5. Bảng màu và ánh sáng dự kiến

Hiện tại chỉ dùng mặt nạ đen đặc và nền alpha 0. Chưa áp dụng bảng màu dưới đây.

| Mã | Vai trò sau khi duyệt dáng |
|---|---|
| #090B11 | Viền ngoài có chọn lọc, tối đa 1 px |
| #10141E | Khe sâu dưới mũ và giáp vai |
| #191F2D | Mặt khuất của giáp |
| #272F40 | Nền thép đen chiếm phần lớn giáp |
| #424F64 | Mặt giáp hứng sáng |
| #77869B | Thép lưỡi kiếm, mép giáp |
| #D4DEEA | Điểm lóe ngắn trên mũ và cạnh lưỡi |
| #957450 | Nhấn đồng xỉn ở chắn kiếm nếu cần |

Ánh sáng từ trên trái. Dùng mảng phẳng ít bão hòa, phản quang thép gọn và cứng. Tương phản cao nhất ở mũ, kế đến cạnh kiếm, giảm ở chân. Tránh viền sáng quanh khối và rải hạt.

## 6. Cấu trúc lớp

| Dưới → trên | Hiển thị hiện tại | Nội dung |
|---|---|---|
| Silhouette | Có | Toàn bộ 13 vùng hợp nhất, giữ để đối chiếu |
| Base | Chưa tạo | Màu nền các khối theo thứ tự z |
| Shadow | Chưa tạo | Mặt khuất, tiếp giáp giữa các khối |
| Light | Chưa tạo | Mặt sáng và mép phản quang trên thép |
| Detail | Chưa tạo | Nét tách tấm giáp, khe mũ và nhấn nhỏ |

Chỉ tạo lớp đầu ở lượt này. Khi dựng màu về sau, ẩn lớp bóng để đối chiếu từng lúc.

## 7. Trình tự vẽ và điểm dừng

1. Khởi tạo 64 × 64 trong suốt, một khung, lớp Silhouette trống.
2. Dựng bóng theo 13 vùng ở mục 4. Xuất PNG 1× và kiểm tra thêm ở 8× bằng láng giềng gần nhất. **Dừng tại đây, báo cáo toàn bộ sai lệch trước khi chuyển bước.**
3. Khi được duyệt, tách mũ, thân, chân và kiếm thành các mảng chính giữ nguyên đường bao.
4. Tách khối phụ theo thứ tự che khuất để thấy vai gần và găng ôm chuôi.
5. Đặt màu nền, kiểm tra giáp vẫn đọc là đen và kiếm tách khỏi tay.
6. Đặt bóng dưới mép giáp, phía xa và phía dưới phải để làm rõ khối.
7. Bắt sáng có chọn lọc ở mũ và kiếm, giữ thân tối.
8. Thêm tối thiểu các nét giúp đọc hướng mặt và mối ghép.
9. Dọn điểm lẻ, kiểm tra lại ở 1× và 8×, so đường bao với bản đã duyệt.

## 8. Tiêu chí nghiệm thu bằng mắt

- Ở 1× nhận ra một chiến binh toàn thân, mũ kín, vai lớn, hai tay, hai chân và một thanh kiếm có mũi, chắn ngang, chuôi nhô dưới tay.
- Vai trái màn hình lớn hơn vai phải, mặt mũ nhô phải, hai bàn chân lệch cao độ. Báo rõ nếu vẫn đọc thành chính diện hoặc nghiêng hẳn.
- Hai đế rộng và tách nhau. Hông nằm giữa hai điểm tựa. Đùi và ống chân không tạo cảm giác đứng kiễng.
- Lưỡi rộng khoảng 8–10 px ở thân kiếm, điểm cao hơn đỉnh mũ 3 px. Không chạm đầu hoặc vai. Găng nối cẳng tay và chuôi, không để kiếm lơ lửng.
- Ở 8× thấy các khe nền mở, không có tiếp tuyến vô tình giữa chắn kiếm và vai, găng gần và vạt giáp. Không pixel rời, nhòe, bán trong suốt, cắt mép hay đường nội thất.
- Ghi từng lỗi theo mã, nhóm, mức độ, khối và vùng tọa độ, kỳ vọng, bằng chứng thực tế, cách sửa và phần cần giữ. Đánh giá màu và ánh sáng để sau. Chưa xác nhận tiêu chí nào từ bản thiết kế đơn thuần.

## 9. Bàn giao và lịch sử

Lưu đặc tả tại `specifications/BlackKnight.md`. Bản dựng cần có tệp Aseprite chỉnh sửa được, PNG gốc 64 × 64 và báo cáo đối chiếu hình thật với ý đồ. Mọi lần sửa cần ghi vùng thay đổi, lý do và kết quả kiểm tra lại.

**v1.0** · Biên soạn hình học và tiêu chí trước lần dựng bóng đầu tiên.


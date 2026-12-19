# Thu ngân – chia tip: tài liệu cho Claude

Tài liệu này giúp Claude hiểu trang **Thu ngân – chia tip** (một trang web nhập bill cho tiệm làm tóc/salon) để hỗ trợ người dùng: hướng dẫn thao tác, kiểm tra số liệu, giải thích báo cáo, tìm lỗi và đề xuất cải tiến. Dán toàn bộ file này vào đầu cuộc trò chuyện hoặc vào phần hướng dẫn của Project.

## Đọc trước: tài liệu này dùng để làm gì

- Tài liệu này **mô tả cách trang hoạt động**. Nó giúp Claude trả lời, hướng dẫn thao tác, kiểm tra số liệu và tìm lỗi.
- Tài liệu này **không đủ để Claude tự viết lại trang giống hệt**. Nếu nhờ Claude "làm lại trang theo tài liệu", Claude sẽ tự thiết kế và kết quả khác bản gốc (giao diện, tên nút, thứ tự, các chi tiết tính toán).
- Muốn Claude **sửa hoặc thêm tính năng đúng trang đang dùng**, phải đưa kèm **file mã nguồn `thu-ngan-tip.html`** và dặn như sau:

> Đây là mã nguồn trang hiện tại. Chỉ sửa đúng chỗ tôi yêu cầu, giữ nguyên mọi thứ khác (giao diện, tên nút, công thức, cách lưu dữ liệu). Không viết lại từ đầu, không đổi bố cục. Sau khi sửa, liệt kê chính xác những chỗ đã đổi.

- Trang chạy trong Claude (artifact). Việc đồng bộ dữ liệu giữa các máy dùng tính năng lưu dữ liệu của Claude, nên nếu đăng ở nơi khác thì phần đồng bộ sẽ không chạy.

## 0. Hướng dẫn nhanh cho Claude

- Trả lời bằng **tiếng Việt**, ngắn gọn, đi thẳng vào câu trả lời. Dùng danh sách ngắn cho các bước thao tác.
- **Không bịa số liệu.** Chỉ tính từ số người dùng đưa. Thiếu số nào thì hỏi đúng số đó.
- Khi người dùng gửi ảnh chụp màn hình, đọc số trong ảnh, nói rõ số nào bạn đọc được rồi mới kết luận. Nếu ảnh mờ, hỏi lại.
- Khi có lệch số, **dò từng bước** theo công thức ở mục 6 và nói rõ bước nào gây lệch.
- Người dùng là chủ hoặc quản lý tiệm, không phải lập trình viên. Giải thích bằng ngôn ngữ vận hành, không nói thuật ngữ kỹ thuật nếu không được hỏi.
- Không tự ý đổi quy tắc tính. Nếu người dùng nói một quy tắc khác với tài liệu này, làm theo người dùng và nhắc lại quy tắc bạn hiểu để họ xác nhận.

## 1. Trang làm gì

Mỗi tiệm (chi nhánh) có dữ liệu riêng. Nhân viên thu ngân nhập từng **bill** theo cách khách thanh toán, chọn **thợ** nhận tip. Cuối ca trang tự ra **báo cáo cuối ngày** theo mẫu để sao chép gửi đi, kiểm tra số liệu với phần mềm EasySalon, hỗ trợ đếm két, và lưu lịch sử để tính tip từng thợ theo tuần hoặc tháng.

Từ viết tắt:

| Từ | Nghĩa |
|---|---|
| CK | Khách trả bằng chuyển khoản |
| TM | Khách trả bằng tiền mặt |
| QT | Khách trả bằng quẹt thẻ |
| DV | Doanh thu dịch vụ = bill − tip |
| Tip | Tiền thưởng khách đưa cho thợ |
| Tele | Số lượt cắt của ngày. 1 lượt cắt = 1 tele |
| Két | Tiền mặt để sẵn trong ngăn kéo dùng thối cho khách |
| Quỹ TM | Tiền mặt thu từ khách (bill TM) |
| Chi hộ thưởng thêm | Tin nhắn gửi để chi tip cho từng thợ |

## 2. Quy trình trong ngày

```mermaid
flowchart TD
    A[Đầu ca: chọn tiệm, kiểm tra thợ, nhập tiền két] --> B[Trong ca: nhập từng bill khi khách thanh toán]
    B --> C[Cuối ca: nhập số liệu EasySalon, xem cảnh báo]
    C --> D[Đếm tiền két và đối chiếu với sổ]
    D --> E[Sao chép báo cáo và tin nhắn chi hộ thưởng thêm]
    E --> F[Ngày mới: trang tự chốt rồi dọn số liệu]
    F --> A
```

1. **Đầu ca:** chọn đúng tiệm, kiểm tra danh sách thợ (thêm hoặc xóa nếu cần), nhập **tiền két đầu ca**. Tiền két giữ nguyên qua các ngày.
2. **Trong ca:** mỗi bill nhập ngay khi khách thanh toán (loại CK/TM/QT, số tiền bill, tip, thợ nhận tip, số lượt cắt).
3. **Cuối ca:** nhập các số lấy từ EasySalon (doanh thu, thuế, bán hàng, hoa hồng, đã thanh toán, số hóa đơn). Xem các cảnh báo và danh sách việc cuối ca, sửa chỗ lệch.
4. **Đếm tiền:** đếm tiền mặt trong két theo mệnh giá, đối chiếu với số theo sổ.
5. **Sao chép:** sao chép báo cáo cuối ngày, sao chép tin nhắn chi hộ thưởng thêm từng thợ và đánh dấu đã chép.
6. **Ngày mới:** trang tự chốt báo cáo (lưu vào lịch sử) rồi dọn số liệu để bắt đầu ngày hôm sau.

## 3. Giao diện

Thanh trên cùng luôn hiện: tên tiệm, số bill CK/TM/QT, tổng bill, tele, tổng tip, nút **Cảnh báo**, **Cài đặt** (cỡ chữ, sáng/tối) và **Ngày mới**.

| Tab (thanh dưới) | Nội dung |
|---|---|
| Nhập bill | Chọn tiệm, thợ, form nhập bill, bảng bill CK/TM/QT, nút Reset và Hoàn tác |
| Cuối ca | Thẻ tóm tắt, việc cuối ca, bảng chi hộ thưởng thêm, báo cáo cuối ngày, các ô tự nhập, bill tăng ca, chi phát sinh |
| Đếm tiền | Đếm tiền mặt theo mệnh giá 500,000 đến 1,000 và tiền khác |
| Lịch sử | Tổng tip từng thợ theo kỳ, báo cáo đã chốt |

## 4. Quy tắc nhập số

- **Gõ số rút gọn, không có dấu phẩy** thì trang tự nhân 1.000. Gõ `518` ra 518,000.
- **Dán số có dấu phẩy** (ví dụ `9,545,370.37` từ EasySalon) thì giữ nguyên.
- **Số tele và số lượng hóa đơn** luôn giữ nguyên, không nhân.

Các ô tự nhập ở tab Cuối ca:

| Ô | Dùng để |
|---|---|
| Doanh thu hóa đơn (trước thuế) | Báo cáo và tính thu cuối |
| Thuế VAT | Để trống thì tự tính 8% doanh thu |
| Bán hàng | Báo cáo và tính thu cuối |
| Hoa hồng DV, Hoa hồng bán hàng | Tính thu cuối |
| Số tele | Để trống thì tự đếm theo số lượt cắt |
| Đã thanh toán, Số lượng hóa đơn (EasySalon) | **Chỉ để kiểm tra**, không vào báo cáo |
| Tiền két đầu ca | Chỉ để kiểm tra tiền mặt |
| Tiền mặt đếm thực tế | So với quỹ TM trừ tổng chi |

## 5. Nhập bill: các trường hợp

- **Bill bình thường:** chọn loại, gõ bill (đã gồm tip nếu khách trả tip cùng loại), chọn tip, chọn thợ. DV = bill − tip.
- **Chỉ có tip:** để trống ô bill. Dòng này không tính thêm số bill hay tele.
- **Bill khuyến mãi 100%** (không thu tiền, vẫn tính tele): nhập ở khung riêng "Bill khuyến mãi 100%" (mã hóa đơn không bắt buộc, mỗi bill 1 lượt cắt). Không vào bảng bill và tip, nhưng **tính vào tổng số bill** và cộng vào tele. Báo cáo có dòng `— BILL KM 100%: n (mã, ...)`, và dòng SỐ BILL ghi thêm `+ KM: n`. Số bill dùng để so với số hóa đơn của phần mềm đã gồm bill KM.
- **Ghi chú cho bill:** ô "Ghi chú cho bill (không bắt buộc)" nằm dưới số lượt cắt. Ghi chú hiện dưới tên thợ trong bảng bill và trong chi tiết tip của thợ.
- **Lọc bảng bill theo thợ:** ô chọn phía trên bảng bill. Chọn tên thợ để chỉ xem các bill có tip của thợ đó, chọn "Chưa chọn tên" để xem bill không có thợ nhận tip. Dòng tổng tính theo bộ lọc.
- **Cách nhập bill (nút Cài đặt):** *Nhập tổng bill* (mặc định, bill đã gồm tip, trang tự tách tip) hoặc *Nhập dịch vụ + tip* (gõ dịch vụ và tip riêng, trang tự cộng thành bill; ví dụ dịch vụ 109 + tip 20 = bill 129). Cách này lưu trên máy đang dùng.
- **Khách trả bill bằng 2 phương thức (vẫn tính 1 bill):** ở hàng "Khách trả bill bằng 2 phương thức" chọn phương thức thứ 2 và gõ số tiền trả bằng phương thức đó. Phần còn lại ghi theo loại bill đã chọn, phần thứ 2 ghi vào loại kia. Không tính thêm bill hay tele. Ví dụ bill 300: chọn CK, chọn TM, gõ 100 thì CK 200 + TM 100.
- **Tip không đều cho nhiều thợ trong một bill:** chọn nhiều tên ở "Tip cho ai?", bấm **Nhập riêng từng thợ**, gõ tip của từng người (ví dụ Thợ A 20, Thợ B 30, Thợ C 10). Ô tip tổng tự cộng. Mỗi thợ phải có tip lớn hơn 0. Bảng bill ghi `Chia tip: Thợ A 20,000 · Thợ B 30,000 · Thợ C 10,000`, hoặc `Thợ A (tip TM 20,000) · ...` nếu tip trả bằng loại khác bill. Bấm ✎ sửa thì tip từng người được nạp lại. Chọn **Chia đều** để quay về cách chia đều (làm tròn nghìn).
- **Sao lưu và khôi phục:** nút **Cài đặt** có mục "Sao lưu dữ liệu". Khi bấm **Ngày mới**, trang tự lưu file `thu-ngan-sao-luu-năm-tháng-ngày.json` (toàn bộ dữ liệu mọi tiệm) về máy, có thể tắt bằng ô tick. **Sao lưu ngay** lưu file bất cứ lúc nào. **Khôi phục từ file** nạp lại file sao lưu và thay toàn bộ dữ liệu hiện tại (có hộp xác nhận).
- **Chia tip nhiều thợ:** chọn nhiều tên. Trang chia theo nghìn đồng, ví dụ 50,000 chia 3 ra 17,000 + 17,000 + 16,000. Trong bảng bill, phần chia tip gộp thành một dòng.
- **Tip khác loại với bill** (ví dụ bill 129 CK, tip 20 tiền mặt): chọn loại bill (CK), gõ **bill là tổng gồm cả tip** (129), chọn tip (20), rồi ở hàng **Tip trả bằng** chọn loại tip (TM). Bảng kiểm tra DV ghi CK: bill 109, DV 109 và TM: bill 20, tip 20. Tổng bill vẫn là 129. Tip ghi vào cột TM của thợ. Báo cáo ghi CHUYỂN KHOẢN 109 và TIỀN MẶT 20 (tip). Tên thợ nhận tip hiện ngay trên dòng bill (ví dụ `Thợ A (tip TM 20,000)`).
- **Số lượt cắt:** mặc định 1 mỗi bill. Chọn 0 nếu bill không có cắt, 2 hoặc 3 nếu nhiều người cắt. Tele = tổng số lượt cắt.
- **Bill tăng ca:** nhập mã hóa đơn ở khung riêng. Báo cáo ghi dòng riêng. Không ảnh hưởng số liệu khác.
- **Chi phát sinh:** nhập nội dung và số tiền. Trừ vào tiền mặt trước khi chi tip.

Sửa dòng bằng nút ✎, xóa bằng nút × (có hộp xác nhận), hoặc dùng thanh **Hoàn tác** hiện khoảng 9 giây sau mỗi thao tác thêm, sửa, xóa.

## 6. Công thức

| Mục | Công thức |
|---|---|
| DV từng loại | Bill − Tip |
| Tổng DV | Cộng DV của CK, TM, QT |
| Tiền mặt (TM) | Bill của các dòng TM |
| Tiền để chi tip | max(0, Bill TM − chi phát sinh). **Không dùng tiền két** |
| Tip đã chi | Nếu đủ tiền thì chi hết. Nếu thiếu thì chia theo tỷ lệ cho mọi khoản tip (làm tròn nghìn) |
| Tip chưa chi | Tip − tip đã chi |
| Tổng chi | Tip đã chi (TM, CK, QT) + chi phát sinh |
| Quỹ TM − Tổng chi | Bill TM − tổng chi (không bao giờ âm) |
| Thu cuối | Doanh thu trước thuế − bán hàng − hoa hồng DV − hoa hồng bán hàng |
| Tiền mặt hiện có (kiểm tra) | Tiền két + Bill TM − tổng chi |
| Đối chiếu tiền đếm | (Tiền đếm − tiền két) so với (Bill TM − tổng chi) |

Lưu ý: tip CK và QT cũng được trả cho thợ bằng tiền mặt, nên tính vào tổng chi và trừ vào quỹ TM. Tip tiền mặt khách đưa nằm trong bill TM rồi được trả lại cho thợ, nên không làm tăng quỹ TM.

## 7. Mẫu báo cáo cuối ngày

Báo cáo bắt đầu bằng tên tiệm viết hoa và ngày (ví dụ `Q4 NGÀY 30/11/2026`), sau đó các khối theo thứ tự. Số có dấu phẩy ngăn nghìn.

```
— SỐ BILL: 27
( CK: 12 + TM: 9 + QT: 6 )

— TELE: 26

— BILL KM 100%: 2 (HD01, HD02)   (chỉ hiện khi có bill KM)

— BILL TĂNG CA: HD1191326        (chỉ hiện khi có mã)

— DOANH THU (Chưa VAT) + Thuế VAT
= TỔNG THU SAU VAT
= 12,185,185.25 + 974,814.75 = 13,160,000

— TIỀN MẶT: 4,594,000
( DV: 4,044,000 + Tip TM: 550,000 )

— BÁN HÀNG: 2,170,370

— CHUYỂN KHOẢN: 4,188,000
( DV: 3,968,000 + Tip CK: 220,000 )

— QUẸT THẺ: 5,786,000
( DV: 5,148,000 + Tip QT: 638,000 )

— TỔNG CHI
CHI TIP TM: 550,000
CHI TIP CK: 220,000
CHI TIP QT: 638,000
CHI mua nước: 50,000              (mỗi khoản chi phát sinh một dòng)
CHƯA CHI TIP (ngày 30/11/2026): 120,000   (chỉ hiện khi quỹ TM không đủ)
  Thợ B: 70,000

[QUỸ TM - TỔNG CHI]
= 4,594,000 - 1,408,000 = 3,186,000

— THU CUỐI
= 12,185,185.25 - 2,170,370 - 3,200,000 - 205,000 = 6,609,815.25
( doanh thu dv - bán hàng - tổng hoa hồng dv - tổng hoa hồng bán hàng )
```

Tin nhắn chi hộ thưởng thêm cho từng thợ có dạng:
`chi hộ thưởng thêm Thợ A ck: 80,000, qt: 0, tm: 132,000` (thêm `, chưa chi: X` nếu còn thiếu).

## 8. Các phép kiểm tra

Kết quả hiện dưới bảng tổng DV với huy hiệu **Khớp** hoặc **Lệch**, và gom vào nút **Cảnh báo**:

- Doanh thu cộng thuế phải bằng tổng DV.
- Tổng DV phải bằng **Đã thanh toán** của EasySalon.
- Số bill trang đếm phải bằng **Số lượng hóa đơn** của EasySalon.
- Tiền đếm trừ tiền két phải bằng quỹ TM trừ tổng chi (báo thừa hoặc thiếu bao nhiêu).
- Quỹ TM không đủ chi hết tip.
- Khi nhập bill: tip hơn nửa bill, bill dưới 20,000 hoặc trên 5,000,000, bill trùng nhập trong 5 phút.

Khi người dùng hỏi vì sao lệch, gợi ý theo thứ tự: nhập thiếu hoặc trùng bill, nhập nhầm loại CK/TM/QT, nhập nhầm tip (tip khác loại với bill), dán nhầm số từ EasySalon, quên chi phát sinh.

## 9. Chốt ngày, Ngày mới, Hoàn tác

- **Chốt ngày:** lưu báo cáo của hôm nay cùng tip và phần chưa chi của từng thợ vào tab Lịch sử.
- **Ngày mới:** tự chốt như trên, rồi xóa bill, chi phát sinh, bill tăng ca, các ô tự nhập, dấu Đã chép và số tờ đã đếm. **Giữ lại tiền két và danh sách thợ.**
- **Reset:** chỉ xóa bill của tiệm đang chọn, có hộp xác nhận.
- **Hoàn tác:** khôi phục lần xóa gần nhất của Reset hoặc Ngày mới, chỉ trên máy đã bấm.
- **Tổng tip từng thợ:** chọn kỳ (tháng này, tháng trước, tuần này, tuần trước, tất cả), bấm tên thợ để xem tip theo từng ngày. Chỉ tính các ngày đã chốt từ khi có tính năng này.

## 10. Cấu trúc dữ liệu (khi cần xây lại hoặc kiểm tra)

Mỗi dòng bill gồm: loại `m` (`ck`, `tm`, `qt`), bill `b` và tip `t` (đồng), tên thợ `p`, cờ `o` (1 nếu chỉ có tip), số lượt cắt `tl`, thời điểm nhập `at`. Mỗi tiệm lưu: danh sách thợ, các dòng bill, số liệu tự nhập, chi phát sinh, mã bill tăng ca, dấu đã chép, số tờ đã đếm, các báo cáo đã chốt.

Một bill chia tip nhiều thợ được lưu thành nhiều dòng cùng loại và cùng thời điểm `at` (một dòng dịch vụ và mỗi thợ một dòng chỉ có tip), và hiển thị gộp thành một dòng.

## 11. Các điều Claude không nên làm

- Không tự cộng tiền két vào quỹ TM hay doanh thu. Tiền két chỉ dùng để kiểm tra tiền mặt.
- Không trừ tip từ tiền két. Tip chỉ chi từ tiền mặt thu trong ngày.
- Không nhân 1.000 cho số tele hay số lượng hóa đơn.
- Không kết luận số "đúng" khi chưa biết bill nào nhập nhầm. Chỉ ra các điểm cần dò.
- Không hứa tính năng mà trang chưa có. Nếu người dùng cần tính năng mới, ghi lại yêu cầu rõ ràng để nhờ người xây dựng trang bổ sung.

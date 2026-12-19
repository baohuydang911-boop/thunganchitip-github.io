# Thu ngân – chia tip: hướng dẫn và quy trình

Trang dùng để nhập bill CK, TM, QT của từng tiệm, chia tip cho thợ, kiểm tra số liệu với EasySalon, đếm tiền mặt và tự ra báo cáo cuối ngày theo mẫu để sao chép.

## 1. Quy trình trong ngày

```mermaid
flowchart TD
    A[Đầu ca: chọn tiệm, kiểm tra danh sách thợ, đếm và nhập tiền két] --> B[Trong ca: nhập từng bill ngay khi khách thanh toán]
    B --> C[Cuối ca: tab Cuối ca, nhập số liệu từ EasySalon]
    C --> D[Xem nút Cảnh báo và Việc cuối ca, sửa chỗ lệch]
    D --> E[Tab Đếm tiền: đếm két, đối chiếu với sổ]
    E --> F[Sao chép báo cáo và chi hộ thưởng thêm, tick Đã chép]
    F --> G[Bấm Ngày mới: trang tự chốt rồi dọn số liệu]
```

### Đầu ca
1. Chọn đúng **tiệm** ở tab Nhập bill. Có thể thêm chi nhánh mới, thêm hoặc xóa thợ.
2. Tab **Đếm tiền**: đếm két đầu ca, bấm **Dùng làm tiền két đầu ca** (hoặc nhập tay ở tab Cuối ca, khung *Số liệu tự nhập*). Số này giữ nguyên qua các ngày.

### Trong ca (tab Nhập bill)
1. Chọn loại **CK, TM hoặc QT**.
2. Gõ **bill**, bấm Enter để sang ô tip.
3. Chọn tip: nút nhanh (10, 20, 50, 100, 200, 500) hoặc gõ **tip lẻ**.
4. Chọn **tên thợ** nhận tip. Chọn nhiều người thì tip chia đều.
5. Nếu khách trả tip bằng loại khác bill, chọn ở hàng **Tip trả bằng**.
6. Chọn **số lượt cắt** của bill (mặc định 1) để tính tele.
7. Bấm **Thêm bill** (nút dính ở đáy màn hình). Dòng tóm tắt phía trên nút cho bạn kiểm tra lại trước khi thêm.

Nhập sai thì dùng **✎** để sửa, **×** để xóa (có hộp xác nhận), hoặc nút **Hoàn tác** hiện khoảng 9 giây sau khi thêm hoặc xóa.

### Cuối ca (tab Cuối ca)
1. Nhập các ô **Số liệu tự nhập** (mục 4).
2. Xem nút **Cảnh báo** ở thanh trên cùng và **Việc cuối ca**. Tab Cuối ca có chấm đỏ khi còn việc chưa xong.
3. Sang tab **Đếm tiền**, đếm két rồi so với sổ.
4. **Sao chép cả báo cáo** (nút to ở đáy), hoặc sao chép từng khối.
5. Ở bảng **Chi hộ thưởng thêm**, sao chép từng người hoặc cả danh sách, rồi tick **Đã chép**.
6. Bấm **Ngày mới** ở đầu trang: trang tự chốt báo cáo rồi dọn số liệu.

## 2. Giao diện

**Thanh trên cùng** (luôn hiện): tên tiệm, số bill CK/TM/QT, tổng bill, số tele, tổng tip, nút **Cảnh báo**, **Cài đặt** (cỡ chữ, sáng/tối) và **Ngày mới**.

| Tab | Gồm có |
|---|---|
| Nhập bill | Chọn tiệm, thợ, nhập bill, bảng bill CK/TM/QT, Reset và Hoàn tác |
| Cuối ca | Thẻ tóm tắt, Việc cuối ca, Chi hộ thưởng thêm, Báo cáo cuối ngày, chi phát sinh, bill tăng ca |
| Đếm tiền | Đếm tiền mặt theo mệnh giá và đối chiếu với sổ |
| Lịch sử | Tổng tip từng thợ theo tuần hoặc tháng, báo cáo đã chốt |

Nút cố định ở đáy: tab Nhập bill có **Thêm bill**, tab Cuối ca có **Sao chép cả báo cáo** và **In**, tab Đếm tiền có thanh tổng tiền đã đếm.

## 3. Quy tắc nhập số

- **Gõ số rút gọn, không có dấu phẩy** thì trang tự nhân 1.000. Gõ `518` ra 518,000.
- **Dán số có dấu phẩy** (ví dụ `9,545,370.37` từ EasySalon) thì giữ nguyên.
- **Số tele và số lượng hóa đơn** luôn giữ nguyên, không nhân.

## 4. Số liệu tự nhập (tab Cuối ca)

| Ô | Dùng để |
|---|---|
| Doanh thu hóa đơn (trước thuế) | Báo cáo, tính thu cuối |
| Thuế VAT | Để trống thì tự tính 8% doanh thu |
| Bán hàng | Báo cáo, tính thu cuối |
| Hoa hồng DV, Hoa hồng bán hàng | Tính thu cuối |
| Số tele | Để trống thì tự đếm theo số lượt cắt |
| Đã thanh toán, Số lượng hóa đơn (EasySalon) | **Chỉ để kiểm tra**, không vào báo cáo |
| Tiền két đầu ca | Chỉ để kiểm tra tiền mặt, không vào báo cáo |
| Tiền mặt đếm thực tế | So với quỹ TM trừ tổng chi |

## 5. Các trường hợp đặc biệt

- **Tip khác loại với bill (ví dụ bill 129 CK, tip 20 tiền mặt):** chọn loại bill, gõ **bill là tổng gồm cả tip** (129), chọn tip (20), rồi ở hàng **Tip trả bằng** chọn TM. Trang ghi CK **109** (DV 109) và tip **20** ở cột TM (tiền mặt 20). Tổng bill vẫn là 129. Báo cáo ghi CHUYỂN KHOẢN 109 và TIỀN MẶT 20 (tip). Tên thợ nhận tip hiện ngay trên dòng bill (ví dụ `Thợ A (tip TM 20,000)`).
- **Chia tip nhiều thợ:** chọn nhiều tên, trang chia theo nghìn đồng (50,000 chia 3 ra 17,000 + 17,000 + 16,000) và hiện dòng giải thích trước khi thêm. Trong bảng bill, phần chia tip gộp thành **một dòng** `Chia tip: tên số tiền · ...`, sửa và xóa theo cả nhóm.
- **Chỉ có tip:** để trống ô bill. Dòng này không tính thêm số bill hay tele.
- **Bill khuyến mãi 100% (không thu tiền, vẫn tính tele):** tab Nhập bill, khung **Bill khuyến mãi 100%**: gõ mã hóa đơn (không bắt buộc), bấm **Thêm bill KM**. Không vào bảng bill và tip, nhưng mỗi bill KM **tính vào tổng số bill** và 1 tele. Báo cáo có dòng `— BILL KM 100%` và dòng SỐ BILL ghi thêm `+ KM: n`.
- **Ghi chú cho bill:** ô "Ghi chú cho bill (không bắt buộc)" nằm dưới số lượt cắt. Ghi chú hiện dưới tên thợ trong bảng bill và trong chi tiết tip của thợ.
- **Lọc bảng bill theo thợ:** ô chọn phía trên bảng bill. Chọn tên thợ để chỉ xem các bill có tip của thợ đó, chọn "Chưa chọn tên" để xem bill không có thợ nhận tip. Dòng tổng tính theo bộ lọc.
- **Cách nhập bill (nút Cài đặt):** *Nhập tổng bill* (mặc định, bill đã gồm tip, trang tự tách tip) hoặc *Nhập dịch vụ + tip* (gõ dịch vụ và tip riêng, trang tự cộng thành bill; ví dụ dịch vụ 109 + tip 20 = bill 129). Cách này lưu trên máy đang dùng.
- **Khách trả bill bằng 2 phương thức (vẫn tính 1 bill):** ở hàng "Khách trả bill bằng 2 phương thức" chọn phương thức thứ 2 và gõ số tiền trả bằng phương thức đó. Phần còn lại ghi theo loại bill đã chọn, phần thứ 2 ghi vào loại kia. Không tính thêm bill hay tele. Ví dụ bill 300: chọn CK, chọn TM, gõ 100 thì CK 200 + TM 100.
- **Tip không đều cho nhiều thợ trong một bill:** chọn nhiều tên ở "Tip cho ai?", bấm **Nhập riêng từng thợ**, gõ tip của từng người (ví dụ Thợ A 20, Thợ B 30, Thợ C 10). Ô tip tổng tự cộng. Mỗi thợ phải có tip lớn hơn 0. Bảng bill ghi `Chia tip: Thợ A 20,000 · Thợ B 30,000 · Thợ C 10,000`, hoặc `Thợ A (tip TM 20,000) · ...` nếu tip trả bằng loại khác bill. Bấm ✎ sửa thì tip từng người được nạp lại. Chọn **Chia đều** để quay về cách chia đều (làm tròn nghìn).
- **Sao lưu và khôi phục:** nút **Cài đặt** có mục "Sao lưu dữ liệu". Khi bấm **Ngày mới**, trang tự lưu file `thu-ngan-sao-luu-năm-tháng-ngày.json` (toàn bộ dữ liệu mọi tiệm) về máy, có thể tắt bằng ô tick. **Sao lưu ngay** lưu file bất cứ lúc nào. **Khôi phục từ file** nạp lại file sao lưu và thay toàn bộ dữ liệu hiện tại (có hộp xác nhận).
- **Bill không có cắt hoặc nhiều lượt cắt:** chọn số lượt cắt 0, 2 hoặc 3. 1 lượt cắt = 1 tele.
- **Bill tăng ca:** nhập mã hóa đơn trong khung *Bill tăng ca*, báo cáo tự ghi dòng `— BILL TĂNG CA`.
- **Chi phát sinh:** nhập nội dung và số tiền, báo cáo ghi `CHI nội dung: số tiền` trong khối TỔNG CHI.

## 6. Chi tip và phần chưa chi

- **Quỹ TM không bao giờ âm.** Tiền dùng để chi tip là tiền mặt thu (TM) trừ chi phát sinh, **không lấy từ tiền két**.
- Nếu tiền không đủ chi hết tip, tiền mặt được **chia theo tỷ lệ** cho mọi khoản tip (mỗi thợ được chi cùng một phần trăm tip của mình, làm tròn nghìn). Phần còn lại là **chưa chi**.
- **Trong báo cáo**, khối TỔNG CHI ghi số đã chi, rồi dòng `CHƯA CHI TIP (ngày d/m/yyyy)` kèm tên từng thợ.
- **Bảng Chi hộ thưởng thêm** có cột **Chưa chi**. Tin nhắn Sao chép chỉ ghi số đã chi, thêm `, chưa chi: X` nếu còn thiếu.
- Số chưa chi được lưu khi chốt ngày và hiện trong hộp xem tip theo ngày của thợ.

## 7. Cách tính

| Mục | Công thức |
|---|---|
| DV từng loại | Bill − Tip |
| TIỀN MẶT, CHUYỂN KHOẢN, QUẸT THẺ | Bill của loại đó, ghi kèm DV và tip |
| TỔNG CHI | Tip đã chi (TM, CK, QT) + chi phát sinh |
| QUỸ TM − TỔNG CHI | Bill TM − tổng chi |
| THU CUỐI | Doanh thu trước thuế − bán hàng − hoa hồng DV − hoa hồng bán hàng |
| Tele | Tổng số lượt cắt của các bill, cộng bill KM 100% |
| Đối chiếu tiền đếm | Tiền đếm − tiền két đầu ca, so với quỹ TM − tổng chi |

Tip tiền mặt khách đưa được trả lại cho thợ từ tiền thu, nên không làm tăng quỹ TM.

## 8. Các phép kiểm tra tự động

Kết quả hiện dưới bảng tổng DV (huy hiệu **Khớp** hoặc **Lệch**) và gom vào nút **Cảnh báo**:

- Doanh thu cộng thuế phải bằng tổng DV.
- Tổng DV phải bằng **Đã thanh toán** của EasySalon.
- Số bill trang đếm phải bằng **Số lượng hóa đơn** của EasySalon.
- Tiền đếm trừ tiền két phải bằng quỹ TM trừ tổng chi (báo thừa hoặc thiếu bao nhiêu).
- Quỹ TM không đủ chi hết tip.
- Cảnh báo khi nhập bill: tip hơn nửa bill, bill dưới 20,000 hoặc trên 5,000,000, bill trùng nhập trong 5 phút.

## 9. Tab Đếm tiền

- Mỗi mệnh giá (500,000 đến 1,000) có ô nhập số tờ, nút − và +, và thành tiền. Có ô **Tiền khác** cho tiền lẻ.
- Bấm **Enter** để sang mệnh giá tiếp theo (mũi tên lên xuống cũng được).
- Thanh tổng ở đáy hiện tổng tiền đã đếm và huy hiệu **Khớp sổ**, **Thừa** hoặc **Thiếu**.
- Các nút **Dùng làm tiền mặt đếm thực tế**, **Dùng làm tiền két đầu ca** và **Xóa số đã đếm** đều có hộp xác nhận.

## 10. Chốt ngày, Ngày mới, Reset

- **Chốt ngày:** lưu báo cáo của hôm nay (kèm tip và phần chưa chi của từng thợ) vào tab Lịch sử. Chốt lại cùng ngày thì thay bản cũ.
- **Ngày mới:** tự chốt như trên, rồi xóa bill, chi phát sinh, bill tăng ca, các ô tự nhập, dấu tick Đã chép và số tờ đã đếm. **Giữ lại tiền két và danh sách thợ.**
- **Hoàn tác** (nút cạnh Reset): khôi phục phần vừa dọn, chỉ lần gần nhất và chỉ trên máy bạn bấm.
- **Reset** chỉ xóa bill của tiệm đang chọn, có hộp xác nhận.

## 11. Tổng tip từng thợ (tab Lịch sử)

- Chọn kỳ: tháng này, tháng trước, tuần này, tuần trước hoặc tất cả. Tuần tính từ thứ Hai.
- Bấm **tên thợ** để xem tip của người đó theo **từng ngày** trong kỳ.
- Chỉ tính các ngày đã chốt từ khi có tính năng này, kèm ô tick để cộng cả hôm nay nếu chưa chốt.

## 12. Lưu ý về dữ liệu

- Dữ liệu **tự đồng bộ giữa các máy** khi máy đó đăng nhập Claude. Chưa đăng nhập thì chỉ lưu trên máy.
- Hai máy nhập cùng lúc cho cùng một tiệm có thể ghi đè nhau. Mỗi tiệm nên có một người nhập tại một thời điểm.
- Ai có quyền sửa trang đều xóa được bill. Chỉ cấp quyền sửa cho người cần.
- Bản hoàn tác chỉ nhớ lần xóa gần nhất và chỉ ở máy đã bấm.
- Bill nhập trước khi có cột giờ không có giờ nhập (hiện dấu –). Ngày chốt trước khi có chi tiết tip từng thợ không được cộng vào tổng tip theo kỳ.

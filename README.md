# SS05 - EX3: Lap trinh phong thu chong ao tuong tham so

## Phan tich loi logic va diem yeu

Doan code ban dau co cac loi phong thu nghiem trong:

1. Dung tham so `String` roi rac lam schema tool kem chat che. LLM chi thay cac tham so thô `checkIn`, `checkOut`, `roomType`, nen de truyen thieu, truyen null hoac truyen sai dinh dang.
2. `LocalDate.parse(checkIn)` va `LocalDate.parse(checkOut)` duoc goi ngay lap tuc. Neu tham so null hoac chuoi khong phai ISO date, tool nem `NullPointerException` hoac `DateTimeParseException`.
3. Logic `start.isAfter(end)` chua du. Dat phong hop le phai yeu cau ngay nhan phong truoc ngay tra phong, khong nen cho phep bang nhau.
4. Throw `IllegalArgumentException` tu tool lam Spring AI tool execution fail, co the bien loi tham so thanh HTTP 500.
5. Ket qua tra ve chi la `String`, khong co co thanh cong/that bai de AI doc va hoi lai nguoi dung.

## Giai phap validate du lieu phong thu

Ban refactor dung:

- `RoomCheckRequest` record de dong goi input va giup Spring AI sinh JSON Schema ro hon.
- `RoomCheckResponse` record de tra ve ket qua co cau truc.
- Regex `yyyy-MM-dd` truoc khi parse ngay.
- Kiem tra null/blank cho tung field.
- Kiem tra `checkInDate` phai truoc `checkOutDate`.
- Khong throw exception cho loi du lieu nguoi dung; tra ve `isSuccess=false` va message cu the.

## Ma nguon Java sau khi refactor

Xem cac file:

- `src/main/java/com/rikkei/rhotels/booking/RoomCheckRequest.java`
- `src/main/java/com/rikkei/rhotels/booking/RoomCheckResponse.java`
- `src/main/java/com/rikkei/rhotels/booking/BookingService.java`

## Ket luan

Prompt va JSON Schema chi giam xac suat sai, khong loai bo duoc output sai cua LLM. Tool la bien gioi thuc thi nghiep vu, nen phai tu bao ve minh bang validation cu the va ket qua loi co cau truc de AI co the tiep tuc hoi lai nguoi dung.
"# SS05_EX_3" 

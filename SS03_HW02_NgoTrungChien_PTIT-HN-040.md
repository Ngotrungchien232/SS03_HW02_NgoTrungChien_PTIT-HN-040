# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## 1. Prompt sau khi tối ưu

```text
Bạn hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giải thích trực quan và dễ hiểu cho sinh viên mới học.

Dựa trên đoạn tài liệu về Java Garbage Collection dưới đây, hãy thực hiện các yêu cầu:

1. Tóm tắt nội dung dưới dạng bảng so sánh giữa Young Generation và Old Generation.

2. Bảng phải có các tiêu chí:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt Garbage Collection
   - Tốc độ thực thi của Garbage Collection

3. Sau bảng so sánh, hãy tạo một sơ đồ ASCII đơn giản mô tả vòng đời của một đối tượng từ khi được tạo bằng từ khóa new cho đến khi được thăng cấp (promoted) sang Old Generation.

4. Chỉ sử dụng thông tin có trong tài liệu được cung cấp.

5. Trình bày ngắn gọn, dễ học thuộc và dễ ôn tập.

Tài liệu:

[Đặt toàn bộ đoạn văn về Garbage Collection vào đây]
```

---

## 2. Phản hồi từ AI sau khi chạy thử Prompt

```md
# Tóm tắt Java Garbage Collection (GC)

## Bảng so sánh Young Generation và Old Generation

| Tiêu chí                  | Young Generation                                         | Old Generation                                            |
| ------------------------- | -------------------------------------------------------- | --------------------------------------------------------- |
| Các vùng con bên trong    | Eden Space, Survivor S0, Survivor S1                     | Không được chia nhỏ trong tài liệu                        |
| Loại đối tượng lưu trữ    | Đối tượng mới được tạo, đối tượng có thời gian sống ngắn | Đối tượng sống lâu, đã vượt qua nhiều lần Minor GC        |
| Điều kiện kích hoạt GC    | Khi Eden Space đầy sẽ kích hoạt Minor GC                 | Khi Old Generation đầy sẽ kích hoạt Major GC hoặc Full GC |
| Tốc độ thực thi của GC    | Nhanh hơn                                                | Chậm hơn do phải quét nhiều bộ nhớ hơn                    |
| Mức độ ảnh hưởng hệ thống | Ảnh hưởng ít hơn                                         | Có thể làm dừng toàn bộ ứng dụng (Stop-the-world)         |

---

## Sơ đồ ASCII vòng đời của đối tượng

+----------------+
| new Object() |
+----------------+
|
v
+----------------+
| Eden Space |
| (Young Gen) |
+----------------+
|
| Eden đầy
| Minor GC
v
+----------------+
| Survivor S0 |
+----------------+
|
| Sống sót qua
| nhiều Minor GC
v
+----------------+
| Survivor S1 |
+----------------+
|
| Đạt ngưỡng tuổi
| (Promotion)
v
+----------------+
| Old Generation |
+----------------+
|
| Old Gen đầy
| Major/Full GC
v
+----------------+
| Dọn dẹp bộ nhớ |
+----------------+

---

## Ghi nhớ nhanh

- new → Eden
- Eden đầy → Minor GC
- Sống sót → Survivor
- Sống sót nhiều lần → Promotion
- Chuyển sang Old Generation
- Old Generation đầy → Major/Full GC
- Full GC chậm hơn và có thể Stop-the-world
```

## Kết luận

Prompt mới đã bổ sung đầy đủ các thành phần quan trọng:

- **Role:** Giảng viên Java giàu kinh nghiệm.
- **Goal:** Tóm tắt kiến thức GC để học tập.
- **Context:** Đoạn tài liệu GC được cung cấp.
- **Constraint:** Chỉ dùng thông tin trong tài liệu, phải có bảng và sơ đồ ASCII.
- **Format:** Bảng so sánh + sơ đồ trực quan + phần ghi nhớ nhanh.

Nhờ đó, kết quả dễ học thuộc, dễ ôn tập và trực quan hơn nhiều so với prompt ban đầu.

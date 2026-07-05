# Bài 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## Prompt sau khi tối ưu

```text
Hãy giải thích ngắn gọn logic của hàm Java dưới đây. Mô tả ý nghĩa của từng điều kiện rẽ nhánh (if), giá trị trả về trong từng trường hợp và giải thích hàm được sử dụng để phân loại hạng thành viên của khách hàng như thế nào. Không cần giải thích cú pháp Java, chỉ tập trung vào logic nghiệp vụ.
```

## Phản hồi của AI

```text
Hàm checkLevel(int points) dùng để xác định hạng thành viên của khách hàng dựa trên số điểm tích lũy.

- Nếu points lớn hơn hoặc bằng 1000 thì điều kiện trong câu lệnh if đúng, hàm trả về chuỗi "VIP". Điều này có nghĩa là khách hàng đạt đủ điểm để được xếp vào hạng VIP.
- Nếu points nhỏ hơn 1000 thì điều kiện if không thỏa mãn, chương trình sẽ thực hiện câu lệnh return "Standard";, nghĩa là khách hàng được xếp vào hạng Standard.

Tóm lại, hàm chỉ có hai kết quả:
- "VIP" khi điểm tích lũy từ 1000 trở lên.
- "Standard" khi điểm tích lũy dưới 1000.
```
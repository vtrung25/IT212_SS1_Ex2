# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## Prompt sau khi tối ưu

```text
Hãy giải thích ngắn gọn hàm Java dưới đây, tập trung vào điều kiện rẽ nhánh (if) và ý nghĩa của giá trị trả về. Cho biết khách hàng sẽ được xếp hạng nào ứng với từng khoảng điểm.
```

## Nội dung code

```java
public class MemberCheck {

    public static String checkLevel(int points) {

        if (points >= 1000) {
            return "VIP";
        }

        return "Standard";
    }
}
```

## Phản hồi nhận được từ AI

```text
Hàm checkLevel(int points) dùng để xác định hạng thành viên của khách hàng dựa trên số điểm tích lũy.

- Nếu points >= 1000 thì điều kiện trong câu lệnh if đúng và hàm trả về "VIP", nghĩa là khách hàng thuộc hạng VIP.
- Nếu points < 1000 thì điều kiện if sai và hàm trả về "Standard", nghĩa là khách hàng thuộc hạng thường.

Ví dụ:
- points = 1500 → kết quả: "VIP"
- points = 800 → kết quả: "Standard"
```

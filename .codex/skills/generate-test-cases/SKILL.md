---
name: generate-test-cases
description: Phát triển các test case dựa trên đặc tả trong requirements và ghi nhận vào test_cases.csv
---

## Ràng buộc

- Nếu thiếu file requirement hoặc nội dung đặc tả không đủ rõ, yêu cầu người dùng bổ sung.
- Chỉ sử dụng thông tin trong `requirements/ecommerce.txt` để phát triển test case.
- Không thực hiện thao tác trên trình duyệt, không đăng nhập hệ thống.
- Tham khảo định dạng của `test_cases.csv` tại `references/test_cases.csv`.

---

## Các bước

1. Đọc và phân tích nội dung trong `requirements/ecommerce.txt`.
2. Tách đặc tả thành các yêu cầu có thể kiểm thử (functional, constraint, non-functional nếu có).
3. Theo chính sách thiết kế test, phát triển tối đa các test case khả thi cho từng yêu cầu.
4. Ghi các test case vào `test_cases.csv` theo đúng định dạng.
5. Rà soát lại test case đã tạo để đảm bảo bao phủ đầy đủ yêu cầu.
6. Nếu phát hiện yêu cầu chưa được kiểm thử, quay lại bước 3.
7. Kết thúc xử lý.

---

## Chính sách thiết kế test

- Bao phủ các luồng chức năng chính được mô tả trong requirement.
- Bao phủ các trường hợp thành công, thất bại và biên (boundary) nếu requirement cho phép.
- Không tạo test case cho chức năng không được nêu trong requirement.
- Nếu cần giả định do requirement mơ hồ, phải ghi chú rõ trong test case.

---

## Định dạng (test_cases.csv)

- Các giá trị được bao quanh bởi dấu nháy kép.
- Mã test case phải duy nhất.
- Mỗi test case phải tham chiếu ít nhất một Requirement ID (nếu có).
- Mô tả, mục đích và kết quả mong đợi viết ngắn gọn, rõ ràng.
- Trạng thái thực thi ghi một trong các giá trị:
  - “Chưa thực hiện”
  - “Thành công”
  - “Thất bại”

# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

## 1. Đáp án lựa chọn
**Prompt 2**

---

## 2. Đoạn phân tích và giải thích

**Prompt 2** mang lại kết quả tối ưu và chính xác nhất nhờ tuân thủ chặt chẽ các tiêu chuẩn thiết kế prompt hiện đại (**Có mục tiêu, ngữ cảnh và ràng buộc rõ ràng**):
* **Chỉ định giải pháp cụ thể:** Prompt 2 định hướng rõ ràng cho AI sử dụng công nghệ nào (`Java Stream API`) để thay thế vòng lặp cũ.
* **Đặt ra tiêu chí đầu ra rõ ràng:** Nêu rõ mục đích tối ưu là hướng tới sự "ngắn gọn" và "dễ bảo trì" chứ không chỉ mơ hồ về tốc độ, đồng thời yêu cầu AI "giải thích lý do" giúp lập trình viên dễ dàng kiểm chứng (Verify).

**Lý do Prompt 1 chưa tốt:**
* Prompt 1 quá mơ hồ và chung chung khi chỉ yêu cầu "chạy nhanh hơn". Với một bài toán duyệt danh sách cơ bản, vòng lặp `for` truyền thống vốn đã có hiệu năng tiệm cận tối ưu về tốc độ phần cứng. Việc ra lệnh thiếu tường minh này dễ khiến AI hiểu lầm, dẫn đến việc sinh ra các đoạn code phức tạp không cần thiết (như chia luồng song song `parallelStream` khi danh sách quá nhỏ, gây phản tác dụng) hoặc phản hồi lan man không đúng trọng tâm.
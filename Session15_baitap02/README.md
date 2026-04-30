# Phần 1 - Phân tích logic sai

## Nguyên nhân câu lệnh UPDATE không hoạt động

Trong Spring Data JPA, annotation `@Query` mặc định được sử dụng cho các truy vấn SELECT.

Trong đoạn code:

```java
@Query("UPDATE Order o SET o.status = 'CANCELLED' WHERE o.id = :orderId")
void cancelFraudulentOrder(@Param("orderId") Long orderId);
```

Mặc dù câu lệnh JPQL là UPDATE, nhưng do thiếu annotation cần thiết nên Spring không nhận diện đây là truy vấn thay đổi dữ liệu.

---

## Sai sót 1: Thiếu annotation @Modifying

- `@Modifying` dùng để thông báo cho Spring rằng đây là truy vấn UPDATE hoặc DELETE
- Nếu không có annotation này:
    - Query vẫn chạy
    - Không có lỗi
    - Nhưng không thực thi thay đổi trên database

=> Đây là nguyên nhân chính khiến dữ liệu không bị cập nhật

---

## Sai sót 2: Thiếu @Transactional

- Các truy vấn thay đổi dữ liệu cần nằm trong transaction
- Nếu không có `@Transactional`:
    - Query có thể không được commit xuống database
    - Dữ liệu thực tế không thay đổi

---

## Kết luận

Câu lệnh UPDATE không hoạt động vì:

1. Thiếu `@Modifying` nên Spring không thực thi UPDATE
2. Thiếu `@Transactional` nên không đảm bảo commit dữ liệu

=> Dẫn đến tình trạng:
- Hệ thống báo "Hủy thành công"
- Nhưng dữ liệu trong database không thay đổi
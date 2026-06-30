# Bài 5: Khởi Tạo Workflow SRS Hoàn Chỉnh

## 1. Phân tích & Thiết kế

### Input

- UserID
- ProductID đang xem
- Lịch sử mua hàng của người dùng
- Danh sách sản phẩm trong hệ thống

### Output

- Danh sách sản phẩm gợi ý
- Mức độ phù hợp (Recommendation Score)

### Luồng xử lý (ASCII)

```text
Người dùng xem sản phẩm
          |
          v
Lấy ProductID hiện tại
          |
          v
Lấy lịch sử mua hàng của User
          |
          v
Phân tích sản phẩm liên quan
          |
          v
Tính điểm phù hợp
          |
          v
Sắp xếp theo điểm giảm dần
          |
          v
Hiển thị danh sách sản phẩm gợi ý
```

---

## 2. Workflow Prompt

```text
Vai trò:
Bạn là Senior Business Analyst và System Analyst.

Mục tiêu:
Từ yêu cầu thô của khách hàng, hãy xây dựng đầy đủ tài liệu SRS cho module AI Product Recommendation.

Ngữ cảnh:
Khách hàng yêu cầu:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Yêu cầu:
1. Viết Use Case Description.
2. Xây dựng Functional Requirements.
3. Mô tả Main Flow và Exception Flow.
4. Xác định Input và Output.
5. Xây dựng Data Dictionary sơ bộ.
6. Liệt kê Business Rules nếu cần.
7. Trình bày theo chuẩn tài liệu SRS.

Định dạng:
- Use Case Description
- Functional Requirements
- Main Flow
- Exception Flow
- Data Dictionary
- Business Rules
```

---

## 3. Minh chứng chạy thực tế (Text Log)

```text
User:
Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ.

AI:
Use Case Description
- Tên: AI Product Recommendation
- Actor: Người dùng
- Mục tiêu: Gợi ý sản phẩm phù hợp dựa trên lịch sử mua hàng.

Functional Requirements
- Hệ thống lấy ProductID hiện tại.
- Hệ thống lấy lịch sử mua hàng của người dùng.
- Phân tích các sản phẩm liên quan.
- Tính điểm phù hợp.
- Trả về danh sách sản phẩm gợi ý theo thứ tự giảm dần.

Main Flow
1. Người dùng mở trang chi tiết sản phẩm.
2. Hệ thống lấy ProductID.
3. Hệ thống phân tích lịch sử mua hàng.
4. Hệ thống tìm các sản phẩm liên quan.
5. Tính Recommendation Score.
6. Hiển thị danh sách sản phẩm gợi ý.

Exception Flow
- Người dùng chưa có lịch sử mua hàng: hiển thị sản phẩm bán chạy.
- Không tìm thấy sản phẩm liên quan: hiển thị sản phẩm cùng danh mục.

Data Dictionary
- UserID: Mã người dùng.
- ProductID: Mã sản phẩm.
- PurchaseHistory: Lịch sử mua hàng.
- RecommendationScore: Điểm đánh giá mức độ phù hợp.
- RecommendedProductList: Danh sách sản phẩm gợi ý.

Business Rules
- Chỉ gợi ý sản phẩm còn hàng.
- Không gợi ý sản phẩm người dùng đã mua gần đây.
- Sắp xếp kết quả theo Recommendation Score giảm dần.
```

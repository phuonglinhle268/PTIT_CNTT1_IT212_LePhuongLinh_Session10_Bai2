# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## 1. Prompt tối ưu

```text
# ROLE
Đóng vai trò Senior System Analyst với hơn 10 năm kinh nghiệm trong việc phân tích yêu cầu phần mềm 
và xây dựng tài liệu SRS cho các hệ thống thương mại điện tử có yêu cầu bảo mật cao.

# OBJECTIVE
Hãy xây dựng tài liệu Functional Requirements cho module Authentication (Đăng nhập) của dự án Shop AI. 
Tài liệu phải mô tả đầy đủ các yêu cầu chức năng, luồng xử lý nghiệp vụ và các trường hợp ngoại lệ theo chuẩn SRS.

# CONTEXT
Dự án: Shop AI
Module: Authentication - Login

Hệ thống sử dụng:
- JWT (JSON Web Token) để xác thực người dùng.
- RBAC (Role-Based Access Control) để phân quyền sau khi đăng nhập thành công.
- Người dùng đăng nhập bằng Username hoặc Email và Password.
- Password được mã hóa trước khi lưu trong cơ sở dữ liệu.
- Sau khi đăng nhập thành công hệ thống sinh Access Token và Refresh Token.
- Access Token được sử dụng để truy cập các API được cấp quyền.
- Refresh Token được sử dụng để cấp lại Access Token khi hết hạn.

Ngoài luồng đăng nhập thành công, tài liệu bắt buộc phải mô tả chi tiết cách hệ thống xử lý các trường hợp ngoại lệ sau:

1. Người dùng nhập sai mật khẩu quá 5 lần.
2. Token JWT hết hạn trong lúc phiên làm việc đang diễn ra.
3. Tài khoản người dùng ở trạng thái Inactive nhưng vẫn cố gắng đăng nhập.

# CONSTRAINTS
- Viết theo chuẩn Software Requirements Specification (SRS).
- Chỉ mô tả yêu cầu nghiệp vụ, không viết code.
- Mỗi Functional Requirement phải có:
  - Requirement ID
  - Requirement Name
  - Description
  - Actors
  - Preconditions
  - Main Flow
  - Alternative Flow (nếu có)
  - Exception Flow
  - Postconditions
- Đặc tả rõ phản hồi của hệ thống (System Response).
- Đặc tả rõ dữ liệu đầu vào và đầu ra.
- Không bỏ sót bất kỳ Edge Case nào.
- Đảm bảo các yêu cầu nhất quán với JWT và RBAC.

# OUTPUT FORMAT
Xuất kết quả dưới dạng tài liệu Markdown với các mục:

1. Module Overview
2. Functional Requirements
3. Business Rules
4. Exception Handling
5. Security Requirements
6. Assumptions
```

# 2. Functional Requirements do AI sinh ra

```text
# Functional Requirements – Authentication Module

## 1. Module Overview

Module Authentication chịu trách nhiệm xác thực người dùng, cấp phát JWT Token 
và phân quyền truy cập theo mô hình RBAC.

# FR-01 Đăng nhập hệ thống

## Requirement ID
FR-01

## Requirement Name
User Login

## Description

Cho phép người dùng đăng nhập bằng Username hoặc Email và Password để truy cập hệ thống.

## Actors

- Customer
- Administrator
- Staff

## Preconditions

- Người dùng đã được tạo tài khoản.
- Tài khoản chưa bị khóa.
- Người dùng chưa đăng nhập.

## Input

- Username hoặc Email
- Password

## Output

- Access Token
- Refresh Token
- Thông tin người dùng
- Danh sách Role

## Main Flow

1. Người dùng nhập Username/Email và Password.
2. Hệ thống kiểm tra dữ liệu đầu vào.
3. Hệ thống tìm tài khoản trong cơ sở dữ liệu.
4. Kiểm tra trạng thái tài khoản.
5. So sánh Password đã mã hóa.
6. Nếu hợp lệ:
   - Sinh Access Token.
   - Sinh Refresh Token.
   - Ghi log đăng nhập.
   - Trả thông tin người dùng cùng Token.

## Postconditions

- Người dùng được xác thực.
- Phiên đăng nhập được tạo.
- RBAC được áp dụng

# FR-02 Sai mật khẩu quá 5 lần

## Requirement ID

FR-02

## Requirement Name

Failed Login Handling

## Description

Hệ thống phải giới hạn số lần nhập sai mật khẩu nhằm chống tấn công Brute Force.

## Preconditions

- Tài khoản tồn tại.

## Main Flow

1. Người dùng nhập sai mật khẩu.
2. Hệ thống tăng bộ đếm số lần thất bại.
3. Khi số lần sai nhỏ hơn 5:
   - Trả thông báo sai mật khẩu.
4. Khi đạt 5 lần:
   - Khóa tài khoản tạm thời.
   - Ghi log bảo mật.
   - Không cho phép tiếp tục đăng nhập.
   - Thông báo người dùng liên hệ quản trị viên hoặc chờ hết thời gian khóa.

## Exception Flow

Nếu quản trị viên mở khóa tài khoản thì người dùng có thể đăng nhập lại.

## Postconditions

- Tài khoản được bảo vệ khỏi Brute Force Attack.

# FR-03 JWT Token Expired

## Requirement ID

FR-03

## Requirement Name

Expired JWT Handling

## Description

Hệ thống phải xử lý khi Access Token hết hạn trong quá trình sử dụng.

## Preconditions

- Người dùng đang đăng nhập.

## Main Flow

1. Người dùng gửi API kèm Access Token.
2. Hệ thống phát hiện Token hết hạn.
3. Nếu Refresh Token còn hiệu lực:
   - Sinh Access Token mới.
   - Trả Token mới.
4. Nếu Refresh Token cũng hết hạn:
   - Yêu cầu đăng nhập lại.

## Exception Flow

Nếu Token bị sửa đổi hoặc giả mạo:
- Từ chối yêu cầu.
- Trả HTTP 401 Unauthorized.
- Ghi Security Log.

## Postconditions

- Phiên làm việc được duy trì nếu Refresh Token hợp lệ.
- Ngược lại người dùng phải xác thực lại.

# FR-04 Đăng nhập tài khoản Inactive

## Requirement ID

FR-04

## Requirement Name

Inactive Account Login

## Description

Không cho phép tài khoản Inactive đăng nhập.

## Preconditions

- Tài khoản tồn tại.
- Trạng thái = Inactive.

## Main Flow

1. Người dùng nhập thông tin đăng nhập.
2. Hệ thống xác thực tài khoản.
3. Phát hiện trạng thái Inactive.
4. Từ chối đăng nhập.
5. Không sinh JWT.
6. Không tạo Session.
7. Trả thông báo: "Tài khoản đã bị khóa hoặc chưa được kích hoạt."

## Exception Flow

Nếu quản trị viên kích hoạt lại tài khoản thì người dùng có thể đăng nhập bình thường.

## Postconditions

- Không phát sinh Access Token.
- Không phát sinh Refresh Token

# Business Rules

- Password phải được mã hóa trước khi lưu.
- JWT phải chứa User ID và Role.
- RBAC kiểm tra quyền trên mọi API.
- Refresh Token chỉ được dùng để cấp lại Access Token.
- Mọi lần đăng nhập thất bại phải được ghi Security Log.

# Security Requirements

- Password Hashing.
- JWT Signature Validation.
- HTTPS bắt buộc.
- Token Expiration.
- Brute Force Protection.
- Audit Log.
- RBAC Authorization.
- Session Timeout.

# Assumptions

- Hệ thống có cơ sở dữ liệu người dùng.
- Đồng hồ hệ thống được đồng bộ.
- JWT sử dụng khóa bí mật hợp lệ.
- Người dùng có kết nối Internet ổn định.
- Refresh Token được lưu an toàn phía Client.
```
# Nhanh.vn SDK v3.0 - Examples

## Tổng quan

Thư mục này chứa các ví dụ sử dụng Nhanh.vn SDK v3.0, bao gồm OAuth flow hoàn chỉnh để lấy access token.

## Cài đặt

### 1. Cài đặt dependencies

```bash
cd examples
composer install
```

### 2. Cấu hình OAuth

Chỉnh sửa file `auth.json` với thông tin thực của bạn (từ Nhanh.vn Developer Console):

```json
{
    "appId": "YOUR_APP_ID",
    "secretKey": "YOUR_SECRET_KEY",
    "businessId": "YOUR_BUSINESS_ID",
    "returnLink": "https://YOUR_DOMAIN/callback.php",
    "service": "pos",
    "verifyCode": "YOUR_RANDOM_VERIFY_CODE_12_64_CHARS"
}
```

**Lưu ý quan trọng (theo tài liệu Nhanh.vn v3.0):**
- `returnLink` **BẮT BUỘC HTTPS** - phải là domain chạy HTTPS
- `verifyCode` **BẮT BUỘC** - random 12-64 ký tự [a-z][A-Z][0-9], lưu trong session/cookie để verify khi callback
- `service` - `pos` (POS/Vpage/WebApp) hoặc `ship` (Nhanh Ship)
- `returnLink` domain phải nằm trong danh sách Redirect URLs đã đăng ký trên app Nhanh.vn

## Chạy ứng dụng

### 1. Khởi động server (cần HTTPS cho OAuth)

```bash
# Sử dụng composer script
composer serve

# Hoặc sử dụng PHP built-in server (chỉ HTTP - dùng cho test local với domain https đã config)
php -S nhanh.localhost:8000 -t public
```

**Quan trọng:** Server phải chạy trên domain HTTPS đã đăng ký trong Nhanh.vn (ví dụ `https://nhanh.localhost`). Cần config SSL cho local domain.

### 2. Truy cập ứng dụng

Mở browser và truy cập: `https://nhanh.localhost:8000` (hoặc domain HTTPS đã config)

## Luồng hoạt động

### Bước 1: Khởi tạo
- Ứng dụng hiển thị thông tin server và cấu hình
- Hiển thị link OAuth để user click

### Bước 2: OAuth Authorization
- User click vào link OAuth (format v3.0: `https://nhanh.vn/oauth?appId=...&service=...&verifyCode=...&returnLink=...`)
- Browser mở trang đăng nhập Nhanh.vn
- User đăng nhập và authorize ứng dụng
- **Lưu ý:** Doanh nghiệp phải bật "Cho phép kết nối Open API" trong Cài đặt chung > Cài đặt Open API

### Bước 3: Callback
- Nhanh.vn redirect về callback URL kèm `accessCode` và `verifyCode`
- Ứng dụng verify `verifyCode` khớp với giá trị đã gửi
- Ứng dụng đổi `accessCode` lấy `access_token` (API v3.0: POST `https://pos.open.nhanh.vn/v3.0/app/getaccesstoken`)
- Lưu token vào file `tokens.json`

### Bước 4: Sử dụng SDK
- Access token được lưu và có thể sử dụng cho các API call tiếp theo
- Token v3.0 có hạn 1 năm, không có refresh token

## Cấu trúc file

```
examples/
├── auth.json              # Cấu hình OAuth
├── auth.json-example      # File mẫu cấu hình
├── composer.json          # Dependencies
├── README.md             # Hướng dẫn này
├── public/               # Web root
│   ├── index.php        # Trang chính
│   ├── callback.php     # OAuth callback handler
│   ├── get_products.php # Product search demo
│   ├── get_product_detail.php # Product detail demo
│   ├── get_categories.php # Categories demo
│   ├── get_products_with_logger.php # Logging demo
│   ├── add_product.php  # Product add demo
│   ├── add_product_images.php # Product external images demo
│   ├── search_customers.php # Customer search demo
│   └── add_customer.php # Customer add demo
├── src/                 # Source code
│   └── OAuthExample.php # Class chính xử lý OAuth
├── boot/                # Boot files
│   └── client.php       # Khởi tạo SDK client
├── tokens.json          # File lưu access token (tự động tạo)
└── vendor/              # Dependencies
```

## Tính năng

- ✅ Hiển thị thông tin server chi tiết
- ✅ Tạo OAuth URL v3.0 tự động (có service, verifyCode)
- ✅ Xử lý callback từ Nhanh.vn với verifyCode validation
- ✅ Đổi access_code lấy access_token (v3.0 API)
- ✅ Lưu token vào file JSON
- ✅ Validation cấu hình
- ✅ Error handling
- ✅ Console output đẹp với emoji
- ✅ Tích hợp với Nhanh.vn SDK v3.0

## Troubleshooting

### Lỗi "File cấu hình không tồn tại"
- Kiểm tra file `auth.json` có tồn tại không
- Đảm bảo đang chạy từ thư mục `examples`

### Lỗi "Thiếu trường bắt buộc"
- Kiểm tra tất cả fields trong `auth.json` (appId, secretKey, returnLink, service, verifyCode)
- Đảm bảo không có field nào để trống

### Lỗi CURL
- Kiểm tra extension curl có được enable không
- Kiểm tra kết nối internet

### Lỗi OAuth "Invalid appId or returnLink or service or verifyCode"
- **returnLink phải HTTPS** và khớp EXACT với Redirect URL trong Nhanh.vn console
- **verifyCode phải khớp** giữa lúc tạo OAuth URL và lúc callback
- **service phải đúng** (pos hoặc ship) theo cấu hình app
- Kiểm tra appId, secretKey đúng từ Nhanh.vn console
- Đảm bảo doanh nghiệp đã bật "Cho phép kết nối Open API"

### Lỗi "Verify code không khớp"
- verifyCode được tạo random, lưu session/cookie trước khi redirect
- Khi callback, Nhanh trả về verifyCode, phải so sánh khớp
- Nếu dùng built-in server test, cần đảm bảo session/cookie hoạt động

## Sử dụng trong code

```php
require_once 'vendor/autoload.php';

use Examples\OAuthExample;

$app = new OAuthExample();

// Khởi tạo SDK client với token đã lưu
$client = $app->initializeClient();

if ($client) {
    // Sử dụng SDK v3.0
    $products = $client->products()->search('iPhone');
    echo "Tìm thấy " . $products->count() . " sản phẩm\n";
} else {
    echo "Chưa có access token, vui lòng authorize trước\n";
}
```

## Ghi chú

- Access token được lưu trong file `tokens.json`
- Token v3.0 có hạn 1 năm từ thời điểm tạo
- Mỗi appId + businessId chỉ duy trì 1 accessToken v3.0 (token cũ hết hạn sau 15 phút khi tạo mới)
- Ứng dụng sử dụng PHP built-in server để demo (cần HTTPS cho production)
- Tất cả output hiển thị trên console
- Có thể mở rộng để thêm web interface

## Tham khảo

- [Nhanh.vn API Docs v3.0](https://developers.nhanh.group/app/access-token)
- [SDK Documentation](https://puleeno.github.io/nhanh-vn-sdk/)
# CaloLens Android APK & AAB Builder (TWA)

Repo đóng gói **Trusted Web Activity (TWA)** nhẹ, **không chứa bí mật hay dữ liệu cá nhân**, tự động build:
- **`CaloLens-v1.3.apk`** — cài thử trực tiếp lên điện thoại Android.
- **`CaloLens-v1.3.aab`** — gói Android App Bundle chuẩn nộp lên Google Play Console (CH Play).

Nguồn web HTTPS: https://calolens-v6.vercel.app

## Tải APK về máy
Vào mục **Releases** bên phải (hoặc mở https://github.com/endenko/calolens-android-apk/releases/latest) và tải `CaloLens-v1.3.apk`.

## Đăng lên CH Play
1. Đăng ký Google Play Console (**25 USD** một lần).
2. Sinh release keystore cố định của bạn (tuyệt đối không commit lên Git).
3. Cập nhật SHA-256 vào `https://calolens-v6.vercel.app/.well-known/assetlinks.json`.
4. Upload file `.aab` vào Closed testing (tài khoản cá nhân mới cần tối thiểu 12 tester × 14 ngày trước khi mở Production).

# Build APK release – NutriTrack AI

## 1. Tạo khóa ký (một lần, trưởng nhóm giữ)

```powershell
keytool -genkey -v -keystore D:\keys\nutritrack-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias nutritrack
```

Tạo file `nhom02-65ktpm/src/android/key.properties` (**không commit** – đã có trong `android/.gitignore`):

```properties
storePassword=<mật khẩu keystore>
keyPassword=<mật khẩu key>
keyAlias=nutritrack
storeFile=D:/keys/nutritrack-release.jks
```

Nếu không có `key.properties`, bản release sẽ tự ký bằng khóa debug (chỉ để thử).

## 2. Khai báo SHA của khóa release với Firebase

```powershell
keytool -list -v -keystore D:\keys\nutritrack-release.jks -alias nutritrack
```

Thêm SHA-1 và SHA-256 vào *Project settings → Android app* (để Google Sign-In hoạt động ở bản release),
rồi tải lại `google-services.json`.

## 3. App Check ở bản release

Bản release dùng **Play Integrity** (`lib/core/firebase/firebase_bootstrap.dart`).
Play Integrity chỉ xác thực được app **cài từ Google Play** (kể cả kênh *Internal testing*),
cần tài khoản Google Play Console và liên kết với dự án Firebase.

| Cách phát hành | Cách build | Ghi chú |
| --- | --- | --- |
| Qua Google Play (Internal testing) | `flutter build appbundle --release` | Đúng chuẩn Play Integrity; cần tài khoản Play Console |
| Cài APK trực tiếp lên máy demo | `flutter build apk --release --dart-define=APP_CHECK_DEBUG=true` | Dùng debug provider: chạy app, lấy debug token trong logcat, thêm vào *App Check → Manage debug tokens*. Chỉ dùng cho máy demo |

> Nhóm cần thống nhất chọn cách nào trước ngày demo (cách 1 tốn phí đăng ký Play Console).

## 4. Build và cài đặt

```powershell
cd nhom02-65ktpm/src
flutter clean
flutter pub get
flutter analyze
flutter test
flutter build apk --release
adb install -r build\app\outputs\flutter-apk\app-release.apk
```

APK nằm ở `build/app/outputs/flutter-apk/app-release.apk` (không commit APK lên Git).

## 5. Checklist trước demo

- [ ] Đăng nhập Email và Google trên bản release.
- [ ] Quét món, gọi món thông minh trả kết quả (App Check hợp lệ).
- [ ] Thông báo nhắc hiện đúng giờ trên máy thật.
- [ ] Chạy `tools/demo_data` cho tài khoản demo vào sáng ngày demo.
- [ ] Thử tắt mạng → thêm món → bật mạng → đồng bộ.

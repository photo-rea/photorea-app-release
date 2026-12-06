# Photorea — bản phát hành app kiosk

Repo này **chỉ chứa file APK** của app kiosk Photorea, đính kèm trong mục
[Releases](https://github.com/photo-rea/photorea-app-release/releases). Không có mã nguồn.

Admin Photorea đọc danh sách release của repo này mỗi giờ, hoặc ngay khi bấm **Quét ngay** ở trang **Phiên bản app**.
Các máy kiosk tải APK trực tiếp từ đây và tự cài khi đang ở màn chờ.

## Quy ước (bắt buộc)

Admin chỉ nhận release làm đúng các quy ước sau. Release sai quy ước bị bỏ qua (Admin ghi log, không báo lỗi trên giao diện).

| Mục | Quy ước | Ví dụ |
|---|---|---|
| Tag | `v<versionName>`, với `versionName` dạng `MAJOR.MINOR.PATCH` | `v0.2.0`, `v1.3.0` |
| `versionName` | MINOR và PATCH từ 0 đến 99; không hậu tố (`-rc1`, `-beta`…); mỗi release một bản khác nhau, bản sau lớn hơn bản trước | `0.2.0`, `0.2.1`, `1.0.0` |
| File đính kèm | đúng **một** file `.apk` | `photorea-0.2.0.apk` |
| Chữ ký APK | keystore release của Photorea | |
| Draft | bị bỏ qua | |
| Pre-release | không tự cài cho máy nào; chỉ cài cho máy được chọn riêng trong Admin | |

Chỉ cần ghi `versionName`. `versionCode` được tính tự động từ nó, ở cả app lẫn Admin, theo công thức
`MAJOR*10000 + MINOR*100 + PATCH` (`1.2.3` → `10203`), nên không phải nhập ở đâu.

`versionName` trong tag phải **trùng với `versionName` thật trong APK**. Nếu không trùng, máy sẽ từ chối cài.
Bản thử dùng ô **Set as a pre-release** của GitHub, không dùng hậu tố trong tên.

## Đăng một bản mới

1. **Build APK** từ repo mã nguồn của app: tăng `versionName`, rồi chạy `./gradlew :app:assembleRelease`
   (xem `README.md` của repo app). File ra ở `app/build/outputs/apk/release/app-release.apk`.
2. **Kiểm tra phiên bản trong APK** trước khi đăng:
   ```bash
   $ANDROID_HOME/build-tools/<phiên-bản>/aapt dump badging app-release.apk | head -1
   # package: name='com.pino.photobooth' versionCode='200' versionName='0.2.0' ...
   ```
3. **Đổi tên file** thành `photorea-<versionName>.apk`, ví dụ `photorea-0.2.0.apk`.
4. **Tạo release** trên GitHub: vào [Releases → Draft a new release](https://github.com/photo-rea/photorea-app-release/releases/new).
   - **Choose a tag**: gõ tag mới, ví dụ `v0.2.0` → *Create new tag on publish*. Target: `main`.
   - **Release title**: `0.2.0`.
   - **Description**: ghi chú thay đổi. Admin hiện nội dung này trong danh sách phiên bản.
   - Kéo thả file `.apk` vào ô *Attach binaries*. Chờ tải lên xong.
   - Muốn thử trên một máy trước: tick **Set as a pre-release**.
   - Bấm **Publish release**. Không để ở dạng draft: Admin bỏ qua draft.
5. **Báo Admin quét**: vào Admin → **Phiên bản app** → **Quét ngay**. Không bấm thì Admin tự quét trong vòng một giờ.

Làm bằng GitHub CLI thay cho bước 4:

```bash
gh release create v0.2.0 photorea-0.2.0.apk \
  --repo photo-rea/photorea-app-release --title "0.2.0" --notes "Ghi chú thay đổi"
# thêm --prerelease để thử trên một máy trước
```

## Máy chọn bản nào để cài

- Máy **chưa được chọn bản riêng** cài **bản mới nhất**: release không phải draft, không phải pre-release, phiên bản lớn nhất.
- Máy **được chọn bản riêng** (Admin → trang máy → tab **Phiên bản app** → **Cài phiên bản này**) cài đúng bản đó,
  kể cả pre-release hoặc bản cũ hơn (hạ cấp).
- Trước khi cài, máy kiểm tra:
  - sha256 của file khớp với giá trị GitHub tính cho file đính kèm;
  - đúng tên package `com.pino.photobooth` và đúng phiên bản;
  - cùng chữ ký với bản đang chạy.
- Máy cài ngay khi về màn chờ (Idle), không cài giữa phiên chụp của khách. Trong lúc cài, máy khoá màn hình với
  "Đang cập nhật phần mềm".
- Bản mới không khởi động được trong 5 phút thì máy tự cài lại bản cũ và không thử lại bản đó nữa. Admin bấm
  **Cài phiên bản này** lần nữa thì máy mới thử lại.

**Thử bản mới an toàn:** đăng dạng pre-release, chọn bản đó cho một máy, chờ máy cài và chạy ổn. Rồi đăng bản ổn định
với `versionName` mới để cả đội máy cập nhật.

## Những việc không được làm

- **Không sửa hoặc thay file APK** của một release đã đăng. Muốn sửa lỗi thì đăng bản mới với `versionName` lớn hơn.
- **Không dùng lại `versionName`** của một release đã có, kể cả release đã xóa.
- **Không xóa release đang có máy dùng.** Release bị xóa hiện "Không còn tải được" trong Admin, và máy đang được chọn bản đó
  sẽ quay về theo bản mới nhất.
- **Không đính kèm file nào khác ngoài APK** (keystore, mật khẩu, file cấu hình…). Repo này là public.

## Cài tay một máy (khi cần)

Tải file `.apk` ở mục Releases, rồi:

```bash
adb connect <ip-máy>:5555
adb install -r photorea-<versionName>.apk      # thêm -d nếu hạ xuống bản cũ hơn
```

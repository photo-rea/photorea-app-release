# Photorea — bản phát hành app kiosk

Repo này **chỉ chứa file APK** của app kiosk Photorea, đính kèm trong mục
[Releases](https://github.com/photo-rea/photorea-app-release/releases). Không có mã nguồn.

Admin Photorea đọc danh sách release của repo này mỗi giờ, hoặc ngay khi bấm **Quét ngay** ở trang **Phiên bản app**.
Các máy kiosk tải APK trực tiếp từ đây và tự cài khi đang ở màn chờ.

## Quy ước (bắt buộc)

Admin chỉ nhận release làm đúng các quy ước sau. Release sai quy ước bị bỏ qua (Admin ghi log, không báo lỗi trên giao diện).

| Mục | Quy ước | Ví dụ |
|---|---|---|
| Tag | `v<versionName>+<versionCode>` | `v0.2.0+2`, `v1.3.0-rc1+16` |
| File đính kèm | đúng **một** file `.apk` | `photorea-0.2.0-2.apk` |
| `versionCode` | số nguyên, mỗi release một số khác nhau, bản sau lớn hơn bản trước | `2`, `3`, `16` |
| Chữ ký APK | keystore release của Photorea | |
| Draft | bị bỏ qua | |
| Pre-release | không tự cài cho máy nào; chỉ cài cho máy được chọn riêng trong Admin | |

`versionName` và `versionCode` trong tag phải **trùng với giá trị thật trong APK**. Nếu `versionCode` không trùng, máy sẽ từ chối cài.

## Đăng một bản mới

1. **Build APK** từ repo mã nguồn của app: tăng `versionCode` / `versionName`, rồi chạy `./gradlew :app:assembleRelease`
   (xem `README.md` của repo app). File ra ở `app/build/outputs/apk/release/app-release.apk`.
2. **Kiểm tra phiên bản trong APK** trước khi đăng:
   ```bash
   $ANDROID_HOME/build-tools/<phiên-bản>/aapt dump badging app-release.apk | head -1
   # package: name='com.pino.photobooth' versionCode='2' versionName='0.2.0' ...
   ```
3. **Đổi tên file** thành `photorea-<versionName>-<versionCode>.apk`, ví dụ `photorea-0.2.0-2.apk`.
4. **Tạo release** trên GitHub: vào [Releases → Draft a new release](https://github.com/photo-rea/photorea-app-release/releases/new).
   - **Choose a tag**: gõ tag mới, ví dụ `v0.2.0+2` → *Create new tag on publish*. Target: `main`.
   - **Release title**: `0.2.0 (2)`.
   - **Description**: ghi chú thay đổi. Admin hiện nội dung này trong danh sách phiên bản.
   - Kéo thả file `.apk` vào ô *Attach binaries*. Chờ tải lên xong.
   - Muốn thử trên một máy trước: tick **Set as a pre-release**.
   - Bấm **Publish release**. Không để ở dạng draft: Admin bỏ qua draft.
5. **Báo Admin quét**: vào Admin → **Phiên bản app** → **Quét ngay**. Không bấm thì Admin tự quét trong vòng một giờ.

Làm bằng GitHub CLI thay cho bước 4:

```bash
gh release create "v0.2.0+2" photorea-0.2.0-2.apk \
  --repo photo-rea/photorea-app-release --title "0.2.0 (2)" --notes "Ghi chú thay đổi"
# thêm --prerelease để thử trên một máy trước
```

## Máy chọn bản nào để cài

- Máy **chưa được chọn bản riêng** cài **bản mới nhất**: release không phải draft, không phải pre-release, `versionCode` lớn nhất.
- Máy **được chọn bản riêng** (Admin → trang máy → tab **Phiên bản app** → **Cài phiên bản này**) cài đúng bản đó,
  kể cả pre-release hoặc bản cũ hơn (hạ cấp).
- Trước khi cài, máy kiểm tra:
  - sha256 của file khớp với giá trị GitHub tính cho file đính kèm;
  - đúng tên package `com.pino.photobooth` và đúng `versionCode`;
  - cùng chữ ký với bản đang chạy.
- Máy chỉ cài khi đang ở màn chờ (Idle) ít nhất 2 phút. Trong lúc cài, máy hiện màn "Đang cập nhật phần mềm".
- Bản mới không khởi động được trong 5 phút thì máy tự cài lại bản cũ và không thử lại bản đó nữa. Admin bấm
  **Cài phiên bản này** lần nữa thì máy mới thử lại.

**Thử bản mới an toàn:** đăng dạng pre-release, chọn bản đó cho một máy, chờ máy cài và chạy ổn. Rồi đăng bản ổn định
với `versionCode` mới để cả đội máy cập nhật.

## Những việc không được làm

- **Không sửa hoặc thay file APK** của một release đã đăng. Muốn sửa lỗi thì đăng bản mới với `versionCode` lớn hơn.
- **Không dùng lại `versionCode`** của một release đã có, kể cả release đã xóa.
- **Không xóa release đang có máy dùng.** Release bị xóa hiện "Không còn tải được" trong Admin, và máy đang được chọn bản đó
  sẽ quay về theo bản mới nhất.
- **Không đính kèm file nào khác ngoài APK** (keystore, mật khẩu, file cấu hình…). Repo này là public.

## Cài tay một máy (khi cần)

Tải file `.apk` ở mục Releases, rồi:

```bash
adb connect <ip-máy>:5555
adb install -r photorea-<versionName>-<versionCode>.apk      # thêm -d nếu hạ xuống bản cũ hơn
```

[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · **Tiếng Việt**

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — đồng hồ lật và hẹn giờ lấy nét cho Windows trên màn hình OLED đen tuyền">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Tải xuống cho Windows"></a>

</div>

<br>

Bạn muốn xem thời gian lớn và luôn tập trung — nhưng đồng hồ hệ thống rất nhỏ và các trang web đồng hồ chứa đầy quảng cáo. **Flipt** là một chiếc đồng hồ lật lớn trên màn hình đen tuyền cùng với bộ hẹn giờ lấy nét 25 phút. Không có trình cài đặt, không có mạng, không có sự lộn xộn.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Tính năng: đồng hồ lật, hẹn giờ lấy nét, OLED màu đen, toàn màn hình, tối thiểu, nhỏ xíu">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB , 0 phụ thuộc, hẹn giờ 25 phút">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Phím: F11 toàn màn hình, đồng hồ M hoặc hẹn giờ, bắt đầu và tạm dừng không gian, mũi tên ±5 phút, đặt lại R, H 12/24 giờ, T luôn ở trên cùng, Q thoát">

## Cài đặt

1. Tải xuống [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) và đặt nó vào một thư mục cố định, ví dụ: `%LOCALAPPDATA%\Flipt`.
2. Chạy nó. Ghim nó vào Bắt đầu hoặc thanh tác vụ nếu bạn muốn.

Yêu cầu Windows 10 hoặc 11: . NET Framework 4.8 được tích hợp sẵn.

> Windows SmartScreen có thể cảnh báo về nhà xuất bản không xác định vì tệp không được ký bằng chứng chỉ trả phí. Nhấp vào "Thông tin thêm → Vẫn chạy" hoặc tự xây dựng.

<details>
<summary><b>Cách xác minh exe được tạo từ mã này</b></summary>

Mọi bản phát hành đều được GitHub Actions xây dựng từ nguồn và GitHub ký tên vào nguồn gốc bản dựng:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Tổng kiểm tra SHA -256 xuất hiện bên cạnh exe trong mỗi bản phát hành (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Xây dựng từ nguồn

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Trình biên dịch C# đi kèm với Windows — không có gì để cài đặt.

| Tài liệu | Có gì bên trong |
|---|---|
| `Flipt.cs` | Cửa sổ, gạch lật, hẹn giờ, nút bấm |
| `flipt.ico` | Biểu tượng: lưới 3×3 chấm tạo thành chữ F |
| `app.manifest` | Chạy mà không có quyền quản trị viên |
| `tools/readme/` | Trình tạo hình ảnh README (`npm install && node build.mjs`) |

## Chính sách ký mã

Ký mã miễn phí được cung cấp bởi [SignPath.io](https://signpath.io), giấy chứng nhận bởi [Tổ chức SignPath](https://signpath.org).

- **Những gì được ký kết:** chỉ có quan chức `Flipt.exe` mà GitHub Actions xây dựng từ kho lưu trữ này khi `v*` thẻ được đẩy (xem `.github/workflows/release.yml`). Các bản dựng từ nhánh, nhánh hoặc máy cục bộ không bao giờ được ký.
- **Vai trò nhóm:** người cam kết, người đánh giá và người phê duyệt mọi yêu cầu ký kết — [@sailxx](https://github.com/sailxx). Cần có xác thực hai yếu tố cho tài khoản GitHub và SignPath.
- **Sự riêng tư:** chương trình này sẽ không chuyển bất kỳ thông tin nào đến các hệ thống nối mạng khác trừ khi được người dùng hoặc người cài đặt hoặc vận hành nó yêu cầu cụ thể.
- **Xác minh:** Ngoài chữ ký, mọi bản phát hành đều có tệp SHA -256 và chứng thực xuất xứ bản dựng GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Giấy phép

[MIT](LICENSE) © sailxx

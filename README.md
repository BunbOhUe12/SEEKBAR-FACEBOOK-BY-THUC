# Thanh Seek Tùy Chỉnh cho Facebook Stories

### 🌐 Ngôn ngữ: Tiếng Việt | [English](./docs/README.en.md)

Thêm **thanh seek kéo được** và **hiển thị thời gian** cho Facebook Stories.

> Script này có **2 cách sử dụng**:
>
> 1) Cài như **Tampermonkey userscript** (khuyến nghị, nhanh gọn)
> 2) Cài như **Chrome Extension** (dành cho người không dùng Tampermonkey)

<table>
  <tr>
    <td><a href="#tong-quan">Tổng quan</a></td>
  </tr>
  <tr>
    <td>&emsp;<a href="#cach-1-tampermonkey-userscript">Cách 1: Tampermonkey (Userscript)</a></td>
  </tr>
  <tr>
    <td>&emsp;<a href="#cach-2-chrome-extension">Cách 2: Chrome Extension</a></td>
  </tr>
  <tr>
    <td>&emsp;<a href="#xem-truoc">Xem trước</a></td>
  </tr>
  <tr>
    <td>&emsp;<a href="#cau-hoi-thuong-gap">Câu hỏi thường gặp</a></td>
  </tr>
  <tr>
    <td>&emsp;&emsp;<a href="#tai-sao-doi-khi-keo-seek-khong-hoat-dong">Tại sao đôi khi kéo seek không hoạt động?</a></td>
  </tr>
  <tr>
    <td>&emsp;&emsp;<a href="#facebook-doi-giao-dien-co-bi-hong-khong">Facebook đổi giao diện có bị hỏng không?</a></td>
  </tr>
</table>

## Tổng quan

Khi bạn xem Facebook Stories, script sẽ:

- **Ẩn thanh tiến trình gốc** của Facebook.
- Thêm **thanh seek tùy chỉnh** (có thể kéo để tua) và **hiển thị thời gian** (current/total).

## Cách 1: Tampermonkey (Userscript)

### Bước 1: Cài Tampermonkey

- Chrome: https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo  
- Edge: https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd

### Bước 2: Cài một lần nhấp (khuyến nghị)

Mở link:  
- **Install:** `userscript/custom_fb_stories_seekbar.user.js`  

Tampermonkey sẽ tự nhận và hiển thị màn hình cài đặt.

**Link cài :**
- https://github.com/BunbOhUe12

## Cách 2: Chrome Extension

### Cách cài (Load unpacked)

1. Tải repo về máy (Download ZIP) hoặc clone.
2. Mở `chrome://extensions`.
3. Bật **Chế độ dành cho nhà phát triển**.
4. Chọn **Load unpacked**.
5. Chọn thư mục `extension/` (nơi có `manifest.json`).


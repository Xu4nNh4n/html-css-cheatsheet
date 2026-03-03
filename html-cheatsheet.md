# 📋 HTML5 CHEAT SHEET — Từ Cơ Bản Đến Nâng Cao

> **Mục tiêu:** Ôn thi nhanh, tra cứu dễ — in ra A4 để học.

---

## 📑 Mục Lục

1. [Cấu trúc cơ bản](#1-cấu-trúc-cơ-bản)
2. [Thẻ văn bản](#2-thẻ-văn-bản)
3. [Liên kết & Hình ảnh](#3-liên-kết--hình-ảnh)
4. [Danh sách](#4-danh-sách)
5. [Bảng](#5-bảng-table)
6. [Form](#6-form-biểu-mẫu)
7. [Thẻ Semantic](#7-thẻ-semantic)
8. [Media](#8-media-audio--video)
9. [Thuộc tính phổ biến](#9-thuộc-tính-phổ-biến)
10. [Meta & Head](#10-meta--head)
11. [Thẻ khác](#11-thẻ-hữu-ích-khác)

---

## 1. Cấu Trúc Cơ Bản

```html
<!DOCTYPE html>           <!-- Khai báo HTML5 -->
<html lang="vi">           <!-- Thẻ gốc, lang = ngôn ngữ -->
<head>                     <!-- Phần cấu hình (không hiển thị) -->
    <meta charset="UTF-8">                <!-- Bảng mã (hỗ trợ tiếng Việt) -->
    <meta name="viewport"
     content="width=device-width,
     initial-scale=1.0">                  <!-- Responsive trên mobile -->
    <title>Tiêu đề tab</title>            <!-- Tiêu đề tab trình duyệt -->
    <link rel="stylesheet" href="style.css">  <!-- Liên kết CSS -->
</head>
<body>                     <!-- Phần nội dung hiển thị -->
    <!-- Nội dung ở đây -->
    <script src="app.js"></script>         <!-- JavaScript -->
</body>
</html>
```

| Thẻ               | Công dụng               | Ghi chú                 |
| ----------------- | ----------------------- | ----------------------- |
| `<!DOCTYPE html>` | Khai báo HTML5          | Luôn ở dòng 1           |
| `<html>`          | Thẻ gốc bao toàn trang  | Dùng `lang="vi"` cho TV |
| `<head>`          | Meta, title, CSS, font  | Không hiển thị          |
| `<body>`          | Nội dung cho người dùng | Mọi thứ nhìn thấy       |

---

## 2. Thẻ Văn Bản

### Heading (Tiêu đề h1–h6)

```html
<h1>Tiêu đề quan trọng nhất</h1>   <!-- Chỉ dùng 1 lần/trang (SEO) -->
<h2>Tiêu đề phụ</h2>               <!-- Chia section -->
<h3>Tiêu đề nhỏ hơn</h3>
<h4>...</h4> <h5>...</h5> <h6>...</h6>   <!-- h6 nhỏ nhất -->
```

> **Ghi nhớ:** `h1` duy nhất 1 cái/trang. Không nhảy cấp (h1 → h3).

### Đoạn văn & Inline

| Thẻ            | Cú pháp                               | Hiển thị                | Khi nào dùng          |
| -------------- | ------------------------------------- | ----------------------- | --------------------- |
| `<p>`          | `<p>Đoạn văn</p>`                     | Đoạn văn, tự xuống dòng | Nội dung chính        |
| `<br>`         | `Dòng 1<br>Dòng 2`                    | Xuống dòng              | Thơ, địa chỉ          |
| `<hr>`         | `<hr>`                                | Đường kẻ ngang          | Phân tách nội dung    |
| `<span>`       | `<span class="x">chữ</span>`          | Bọc inline              | Style 1 phần text     |
| `<strong>`     | `<strong>Đậm</strong>`                | **In đậm** + SEO        | Nhấn mạnh quan trọng  |
| `<em>`         | `<em>Nghiêng</em>`                    | *In nghiêng* + SEO      | Nhấn mạnh ngữ nghĩa   |
| `<b>`          | `<b>Đậm</b>`                          | **Đậm** (chỉ style)     | Đậm thuần hiển thị    |
| `<i>`          | `<i>Nghiêng</i>`                      | *Nghiêng* (chỉ style)   | Thuật ngữ, tên sách   |
| `<u>`          | `<u>Gạch chân</u>`                    | Gạch dưới               | Đánh dấu lỗi chính tả |
| `<s>`          | `<s>Gạch ngang</s>`                   | ~~Gạch ngang~~          | Giá cũ, hết hạn       |
| `<mark>`       | `<mark>Highlight</mark>`              | Tô sáng nền vàng        | Kết quả tìm kiếm      |
| `<small>`      | `<small>Nhỏ</small>`                  | Chữ nhỏ hơn             | Ghi chú, bản quyền    |
| `<sub>`        | `H<sub>2</sub>O`                      | Chỉ số dưới: H₂O        | Công thức hoá học     |
| `<sup>`        | `x<sup>2</sup>`                       | Chỉ số trên: x²         | Luỹ thừa, chú thích   |
| `<code>`       | `<code>var x</code>`                  | `Code inline`           | Mã nguồn ngắn         |
| `<pre>`        | `<pre>  giữ format  </pre>`           | Giữ khoảng trắng        | Code block            |
| `<blockquote>` | `<blockquote>Trích dẫn</blockquote>`  | Đoạn trích (thụt vào)   | Trích lời người khác  |
| `<abbr>`       | `<abbr title="HyperText">HTML</abbr>` | Hover hiện đầy đủ       | Từ viết tắt           |

> **strong vs b:** `<strong>` = nhấn mạnh ngữ nghĩa (SEO hiểu). `<b>` = chỉ đậm hiển thị.

---

## 3. Liên Kết & Hình Ảnh

### Thẻ `<a>` — Hyperlink

```html
<!-- Liên kết cơ bản -->
<a href="https://google.com">Google</a>

<!-- Mở tab mới (luôn thêm rel="noopener") -->
<a href="url" target="_blank" rel="noopener">Tab mới</a>

<!-- Nhảy đến section (anchor) -->
<a href="#section-id">Đến section</a>

<!-- Email / Điện thoại -->
<a href="mailto:abc@mail.com">Gửi email</a>
<a href="tel:+84123456789">Gọi điện</a>

<!-- Download file -->
<a href="file.pdf" download>Tải file</a>
```

| Thuộc tính | Giá trị                 | Công dụng                  |
| ---------- | ----------------------- | -------------------------- |
| `href`     | URL, #id, mailto:, tel: | Đích đến                   |
| `target`   | `_blank`, `_self`       | Cách mở (_blank = tab mới) |
| `rel`      | `noopener noreferrer`   | Bảo mật khi _blank         |
| `download` | (tên file)              | Tải thay vì mở             |

### Thẻ `<img>` — Hình ảnh

```html
<!-- Cơ bản -->
<img src="photo.jpg" alt="Mô tả ảnh">

<!-- Có kích thước (tránh layout shift) -->
<img src="photo.jpg" alt="Mô tả" width="300" height="200">

<!-- Lazy loading (tối ưu performance) -->
<img src="photo.jpg" alt="Mô tả" loading="lazy">

<!-- Ảnh + caption -->
<figure>
    <img src="photo.jpg" alt="Mô tả">
    <figcaption>Chú thích ảnh</figcaption>
</figure>
```

| Thuộc tính     | Công dụng                           | Ghi chú            |
| -------------- | ----------------------------------- | ------------------ |
| `src`          | Đường dẫn ảnh                       | **Bắt buộc**       |
| `alt`          | Mô tả khi lỗi (SEO + accessibility) | **Bắt buộc**       |
| `width/height` | Kích thước (px)                     | Tránh layout shift |
| `loading`      | `"lazy"` = tải khi cuộn đến         | Tối ưu performance |

---

## 4. Danh Sách

```html
<!-- Không thứ tự (• bullet) -->
<ul>
    <li>Mục 1</li>
    <li>Mục 2</li>
</ul>

<!-- Có thứ tự (1, 2, 3...) -->
<ol>
    <li>Bước 1</li>
    <li>Bước 2</li>
</ol>

<!-- Bắt đầu từ số 5, kiểu a/b/c -->
<ol start="5" type="a">
    <li>Mục e</li>
</ol>

<!-- Danh sách mô tả (thuật ngữ) -->
<dl>
    <dt>HTML</dt>
    <dd>Ngôn ngữ đánh dấu siêu văn bản</dd>
    <dt>CSS</dt>
    <dd>Ngôn ngữ tạo kiểu</dd>
</dl>

<!-- Lồng nhau -->
<ul>
    <li>Frontend
        <ul>
            <li>HTML</li>
            <li>CSS</li>
        </ul>
    </li>
</ul>
```

| Thẻ    | Công dụng                | Khi nào dùng           |
| ------ | ------------------------ | ---------------------- |
| `<ul>` | Danh sách không thứ tự   | Menu, tính năng        |
| `<ol>` | Danh sách có thứ tự      | Bước, xếp hạng         |
| `<li>` | Mục trong danh sách      | Bên trong ul/ol        |
| `<dl>` | Danh sách mô tả          | Thuật ngữ + định nghĩa |
| `<dt>` | Thuật ngữ (term)         | Trong `<dl>`           |
| `<dd>` | Định nghĩa (description) | Trong `<dl>`           |

---

## 5. Bảng (Table)

```html
<table>
    <thead>                 <!-- Header -->
        <tr>                <!-- Hàng (table row) -->
            <th>Tên</th>    <!-- Ô header (đậm) -->
            <th>Tuổi</th>
        </tr>
    </thead>
    <tbody>                 <!-- Body -->
        <tr>
            <td>An</td>     <!-- Ô dữ liệu -->
            <td>20</td>
        </tr>
    </tbody>
    <tfoot>                 <!-- Footer (tuỳ chọn) -->
        <tr>
            <td colspan="2">Tổng: 1</td>  <!-- Gộp 2 cột -->
        </tr>
    </tfoot>
</table>
```

| Thẻ/Thuộc tính | Công dụng      | Ghi chú                 |
| -------------- | -------------- | ----------------------- |
| `<table>`      | Container bảng | Bao bọc tất cả          |
| `<thead>`      | Nhóm header    | Semantic, SEO tốt       |
| `<tbody>`      | Nhóm dữ liệu   | Tách biệt header/data   |
| `<tfoot>`      | Nhóm footer    | Tổng kết                |
| `<tr>`         | Một hàng       | Table Row               |
| `<th>`         | Ô header (đậm) | Table Header            |
| `<td>`         | Ô dữ liệu      | Table Data              |
| `colspan="2"`  | Gộp 2 cột      | Trên `<td>` hoặc `<th>` |
| `rowspan="3"`  | Gộp 3 hàng     | Trên `<td>` hoặc `<th>` |

---

## 6. Form (Biểu Mẫu)

```html
<form action="/submit" method="POST">

    <!-- Text input + Label -->
    <label for="name">Họ tên:</label>
    <input type="text" id="name" name="name"
           placeholder="Nhập họ tên" required>

    <!-- Email (tự validate @) -->
    <input type="email" name="email" placeholder="abc@mail.com">

    <!-- Password -->
    <input type="password" name="pass" minlength="6">

    <!-- Textarea (nhiều dòng) -->
    <textarea name="msg" rows="4" cols="50"></textarea>

    <!-- Select dropdown -->
    <select name="city">
        <option value="">-- Chọn --</option>
        <option value="hn">Hà Nội</option>
        <option value="hcm">TP.HCM</option>
    </select>

    <!-- Radio (chọn 1) -->
    <input type="radio" name="gender" value="male" id="m">
    <label for="m">Nam</label>

    <!-- Checkbox (chọn nhiều) -->
    <input type="checkbox" name="agree" id="agree">
    <label for="agree">Đồng ý</label>

    <!-- Nút gửi -->
    <button type="submit">Gửi</button>
</form>
```

### Các type của `<input>`

| Type       | Hiển thị              | Dùng khi              |
| ---------- | --------------------- | --------------------- |
| `text`     | Ô nhập 1 dòng         | Họ tên, địa chỉ       |
| `password` | Ô ẩn ký tự            | Mật khẩu              |
| `email`    | Ô email (có validate) | Email                 |
| `number`   | Ô số + nút ±          | Tuổi, số lượng        |
| `tel`      | Ô điện thoại          | SĐT (mobile keyboard) |
| `url`      | Ô URL (validate)      | Website               |
| `date`     | Bộ chọn ngày          | Ngày sinh             |
| `time`     | Bộ chọn giờ           | Giờ hẹn               |
| `color`    | Bộ chọn màu           | Chọn màu              |
| `range`    | Thanh kéo slider      | Âm lượng, giá         |
| `file`     | Nút chọn file         | Upload                |
| `checkbox` | Ô tick ☑              | Chọn nhiều            |
| `radio`    | Nút tròn ◉            | Chọn 1                |
| `hidden`   | Ẩn                    | Gửi data ẩn (token)   |
| `submit`   | Nút gửi               | Submit form           |
| `reset`    | Nút xoá               | Reset form            |
| `search`   | Ô tìm kiếm (có ×)     | Thanh search          |

### Thuộc tính Form

| Thuộc tính            | Dùng cho          | Công dụng             |
| --------------------- | ----------------- | --------------------- |
| `action`              | form              | URL gửi dữ liệu       |
| `method`              | form              | GET (URL) / POST (ẩn) |
| `name`                | input/select      | Tên field khi gửi     |
| `value`               | input/option      | Giá trị mặc định/gửi  |
| `placeholder`         | input/textarea    | Text gợi ý (mờ)       |
| `required`            | input/select      | Bắt buộc điền         |
| `disabled`            | mọi thẻ           | Vô hiệu hoá           |
| `readonly`            | input/textarea    | Chỉ đọc               |
| `min/max`             | number/date/range | Giá trị min/max       |
| `minlength/maxlength` | text/password     | Độ dài ký tự          |
| `pattern`             | input             | Regex validate        |
| `autofocus`           | input             | Tự focus khi load     |
| `multiple`            | file/select       | Chọn nhiều            |

---

## 7. Thẻ Semantic

> Thẻ có ý nghĩa rõ ràng → trình duyệt & SEO hiểu cấu trúc. **Luôn ưu tiên dùng thay `<div>`!**

```html
<header>  Logo, navigation chính       </header>
<nav>     Menu điều hướng               </nav>
<main>    Nội dung chính (1 lần/trang)  </main>
<section> Phân đoạn nội dung            </section>
<article> Bài viết độc lập              </article>
<aside>   Sidebar, nội dung phụ         </aside>
<footer>  Chân trang, bản quyền        </footer>
```

```
┌──────────── <header> ────────────┐
│         Logo    <nav>            │
├──────────────────────────────────┤
│  ┌─ <main> ──────────┐ ┌──────┐ │
│  │ <section>          │ │      │ │
│  │  ┌─ <article> ──┐ │ │<aside│ │
│  │  │ Bài viết      │ │ │  >   │ │
│  │  └───────────────┘ │ │      │ │
│  └────────────────────┘ └──────┘ │
├──────────── <footer> ────────────┤
│         © 2024 Bản quyền        │
└──────────────────────────────────┘
```

| Thẻ         | Khi nào dùng             | Thay thế cho            |
| ----------- | ------------------------ | ----------------------- |
| `<header>`  | Đầu trang / đầu section  | `<div class="header">`  |
| `<nav>`     | Menu, breadcrumb         | `<div class="nav">`     |
| `<main>`    | Nội dung chính (1 lần)   | `<div class="main">`    |
| `<section>` | Nhóm cùng chủ đề         | `<div class="section">` |
| `<article>` | Bài viết, card (độc lập) | `<div class="post">`    |
| `<aside>`   | Sidebar, quảng cáo       | `<div class="sidebar">` |
| `<footer>`  | Chân trang, bản quyền    | `<div class="footer">`  |
| `<figure>`  | Ảnh/biểu đồ + caption    | `<div class="image">`   |
| `<details>` | Ẩn/hiện (accordion)      | JS toggle               |
| `<summary>` | Tiêu đề details          | Button toggle           |
| `<time>`    | Ngày giờ                 | `<span>`                |
| `<address>` | Thông tin liên hệ        | `<p>`                   |

### `<details>` — Accordion không cần JS

```html
<details>
    <summary>Click để xem thêm ▾</summary>
    <p>Nội dung ẩn, hiện khi click!</p>
</details>
```

---

## 8. Media (Audio & Video)

```html
<!-- Video (có controls + poster) -->
<video src="video.mp4" controls
       width="640" height="360"
       poster="thumb.jpg"
       autoplay muted loop>
    Trình duyệt không hỗ trợ.
</video>

<!-- Video nhiều nguồn (fallback) -->
<video controls>
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
</video>

<!-- Audio -->
<audio src="song.mp3" controls>
    Trình duyệt không hỗ trợ.
</audio>

<!-- Nhúng YouTube -->
<iframe src="https://youtube.com/embed/xxx"
        width="560" height="315"
        allowfullscreen></iframe>
```

| Thuộc tính | Dùng cho    | Công dụng              |
| ---------- | ----------- | ---------------------- |
| `controls` | video/audio | Hiện nút play/pause    |
| `autoplay` | video/audio | Tự phát (cần `muted`)  |
| `muted`    | video/audio | Tắt tiếng mặc định     |
| `loop`     | video/audio | Phát lại liên tục      |
| `poster`   | video       | Ảnh thumbnail          |
| `preload`  | video/audio | none / metadata / auto |

---

## 9. Thuộc Tính Phổ Biến

> Dùng được trên **mọi thẻ HTML** (Global Attributes).

| Thuộc tính        | Cú pháp                  | Công dụng                 | Ví dụ                                  |
| ----------------- | ------------------------ | ------------------------- | -------------------------------------- |
| `id`              | `id="main"`              | Định danh duy nhất        | CSS: `#main`, JS: `getElementById`     |
| `class`           | `class="btn lg"`         | Phân nhóm (nhiều phần tử) | CSS: `.btn`, nhiều class cách dấu cách |
| `style`           | `style="color:red"`      | CSS inline                | ⚠️ Không khuyến khích nhiều             |
| `title`           | `title="Tooltip"`        | Tooltip khi hover         | Giải thích ngắn                        |
| `hidden`          | `hidden`                 | Ẩn phần tử                | Giống display: none                    |
| `tabindex`        | `tabindex="1"`           | Thứ tự Tab                | Accessibility                          |
| `data-*`          | `data-id="42"`           | Data tuỳ chỉnh            | JS: `element.dataset.id`               |
| `contenteditable` | `contenteditable="true"` | Cho phép sửa nội dung     | Editor inline                          |
| `draggable`       | `draggable="true"`       | Cho phép kéo thả          | Drag & Drop                            |
| `lang`            | `lang="vi"`              | Ngôn ngữ                  | SEO, đọc màn hình                      |
| `role`            | `role="button"`          | Vai trò ARIA              | Accessibility                          |

---

## 10. Meta & Head

```html
<!-- Cơ bản -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Mô tả trang cho SEO">
<meta name="keywords" content="html, css, cheatsheet">
<meta name="author" content="Tên bạn">

<!-- Open Graph (Facebook, Zalo share) -->
<meta property="og:title" content="Tiêu đề">
<meta property="og:description" content="Mô tả">
<meta property="og:image" content="thumb.jpg">

<!-- Favicon -->
<link rel="icon" href="favicon.ico">

<!-- CSS & Font -->
<link rel="stylesheet" href="style.css">

<!-- JavaScript -->
<script src="app.js" defer></script>
```

| Thẻ/Thuộc tính    | Công dụng                           |
| ----------------- | ----------------------------------- |
| `<title>`         | Tiêu đề tab (SEO quan trọng)        |
| `charset="UTF-8"` | Hỗ trợ tiếng Việt & Unicode         |
| `viewport`        | Responsive mobile                   |
| `description`     | Mô tả trên Google Search            |
| `og:*`            | Preview khi share Facebook/Zalo     |
| `defer`           | Script chạy sau khi HTML parse xong |
| `async`           | Script tải song song, chạy ngay     |

---

## 11. Thẻ Hữu Ích Khác

| Thẻ          | Cú pháp                           | Công dụng                  |
| ------------ | --------------------------------- | -------------------------- |
| `<div>`      | `<div class="box">...</div>`      | Container block            |
| `<span>`     | `<span>text</span>`               | Container inline           |
| `<iframe>`   | `<iframe src="url"></iframe>`     | Nhúng trang (YouTube, Map) |
| `<canvas>`   | `<canvas id="c"></canvas>`        | Vẽ 2D/3D bằng JS           |
| `<svg>`      | `<svg>...</svg>`                  | Đồ hoạ vector              |
| `<template>` | `<template>...</template>`        | HTML ẩn, clone bằng JS     |
| `<noscript>` | `<noscript>Bật JS</noscript>`     | Hiện khi JS tắt            |
| `<progress>` | `<progress value="70" max="100">` | Thanh tiến trình           |
| `<meter>`    | `<meter value="0.7">`             | Đo lường (pin, dung lượng) |
| `<dialog>`   | `<dialog open>Popup</dialog>`     | Modal native               |
| `<wbr>`      | `super<wbr>long`                  | Gợi ý vị trí ngắt dòng     |

---

## 🎯 Tóm Tắt Nhanh

| Muốn làm gì?        | Dùng cái gì?                               |
| ------------------- | ------------------------------------------ |
| Tiêu đề trang       | `<h1>` (1 lần), `<h2>`–`<h6>`              |
| Đoạn văn            | `<p>`                                      |
| In đậm (SEO)        | `<strong>`                                 |
| In nghiêng (SEO)    | `<em>`                                     |
| Liên kết            | `<a href="url">`                           |
| Hình ảnh            | `<img src="" alt="">`                      |
| Danh sách           | `<ul>/<ol>` + `<li>`                       |
| Bảng dữ liệu        | `<table>` + `<tr>/<th>/<td>`               |
| Form nhập liệu      | `<form>` + `<input>/<select>/<textarea>`   |
| Bố cục rõ ràng      | `<header>/<nav>/<main>/<section>/<footer>` |
| Video/Audio         | `<video controls>` / `<audio controls>`    |
| Ẩn/hiện (accordion) | `<details>` + `<summary>`                  |

---

> 📝 **Xem demo trực quan:** Mở `html-cheatsheet.html` trong trình duyệt.

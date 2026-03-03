# 📘 CSS CHEAT SHEET — Từ Cơ Bản Đến Nâng Cao

> **Mục tiêu:** Ôn thi nhanh, tra cứu dễ — in ra A4 để học.

---

## 📑 Mục Lục

1. [Cách chèn CSS](#1-cách-chèn-css)
2. [Selector](#2-selector)
3. [Màu sắc & Đơn vị](#3-màu-sắc--đơn-vị)
4. [Box Model](#4-box-model)
5. [Text & Font](#5-text--font)
6. [Display & Position](#6-display--position)
7. [Flexbox](#7-flexbox)
8. [Grid](#8-grid)
9. [Transition](#9-transition)
10. [Transform](#10-transform)
11. [Animation](#11-animation)
12. [Responsive](#12-responsive-media-query)

---
 
## 1. Cách Chèn CSS

### Inline CSS — Viết trực tiếp trên thẻ

```html
<p style="color: red; font-size: 20px;">Chữ đỏ</p>
```

> **Dùng khi:** Cần override nhanh 1 phần tử duy nhất. ⚠️ Không khuyến khích dùng nhiều.

### Internal CSS — Viết trong `<style>` ở `<head>`

```html
<head>
  <style>
    p { color: blue; }
  </style>
</head>
```

> **Dùng khi:** Trang đơn lẻ, không cần tái sử dụng CSS.

### External CSS — File `.css` riêng (✅ khuyến khích)

```html
<link rel="stylesheet" href="style.css">
```

```css
/* style.css */
p { color: green; }
```

> **Dùng khi:** Mọi dự án thực tế. Tách biệt HTML & CSS, dễ bảo trì.

### 🔑 Thứ tự ưu tiên (Specificity)

```
Inline style > ID (#) > Class (.) > Element (tag)
!important > tất cả (tránh lạm dụng!)
```

---

## 2. Selector

| Selector            | Cú pháp  | Ví dụ                    | Chọn cái gì                         |
| ------------------- | -------- | ------------------------ | ----------------------------------- |
| **Element**         | `tag`    | `p { }`                  | Tất cả thẻ `<p>`                    |
| **Class**           | `.tên`   | `.btn { }`               | Phần tử có `class="btn"`            |
| **ID**              | `#tên`   | `#header { }`            | Phần tử có `id="header"` (duy nhất) |
| **Universal**       | `*`      | `* { }`                  | Tất cả phần tử                      |
| **Group**           | `A, B`   | `h1, h2 { }`             | Cả `h1` và `h2`                     |
| **Descendant**      | `A B`    | `.box p { }`             | `<p>` bên trong `.box`              |
| **Child**           | `A > B`  | `.box > p { }`           | `<p>` là con trực tiếp của `.box`   |
| **Adjacent**        | `A + B`  | `h2 + p { }`             | `<p>` ngay sau `h2`                 |
| **General Sibling** | `A ~ B`  | `h2 ~ p { }`             | Mọi `<p>` cùng cấp sau `h2`         |
| **Attribute**       | `[attr]` | `input[type="text"] { }` | Input có type="text"                |

### Pseudo-class (Trạng thái)

```css
a:hover   { color: red; }       /* Khi rê chuột */
a:active  { color: blue; }      /* Khi đang click */
input:focus { border: 2px solid blue; }  /* Khi đang nhập */
li:first-child { font-weight: bold; }    /* Con đầu tiên */
li:nth-child(odd) { background: #eee; }  /* Lẻ: 1,3,5... */
li:not(.active) { opacity: 0.5; }        /* Tất cả TRỪ .active */
```

### Pseudo-element (Nội dung ảo)

```css
p::before { content: "👉 "; }     /* Chèn trước nội dung */
p::after  { content: " ✓"; }      /* Chèn sau nội dung */
p::first-line { font-weight: bold; }  /* Dòng đầu tiên */
p::selection { background: yellow; }   /* Khi bôi đen text */
```

---

## 3. Màu Sắc & Đơn Vị

### Màu sắc

```css
color: red;                          /* Tên màu */
color: #ff6b6b;                      /* HEX */
color: rgb(255, 107, 107);           /* RGB */
color: rgba(255, 107, 107, 0.5);     /* RGBA (có alpha) */
color: hsl(0, 80%, 70%);             /* HSL */
background: linear-gradient(135deg, #667eea, #764ba2);  /* Gradient */
```

### Đơn vị

| Đơn vị | Loại      | Giải thích                                  | Ví dụ               |
| ------ | --------- | ------------------------------------------- | ------------------- |
| `px`   | Tuyệt đối | Pixel cố định                               | `font-size: 16px`   |
| `%`    | Tương đối | % so với phần tử cha                        | `width: 50%`        |
| `em`   | Tương đối | Nhân với font-size cha                      | `1.5em` = 1.5 × cha |
| `rem`  | Tương đối | Nhân với font-size `<html>` (mặc định 16px) | `2rem` = 32px       |
| `vw`   | Viewport  | % chiều rộng màn hình                       | `100vw` = full rộng |
| `vh`   | Viewport  | % chiều cao màn hình                        | `100vh` = full cao  |
| `fr`   | Grid      | Phần tỷ lệ trong Grid                       | `1fr 2fr` = 1:2     |

> **Mẹo:** Dùng `rem` cho font, `%` hoặc `vw` cho layout responsive.

---

## 4. Box Model

Mọi phần tử = **Content → Padding → Border → Margin**

```
┌─────────────── Margin ───────────────┐
│  ┌─────────── Border ────────────┐   │
│  │  ┌──────── Padding ───────┐   │   │
│  │  │  ┌──── Content ────┐   │   │   │
│  │  │  │                 │   │   │   │
│  │  │  └─────────────────┘   │   │   │
│  │  └────────────────────────┘   │   │
│  └───────────────────────────────┘   │
└──────────────────────────────────────┘
```

```css
/* ⭐ LUÔN DÙNG border-box */
* { box-sizing: border-box; }

.box {
    width: 300px;          /* Tổng width = 300px (bao gồm padding + border) */
    padding: 20px;         /* Đệm bên trong */
    border: 2px solid #333; /* Viền */
    margin: 10px;          /* Cách phần tử khác */
}

/* Viết tắt: trên phải dưới trái */
margin: 10px 20px 10px 20px;
margin: 10px 20px;       /* Trên-dưới: 10px, Trái-phải: 20px */
margin: 10px;            /* Tất cả 4 phía */
margin: 0 auto;          /* ⭐ Căn giữa block theo chiều ngang */
```

> **Ghi nhớ:** `border-box` = width bao gồm padding + border → dễ tính kích thước hơn.

---

## 5. Text & Font

```css
/* Font */
font-family: 'Inter', Arial, sans-serif;  /* Font chính, fallback */
font-size: 1.2rem;                         /* Cỡ chữ */
font-weight: bold;        /* normal(400) | bold(700) | 100-900 */
font-style: italic;       /* normal | italic */

/* Text */
text-align: center;       /* left | center | right | justify */
text-decoration: none;    /* none | underline | line-through */
text-transform: uppercase; /* none | uppercase | lowercase | capitalize */
line-height: 1.6;         /* Chiều cao dòng (1.6 × font-size) */
letter-spacing: 2px;      /* Khoảng cách giữa chữ cái */
word-spacing: 5px;        /* Khoảng cách giữa từ */
text-shadow: 2px 2px 4px rgba(0,0,0,0.3); /* x y blur màu */

/* Cắt text dài */
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;   /* Hiện ... khi text dài */
```

> **Mẹo:** `line-height: 1.5–1.8` cho đoạn văn dễ đọc. Dùng `rem` cho `font-size` để responsive.

---

## 6. Display & Position

### Display

```css
display: block;         /* Chiếm trọn 1 dòng (div, p, h1) */
display: inline;        /* Chỉ bằng nội dung, không set width/height (span, a) */
display: inline-block;  /* Cùng hàng + set được width/height */
display: flex;          /* ⭐ Bật Flexbox */
display: grid;          /* ⭐ Bật Grid */
display: none;          /* Ẩn hoàn toàn (không chiếm chỗ) */
```

### Position

| Giá trị    | Cách hoạt động                                       | Dùng khi               |
| ---------- | ---------------------------------------------------- | ---------------------- |
| `static`   | Mặc định, theo luồng thường                          | —                      |
| `relative` | Dời so với **chính nó**, vẫn chiếm chỗ gốc           | Làm cha cho `absolute` |
| `absolute` | Dời so với **cha có position ≠ static**, thoát luồng | Đặt badge, tooltip     |
| `fixed`    | Cố định trên viewport, không di chuyển khi cuộn      | Navbar cố định         |
| `sticky`   | `relative` + `fixed` khi cuộn đến vị trí             | Header dính            |

```css
/* Ví dụ: Badge góc phải */
.parent { position: relative; }
.badge  { position: absolute; top: 0; right: 0; }

/* Navbar cố định */
.navbar { position: fixed; top: 0; left: 0; width: 100%; z-index: 999; }

/* Header dính */
.header { position: sticky; top: 0; }
```

> **z-index:** Số càng lớn = càng ở trên. Chỉ hoạt động khi `position ≠ static`.

---

## 7. Flexbox

> **Một chiều** — sắp xếp theo hàng HOẶC cột.

### Container (cha)

```css
.container {
    display: flex;
    flex-direction: row;          /* row | column | row-reverse | column-reverse */
    justify-content: center;      /* ⭐ Căn theo TRỤC CHÍNH */
    align-items: center;          /* ⭐ Căn theo TRỤC PHỤ */
    flex-wrap: wrap;              /* wrap | nowrap */
    gap: 12px;                    /* Khoảng cách giữa items */
}
```

### `justify-content` (trục chính)

```
flex-start:    |■ ■ ■         |
center:        |     ■ ■ ■    |
flex-end:      |         ■ ■ ■|
space-between: |■    ■    ■   |
space-evenly:  |  ■   ■   ■  |
```

### `align-items` (trục phụ)

```
flex-start: ■ ■ ■   (dính trên)
center:     ■ ■ ■   (giữa)
flex-end:   ■ ■ ■   (dính dưới)
stretch:    █ █ █   (kéo full chiều cao)
```

### Item (con)

```css
.item {
    flex: 1;           /* Chia đều không gian (flex: 2 = gấp đôi) */
    flex-grow: 1;      /* Giãn ra */
    flex-shrink: 0;    /* Không co lại */
    flex-basis: 200px; /* Kích thước mặc định */
    align-self: center; /* Tự căn riêng */
    order: -1;         /* Thứ tự hiển thị */
}
```

> **Mẹo căn giữa hoàn hảo:** `display: flex; justify-content: center; align-items: center;`

---

## 8. Grid

> **Hai chiều** — sắp xếp theo hàng VÀ cột.

### Container

```css
.grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;  /* 3 cột đều nhau */
    grid-template-columns: repeat(3, 1fr); /* Viết gọn */
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); /* ⭐ Responsive */
    grid-template-rows: 100px auto;       /* Hàng 1: 100px, hàng 2: tự động */
    gap: 16px;                             /* Khoảng cách */
}
```

### Item

```css
.item {
    grid-column: span 2;       /* Chiếm 2 cột */
    grid-column: 1 / 3;        /* Từ cột 1 đến cột 3 */
    grid-row: span 2;          /* Chiếm 2 hàng */
    grid-area: 1 / 1 / 3 / 3;  /* row-start / col-start / row-end / col-end */
}
```

### Grid Template Areas (đặt tên vùng)

```css
.layout {
    display: grid;
    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
    grid-template-columns: 200px 1fr;
}
.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }
```

> **Dùng Grid khi:** Layout 2 chiều phức tạp. **Dùng Flex khi:** Sắp xếp 1 chiều đơn giản.

---

## 9. Transition

> Tạo hiệu ứng **mượt** khi thuộc tính CSS thay đổi (hover, focus...).

```css
/* Cú pháp đầy đủ */
transition-property: background, transform;    /* Thuộc tính */
transition-duration: 0.3s;                     /* Thời gian */
transition-timing-function: ease;              /* Tốc độ */
transition-delay: 0.1s;                        /* Độ trễ */

/* ⭐ Viết tắt */
transition: all 0.3s ease;
transition: background 0.3s ease, transform 0.5s ease-in-out;
```

### Timing Functions

| Hàm                         | Mô tả                          |
| --------------------------- | ------------------------------ |
| `ease`                      | Chậm → nhanh → chậm (mặc định) |
| `linear`                    | Tốc độ đều                     |
| `ease-in`                   | Bắt đầu chậm                   |
| `ease-out`                  | Kết thúc chậm                  |
| `ease-in-out`               | Chậm hai đầu                   |
| `cubic-bezier(x1,y1,x2,y2)` | Tuỳ chỉnh                      |

```css
/* Ví dụ: Button hover mượt */
.btn {
    background: #333;
    transition: background 0.3s ease, transform 0.3s ease;
}
.btn:hover {
    background: #e91e63;
    transform: scale(1.05);
}
```

---

## 10. Transform

> **Biến đổi hình dạng** — không ảnh hưởng layout xung quanh.

```css
transform: translateX(50px);        /* Di chuyển ngang */
transform: translateY(-20px);       /* Di chuyển dọc */
transform: translate(50px, -20px);  /* Cả hai */
transform: scale(1.5);             /* Phóng to 150% */
transform: rotate(45deg);          /* Xoay 45° */
transform: skewX(10deg);           /* Nghiêng */

/* Kết hợp nhiều transform */
transform: scale(1.1) rotate(5deg) translateY(-10px);

/* Gốc xoay/scale */
transform-origin: center center;   /* top left, 50% 50%, etc. */
```

> **Dùng khi:** Hover effects, animation, di chuyển phần tử mà không làm layout nhảy.

---

## 11. Animation

> Animation tự chạy (không cần hover). Dùng **@keyframes** khai báo.

```css
/* Bước 1: Khai báo @keyframes */
@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50%      { transform: translateY(-30px); }
}

/* Bước 2: Gán cho phần tử */
.ball {
    animation: bounce 1s ease infinite alternate;
    /* tên | thời gian | timing | lặp | hướng */
}
```

### Thuộc tính Animation

| Thuộc tính                  | Giá trị                    | Giải thích          |
| --------------------------- | -------------------------- | ------------------- |
| `animation-name`            | tên keyframes              | Tên animation       |
| `animation-duration`        | 1s, 500ms                  | Thời gian 1 lần     |
| `animation-timing-function` | ease, linear               | Tốc độ              |
| `animation-delay`           | 0.5s                       | Chờ trước khi chạy  |
| `animation-iteration-count` | 3, infinite                | Số lần lặp          |
| `animation-direction`       | normal, reverse, alternate | Hướng chạy          |
| `animation-fill-mode`       | forwards, backwards        | Giữ trạng thái cuối |

```css
/* Fade in */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
}
.element { animation: fadeIn 0.6s ease forwards; }
```

---

## 12. Responsive (Media Query)

> Thay đổi CSS dựa trên **kích thước màn hình**.

```css
/* Mobile First: CSS mặc định cho mobile, thêm cho lớn hơn */
.container { flex-direction: column; }

@media (min-width: 768px) {   /* Tablet trở lên */
    .container { flex-direction: row; }
}

@media (min-width: 1024px) {  /* Desktop trở lên */
    .container { max-width: 1200px; }
}
```

### Breakpoints phổ biến

| Tên      | Kích thước | Dùng cho           |
| -------- | ---------- | ------------------ |
| Mobile   | `< 576px`  | Điện thoại nhỏ     |
| Mobile L | `≥ 576px`  | Điện thoại lớn     |
| Tablet   | `≥ 768px`  | iPad dọc           |
| Desktop  | `≥ 1024px` | Laptop, iPad ngang |
| Large    | `≥ 1200px` | Desktop lớn        |

### Các kỹ thuật Responsive khác

```css
/* Ảnh responsive */
img { max-width: 100%; height: auto; }

/* Grid tự responsive */
grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));

/* Ẩn trên mobile */
@media (max-width: 768px) {
    .sidebar { display: none; }
}

/* Meta viewport (BẮT BUỘC trong HTML) */
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## 🎯 Tóm Tắt Nhanh

| Muốn làm gì?        | Dùng cái gì?                                                      |
| ------------------- | ----------------------------------------------------------------- |
| Căn giữa hoàn hảo   | `display: flex; justify-content: center; align-items: center;`    |
| Layout 1 chiều      | Flexbox                                                           |
| Layout 2 chiều      | Grid                                                              |
| Navbar cố định      | `position: fixed; top: 0;`                                        |
| Header dính         | `position: sticky; top: 0;`                                       |
| Hiệu ứng hover mượt | `transition: all 0.3s ease;`                                      |
| Animation tự chạy   | `@keyframes` + `animation`                                        |
| Responsive mobile   | `@media (max-width: 768px) { }`                                   |
| Ẩn phần tử          | `display: none;` (mất chỗ) hoặc `visibility: hidden;` (giữ chỗ)   |
| Cắt text dài        | `text-overflow: ellipsis; overflow: hidden; white-space: nowrap;` |

---

> 📝 **File tham khảo kèm theo:** Mở `css-demo.html` để xem demo trực quan từng phần.

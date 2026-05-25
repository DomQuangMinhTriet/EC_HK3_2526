# Layout website with CSS

## 1 - CSS - Format Selector name

1. CSS - Element -> HTML Tag
2. CSS - ID -> 
3. CSS - Class
4. CSS - Element.Class 
5. CSS - Grouping
6. CSS - Contextual 
7. CSS - Pseudo

## 2 - Responsive 
1. Screen size: Mobile, Tablet, Desktop (size < FullHD>), Large Screen.

Dưới đây là tài liệu chi tiết về 7 loại bộ chọn CSS, được trình bày chuẩn Markdown với cấu trúc phân cấp, bảng tóm tắt và các khối mã (code blocks) để bạn dễ dàng lưu trữ, sao chép và tra cứu.

# Hướng Dẫn Chi Tiết Về Các Bộ Chọn CSS (CSS Selectors)

CSS Selectors là công cụ giúp trình duyệt xác định chính xác phần tử HTML nào trên trang web sẽ được áp dụng các định dạng (màu sắc, kích thước, bố cục,...).

### Bảng Tóm Tắt Nhanh

| Loại Bộ Chọn | Cú Pháp Cơ Bản | Chức Năng Chính | Ví Dụ Nhanh |
| --- | --- | --- | --- |
| **1. Element** | `tenthe` | Chọn tất cả các thẻ HTML cùng loại. | `p { color: red; }` |
| **2. ID** | `#ten-id` | Chọn một phần tử duy nhất có ID tương ứng. | `#header { margin: 0; }` |
| **3. Class** | `.ten-class` | Chọn nhiều phần tử có chung một Class. | `.btn { border: none; }` |
| **4. Element.Class** | `tenthe.ten-class` | Chọn thẻ HTML cụ thể mang Class tương ứng. | `h1.title { size: 24px; }` |
| **5. Grouping** | `selector1, selectorN` | Gộp nhiều bộ chọn dùng chung một định dạng. | `h1, h2 { color: blue; }` |
| **6. Contextual** | `cha con` | Chọn phần tử nằm bên trong một phần tử khác. | `div p { color: gray; }` |
| **7. Pseudo** | `:trang-thai` | Chọn theo trạng thái hoặc một phần của phần tử. | `a:hover { color: red; }` |

---

## 1. CSS - Element (Bộ chọn theo Thẻ HTML)

**Khái niệm:**
Đây là cách cơ bản nhất. Bạn gọi trực tiếp tên của thẻ HTML (ví dụ: `p`, `h1`, `div`, `a`...) để áp dụng kiểu dáng cho **tất cả** các thẻ đó có mặt trên trang web.

**Ví dụ:**

```css
/* Tất cả các đoạn văn bản (thẻ <p>) sẽ có chữ màu xanh và cỡ chữ 16px */
p {
  color: blue;
  font-size: 16px;
}

```

---

## 2. CSS - ID (Bộ chọn theo ID)

**Khái niệm:**
ID dùng để nhắm đến một phần tử **duy nhất** và **cụ thể** trên trang. Trong một trang HTML, mỗi giá trị `id` chỉ được xuất hiện một lần. Trong CSS, bạn sử dụng dấu thăng (`#`) trước tên ID.

**Ví dụ:**

```html
<div id="header-chinh">Đây là tiêu đề</div>

```

```css
/* Chỉ áp dụng cho phần tử duy nhất có id là "header-chinh" */
#header-chinh {
  background-color: black;
  color: white;
}

```

---

## 3. CSS - Class (Bộ chọn theo Lớp)

**Khái niệm:**
Khác với ID, Class (Lớp) có thể được sử dụng lại cho **nhiều phần tử khác nhau** trên cùng một trang. Đây là bộ chọn được sử dụng phổ biến nhất vì tính linh hoạt. Trong CSS, bạn sử dụng dấu chấm (`.`) trước tên Class.

**Ví dụ:**

```html
<p class="thong-bao-loi">Lỗi nhập mật khẩu!</p>
<span class="thong-bao-loi">Sai định dạng email!</span>

```

```css
/* Áp dụng cho mọi phần tử (bất kể thẻ gì) có class là "thong-bao-loi" */
.thong-bao-loi {
  color: red;
  font-weight: bold;
}

```

---

## 4. CSS - Element.Class (Kết hợp Thẻ và Lớp)

**Khái niệm:**
Dùng để giới hạn phạm vi của một Class. Nghĩa là bạn chỉ muốn áp dụng kiểu dáng cho một **thẻ HTML cụ thể** mang **Class cụ thể** đó, các thẻ HTML khác dù có cùng Class cũng không bị ảnh hưởng. Viết liền nhau, không có khoảng trắng.

**Ví dụ:**

```html
<p class="noi-bat">Đoạn văn này sẽ có màu vàng.</p>
<div class="noi-bat">Thẻ div này sẽ KHÔNG bị ảnh hưởng bởi CSS bên dưới.</div>

```

```css
/* Chỉ thẻ <p> mang class "noi-bat" mới được áp dụng */
p.noi-bat {
  background-color: yellow;
}

```

---

## 5. CSS - Grouping (Nhóm các bộ chọn)

**Khái niệm:**
Khi bạn có nhiều phần tử khác nhau nhưng muốn chúng chia sẻ **cùng một định dạng** (ví dụ: cùng font chữ, cùng màu), bạn có thể gộp chúng lại bằng dấu phẩy (`,`). Điều này giúp mã CSS ngắn gọn, tránh lặp lại code (DRY - Don't Repeat Yourself).

**Ví dụ:**

```css
/* Thay vì viết h1, h2, h3 thành 3 đoạn riêng biệt, ta gộp lại */
h1, h2, h3 {
  font-family: Arial, sans-serif;
  color: #333333;
  margin-bottom: 10px;
}

```

---

## 6. CSS - Contextual (Bộ chọn theo Ngữ cảnh / Phân cấp)

**Khái niệm:**
Còn được gọi là *Descendant Selector* (Bộ chọn con cháu). Nó giúp bạn chọn các phần tử nằm **bên trong** một phần tử khác. Sử dụng khoảng trắng (` `) giữa các bộ chọn để thể hiện mối quan hệ cha-con hoặc tổ tiên-con cháu.

**Ví dụ:**

```html
<div class="bai-viet">
  <p>Đoạn văn này nằm trong bài viết, sẽ bị đổi màu.</p>
</div>
<p>Đoạn văn này nằm ngoài, không bị ảnh hưởng.</p>

```

```css
/* Chọn tất cả các thẻ <p> nằm bên trong phần tử có class "bai-viet" */
.bai-viet p {
  color: gray;
  line-height: 1.5;
}

```

> **Lưu ý mở rộng:** Ngoài khoảng trắng, CSS còn có các dấu phân cấp khác:
> * `>` : Chỉ chọn con trực tiếp.
> * `+` : Chọn anh em liền kề (ngay sát dưới).
> * `~` : Chọn anh em cùng cấp (nằm dưới).
> 
> 

---

## 7. CSS - Pseudo (Bộ chọn Giả / Trạng thái)

**Khái niệm:**
Bao gồm *Pseudo-classes* (Lớp giả) và *Pseudo-elements* (Phần tử giả), dùng để định dạng một phần tử dựa trên **trạng thái** của nó (ví dụ: khi người dùng rê chuột vào) hoặc một **phần cấu trúc cụ thể** (như chữ cái đầu tiên).

* Sử dụng dấu hai chấm (`:`) cho trạng thái (Pseudo-class).
* Sử dụng hai dấu hai chấm (`::`) cho phần tử giả (Pseudo-element).

**Ví dụ:**

```css
/* Pseudo-class: Khi rê chuột vào thẻ <a> (liên kết) */
a:hover {
  text-decoration: underline;
  color: orange;
}

/* Pseudo-class: Chọn phần tử <p> là phần tử con đầu tiên */
p:first-child {
  margin-top: 0;
}

/* Pseudo-element: Làm to chữ cái đầu tiên của đoạn văn */
p::first-letter {
  font-size: 24px;
  font-weight: bold;
}

```
# Star Map content (News + Tours)

App Star Map đọc toàn bộ News và Tours từ repo này qua
`https://raw.githubusercontent.com/<owner>/<repo>/main/`. Sửa xong chỉ cần push lên `main`, không cần build lại app.
GitHub cache file raw khoảng 5 phút, app mở lại sau đó mới thấy nội dung mới.

## Cấu trúc

```
content.json                 # file chung: {"version": 1, "news": [...], "tours": [...]}
news/articles/<id>.md        # nội dung bài viết (markdown)
news/images/<file>.jpg       # ảnh bài viết
tours/<id>/tour_<id>.webp    # ảnh preview tour
```

Mọi đường dẫn trong `content.json` và trong file `.md` đều **tương đối so với gốc repo**
(ví dụ `news/images/OrionReturns.jpg`), hoặc là URL `https://...` đầy đủ.

## Thêm bài News

1. Thêm `news/articles/<Id>.md` và ảnh vào `news/images/`. Trong markdown chèn ảnh bằng
   `![Chú thích](news/images/<Id>_1.jpg)`; link mở vật thể trên bầu trời: `[Orion](goto://Orion)`.
2. Thêm 1 phần tử vào mảng `news` (thứ tự trong mảng = thứ tự hiển thị):

```json
{
  "id": "MyNewArticle",
  "date": "2026-12-05T20:00:00Z",
  "headerImage": "news/images/MyNewArticle.jpg",
  "previewImage": "news/images/MyNewArticle.jpg",
  "imageCredit": "NASA",
  "title": "Tiêu đề",
  "subtitle": "Mô tả ngắn",
  "briefSubtitle": "Mô tả rất ngắn",
  "category": "IN THE SKY",
  "articleFile": "news/articles/MyNewArticle.md"
}
```

## Thêm Tour

1. Thêm ảnh `tours/<id>/tour_<id>.webp`.
2. Thêm 1 object tour vào mảng `tours` (cùng định dạng các tour đang có: `id`, `title`,
   `category`, `description`, `summary`, `init_state`, `cards`, ...). `previewImage` bỏ trống thì
   mặc định là `tours/<id>/tour_<id>.webp`.

Kiểm tra JSON hợp lệ trước khi push: `python3 -m json.tool content.json > /dev/null`.
JSON lỗi thì app sẽ không hiện News/Tours nào.

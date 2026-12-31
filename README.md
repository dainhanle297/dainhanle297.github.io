# dainhanle297.github.io

Personal website and blog, built with [al-folio](https://github.com/alshedivat/al-folio) (MIT licence). Every push to `main` rebuilds and publishes the site.

## Sửa nội dung

| Muốn sửa | Sửa file |
| --- | --- |
| Phần giới thiệu ở trang chủ | `_pages/about.md` |
| Ảnh chân dung | `assets/img/profile.jpg` (ảnh cũ: `assets/img/prof_pic.jpg`; chọn ảnh ở dòng `image:` trong `_pages/about.md`) |
| Bài báo | `_bibliography/papers.bib` |
| CV (cả trang web lẫn file PDF) | `_data/cv.yml` |
| Hướng nghiên cứu | các file trong `_projects/` |
| Email, Scholar, ORCID, LinkedIn | `_data/socials.yml` |
| Tên web, tính năng bật/tắt | `_config.yml` |

## Viết blog

1. Chép `_drafts/post-template.md` thành `_posts/2027-01-15-ten-bai.md` (đúng dạng ngày-tên).
2. Viết nội dung rồi push lên `main`.
3. Khi đã có bài đầu tiên, đổi `latest_posts: enabled` thành `true` trong `_pages/about.md` để bài hiện ở trang chủ.

## Thêm bài báo

Thêm một mục vào `_bibliography/papers.bib` theo mẫu các mục có sẵn. `selected = {true}` đưa bài lên trang chủ. `topic` xếp bài vào trang dự án: `girders`, `cfdst`, `plates` hoặc `concrete`. Nhớ thêm bài vào `_data/cv.yml` để CV cũng được cập nhật.

## Chạy thử trên máy

Cần Ruby 3.3, Python và ImageMagick.

```
bundle install
bundle exec jekyll serve
```

Sau đó mở http://localhost:4000. Thêm `--drafts` để xem cả bài nháp.

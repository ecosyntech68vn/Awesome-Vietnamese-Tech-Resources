# Contributing to Awesome-Vietnamese-Tech-Resources

Cảm ơn bạn đã quan tâm đến việc đóng góp! Dưới đây là hướng dẫn để thêm tài nguyên mới vào danh sách.

## Tiêu chí chấp nhận

- Tài nguyên **miễn phí** hoặc có free tier đáng kể
- **Mã nguồn mở** được ưu tiên
- Phù hợp với lập trình viên và kỹ sư Việt Nam
- Không chứa nội dung độc hại hoặc vi phạm pháp luật

## Format thêm tài nguyên

```
- [Tên](URL) — Mô tả ngắn bằng tiếng Việt (50-150 ký tự)
```

### Ví dụ:

```
- [PostgreSQL](https://www.postgresql.org/) — Hệ quản trị cơ sở dữ liệu quan hệ mã nguồn mở, 
  miễn phí, hỗ trợ JSON, full-text search, GIS extensions. *Phổ biến trong production.*
```

## Cấu trúc thư mục

```
Awesome-Vietnamese-Tech-Resources/
├── README.md              # Danh sách chính
├── CONTRIBUTING.md        # File này
├── CODE_OF_CONDUCT.md     # Quy tắc ứng xử
└── docs/                  # Tài liệu bổ sung (nếu có)
```

## Quy tắc đặt tên

- Tên tool/API: giữ nguyên tiếng Anh
- Mô tả: tiếng Việt
- URLs: giữ nguyên
- Code blocks, technical terms: tiếng Anh

## Checklist trước khi gửi PR

- [ ] Tài nguyên hoạt động và URL còn valid
- [ ] Mô tả ngắn gọn, đúng format
- [ ] Thêm vào section phù hợp
- [ ] Sắp xếp theo bảng chữ cái trong section
- [ ] Không trùng lặp với tài nguyên đã có

## Workflow

1. **Fork** repo này
2. **Clone** về máy:
   ```bash
   git clone https://github.com/[your-username]/Awesome-Vietnamese-Tech-Resources.git
   ```
3. **Tạo branch** mới:
   ```bash
   git checkout -b add/[tool-name]
   ```
4. **Thêm** tài nguyên vào `README.md`
5. **Commit**:
   ```bash
   git commit -m "Add [Tool Name] - [short description]"
   ```
6. **Push**:
   ```bash
   git push origin add/[tool-name]
   ```
7. **Mở Pull Request** trên GitHub

---

*Cảm ơn mọi đóng góp từ cộng đồng!*

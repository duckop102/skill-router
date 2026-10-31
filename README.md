# skill-router

Plugin Claude Code:

- Mỗi lượt nhắc AI so yêu cầu với danh sách skill/MCP và dùng skill hợp nhất.
- Đầu câu trả lời: **🔧 Dùng: `skill`** — chỉ khi có dùng skill.
- Cuối câu trả lời: **💡 Lần sau: gõ `/skill`** — chỉ khi bỏ lỡ skill tốt hơn.
- Status line: dòng `🔧 Skill <tên>` cho skill/MCP lượt hiện tại (ẩn khi không dùng).
  Bắt cả tool `Skill`, việc đọc `SKILL.md`, tool MCP và `/skill` bạn tự gõ.

Cần có `node` trong PATH.

## Cài

1. Repo là private, nên trên máy mới cần đăng nhập GitHub trước: `gh auth login`, rồi `gh auth setup-git`.
2. Trong Claude Code:

   ```
   /plugin marketplace add duckop102/skill-router
   /plugin install skill-router@skill-router
   ```

   Cập nhật bản mới: `/plugin marketplace update skill-router`.
   Cài offline: chép cả thư mục rồi `/plugin marketplace add <đường dẫn thư mục>`.

3. Mở phiên mới, chạy `/skill-router:setup` để thêm dòng status line và (tùy chọn)
   tạo file route riêng `~/.claude/skill-routes.md` từ `skill-routes.example.md`.

## Gỡ

```
/plugin uninstall skill-router@skill-router
```

Rồi xóa `skill-router-statusline.js` khỏi lệnh `statusLine` trong `settings.json`
(giữ lại lệnh status line cũ nằm trong ngoặc kép).

## Lưu ý

- Account đang có hook tự viết cùng chức năng (`hooks/skill-reminder.js`,
  `hooks/skill-tracker.js` trong `settings.json`) thì gỡ chúng trước, kẻo nhắc hai lần.
- Dùng `CLAUDE_CONFIG_DIR` nếu account mới dùng thư mục cấu hình riêng; plugin
  tự đọc biến này.

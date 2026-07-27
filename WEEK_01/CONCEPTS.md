# 🧠 Git Concepts - Week 1

---

## 1️⃣ Git là gì?

**Git** = Version Control System (VCS)  
= Hệ thống quản lý phiên bản code

### Tại sao cần Git?
- 📜 Lưu trữ lịch sử thay đổi (ai thay đổi gì, khi nào, tại sao)
- 🔄 Collaboration - Nhiều người làm việc cùng lúc
- 🔙 Rollback - Quay lại phiên bản cũ nếu cần
- 🌿 Branching - Làm việc trên multiple features
- ☁️ Backup - Code được lưu ở nhiều nơi

---

## 2️⃣ Git vs GitHub

### Git
- Hệ thống version control **local**
- Chạy trên máy tính của bạn
- Quản lý code

### GitHub
- Platform **online** dùng Git
- Remote repository storage
- Collaboration tools (Pull requests, issues, etc.)

---

## 3️⃣ Key Concepts

### Repository (Repo)
- Folder chứa `.git` directory
- Nơi Git lưu trữ lịch sử

**Tạo repo:**
```bash
git init
```

### Staging Area (Index)
- "Vùng chờ" trước khi commit
- Chọn files nào muốn save

**Add files vào staging:**
```bash
git add .              # Add tất cả files
git add file.txt       # Add file cụ thể
```

### Commit
- Snapshot của code tại 1 thời điểm
- Có message giải thích thay đổi gì

**Make commit:**
```bash
git commit -m "Your message"
```

### Branch
- Nhánh phát triển độc lập
- `main` = nhánh chính
- Có thể tạo nhiều branches

**Quản lý branches:**
```bash
git branch                    # List branches
git branch <name>             # Create branch
git checkout <name>           # Switch branch
git checkout -b <name>        # Create & switch
```

### Merge
- Gộp 2 branches lại
- Combine code từ branch này sang branch khác

**Merge:**
```bash
git merge <branch-name>
```

### Remote
- Repository ở server khác (GitHub, GitLab, etc.)
- Để share code với team

**Remote operations:**
```bash
git push                # Upload code lên remote
git pull                # Download code từ remote
git clone <url>         # Copy repo từ remote
```

---

## 4️⃣ Git Workflow

```
1. Modify files
    ↓
2. git status (check what changed)
    ↓
3. git add . (stage changes)
    ↓
4. git commit -m "message" (save snapshot)
    ↓
5. git push (upload to remote)
    ↓
6. git pull (download from remote)
```

---

## 5️⃣ Commit Message Best Practices

### ❌ BAD
```
fix stuff
Update
changes made
asdf
```

### ✅ GOOD
```
Add user authentication feature
Fix login page styling bug
Remove deprecated API calls
Refactor database queries for performance
```

### 📋 Format:
```
<action> <object> <description>
```

**Actions:** Add, Fix, Update, Remove, Refactor, Improve, etc.

---

## 6️⃣ Git Status Flow

```
Untracked         Tracked
    ↓             ↓
    └─→ (git add) → Staged
            ↓
        (git commit) → Committed
            ↓
        (git push) → Remote
```

---

## 7️⃣ Conflict Resolution

Khi 2 người thay đổi cùng file → **conflict**

**Giải quyết:**
1. Git đánh dấu conflict
2. Sửa file (chọn code muốn giữ)
3. `git add` file đã fix
4. `git commit` merge commit

---

## 🎯 Mục Tiêu Hiểu Sau Week 1

✅ Git là VCS  
✅ Repository / Staging / Commit  
✅ Branch / Merge  
✅ Basic Git commands  
✅ GitHub push/pull  

---

**Next:** Xem WEEK_01/EXERCISES.md để làm bài tập thực hành

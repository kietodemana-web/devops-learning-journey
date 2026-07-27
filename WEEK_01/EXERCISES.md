# 💻 Week 1 - Git Exercises

**Mục tiêu:** Thực hành Git commands qua các bài tập cụ thể

---

## ⚙️ Setup (Already Done ✅)

## ✅ Tiến trình đã học hôm nay

- [x] Hiểu khái niệm commit và snapshot
- [x] Thực hành `git status`
- [x] Thực hành `git add` và `git commit`
- [x] Thực hành `git diff` và `git diff --staged`
- [x] Thực hành tạo và chuyển branch
- [x] Hiểu cách `git merge` hoạt động
- [x] Thực hành `git reset --soft`
- [x] Thực hành `git revert`
- [x] Thực hành `git stash` và `git stash pop`
- [ ] Hoàn thành GitHub remote / push / pull / PR

---

```bash
# Repo đã được tạo tại:
# C:\Users\COMPUTER\DevOps-Learning

# Git config đã được setup:
git config --global user.name "DevOps Learner"
git config --global user.email "learner@devops.local"
```

---

## 🔥 Exercise 1: Make First Commit

**Mục tiêu:** Create file đầu tiên, commit vào repo

### Steps:

**Step 1:** Tạo file
```bash
cd C:\Users\COMPUTER\DevOps-Learning
echo "# My DevOps Journey" > FIRST_FILE.md
```

**Step 2:** Check status
```bash
git status
```
👉 Bạn sẽ thấy `FIRST_FILE.md` là **Untracked**

**Step 3:** Add file
```bash
git add FIRST_FILE.md
```

**Step 4:** Check status lại
```bash
git status
```
👉 Lúc này file ở **Staging Area**

**Step 5:** Make commit
```bash
git commit -m "Day 1: Create first file in DevOps journey"
```

**Step 6:** Check log
```bash
git log --oneline
```

### ✅ Khi xong:
- [x] File FIRST_FILE.md created
- [x] Commit made
- [x] Commit log visible

---

## 🌿 Exercise 2: Create Branches

**Mục tiêu:** Tạo branches và switch qua lại

### Steps:

**Step 1:** List current branches
```bash
git branch
```
👉 Chỉ thấy `main` (hoặc `master`)

**Step 2:** Create branch 1
```bash
git branch feature/login
```

**Step 3:** Create branch 2
```bash
git branch feature/database
```

**Step 4:** List branches
```bash
git branch
```
👉 Thấy 3 branches: `main`, `feature/login`, `feature/database`

**Step 5:** Switch to login branch
```bash
git checkout feature/login
```

**Step 6:** Tạo file mới ở branch này
```bash
echo "# Login Feature" > feature_login.md
git add feature_login.md
git commit -m "Day 3: Add login feature"
```

**Step 7:** Switch to database branch
```bash
git checkout feature/database
echo "# Database Schema" > db_schema.md
git add db_schema.md
git commit -m "Day 3: Add database schema"
```

**Step 8:** Check log trên branch này
```bash
git log --oneline
```
👉 Chỉ thấy commits từ branch này, không có `feature/login` commits

### ✅ Khi xong:
- [x] 2 branches created
- [x] 1 commit trên mỗi branch
- [x] Có thể switch giữa branches

---

## 🔀 Exercise 3: Merge Branches

**Mục tiêu:** Gộp branches vào main

### Steps:

**Step 1:** Switch back to main
```bash
git checkout main
```

**Step 2:** Check files
```bash
ls
```
👉 Chỉ thấy `FIRST_FILE.md`, không thấy `feature_login.md` và `db_schema.md`

**Step 3:** Merge login feature
```bash
git merge feature/login
```

**Step 4:** Check files lại
```bash
ls
```
👉 Giờ thấy `feature_login.md`

**Step 5:** Merge database feature
```bash
git merge feature/database
```

**Step 6:** Check log
```bash
git log --oneline --graph
```
👉 Thấy tree structure của merges

### ✅ Khi xong:
- [x] 2 branches merged to main
- [x] main có tất cả files
- [x] Commit log có merge commits

---

## 📤 Exercise 4: GitHub (Optional)

**Mục tiêu:** Push code lên GitHub

### Steps:

**Step 1:** Create GitHub repo
- Vào https://github.com/new
- Repository name: `devops-learning-journey`
- Initialize với: README, .gitignore, License

**Step 2:** Add remote
```bash
git remote add origin https://github.com/YOUR_USERNAME/devops-learning-journey.git
```

**Step 3:** Pull first (get README từ GitHub)
```bash
git pull origin main --allow-unrelated-histories
```

**Step 4:** Push code
```bash
git push -u origin main
```

**Step 5:** Verify on GitHub
- Vào GitHub repo
- Thấy files bạn vừa push

### ✅ Khi xong:
- [ x] GitHub repo created
- [ x] Code pushed
- [ x] Visible on GitHub

---

## 🧪 Exercise 5: Practice History & Temporary Save

**Mục tiêu:** Thực hành stash, pop và hiểu về untracked files

### Steps:

**Step 1:** Sửa file có sẵn như [FIRST_FILE.md](FIRST_FILE.md)
```bash
git status
```
👉 Bạn sẽ thấy file đang bị modified

**Step 2:** Lưu thay đổi tạm thời
```bash
git stash
```
👉 Thay đổi sẽ được lưu tạm thời

**Step 3:** Xem danh sách stash
```bash
git stash list
```

**Step 4:** Lấy lại stash
```bash
git stash pop
```
👉 Thay đổi sẽ quay trở lại working directory

**Step 5:** Nếu muốn stash cả file chưa được track
```bash
git stash push -u
```

### ✅ Khi xong:
- [x] Đã hiểu `git stash`
- [x] Đã hiểu `git stash pop`
- [✅ ] Đã hiểu `untracked files`

---

## 📝 Exercise 6: Daily Notes

**Mục tiêu:** Ghi chép học tập

### Steps:

**Step 1:** Create notes file
```bash
echo "# My Git Learnings

## Day 1
- Learned git init, add, commit
- Made first commit

## Day 2
- Created branches
- Practiced switching branches

## Day 3
- Merged branches to main
- Resolved conflicts
" > MY_NOTES.md
```

**Step 2:** Commit
```bash
git add MY_NOTES.md
git commit -m "Day 1-3: Add learning notes"
```

---

## 🎯 Summary Checklist

- [✅ ] Exercise 1: First commit ✅
- [✅ ] Exercise 2: Branches ✅
- [✅ ] Exercise 3: Merge ✅
- [ x] Exercise 4: GitHub (optional) ✅
- [✅ ] Exercise 5: Notes ✅

**Total commits made:** ____ (mục tiêu 7)

---

## 🆘 Troubleshooting

### Merge conflict?
```bash
# 1. Check status
git status

# 2. Open file & fix manually
# (Choose which code to keep)

# 3. Add fixed file
git add <filename>

# 4. Complete merge
git commit -m "Resolve merge conflict"
```

### Undo last commit?
```bash
git reset --soft HEAD~1
```

### Check differences?
```bash
git diff
```

---

**Next:** Back to WEEK_01/PROGRESS.md để track hàng ngày

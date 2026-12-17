# تاسك GitHub - خطوة بخطوة (VS Code)

## 0) تجهيز
1. نزّل Git من git-scm.com وسجّل حساب على github.com.
2. أول مرة بس:
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 1) اعمل Repository
على GitHub: New repository ← الاسم `student-performance-viz` ← Public ← Add README ← Create.

## 2) Clone
```
git clone https://github.com/<your-username>/student-performance-viz.git
cd student-performance-viz
code .
```

## 3) حط الملفات
انسخ جوّا الفولدر: `student_performance.csv` و `dashboard.html` و `.gitignore`.
```
git status
```

## 4) Branch جديد (ممنوع الشغل على main)
```
git checkout -b feature/student-dashboard
```

## 5) Add + Commit
```
git add student_performance.csv
git commit -m "feat: add student performance dataset"
git add dashboard.html .gitignore
git commit -m "feat: add dashboard with score trends and attendance chart"
```

## 6) Push
```
git push origin feature/student-dashboard
```

## 7) Pull Request
على GitHub اضغط **Compare & pull request** ← اكتب وصف ← Create. بعدين Review و **Merge** (من زميل أو منك للتدريب).

## 8) Sync
```
git checkout main
git pull origin main
```

## 9) (اختياري) Merge Conflict
عدّلوا نفس السطر في README من branchين مختلفين، وبعد الـ merge افتح الملف في VS Code، سيب السطر الصح وامسح `<<<<<<<` و `=======` و `>>>>>>>`، وبعدها:
```
git add .
git commit -m "fix: resolve README conflict"
git push
```

## التسليم
- لينك الـ repo (Public).
- Screenshot للـ Pull Request بعد الـ Merge.
- Screenshot من `git log --oneline`.

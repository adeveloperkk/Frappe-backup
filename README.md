# 🔄 Frappe Site Restore Guide (Step-by-Step)

A complete guide to restoring your Frappe/ERPNext site from backup safely and correctly.

---

## 📌 Table of Contents

* [Prerequisites](#prerequisites)
* [Restore Steps](#restore-steps)
* [Optional Fixes](#optional-fixes)
* [Troubleshooting](#troubleshooting)
* [Author](#author)
* [Support](#support)
* [License](#license)

---

## ✅ Prerequisites

Before restoring, make sure you have:

* ✔️ Working **bench environment**
* ✔️ Site already created *(or create one before restore)*
* ✔️ Backup files:

  * `database.sql.gz`
  * `public_files.tar` *(optional if images not important)*
  * `private_files.tar` *(recommended)*

---

## 🔄 Restore Steps

### 📁 Step 1: Go to Bench Directory

```bash
cd frappe-bench
```

---

### 📥 Step 2: Restore Database

```bash
bench --site local.com restore /path/to/database.sql.gz
```

---

### 📂 Step 3: Restore Files (Manual)

Use **WinSCP** or any file transfer tool:

* Copy contents to:

  * `sites/local.com/public/files`
  * `sites/local.com/private/files`

---

### 🔧 Step 4: Run Migration

This syncs database with installed apps:

```bash
bench --site local.com migrate
```

---

### 🔄 Step 5: Clear Cache & Restart

```bash
bench --site local.com clear-cache
bench restart
```

---

## 🚀 Optional Fixes

### 🔹 Missing App Error

If you see errors like *App not installed*:

Install required app:

```bash
bench get-app app_name
```

Then run:

```bash
bench --site local.com migrate
```

---

## 🛠️ Troubleshooting

* ❌ **Site not loading**
  → Run:

  ```bash
  bench restart
  ```

* ❌ **Database restore failed**
  → Check file path and permissions

* ❌ **Images not showing**
  → Ensure `public_files` restored correctly

* ❌ **Permission issues**
  → Fix ownership:

  ```bash
  sudo chown -R frappe:frappe frappe-bench
  ```

---

## 🎯 Best Practices

* Always take backup before restore
* Use staging server for testing
* Keep app versions compatible
* Verify site after restore

---

## 👨‍💻 Author

**DeveloperKK**
🌐 https://developerkk.in

---

## 📺 YouTube Channel

🎥 Tutorials & Guides:
👉 https://www.youtube.com/@developerkk

---

## 💖 Support

Buy Me a Coffee ☕
👉 https://razorpay.me/@elevatebharat

---

## 📄 License

Free to use for educational and professional purposes.

---

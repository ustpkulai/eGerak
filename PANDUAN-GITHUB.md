# Panduan Upload ke GitHub & Deploy ke GitHub Pages

## 📋 Ringkasan

Panduan ini akan tunjukkan cara upload sistem e-Hadir PPD Kulai ke GitHub dan deploy sebagai website yang boleh diakses online.

**Masa diperlukan:** 15-20 minit

---

## ✅ Perkara Yang Perlu Ada

1. ✅ Account GitHub (buat di [github.com](https://github.com) jika belum ada)
2. ✅ Git installed di komputer (download dari [git-scm.com](https://git-scm.com))
3. ✅ Backup data semasa (export dari sistem dahulu!)

---

## 🚨 PENTING - Backup Data Dahulu!

**SEBELUM upload ke GitHub, MESTI backup data!**

### Cara Backup:

1. Buka `index.html` di browser
2. Login sebagai **Admin** (IC: `999999999999`, Password: `ADMIN2024`)
3. Pergi **"Panel Admin"** → Tab **"💾 Backup Data"**
4. Klik **"📥 Muat Turun Backup"**
5. Simpan fail JSON dengan selamat (Google Drive/OneDrive/USB)

**Kenapa penting?**
- Data di localStorage akan hilang bila tukar domain (localhost → GitHub Pages)
- Anda perlu import semula data selepas deploy

---

## 📤 Langkah 1: Buat GitHub Repository

### 1.1 Login ke GitHub

1. Pergi ke [github.com](https://github.com)
2. Login dengan account anda
3. Jika belum ada account, klik "Sign Up" untuk buat account baru (PERCUMA)

### 1.2 Buat Repository Baru

1. Klik butang **"+"** di kanan atas
2. Pilih **"New repository"**
3. Isi maklumat:
   - **Repository name**: `sistem-ehadir-ppd-kulai` (atau nama lain tanpa spasi)
   - **Description**: "Sistem Keberadaan & Pergerakan Staf PPD Kulai V4.0"
   - **Visibility**:
     - Pilih **"Private"** jika nak repository rahsia (recommended)
     - Pilih **"Public"** jika nak kongsi dengan orang lain
4. ✅ Tick "Add a README file"
5. ✅ Tick "Add .gitignore" → Pilih template "None" (kita dah ada .gitignore sendiri)
6. Klik **"Create repository"**

**Repository created!** ✅

---

## 💻 Langkah 2: Upload Files ke GitHub

### Option A: Upload via Web (Mudah - untuk pemula)

1. Dalam repository yang baru dibuat, klik **"Add file"** → **"Upload files"**

2. **Drag & drop** atau klik "choose your files", pilih semua file:
   - `index.html`
   - `PREVIEW-V4.html`
   - `README.md`
   - `PANDUAN-FIREBASE.md`
   - `PANDUAN-GITHUB.md` (this file)
   - `.gitignore`
   - Folder lain jika ada

3. Scroll ke bawah, dalam "Commit changes":
   - Tulis: "Upload Sistem e-Hadir PPD Kulai V4.0"

4. Klik **"Commit changes"**

**Files uploaded!** ✅

### Option B: Upload via Git Command Line (Advanced)

Jika anda biasa dengan command line:

```bash
# 1. Navigate to project folder
cd "/Users/yusoflatip/Desktop/SISTEM KEBERADAAN KPPD KULAI"

# 2. Initialize git
git init

# 3. Add all files
git add .

# 4. Commit
git commit -m "Initial commit - Sistem e-Hadir PPD Kulai V4.0"

# 5. Add remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/sistem-ehadir-ppd-kulai.git

# 6. Push to GitHub
git branch -M main
git push -u origin main
```

**Files uploaded!** ✅

---

## 🌐 Langkah 3: Deploy ke GitHub Pages

### 3.1 Enable GitHub Pages

1. Dalam repository anda, klik tab **"Settings"** (⚙️)
2. Scroll sidebar sebelah kiri, cari **"Pages"** di bawah "Code and automation"
3. Klik **"Pages"**

4. Dalam section **"Source"**:
   - Branch: Pilih **"main"** (atau "master")
   - Folder: Pilih **"/ (root)"**
   - Klik **"Save"**

5. Tunggu **1-2 minit** untuk deployment

6. **Refresh** page

7. Anda akan nampak green box dengan message:
   ```
   ✅ Your site is published at https://YOUR_USERNAME.github.io/sistem-ehadir-ppd-kulai/
   ```

**Copy URL ini!** Ini adalah link untuk access sistem anda online.

---

## 📥 Langkah 4: Restore Data di GitHub Pages

Sekarang sistem sudah online, tapi **data kosong**. Anda perlu restore data dari backup.

### 4.1 Access Sistem Online

1. Buka URL GitHub Pages yang anda dapat:
   ```
   https://YOUR_USERNAME.github.io/sistem-ehadir-ppd-kulai/
   ```

2. Anda akan nampak login page

### 4.2 Login sebagai Admin

- Username: `999999999999`
- Password: `ADMIN2024`

### 4.3 Import Data

1. Pergi **"Panel Admin"** → Tab **"💾 Backup Data"**

2. Klik **"📤 Pilih Fail Backup"**

3. Pilih fail backup JSON yang anda simpan sebelum ini

4. Klik "Open"

5. Confirm dialog yang muncul

6. Sistem akan reload dengan semua data anda

**Data restored!** ✅

---

## 🎉 DONE! Sistem Sudah Online!

Sistem anda sekarang boleh diakses dari mana-mana dengan URL:
```
https://YOUR_USERNAME.github.io/sistem-ehadir-ppd-kulai/
```

### Kongsi URL ini dengan staf-staf untuk mereka access sistem.

---

## 🔄 Update Sistem (Bila Ada Perubahan)

### Jika guna Web Upload:

1. Pergi ke repository GitHub
2. Klik pada fail yang nak update (contoh: `index.html`)
3. Klik icon ✏️ (Edit)
4. Buat perubahan
5. Scroll bawah, klik "Commit changes"
6. Tunggu 1-2 minit untuk auto-deploy

### Jika guna Git Command Line:

```bash
# 1. Edit files
# ... make your changes ...

# 2. Commit
git add .
git commit -m "Update: [describe your changes]"

# 3. Push
git push
```

GitHub Pages akan auto-deploy dalam 1-2 minit.

---

## ⚠️ Penting - Data Backup Routine

Selepas deploy ke GitHub Pages, **DATA MASIH di browser localStorage!**

### Best Practice:

1. **Backup Mingguan**
   - Setiap Jumaat/Ahad, export backup
   - Simpan di Google Drive atau OneDrive

2. **Backup After Updates**
   - Selepas tambah staf baru
   - Selepas buat perubahan penting
   - Sebelum system maintenance

3. **Multiple Backups**
   - Simpan 2-3 backup terkini
   - Beri nama mengikut tarikh: `Backup_2024-01-15.json`

### Auto-Backup Schedule (Recommended):

- **Harian**: Auto-download backup di system (Coming Soon)
- **Mingguan**: Manual export setiap Jumaat
- **Bulanan**: Upload backup ke Google Drive

---

## 🔒 Keselamatan

### 1. Private Repository

Jika repository adalah **Private**:
- ✅ Source code tidak visible kepada public
- ✅ Hanya anda boleh access repository
- ❌ **TETAPI** GitHub Pages tetap public accessible

Untuk truly private system, perlu guna Firebase hosting dengan authentication.

### 2. Change Admin Password

**PENTING:** Tukar password admin selepas deploy!

1. Login sebagai Admin
2. Pergi "Panel Admin" → "Pengurusan Staf"
3. Cari admin user
4. Edit atau reset password

### 3. Sensitive Data

- ❌ Jangan commit fail yang ada sensitive data (passwords, API keys)
- ✅ Guna `.gitignore` untuk exclude sensitive files
- ✅ Backup files dengan password/encryption jika perlu

---

## 🆘 Troubleshooting

### Masalah 1: GitHub Pages tidak muncul

**Solution:**
- Tunggu 2-3 minit untuk deployment
- Refresh browser
- Check Settings > Pages > pastikan Source dah set betul
- Try access dengan Incognito mode

### Masalah 2: Styling broken (no Tailwind)

**Solution:**
- Check internet connection (Tailwind dari CDN)
- Clear browser cache
- Try different browser

### Masalah 3: Data hilang selepas reload

**Solution:**
- Import backup semula
- Check browser console untuk errors (F12)
- Pastikan localStorage tidak disabled

### Masalah 4: Cannot push to GitHub (Permission denied)

**Solution:**
```bash
# Setup Git credentials
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

# Use Personal Access Token instead of password
# Generate token: GitHub Settings > Developer Settings > Personal Access Tokens
```

---

## 📞 Need Help?

Jika jumpa masalah:

1. **Check GitHub Status**: [githubstatus.com](https://www.githubstatus.com)
2. **GitHub Docs**: [docs.github.com/pages](https://docs.github.com/pages)
3. **YouTube**: Search "GitHub Pages tutorial"
4. **Open Issue**: Di repository anda sendiri untuk track problems

---

## 🎯 Next Steps

Selepas sistem online, anda boleh:

1. ✅ **Share URL** dengan semua staf
2. ✅ **Train users** untuk guna sistem
3. ✅ **Setup backup routine** (weekly/monthly)
4. ✅ **Monitor usage** dan feedback
5. 🔄 **Plan Firebase migration** untuk permanent solution

---

## 📚 Resources

- [README.md](README.md) - Panduan guna sistem
- [PANDUAN-FIREBASE.md](PANDUAN-FIREBASE.md) - Panduan migrate ke Firebase
- [GitHub Pages Docs](https://docs.github.com/pages)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

---

**Selamat Menggunakan GitHub Pages!** 🚀

Jika ada soalan, sila buka GitHub Issues atau hubungi admin sistem.

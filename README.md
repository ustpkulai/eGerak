# Sistem e-Hadir PPD Kulai V4.0

Sistem Keberadaan & Pergerakan Staf Pejabat Pendidikan Daerah Kulai

## 🎯 Tentang Sistem

Sistem e-Hadir PPD Kulai adalah aplikasi web untuk pengurusan keberadaan dan pergerakan staf di Pejabat Pendidikan Daerah Kulai. Sistem ini membolehkan:

- 📊 Pantau keberadaan staf secara realtime
- 📝 Kemaskini status pergerakan harian
- 📅 Pengurusan kalendar dan program
- 🏢 Tempahan bilik mesyuarat
- 📈 Laporan pintar & analitik
- 💾 Backup & restore data

## 🚀 Cara Guna

### Untuk Pengguna Baru:

1. **Download atau Clone repository ini**
   ```bash
   git clone https://github.com/[your-username]/sistem-ehadir-ppd-kulai.git
   ```

2. **Buka fail `index.html` di browser**
   - Double-click pada fail `index.html`, atau
   - Klik kanan > Open with > Chrome/Firefox/Edge

3. **Login sebagai Admin** (first time setup)
   - Username: `999999999999`
   - Password: `ADMIN2024`

4. **Tambah Staf**
   - Pergi ke "Panel Admin" > Tab "Pengurusan Staf"
   - Klik "➕ Tambah Staf"
   - Masukkan maklumat staf
   - Password default = No. Telefon

### Peranan Pengguna:

| Peranan | Akses |
|---------|-------|
| **Admin** | Akses penuh ke semua fungsi |
| **Sub Admin** | Pengurusan staf Sektor Timbalan sahaja |
| **Admin Timbalan** | Akses terhad untuk 30 hari, sektor-specific |
| **PPD (View Only)** | Lihat laporan sahaja, tidak boleh ubah data |
| **Timbalan (by sector)** | Admin terhad untuk sektor masing-masing |
| **User** | Kemaskini pergerakan sendiri sahaja |

## 💾 Backup & Restore Data

### ⚠️ PENTING - Data Storage

Sistem ini menggunakan **localStorage** (browser storage) untuk simpan data. Data akan **HILANG** bila:
- Clear browser cache/cookies
- Guna browser lain atau komputer lain
- Guna Incognito/Private mode
- Domain berubah (localhost → GitHub Pages)

### ✅ Cara Backup Data

1. Login sebagai **Admin**
2. Pergi ke **"Panel Admin"** → Tab **"💾 Backup Data"**
3. Klik **"📥 Muat Turun Backup"**
4. Simpan fail `.json` di tempat selamat (Google Drive, OneDrive, USB, etc.)

**Recommended:** Export backup setiap minggu atau selepas update data penting!

### ✅ Cara Restore Data

1. Login sebagai **Admin**
2. Pergi ke **"Panel Admin"** → Tab **"💾 Backup Data"**
3. Klik **"📤 Pilih Fail Backup"**
4. Pilih fail backup (`.json`) yang telah disimpan
5. Confirm untuk restore
6. Sistem akan reload dengan data dari backup

## 🌐 Deploy ke GitHub Pages

### Langkah 1: Upload ke GitHub

1. **Buat GitHub repository**
   - Pergi ke [github.com](https://github.com)
   - Login atau buat account
   - Klik "New Repository"
   - Nama: `sistem-ehadir-ppd-kulai` (atau nama lain)
   - Public/Private: Pilih **Private** (untuk keselamatan data)
   - Klik "Create Repository"

2. **Upload files**
   ```bash
   cd /path/to/SISTEM KEBERADAAN KPPD KULAI
   git init
   git add .
   git commit -m "Initial commit - Sistem e-Hadir PPD Kulai V4.0"
   git branch -M main
   git remote add origin https://github.com/[username]/[repo-name].git
   git push -u origin main
   ```

### Langkah 2: Enable GitHub Pages

1. Pergi ke repository di GitHub
2. Klik **"Settings"** tab
3. Scroll ke **"Pages"** di sidebar
4. Dalam "Source", pilih **"main"** branch
5. Pilih **"/ (root)"** folder
6. Klik **"Save"**
7. Tunggu 1-2 minit
8. URL akan muncul: `https://[username].github.io/[repo-name]/`

### Langkah 3: Restore Data di GitHub Pages

1. Buka URL GitHub Pages
2. Login sebagai Admin
3. Pergi "Backup Data" tab
4. Import fail backup yang telah disimpan

**DONE!** Sistem sudah boleh digunakan online.

## 📱 Features

### 1. Dashboard
- Statistik keberadaan hari ini
- Kalendar bulanan dengan program
- Quick actions
- Pengumuman terkini

### 2. Kemaskini Pergerakan
- Status: Di Pejabat, Urusan Rasmi, Cuti, Peribadi
- Program 7 hari akan datang
- Auto-fill dari program
- Simpan masa mula & tamat

### 3. Kalendar
- View bulanan program semua staf
- Filter by sektor
- Klik program untuk details
- Color-coded by status

### 4. Panel Admin (Admin sahaja)

#### Tab "Pengurusan Staf"
- Tambah/Edit/Padam staf
- Reset password
- Search & filter by sektor
- View full staff list

#### Tab "Pengesahan KPPD"
- Approve/Reject permohonan program
- Notification system
- Comments & feedback

#### Tab "Export"
- Export program to Excel
- Export room bookings
- Export pergerakan reports
- Customizable date range

#### Tab "Pengumuman"
- Buat pengumuman untuk semua staf
- Edit/Delete pengumuman
- Auto-show on dashboard

#### Tab "Timbalan"
- Manage Timbalan access by sector
- Tempoh akses (30 hari default)
- View Timbalan sync status

#### Tab "Keberadaan KPPD"
- View semua staf movements
- Edit movements (PPD/Timbalan)
- Add scheduled movements
- Export to Excel

#### Tab "Tempahan Bilik"
- View semua tempahan
- Manage room bookings
- Conflict detection
- Room availability calendar

#### Tab "Laporan Pintar"
- Analytics dashboard
- Daily/Weekly/Monthly stats
- Interactive pie charts
- Click categories for details
- Export to PDF/Excel

#### Tab "Backup Data" 💾
- Export all system data
- Import/Restore from backup
- Version tracking
- Data safety guidelines

### 5. PPD (View Only) Panel
- View all statistics
- Access to Laporan Pintar
- Access to Export reports
- Read-only access (no edit)

## 🛠️ Teknologi

- **React** (via Babel standalone)
- **Tailwind CSS** (via CDN)
- **LocalStorage** untuk data persistence
- Pure HTML/CSS/JavaScript (no build process)

## 📊 Data Structure

Data disimpan dalam localStorage dengan keys:
- `mockStaff_v4` - Maklumat staf
- `mockPergerakan_v4` - Pergerakan harian
- `mockPrograms_v4` - Program/aktiviti
- `mockPengumuman_v4` - Pengumuman
- `mockRoomBookings_v4` - Tempahan bilik

## 🔐 Keselamatan

- Password-protected login
- Role-based access control (RBAC)
- Admin approval untuk program KPPD
- Input validation
- Secure data handling

## 📈 Penyelesaian Jangka Panjang: Firebase

Untuk data yang kekal dan boleh access dari mana-mana, kami cadangkan migrate ke Firebase.

**Lihat panduan lengkap:** [PANDUAN-FIREBASE.md](PANDUAN-FIREBASE.md)

Kelebihan Firebase:
- ✅ Data tersimpan di cloud (tidak hilang)
- ✅ Realtime synchronization
- ✅ Akses dari mana-mana browser/komputer
- ✅ Percuma untuk penggunaan PPD
- ✅ Selamat & scalable

## 🐛 Known Limitations

1. **Data persistence** - Guna localStorage, data boleh hilang
   - **Solution:** Guna Backup/Restore feature atau migrate ke Firebase

2. **Single-user login** - Satu browser = satu user login
   - **Solution:** Guna different browsers atau migrate ke Firebase Authentication

3. **No real-time sync** - Perubahan tidak sync across devices
   - **Solution:** Migrate ke Firebase untuk realtime sync

## 📞 Sokongan

Untuk bantuan atau pertanyaan:
- Buka GitHub Issues
- Email: [your-email]
- WhatsApp: [your-number]

## 📄 License

Sistem ini dibangunkan untuk kegunaan Pejabat Pendidikan Daerah Kulai.

## 🙏 Credits

Dibangunkan dengan ❤️ untuk PPD Kulai
Versi: 4.0
Tarikh: 2024

---

**Selamat Menggunakan Sistem e-Hadir PPD Kulai!** 🎉

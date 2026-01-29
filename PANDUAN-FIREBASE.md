# Panduan Firebase Integration untuk Sistem e-Hadir PPD Kulai

## 📋 Pengenalan

Firebase adalah platform Backend-as-a-Service (BaaS) oleh Google yang menyediakan database cloud, authentication, dan hosting secara percuma (untuk penggunaan kecil hingga sederhana).

### Kelebihan Firebase:
- ✅ **Data Kekal** - Data tersimpan di cloud, tidak akan hilang
- ✅ **Akses Di Mana-mana** - Boleh login dari mana-mana browser/komputer
- ✅ **Realtime Sync** - Perubahan data sync secara realtime
- ✅ **Authentication** - Sistem login yang selamat
- ✅ **Percuma** - Free tier mencukupi untuk PPD (< 50 users)
- ✅ **Mudah Maintain** - Tidak perlu setup server sendiri

---

## 🚀 Langkah-langkah Setup Firebase

### Fasa 1: Setup Firebase Project (15-20 minit)

#### 1. Buat Firebase Account & Project

1. Pergi ke [https://console.firebase.google.com](https://console.firebase.google.com)
2. Login dengan Google Account
3. Klik "Add Project" / "Tambah Projek"
4. Nama project: `ehadir-ppd-kulai` (atau nama lain)
5. Disable Google Analytics (optional untuk projek kecil)
6. Klik "Create Project"

#### 2. Setup Firestore Database

1. Dari Firebase Console, klik **"Firestore Database"** di menu kiri
2. Klik "Create Database"
3. Pilih **"Production Mode"** (kita akan setup rules kemudian)
4. Pilih location: **"asia-southeast1"** (Singapore - paling dekat)
5. Klik "Enable"

#### 3. Setup Authentication

1. Dari menu kiri, klik **"Authentication"**
2. Klik "Get Started"
3. Enable **"Email/Password"** authentication
4. Click pada "Email/Password" tab
5. Toggle "Enable" dan Save

#### 4. Dapatkan Firebase Config

1. Dari menu kiri atas, klik icon ⚙️ (Settings) > "Project settings"
2. Scroll ke bawah, klik icon **"</>"** (Web)
3. Register app dengan nama: `e-Hadir PPD Kulai Web`
4. **Copy** Firebase configuration code yang diberikan
5. Simpan config ini untuk digunakan kemudian

Contoh config yang anda akan dapat:
```javascript
const firebaseConfig = {
  apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "ehadir-ppd-kulai.firebaseapp.com",
  projectId: "ehadir-ppd-kulai",
  storageBucket: "ehadir-ppd-kulai.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890"
};
```

---

### Fasa 2: Update HTML Code (30-45 minit)

#### 1. Tambah Firebase SDK

Tambah Firebase SDK di dalam tag `<head>` dalam `index.html`:

```html
<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore-compat.js"></script>

<script>
  // Firebase configuration - GANTI dengan config anda
  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_AUTH_DOMAIN",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_STORAGE_BUCKET",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
  };

  // Initialize Firebase
  firebase.initializeApp(firebaseConfig);
  const db = firebase.firestore();
  const auth = firebase.auth();
</script>
```

#### 2. Update Fungsi CRUD

Tukar semua localStorage calls kepada Firestore calls:

**Before (localStorage):**
```javascript
// Read
const staff = JSON.parse(localStorage.getItem('mockStaff_v4') || '[]');

// Create/Update
localStorage.setItem('mockStaff_v4', JSON.stringify(staff));

// Delete
localStorage.removeItem('mockStaff_v4');
```

**After (Firestore):**
```javascript
// Read
const loadStaffList = async () => {
    const snapshot = await db.collection('staff').get();
    const staff = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
    setStaffList(staff);
};

// Create
const addStaff = async (newStaff) => {
    await db.collection('staff').add(newStaff);
    loadStaffList();
};

// Update
const updateStaff = async (staffId, updatedData) => {
    await db.collection('staff').doc(staffId).update(updatedData);
    loadStaffList();
};

// Delete
const deleteStaff = async (staffId) => {
    await db.collection('staff').doc(staffId).delete();
    loadStaffList();
};
```

#### 3. Collections Yang Perlu Dibuat

Di Firestore, anda perlu buat collections untuk:

1. **staff** - Maklumat staf
2. **pergerakan** - Pergerakan harian staf
3. **programs** - Program/aktiviti
4. **pengumuman** - Pengumuman admin
5. **roomBookings** - Tempahan bilik

---

### Fasa 3: Migration Data (15 minit)

#### 1. Export Data Semasa

1. Login sebagai Admin
2. Pergi ke tab **"Backup Data"**
3. Klik **"Muat Turun Backup"**
4. Simpan fail JSON

#### 2. Import ke Firestore

Option 1 - Manual (untuk data kecil):
1. Buka Firebase Console > Firestore
2. Manually create collections dan documents

Option 2 - Script (recommended untuk data besar):

```javascript
// Script untuk import data ke Firestore
const importData = async () => {
    // Load backup file
    const backupData = /* paste data dari backup.json */;

    // Import staff
    for (const staff of backupData.data.staff) {
        await db.collection('staff').add(staff);
    }

    // Import pergerakan
    for (const move of backupData.data.pergerakan) {
        await db.collection('pergerakan').add(move);
    }

    // ... repeat untuk collections lain

    alert('Import selesai!');
};
```

---

### Fasa 4: Setup Firestore Security Rules

Setup security rules untuk protect data:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Helper functions
    function isSignedIn() {
      return request.auth != null;
    }

    function isAdmin() {
      return isSignedIn() &&
             get(/databases/$(database)/documents/staff/$(request.auth.uid)).data.peranan == 'Admin';
    }

    function isOwner(userId) {
      return isSignedIn() && request.auth.uid == userId;
    }

    // Staff collection
    match /staff/{staffId} {
      allow read: if isSignedIn();
      allow create, update, delete: if isAdmin();
    }

    // Pergerakan collection
    match /pergerakan/{moveId} {
      allow read: if isSignedIn();
      allow create, update: if isSignedIn();
      allow delete: if isAdmin();
    }

    // Programs collection
    match /programs/{programId} {
      allow read: if isSignedIn();
      allow create, update, delete: if isAdmin();
    }

    // Pengumuman collection
    match /pengumuman/{pengumumanId} {
      allow read: if isSignedIn();
      allow create, update, delete: if isAdmin();
    }

    // Room Bookings collection
    match /roomBookings/{bookingId} {
      allow read: if isSignedIn();
      allow create, update, delete: if isSignedIn();
    }
  }
}
```

---

## 💰 Kos Firebase (Free Tier Limits)

Firebase Free (Spark Plan):
- **Firestore Storage**: 1 GB (cukup untuk > 100,000 rekod)
- **Firestore Reads**: 50,000 reads/day (cukup untuk ~50 users aktif)
- **Firestore Writes**: 20,000 writes/day
- **Authentication**: Unlimited users
- **Hosting**: 10 GB storage, 360 MB/day bandwidth

**Untuk PPD Kulai (~30-40 staf), Free tier lebih dari cukup!**

---

## 🔄 Migration Roadmap (Cadangan)

### Week 1: Backup & Setup
- ✅ Setup backup/restore (DONE)
- Export data semasa menggunakan "Backup Data" tab
- Buat Firebase project
- Setup Firestore & Authentication

### Week 2: Development
- Update code untuk guna Firestore
- Test dengan data sample
- Debug dan fix issues

### Week 3: Migration
- Import data sebenar ke Firestore
- Test semua fungsi
- User Acceptance Testing (UAT)

### Week 4: Go Live
- Deploy ke Firebase Hosting
- Train users
- Monitor usage

---

## 📞 Sokongan & Resources

### Official Documentation:
- [Firebase Firestore Docs](https://firebase.google.com/docs/firestore)
- [Firebase Authentication Docs](https://firebase.google.com/docs/auth)

### Video Tutorials (Malay):
- Search YouTube: "Firebase Firestore tutorial Bahasa Malaysia"
- Search YouTube: "React Firebase authentication"

### Firebase Pricing:
- [https://firebase.google.com/pricing](https://firebase.google.com/pricing)

---

## ⚠️ Nota Penting

1. **Jangan share Firebase config publicly** - Config mengandungi API keys
2. **Guna environment variables** untuk production
3. **Setup Firestore rules** dengan betul untuk elakkan unauthorized access
4. **Backup regularly** - Walaupun data di cloud, backup tetap penting
5. **Monitor usage** - Check Firebase Console regularly untuk usage stats

---

## 🎯 Kesimpulan

Firebase integration adalah penyelesaian terbaik untuk sistem e-Hadir PPD Kulai jangka panjang kerana:

✅ Data kekal dan selamat
✅ Boleh akses dari mana-mana
✅ Percuma untuk usage PPD
✅ Mudah maintain
✅ Scalable untuk masa depan

**Untuk sekarang**, anda boleh guna **Backup/Restore feature** yang telah disediakan untuk keselamatan data. Bila ada masa, boleh migrate ke Firebase untuk penyelesaian permanent.

---

**Jika perlukan bantuan untuk Firebase migration, saya boleh bantu step by step!**

# verify-indexed-literature

Custom AI Agent Skill (`SKILL.md`) untuk mencari artikel jurnal ilmiah, memverifikasi status indeksasi **SINTA** maupun **Scopus** menggunakan bukti resmi, serta mengumpulkan *full-text* PDF secara legal lengkap dengan *provenance manifest*.

## Transparansi Asal-Usul

Skill ini **dibuat custom dari nol** untuk kebutuhan riset literatur akademik (pencarian referensi jurnal terindeks SINTA dan Scopus yang bisa dipertanggungjawabkan), bukan hasil *fork* atau salinan modifikasi dari repositori skill pihak ketiga. Strukturnya mengikuti konvensi terbuka `SKILL.md` (YAML frontmatter `name` dan `description` + instruksi Markdown) agar langsung kompatibel lintas AI Coding Agent.

## Masalah yang Diselesaikan

Saat diminta mencari referensi jurnal, AI sering mengalami empat masalah klasik:
1. Mengarang sitasi, DOI, atau judul artikel yang tidak pernah ada.
2. Mengklaim jurnal terindeks SINTA atau Scopus hanya bermodal *badge* di situs penerbit, Google Scholar, atau SCImago tanpa cek sumber resmi.
3. Menganggap peringkat SINTA saat ini otomatis berlaku untuk artikel terbitan tahun lama.
4. Menyimpan halaman error HTML dari link berbayar lalu melaporkannya seolah PDF berhasil diunduh.

`verify-indexed-literature` memaksa AI Agent bekerja dengan aturan verifikasi ketat sebelum menghitung satu artikel pun sebagai referensi valid.

## 7 Guardrail Utama di Dalam Skill

1. **Pisahkan 4 lapisan verifikasi:** relevansi artikel, identitas jurnal (Judul + ISSN), status indeksasi jurnal, dan cakupan tahun publikasi.
2. **Wajib bukti indeks resmi:** gunakan profil jurnal resmi SINTA / SK akreditasi untuk SINTA, serta Scopus Sources / daftar resmi Elsevier untuk Scopus. *Badge* penerbit, Google Scholar, SCImago, dan listing pihak ketiga saja tidak dihitung cukup.
3. **Catatan metadata lengkap & jujur:** catat judul, daftar penulis, tahun, DOI, landing page publisher, tautan bukti resmi, tanggal akses bukti, serta pisahkan hasil observasi artikel dari rencana pemakaiannya di proyek/riset.
4. **Unduhan full-text legal saja:** ambil hanya dari endpoint terbuka publisher atau repositori resmi. Dilarang membypass autentikasi atau *paywall*; jika terkunci, cari salinan legal lain atau laporkan secara jujur bahwa full-text tidak tersedia.
5. **Validasi PDF nyata:** pertahankan PDF asli penerbit tanpa dimodifikasi. Validasi *PDF signature* (`%PDF`), keterbacaan file, jumlah halaman, kecocokan halaman pertama, dan hash duplikat. Halaman error HTML tidak dihitung sebagai PDF.
6. **Provenance manifest terpisah:** hasilkan manifest yang mudah dibaca manusia (`Markdown`) dan metadata terstruktur (`JSON`), pisahkan bukti indeks level-jurnal dari file PDF artikel, dan jangan pernah mencampur kandidat yang belum terverifikasi ke hitungan terverifikasi.
7. **Kebersihan direktori:** jangan menimpa file yang sudah ada, gunakan subfolder kategori yang jelas, ID stabil, dan nama file deskriptif.

## Struktur Repositori

```text
verify-indexed-literature/
├── SKILL.md                      # Instruksi inti Agent Skill
├── examples/
│   └── manifest-schema.json      # Contoh struktur metadata provenance terverifikasi
├── LICENSE                       # Lisensi MIT
└── README.md
```

## Cara Memasang & Menggunakan

### 1. Antigravity IDE
Salin folder repositori ini ke direktori skill Anda (misalnya `<skill-root>/verify-indexed-literature/SKILL.md`), lalu aktifkan di konfigurasi skill workspace atau global.

### 2. Codex / Claude Code / Agent Berbasis `SKILL.md`
Clone repositori ini ke folder skills agent Anda:

```bash
git clone https://github.com/QiuuDev/verify-indexed-literature.git
```

### Contoh Prompt Pemakaian

```text
Gunakan skill verify-indexed-literature untuk mencari 5 artikel jurnal terindeks SINTA 2 atau Scopus (2022-2026) tentang deteksi cyberbullying bahasa Indonesia. Verifikasi ISSN di sumber resmi, unduh hanya PDF open-access yang valid, dan buat manifest provenance di folder literature/.
```

## Lisensi

Dirilis di bawah lisensi **MIT** oleh **QiuuDev / BoringDev**. Bebas digunakan, dipelajari, dan disesuaikan untuk kebutuhan riset akademik maupun pengembangan workflow AI Agent.

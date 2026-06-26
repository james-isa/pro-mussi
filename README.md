# pro-mussi
# PANDUAN DEPLOY PROPERTYMUSLIM
## Live Hari Ini — Step by Step
*Linux Mint · Cloudflare · Google Sheets*

---

## CHECKLIST SEBELUM MULAI

- [ ] propertymuslim.com sudah pointing ke Cloudflare
- [ ] propertymuslim.web.id hosting di Domainesia
- [ ] Punya akun Google (untuk Sheets)
- [ ] Punya akun Cloudflare
- [ ] File HTML & Worker sudah di tangan

---

## TAHAP 1 — GOOGLE SHEETS (10 menit)

### 1.1 Buat Spreadsheet

1. Buka https://sheets.google.com
2. Buat spreadsheet baru
3. Rename Sheet1 → **LISTINGS**
4. Isi Row 1 (header) persis seperti ini:

```
id | title | location | price | badge | akad | tags | url | wa_number | active | kota | desc | image_emoji
```

### 1.2 Isi Data Contoh (Row 2 & 3)

**Row 2:**
```
PM-001 | Tandjung Hills Serpong | Serpong, Tangerang Selatan | Mulai Rp 800 Jt | Syariah | Murabahah | Tanpa BI Checking,Ready Stock,Cicilan Tetap | https://kawanhijrah.co.id/properti/ths | 6281234567890 | TRUE | Serpong | Hunian modern eksklusif di pusat pertumbuhan Serpong | 🏡
```

**Row 3:**
```
PM-002 | Amanah Garden Village | Tangerang Selatan | Mulai Rp 650 Jt | Promo | Murabahah | Cicilan Tetap,Green Concept,Komunitas Islami | https://kawanhijrah.co.id/properti/agv | 6281234567890 | TRUE | Tangerang | Cluster islami dengan konsep taman asri | 🌳
```

### 1.3 Publish Sheet

1. **File → Share → Publish to web**
2. Pilih: **LISTINGS** (bukan "Entire document")
3. Format: **Comma-separated values (.csv)**
4. Klik **Publish** → Konfirmasi OK
5. Copy URL yang muncul

### 1.4 Ambil Spreadsheet ID

Dari URL Google Sheets kamu:
```
https://docs.google.com/spreadsheets/d/SPREADSHEET_ID_ADA_DI_SINI/edit
```
Copy bagian antara `/d/` dan `/edit` — itulah SPREADSHEET_ID.

---

## TAHAP 2 — CLOUDFLARE WORKER (15 menit)

### 2.1 Deploy Worker via Dashboard (paling mudah)

1. Login https://dash.cloudflare.com
2. Klik **Workers & Pages** di sidebar kiri
3. Klik **Create Application**
4. Pilih **Create Worker**
5. Beri nama: `propertymuslim-api`
6. Klik **Deploy** (deploy dulu yang kosong)

### 2.2 Edit Worker

1. Setelah deploy, klik **Edit Code**
2. Hapus semua kode default
3. Paste seluruh isi file `propertymuslim-worker.js`
4. **Ganti SPREADSHEET_ID:**
   ```js
   SPREADSHEET_ID: 'GANTI_DENGAN_SPREADSHEET_ID_KAMU',
   ```
5. Klik **Save and Deploy**

### 2.3 Test Worker

Buka browser, akses:
```
https://propertymuslim-api.YOUR_SUBDOMAIN.workers.dev/ping
```
Harus muncul: `{"status":"ok","time":"..."}`

Lalu test listings:
```
https://propertymuslim-api.YOUR_SUBDOMAIN.workers.dev/listings
```
Harus muncul data dari Google Sheets.

### 2.4 Custom Domain (opsional tapi direkomendasikan)

1. Di halaman Worker → **Triggers** → **Custom Domains**
2. Tambahkan: `api.propertymuslim.com`
3. Cloudflare akan otomatis setup SSL

### 2.5 Update URL Worker di HTML

Buka `propertymuslim-com.html`, cari baris:
```js
const WORKER_URL = 'https://YOUR_WORKER_NAME.YOUR_SUBDOMAIN.workers.dev/listings';
```
Ganti dengan URL Worker kamu:
```js
const WORKER_URL = 'https://api.propertymuslim.com/listings';
// atau
const WORKER_URL = 'https://propertymuslim-api.namakamu.workers.dev/listings';
```

---

## TAHAP 3 — DEPLOY propertymuslim.web.id (10 menit)

### Opsi A: Cloudflare Pages (RECOMMENDED — gratis & cepat)

```bash
# Di terminal Linux Mint:
npm install -g wrangler

# Login Cloudflare
wrangler login

# Buat folder project
mkdir propertymuslim-webid && cd propertymuslim-webid

# Copy file HTML ke dalam folder, rename jadi index.html
cp ~/Downloads/propertymuslim-web-id.html ./index.html

# Deploy
wrangler pages deploy . --project-name=propertymuslim-webid
```

Setelah deploy:
1. Cloudflare Pages Dashboard → project `propertymuslim-webid`
2. **Custom Domains** → Tambah `propertymuslim.web.id`
3. Arahkan DNS domain ke Cloudflare Pages

### Opsi B: Upload Manual via Domainesia

1. Login cPanel Domainesia
2. **File Manager** → public_html
3. Upload `propertymuslim-web-id.html`
4. Rename jadi `index.html`
5. Done — langsung live!

---

## TAHAP 4 — DEPLOY propertymuslim.com (15 menit)

### 4.1 Via Cloudflare Pages (sama seperti web.id)

```bash
mkdir propertymuslim-com && cd propertymuslim-com
cp ~/Downloads/propertymuslim-com.html ./index.html
wrangler pages deploy . --project-name=propertymuslim-main
```

Lalu tambah custom domain `propertymuslim.com` di Cloudflare Pages.

### 4.2 Pastikan DNS Sudah Benar

Di Cloudflare DNS dashboard untuk propertymuslim.com:
```
Type: CNAME
Name: @
Target: propertymuslim-main.pages.dev
Proxy: ✓ (orange cloud ON)
```

---

## TAHAP 5 — META PIXEL + GA4 (5 menit)

### Ganti di KEDUA file HTML:

```html
<!-- Cari baris ini: -->
fbq('init', 'YOUR_PIXEL_ID');
<!-- Ganti YOUR_PIXEL_ID dengan ID dari Meta Business Manager -->

<!-- Cari baris ini: -->
gtag('config', 'G-XXXXXXXXXX');
<!-- Ganti G-XXXXXXXXXX dengan Measurement ID dari Google Analytics -->
```

### Nomor WhatsApp:
```html
<!-- Cari: -->
https://wa.me/6281234567890
<!-- Ganti dengan nomor WA aktif anak muda delegasimu -->
```

---

## TAHAP 6 — KV CACHE (opsional, untuk performa maksimal)

Jika traffic sudah mulai ramai, aktifkan KV untuk caching:

```bash
# Buat KV namespace
wrangler kv:namespace create "PM_CACHE"

# Salin ID yang muncul, tambahkan ke wrangler.toml:
[[kv_namespaces]]
binding = "PM_CACHE"
id = "ID_YANG_MUNCUL_TADI"
```

---

## VERIFIKASI AKHIR — CHECKLIST

- [ ] propertymuslim.web.id → buka di browser → live ✓
- [ ] propertymuslim.com → buka di browser → live ✓
- [ ] Worker `/ping` → response OK ✓
- [ ] Worker `/listings` → data dari Sheets muncul ✓
- [ ] Listing cards muncul di propertymuslim.com ✓
- [ ] Tombol WhatsApp berfungsi ✓
- [ ] Meta Pixel terpasang (cek via Meta Pixel Helper extension) ✓
- [ ] Google Analytics aktif (cek via GA Debugger) ✓
- [ ] Mobile view bagus di HP ✓

---

## STRUKTUR EKOSISTEM FINAL

```
propertymuslim.com          ← Platform utama
  └── Cloudflare Worker     ← api.propertymuslim.com/listings
        └── Google Sheets   ← DB_LISTINGS (kelola dari mana saja)

propertymuslim.web.id       ← SEO direktori & landing page
  └── Link ke propertymuslim.com untuk detail

Ekosistem links:
  → kawanhijrah.co.id       (agen properti)
  → akomodanetwork.com/gate-way-to-web3  (infrastruktur)
  → aiholistic.xyz/knowledge (edukasi & narasi)
```

---

## CARA UPDATE LISTING (untuk delegasi)

Cukup buka Google Sheets → edit data → Save.
Worker otomatis mengambil data terbaru dalam 5 menit.
**Tidak perlu sentuh kode sama sekali.**

---

## TROUBLESHOOTING

**Worker error "fetch gagal":**
→ Pastikan Spreadsheet sudah di-publish (bukan hanya shared)

**Listing tidak muncul:**
→ Pastikan kolom `active` diisi `TRUE` (huruf kapital)

**CORS error di browser:**
→ Pastikan domain sudah ditambahkan di `ALLOWED_ORIGINS` dalam Worker

https://propertymuslim.com :
→ Tunggu propagasi DNS maksimal 24 jam (biasanya <1 jam di Cloudflare)

---

*Dibuat untuk ekosistem Property Muslim — bagian dari Akomoda Network*
*Time is Precious Currency — Jim Koto, 2026*

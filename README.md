# Template Website Personal (DonatJS Kit)

Website profil satu halaman untuk dosen, peneliti, praktisi, atau profesional. Tanpa server, tanpa database, tanpa proses build. Cukup fork, ganti isinya, lalu terbitkan gratis lewat GitHub Pages.

Contoh hasil: <https://wawan.sismadi.com/>

Bila template ini bermanfaat, beri ⭐ **Star** pada [repositori aslinya](https://github.com/sismadi/site-wawan.sismadi.com).

## Daftar Isi

1. [Isi repositori](#isi-repositori)
2. [Fork dan Star](#1-fork-dan-star)
3. [Siapkan agar mudah diedit](#2-siapkan-agar-mudah-diedit-cukup-sekali)
4. [Ganti konten](#3-ganti-konten)
5. [Publikasikan](#4-publikasikan-ke-internet)
6. [Domain sendiri](#5-memakai-domain-sendiri-opsional)
7. [Daftar periksa](#daftar-periksa-sebelum-dibagikan)
8. [Bila bermasalah](#bila-bermasalah)

## Isi Repositori

| Berkas | Fungsi | Tindakan |
|---|---|---|
| `index.html` | Halaman utama, judul, SEO, pratinjau tautan | **Ubah** |
| `config.js` | Seluruh konten: menu, slide, bagian, karya, footer, foto | **Ubah** |
| `og.jpg` | Gambar saat tautan dibagikan (1200×630) | **Ganti** |
| `wawansismadi.jpeg` | Foto pemilik asli (400×400) | **Hapus** |
| `CNAME` | Domain kustom pemilik asli | **Hapus** atau ganti |
| `robots.txt`, `sitemap.xml` | Untuk mesin pencari | **Ubah** |
| `sw.js` | Service worker (PWA) | Biarkan |
| `index (1).html` | Salinan sisa unggahan | Hapus |
| `LICENSE` | Lisensi MIT | Pertahankan |

> Tampilan dan mesin halaman dimuat dari `https://kit.donat.id`. Website memerlukan layanan tersebut tetap aktif.

## 1. Fork dan Star

1. Buat akun di [github.com](https://github.com) lalu masuk.
2. Buka <https://github.com/sismadi/site-wawan.sismadi.com>.
3. Klik **⭐ Star** (kanan atas).
4. Klik **Fork**.
5. Pada **Repository name**, isi `USERNAME.github.io` (ganti `USERNAME` dengan nama akun Anda, huruf kecil). Alamat website Anda menjadi `https://USERNAME.github.io/`.
6. Klik **Create fork**.
7. Di repositori hasil fork, **hapus berkas `CNAME`**.

Jika Anda sudah punya repositori `USERNAME.github.io`, pakai domain sendiri (langkah 5). Penempatan di subfolder `USERNAME.github.io/nama-repo/` belum diuji.

**Ingin menyalin ke komputer?**

```bash
git clone https://github.com/USERNAME/USERNAME.github.io.git
cd USERNAME.github.io
python3 -m http.server 8000     # buka http://localhost:8000
```

## 2. Siapkan agar Mudah Diedit (cukup sekali)

**Penting:** pada template asli, isi `config.js` juga *tertanam* di dalam `index.html`. Akibatnya, mengubah `config.js` saja **tidak mengubah tampilan**.

Buka `index.html`, cari baris yang sangat panjang dan diawali:

```html
<script src="data:text/javascript;charset=utf-8,...
```

Ganti **seluruh baris itu** (sampai `</script>`) dengan:

```html
<script src="config.js" defer></script>
```

Jangan pindahkan posisinya: baris ini harus tetap berada setelah `dataset.js`.

Cara otomatis (di komputer, dari folder repositori):

```bash
python3 -c "import re;p='index.html';h=open(p,encoding='utf-8').read();h=re.sub(r'<script src=\"data:text/javascript[^\"]*\"','<script src=\"config.js\"',h);open(p,'w',encoding='utf-8').write(h)"
```

## 3. Ganti Konten

Di GitHub: buka berkas → ikon pensil ✏️ → ubah → **Commit changes**.

### 3.1 Identitas (`config.js`)

```js
var appInfo = {
 "nama": "Nama Anda",
 "organisasi": "Instansi Anda",
 "deskripsi": "Satu kalimat tentang Anda.",
 "prefix": "namaanda",     // huruf kecil tanpa spasi
 "warna": { ... }          // warna status pada simulasi alur
};
```

### 3.2 Tampilan dan isi halaman (`appLanding`)

| Kunci | Isi |
|---|---|
| `merek` | Nama di pojok atas |
| `demo` | Alamat website Anda |
| `kontak` | `mailto:email@anda.com` |
| `tema.palet` | `laut`, `hutan`, `senja`, `anggur`, `batu`, `mawar`, `emas` |
| `nav.tautan` | Menu: `["Teks menu","id-bagian"]` |
| `slides` | Spanduk atas. Teks dalam `[[ ]]` diberi sorotan |
| `bagian` | Bagian-bagian halaman (lihat di bawah) |
| `footer.tautan` | Tautan media sosial |

Jenis bagian (`tipe`):

| `tipe` | Kegunaan | Pada template |
|---|---|---|
| `angka` | Ringkasan pencapaian | Riset, hak cipta, sertifikasi |
| `kartu` | Kartu informasi | Profil, karir, keahlian, edukasi, industri |
| `sim` | Simulasi alur kerja | Alur konsultasi |
| `katalog` | Daftar karya dengan pencarian | Karya |
| `faq` | Judul dan penjelasan | Riset, tanya jawab |
| `cta` | Ajakan menghubungi | Kontak |

Contoh satu bagian kartu:

```json
{"tipe":"kartu","id":"profil","eyebrow":"Profil","judul":"Tentang saya","kolom":3,
 "item":[{"ikon":"code","judul":"Developer","teks":"Membangun aplikasi web."}]}
```

Ikon yang dipakai pada template: `code`, `database`, `lock`, `check`, `edu`, `person`, `web`, `mobile`, `file`.

Bagian yang tidak diperlukan boleh dihapus. Hapus juga menu di `nav.tautan` dan tombol yang menuju `id` tersebut.

### 3.3 Daftar karya (`dataset`)

```js
var datasetVersi = "2027-01-01a";   // ubah setiap kali data karya berubah

var dataset = {
  item: _T("slug|nama|kelompok|deskripsi", [
    ["karya-1?m=0","Judul Karya Pertama","Buku","Keterangan singkat."],
    ["karya-2?m=0","Judul Karya Kedua","Hak Cipta","Keterangan singkat."]
  ])
};
```

`slug` harus unik; pertahankan akhiran `?m=0`.

### 3.4 Foto profil

Unggah foto persegi Anda dengan nama `foto.jpg` (disarankan 400×400). Di `config.js`, cari komentar `// foto profil di blok kontak`. Di bawahnya ada dua baris sangat panjang: `var appProfil = ...` dan `(function(){...})();`. **Ganti keduanya** dengan:

```js
var appProfil = "foto.jpg";
(function(){var s=document.getElementById('profil-css')||document.head.appendChild(document.createElement('style'));s.id='profil-css';s.textContent='#kontak::before{content:"";display:block;box-sizing:border-box;width:180px;height:180px;margin:0 auto 16px;border-radius:50%;border:6px solid #fff;box-shadow:0 6px 24px rgba(0,0,0,.25);background:url("'+appProfil+'") center/cover}@media(min-width:720px){#kontak{position:relative;min-height:240px;padding-left:250px!important}#kontak::before{position:absolute;left:36px;top:50%;margin:0;transform:translateY(-50%)}}';})();
```

### 3.5 SEO dan pratinjau tautan (`index.html`)

Google dan WhatsApp membaca `index.html`, jadi bagian ini juga harus diganti:

- `<title>` dan semua `<meta>` (deskripsi, `og:*`, `twitter:*`)
- `<link rel="canonical">`
- Blok `<script type="application/ld+json">`
- Seluruh teks di dalam `<div class="seo"> ... </div>`

Ganti pula `og.jpg` dengan gambar Anda (1200×630), lalu ubah alamat di `sitemap.xml` dan `robots.txt`.

## 4. Publikasikan ke Internet

1. Buka repositori Anda → **Settings** → **Pages**.
2. **Source**: *Deploy from a branch*.
3. **Branch**: `main`, folder `/ (root)` → **Save**.
4. Tunggu beberapa menit, lalu buka `https://USERNAME.github.io/`.

Setiap commit berikutnya akan diterbitkan otomatis. Jika mengedit di komputer:

```bash
git add -A
git commit -m "Ganti konten dengan profil saya"
git push
```

## 5. Memakai Domain Sendiri (opsional)

1. **Settings → Pages → Custom domain**, isi domain Anda, lalu **Save**.
2. Di pengelola DNS:
   - Subdomain (`nama.domain.com`): record **CNAME** ke `USERNAME.github.io`
   - Domain utama (`domain.com`): record **A** ke `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Setelah DNS aktif, centang **Enforce HTTPS**.
4. Sesuaikan alamat di `index.html`, `config.js`, `sitemap.xml`, dan `robots.txt`.

## Daftar Periksa Sebelum Dibagikan

- [ ] `CNAME` milik pemilik asli sudah dihapus atau diganti
- [ ] Nama, email, media sosial, dan ID peneliti asli sudah diganti
- [ ] Foto asli dan `og.jpg` sudah diganti
- [ ] Daftar karya, paten, merek, dan hak cipta hanya berisi milik Anda
- [ ] Pencarian kata `sismadi` dan `wawan` di `index.html` dan `config.js` sudah bersih

## Bila Bermasalah

| Gejala | Solusi |
|---|---|
| Perubahan `config.js` tidak muncul | Pastikan langkah 2 sudah dilakukan |
| Masih menampilkan versi lama | Muat ulang paksa (Ctrl+Shift+R) atau buka mode privat |
| Halaman kosong atau berantakan | Periksa koma dan tanda kutip di `config.js` (F12 → Console) |
| Halaman 404 | Periksa nama repositori dan pengaturan Pages |

## Lisensi

[MIT](LICENSE) © 2026 Wawan Sismadi. Pertahankan pemberitahuan hak cipta ini pada salinan Anda. Data pribadi, foto, merek, dan daftar karya pemilik asli bukan bahan template; ganti dengan milik Anda.

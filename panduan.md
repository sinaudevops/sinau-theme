# Panduan Lengkap Sinau-Theme — Instalasi & Fitur

Selamat datang! Dokumen ini adalah panduan komprehensif untuk mengerti cara kerja **sinau-theme**, menginstalnya ke project Hugo baru, dan memaksimalkan semua fitur yang tersedia.

---

## Bagian 1: Instalasi & Migrasi ke Project Hugo Lain

### 1.1 Prasyarat

Tema ini **wajib** menggunakan:

- **Hugo Extended** (bukan versi standar)
  - Tema menggunakan SCSS pipeline (`resources.Get "scss/main.scss" | toCSS`), yang hanya tersedia di Hugo Extended.
  - **Perhatian:** File `themes/sinau-theme/hugo.toml` salah menyatakan `extended = false` — abaikan itu, gunakan Extended.
- **Versi Hugo minimum:** `0.116.0` (dari deklarasi theme; telah diuji dengan `0.161.0`).
- **Node.js/npm** (opsional): tema tidak pakai build-step npm; Alpine.js 3.15.11 tercantum di `package.json` tapi hanya sebagai referensi, bukan requirement.

### 1.2 Cara Memasang Tema ke Project Baru

1. **Copy folder tema:**
   ```bash
   # Di project Hugo Anda yang baru
   cp -r /path/to/sinaudevops/themes/sinau-theme ./themes/
   ```

2. **Set tema di `hugo.toml`:**
   ```toml
   theme = 'sinau-theme'
   ```

3. **Verifikasi:** Jalankan `HUGO_ENV=development hugo server -D` — tidak boleh ada error "partial not found" atau "shortcode not found".

Tema adalah **vendored directory** (bukan git submodule), jadi cukup dicopy langsung.

### 1.3 Konfigurasi `hugo.toml` — Referensi Lengkap

Berikut contoh konfigurasi minimal yang wajib ada di root `hugo.toml` Anda:

```toml
# URL dasar site
baseURL = 'https://yourdomain.com/'

# PENTING: Gunakan 'locale', bukan 'languageCode' (sudah deprecated)
locale = 'id'

# Judul site
title = 'Nama Blog Anda'

# Pagination: berapa artikel per halaman
[pagination]
  pagerSize = 6

# Kategori yang dianggap "konten utama" (posts vs pages)
[params]
  description = "Deskripsi singkat blog Anda"
  author = "alex"                           # Author default
  mainSections = ["posts"]                  # Section yang feed homepage/search

# ===== WAJIB untuk SETIAP blog =====

# Definisikan semua author di sini
[[params.authors]]
  id = "alex"
  name = "Alex Rivera"
  bio = "Cloud Architect & Open Source Enthusiast."
  avatar = "https://i.pravatar.cc/150?u=alex"
  github = "https://github.com/alex"
  linkedin = "https://linkedin.com/in/alex"

[[params.authors]]
  id = "budi"
  name = "Budi Santoso"
  bio = "DevOps Specialist."
  avatar = "https://i.pravatar.cc/150?u=budi"

# Social links (tampil di navbar, footer, follow CTA)
[[params.social]]
  name = "Twitter"
  url = "https://twitter.com/youraccount"
  icon = "brand-twitter"

[[params.social]]
  name = "GitHub"
  url = "https://github.com/youraccount"
  icon = "brand-github"

# Follow CTA (RSS + Social media, pengganti newsletter lama)
[params.followCta]
  title = "Jangan Lewatkan Update Terbaru"
  description = "Ikuti catatan teknis via RSS atau media sosial."
  rssText = "Ikuti via RSS"

# Footer
[params.footer]
  logo = "yourname."
  copyright = "yourname. Blog teknis pribadi."

# Analytics (Umami/Plausible/Google) — opsional
[params.analytics]
  [params.analytics.umami]
    id = ""                               # Masukkan Umami website ID
    server = "https://analytics.umami.is" # Atau self-hosted URL
  [params.analytics.plausible]
    domain = ""                           # Masukkan domain Plausible
    server = "https://plausible.io"       # Atau self-hosted URL
  [params.analytics.google]
    id = ""                               # Masukkan Google Analytics 4 ID

# Image processing defaults
[imaging]
  resampleFilter = "Lanczos"
  quality = 82
  anchor = "smart"

# Taxonomies: kategori, tags, series
[taxonomies]
  category = 'categories'
  tag = 'tags'
  series = 'series'

# Table of Contents settings (H2-H3 hanya)
[markup]
  [markup.tableOfContents]
    startLevel = 2
    endLevel = 3
    ordered = false
  [markup.highlight]
    lineNos = true
    noClasses = false
    style = "github"

# Output formats: HTML, RSS, JSON (JSON wajib untuk search)
[outputs]
  home = ["HTML", "RSS", "JSON"]
```

### 1.4 Struktur Konten

Gunakan **Leaf Bundle** pattern untuk setiap artikel:

```
content/
└── posts/
    └── judul-artikel/
        ├── index.md          # Front matter + isi artikel
        ├── featured.jpg      # Gambar hero (auto-diproses ke WebP + srcset)
        └── (file lain yang dibutuhkan)
```

File `index.md` minimal:

```yaml
---
title: "Judul Artikel"
date: 2026-04-21T14:00:00+07:00
draft: false
author: "alex"                    # Harus cocok dengan params.authors[].id
description: "Ringkasan singkat untuk preview di homepage."
image: "featured.jpg"             # Gambar di folder yang sama
categories: ["Linux"]
tags: ["server", "docker"]
series: ["Panduan Docker"]        # Array, bisa kosong []
featured: false                   # Set true untuk slider POPULER
editorspick: false                # Set true untuk section PILIHAN PENULIS
---

Isi artikel Anda di sini...
```

**Catatan:** `archetypes/default.md` hanya mengisi `title`, `date`, `draft` — field lain harus ditambah manual.

### 1.5 Dependency Eksternal (CDN)

Semua dependency dimuat dari CDN, tanpa build step local:

| Library | Versi | Dipakai untuk | Catatan |
|---------|-------|---------------|---------|
| Google Fonts (Inter) | Latest | Typography | Font CSS2 API tanpa versionning |
| Splide.js | 4.1.4 | Homepage slider | Hanya dimuat di halaman utama |
| Fuse.js | 7.0.0 | Search | Lazy-loaded saat search modal dibuka |
| Alpine.js | 3.15.11 | JS framework | Listed di package.json, bukan wajib pakai saat ini |

Semua dimuat di `themes/sinau-theme/layouts/_default/baseof.html`.

### 1.6 Deploy ke Netlify (dan Platform Lain)

#### Deploy ke Netlify

Sertakan `netlify.toml` di root repo:

```toml
[build]
  publish = "public"
  command = "hugo --gc --minify"

[build.environment]
  HUGO_VERSION = "0.161.0"

[context.production]
  command = "hugo --gc --minify -b $URL"
  environment = { HUGO_ENV = "production", HUGO_BASEURL = "$URL" }

[context.branch-deploy]
  command = "hugo --gc --minify -b $DEPLOY_PRIME_URL"
  environment = { HUGO_ENV = "development" }

[context.deploy-preview]
  command = "hugo --gc --minify -b $DEPLOY_PRIME_URL"
  environment = { HUGO_ENV = "development" }
```

Env var penting:
- `HUGO_ENV`: "production" vs "development" → mengontrol apakah analytics script diinjeksi (lihat Bagian 2.16).
- `HUGO_BASEURL` / `-b` flag: pastikan URL correct untuk canonical tags dan RSS.

#### Deploy ke Platform Lain (Vercel, GitHub Pages, dsb)

Tema memakai **`os.Getenv "HUGO_ENV"`** untuk gating analytics, bukan `hugo.Environment` bawaan Hugo. Implikasi:

- Jika Anda **tidak set** env var `HUGO_ENV`, analytics akan **selalu aktif** — termasuk saat local testing (`hugo server` tanpa var itu dianggap bukan "development").
- **Solusi**: Set `HUGO_ENV=development` di lingkungan build Anda (Vercel env vars, GitHub Actions, dsb) saat testing/staging, dan biarkan kosong atau `HUGO_ENV=production` saat production build.

Contoh GitHub Actions:

```yaml
- name: Build production site
  env:
    HUGO_ENV: production
  run: hugo --gc --minify -b ${{ secrets.SITE_URL }}
```

### 1.7 Checklist Verifikasi Instalasi

Jalankan kedua command ini dan pastikan tidak ada error:

```bash
# Development (analytics mati)
HUGO_ENV=development hugo server -D

# Production build (analytics aktif)
HUGO_ENV=production hugo --gc --minify
```

Checklist:
- [ ] Tidak ada error `partial not found` / `shortcode not found`.
- [ ] Homepage muncul dengan 3 section: POPULER (slider), PILIHAN PENULIS, ARTIKEL TERBARU.
- [ ] Single post page menampilkan progress bar, table of contents, author bio.
- [ ] Navbar hamburger menu muncul di mobile (<768px).
- [ ] Search icon di navbar fungsional (modal muncul).
- [ ] RSS link muncul di Follow CTA section.

---

## Bagian 2: Panduan Fitur & Front Matter

### 2.1 Homepage — 3 Section Utama

Homepage (`layouts/index.html`) menampilkan tiga section **hanya di halaman 1** (tidak muncul di halaman 2, 3, dst):

1. **Slider "POPULER"** (Splide.js)
   - Tampilkan max 6 artikel dengan `featured: true`.
   - Fallback: 6 artikel terbaru kalau tidak ada yang `featured: true`.
   - Gambar diambil dari front matter `image:`.

2. **Section "PILIHAN PENULIS"** (2 kartu besar)
   - Tampilkan max 2 artikel dengan `editorspick: true`.
   - Fallback: 2 artikel terbaru yang punya `image:`.
   - Overlay teks di atas gambar.

3. **Grid "ARTIKEL TERBARU"** (berpaginasi)
   - Tampil di halaman 1, 2, 3, dst.
   - Paginate per 6 artikel (configurable via `[pagination] pagerSize` di `hugo.toml`).
   - Setiap kartu punya image, kategori badge, title, excerpt.

### 2.2 Referensi Front Matter Lengkap

| Field | Tipe | Default | Efek | File yang Baca |
|-------|------|---------|------|---|
| `title` | string | (wajib) | Judul artikel | Semua template |
| `date` | datetime | (wajib) | Tanggal publikasi; sorting | Metadata, sorting |
| `draft` | bool | false | Exclude dari build kecuali `-D` flag | Hugo core |
| `author` | string | `params.author` | Author ID; harus cocok `params.authors[].id` | `single.html`, `seo/schema.html` |
| `description` | string | auto (summary) | Meta description, preview di cards | Banyak: `list.html`, `index.html`, dsb. |
| `categories` | []string | [] | Taxonomy; tampil sebagai badge di article header | `article-header.html` |
| `tags` | []string | [] | Taxonomy; untuk halaman tag | Taxonomy pages |
| `series` | []string | [] | Taxonomy; series nav widget muncul di single post | `series-nav.html` |
| `featured` | bool | false | Include di slider POPULER | `featured-posts.html:8` |
| `editorspick` | bool | false | Include di section PILIHAN PENULIS | `editors-pick.html:8` |
| `image` | string | (fallback Unsplash) | Featured image; diproses srcset+WebP via `image.html` | `article-header.html`, list, schema |
| `quote` | string | (none) | Hero pull-quote di bawah title | `article-header.html:30` |
| `followCta` | bool | true | Opt-out: set `false` untuk hide RSS/social CTA di halaman itu | `follow-cta.html:8` |
| `toc` | bool tri-state | unset | `true` = force show; `false` = force hide; unset = auto jika >400 words | `toc.html:2,5` |
| `comments` | bool | true | Opt-out: set `false` untuk hide Disqus di halaman itu | `comments.html:7` |
| `showAuthor` | bool | true | Opt-out: set `false` untuk hide author bio box | `single.html:18` |
| `tableStyle` | string | (default "modern") | Page-level default style untuk shortcode `custom-table` | `shortcodes/custom-table.html:1` |

Contoh front matter lengkap:

```yaml
---
title: "Setup Docker di VPS Ubuntu 22.04"
date: 2026-04-21T14:00:00+07:00
draft: false
author: "budi"
description: "Panduan lengkap instalasi Docker Engine dan docker-compose di VPS Ubuntu 22.04 LTS."
image: "featured.jpg"
categories: ["DevOps"]
tags: ["docker", "vps", "ubuntu"]
series: ["Panduan Docker"]
featured: true
editorspick: false
quote: "Docker adalah future of deployment."
toc: true
comments: true
showAuthor: true
tableStyle: "modern"
---
```

### 2.3 Gambar & Optimasi Otomatis

Tema menyediakan `themes/sinau-theme/layouts/partials/image.html` yang otomatis:

- Deteksi gambar lokal (di page bundle) vs eksternal URL.
- Untuk gambar lokal: generate **srcset dengan 2 resolusi** (400w, 800w) dalam **format WebP** (quality 80).
- Inject `sizes` attribute (responsive breakpoints).
- Inject `width`/`height` untuk prevent Cumulative Layout Shift (CLS).
- Untuk elemen LCP (featured slider, hero image): auto-set `loading="eager" fetchpriority="high"`.

Semua otomatis — Anda cukup:

1. Letakkan gambar di folder post (leaf bundle).
2. Isi front matter: `image: "nama-gambar.jpg"`.
3. Tema handle sisanya.

**Contoh:**
```
content/posts/my-post/
├── index.md          # image: "featured.jpg"
└── featured.jpg      # Gambar 800x600px, format JPEG
```

Saat build, `featured.jpg` akan:
- Di-resize ke 400px + 800px.
- Dikonversi ke WebP.
- Rendered dengan srcset + sizes.

### 2.4 Table of Contents (TOC)

TOC muncul otomatis di single post berdasarkan aturan:

- Default: Muncul jika artikel **>400 kata**.
- Manual show: Tambah `toc: true` di front matter → force show meski pendek.
- Manual hide: Tambah `toc: false` → force hide meski panjang.

TOC hanya menangkap **H2 dan H3** headings (H1 dan H4+ diabaikan). Configure di `hugo.toml`:

```toml
[markup.tableOfContents]
  startLevel = 2
  endLevel = 3
  ordered = false
```

### 2.5 Series Navigation

Tambahkan artikel ke series dengan:

```yaml
series: ["Nama Series"]
```

Widget "SERIES" otomatis muncul di single post, menampilkan:

- Semua artikel dalam series yang sama (urut by date).
- Menandai post yang sedang dibaca dengan emoji 👉 (bukan link).
- Link ke post lain dalam series.

Jika post tidak punya `series:` atau `series: []`, widget tidak tampil.

### 2.6 Sistem Author

**Setup di `hugo.toml`:**

```toml
[[params.authors]]
  id = "alex"
  name = "Alex Rivera"
  bio = "Cloud Architect. Penggemar Go & Kubernetes."
  avatar = "https://i.pravatar.cc/150?u=alex"
  github = "https://github.com/alex"
  linkedin = "https://linkedin.com/in/alex"
  twitter = "https://twitter.com/alex"
```

**Pakai di post:**

```yaml
author: "alex"
```

**Efek:**
- Bio box muncul di single post dengan nama, avatar, bio, social links.
- Schema.org Article schema include author.
- Opt-out: `showAuthor: false` → bio box tidak tampil (tapi author tetap di schema).

**Fallback jika author ID tidak ditemukan:** Bio box diam-diam tidak tampil (no error).

**Halaman Tentang:** File `content/tentang.md` dengan layout `tentang` menampilkan semua author sekaligus dalam grid.

### 2.7 Related Posts ("Baca Juga")

Muncul di bawah single post content (section "BACA JUGA"), otomatis via Hugo's `.Related` feature.

- Fallback: jika `.Related` kosong, tampilkan 4 artikel terbaru dari `params.mainSections`.
- Urut by date.

Tidak ada config — fully otomatis.

### 2.8 Komentar Disqus

Tampil di bawah related posts (section "Komentar/Diskusi").

**Aktivasi:**

1. Setup Disqus shortname (e.g., "mysite-disqus").
2. Di `hugo.toml`: isi `disqusshortname = "mysite-disqus"` (atau kosongkan untuk non-aktif).
3. Jika deploy ke Netlify, gunakan env var: `HUGO_PARAMS_DISQUSSHORTNAME` di Netlify dashboard (lebih aman).

**Opt-out per halaman:** Tambah `comments: false` di front matter → Disqus tidak tampil di halaman itu.

### 2.9 Follow CTA (RSS + Social Media)

Pengganti form newsletter lama (yang sudah di-remove). Muncul di akhir setiap halaman.

**Setup di `hugo.toml`:**

```toml
[params.followCta]
  title = "Jangan Lewatkan Update Terbaru"
  description = "Ikuti catatan teknis via RSS atau media sosial."
  rssText = "Ikuti via RSS"

[[params.social]]
  name = "Twitter"
  url = "https://twitter.com/youraccount"
  icon = "brand-twitter"

[[params.social]]
  name = "GitHub"
  url = "https://github.com/youraccount"
  icon = "brand-github"
```

**Opt-out per halaman:** `followCta: false` → section tidak tampil.

### 2.10 Shortcode: `custom-table`

Ubah tabel Markdown biasa menjadi 3 gaya berbeda.

**Syntax:**

```markdown
{{< custom-table style="modern" >}}
| Header 1 | Header 2 |
| :--- | :--- |
| Data 1 | Data 2 |
{{< /custom-table >}}
```

**Gaya & Contoh:**

#### A. Style "modern" (default)
Tabel rapi dengan header berwarna, shadow lembut.

```markdown
{{< custom-table style="modern" >}}
| Kategori | Aplikasi |
| :--- | :--- |
| Database | PostgreSQL, MySQL |
| Monitoring | Prometheus, Grafana |
{{< /custom-table >}}
```

#### B. Style "badge"
Kolom ke-2 diubah menjadi badges (kotak berwarna biru). **Wajib 2 kolom**, kolom ke-2 berisi item terpisah koma.

```markdown
{{< custom-table style="badge" >}}
| Kategori | Stack |
| :--- | :--- |
| Backend | Go, Python, Node.js |
| DevOps | Docker, Kubernetes, Terraform |
{{< /custom-table >}}
```

#### C. Style "card"
Tabel berubah jadi layout kartu (sangat mobile-friendly). **Wajib 2 kolom**, kolom 1 = title, kolom 2 = items terpisah koma.

```markdown
{{< custom-table style="card" >}}
| Service | Features |
| :--- | :--- |
| Nginx | Reverse Proxy, SSL, Caching |
| Traefik | Auto HTTPS, Load Balancing, API Gateway |
{{< /custom-table >}}
```

**Front matter default:** Jika Anda ingin gaya yang sama di semua tabel satu artikel:

```yaml
tableStyle: "badge"
```

Maka Anda tidak perlu `style="badge"` di setiap shortcode.

### 2.11 Shortcode & Sistem Icon

Tema pakai SVG icons dari Tabler Icons set, dimuat inline via Hugo Pipes (no HTTP requests).

**Syntax di content:**

```markdown
Klik {{< icon name="copy" >}} untuk menyalin.
```

**Template:**

```html
{{ partial "icon.html" (dict "name" "calendar" "class" "my-class") }}
```

**Daftar icon tersedia:**
- `brand-github`, `brand-linkedin`, `brand-twitter`
- `calendar`, `check`, `clock`, `copy`
- `home`, `list-details`, `mail`, `rss`, `search`

**Nambah icon baru:**

1. Cari SVG dari [Tabler Icons](https://tabler.io/icons).
2. Save di `themes/sinau-theme/assets/icons/nama-icon.svg`.
3. Pastikan SVG punya `stroke="currentColor"` (biar bisa dicolor via CSS).
4. Pakai di content: `{{< icon name="nama-icon" >}}`.

### 2.12 Pencarian (Fuse.js)

Klik icon search di navbar → modal search muncul.

Cara kerja:

1. **First load:** /index.json di-fetch (lazy, baru saat modal dibuka).
2. **Loading state:** Spinner + "Memuat indeks pencarian..." tampil selama fetch.
3. **Error handling:** Jika fetch gagal, pesan error friendly: "Gagal memuat data pencarian. Coba lagi nanti."
4. **Search:** Fuse.js fuzzy-search di client-side. Hit enter atau ketik untuk filter.
5. **Results:** Max 10 hasil, searchable di title, category, summary, content.

**Index generation:** Otomatis via `[outputs] home = ["HTML", "RSS", "JSON"]` di `hugo.toml`. Wajib ada JSON format.

### 2.13 Kategori, Tag, Series & Archive

**Halaman Taksonomi** (`/categories/`, `/tags/`, `/series/`):
- Tampilkan semua term dalam taksonomi itu sebagai grid kartu.
- Setiap kartu punya nama term + jumlah artikel dalam term.

**Halaman Spesifik Term** (`/categories/linux/`, `/tags/docker/`, dsb):
- Tampilkan semua artikel yang tagged/categorized dengan term itu.
- Render sebagai grid kartu (sama seperti list.html).

**Halaman `/archive`:**
- Group semua artikel by tahun.
- Format: **Tahun** → list artikel (date, title, kategori).
- Otomatis difilter: hanya artikel dari `params.mainSections` (default `["posts"]`), bukan pages/tentang/dsb.

### 2.14 Navigasi Mobile

Hamburger menu dropdown muncul di bawah breakpoint **tablet** (<768px).

- Top navbar menjadi:
  - Logo + brand (kiri).
  - Hamburger icon (kanan).
- Klik hamburger → dropdown menu.
- Menu items: Catatan, Kategori, Series, Archive, Tentang.

Otomatis via `themes/sinau-theme/layouts/partials/navbar.html`.

### 2.15 SEO Otomatis

Tema auto-generate:

1. **Schema.org JSON-LD:**
   - `Article` schema (headline, image, datePublished, author, description).
   - `BreadcrumbList` schema (navigation trail).
   - Auto-build dari front matter.

2. **Meta tags:**
   - `<title>` (title + site title).
   - `<meta name="description">` (description atau summary).
   - Open Graph tags (untuk WhatsApp, Facebook, LinkedIn preview).
   - Twitter Cards.

3. **Canonical URL:** Auto-generated, prevent duplicate content.

4. **RSS auto-discovery:** `<link rel="alternate" type="application/rss+xml" href="/index.xml">` di `<head>`.

**Setup:**
- Isi `description` di front matter (recommended: 150-160 chars).
- Isi `image:` (untuk og:image + schema image).
- Isi `author:` (untuk author schema).

### 2.16 Analitik (Umami / Plausible / Google Analytics)

Tema support 3 platform analytics popular. Semua opsional & configurable.

**Setup di `hugo.toml`:**

```toml
[params.analytics]
  [params.analytics.umami]
    id = "your-website-id"
    server = "https://analytics.umami.is"  # Atau self-hosted URL
  [params.analytics.plausible]
    domain = "yourdomain.com"
    server = "https://plausible.io"        # Atau self-hosted URL
  [params.analytics.google]
    id = "G-XXXXXXXXXX"  # Google Analytics 4 Gtag ID
```

**Penting: Gating Mechanism**

Tema menggunakan `os.Getenv "HUGO_ENV"` (env var eksplisit) untuk mengontrol apakah script analytics diinjeksi:

- **`HUGO_ENV=development`** → Analytics **TIDAK** diinjeksi.
- **`HUGO_ENV=production`** (atau unset) → Analytics diinjeksi.

Ini **berbeda dari** `hugo.Environment` bawaan Hugo. Implikasi:

- Di Netlify: contexts sudah handle ini (production context set `HUGO_ENV=production`; branch-deploy/preview set `HUGO_ENV=development`).
- **Di platform lain:** Anda **wajib** set `HUGO_ENV` secara eksplisit, atau analytics akan muncul di development juga (termasuk local `hugo server`).

**Contoh Vercel:**

```yaml
# vercel.json atau Vercel dashboard
{
  "env": {
    "HUGO_ENV": "production"
  }
}
```

**Contoh GitHub Actions:**

```yaml
- name: Build
  env:
    HUGO_ENV: production
  run: hugo --gc --minify
```

### 2.17 Copy-to-Clipboard Kode

Setiap code block syntax-highlighted otomatis dapet tombol "Copy" di pojok kanan atas.

- **Berhasil:** Icon berubah checkmark hijau, revert ke icon copy setelah 2 detik.
- **Gagal** (API clipboard unavailable / permission denied): Icon berubah X merah, revert 2 detik.
- Text content di-copy (bukan HTML/styling).

Fully otomatis via `themes/sinau-theme/assets/js/copy-code.js`.

### 2.18 Reading Progress Bar

Single post page punya progress bar horizontal di top, menunjukkan % halaman yang sudah dibaca.

- Hanya tampil di `.IsPage` (single post), tidak di homepage/list/taxonomy.
- Safe dari artikel pendek (jika artikel lebih pendek dari viewport, progress bar aman menampilkan 0% bukan NaN/Infinity).
- Otomatis via `themes/sinau-theme/assets/js/progress.js`.

---

## Bagian 3: Tips & Best Practices

### 3.1 Struktur Artikel yang Baik

```markdown
---
title: "Judul yang Deskriptif"
date: 2026-04-21T14:00:00+07:00
description: "Ringkasan 1-2 kalimat, <160 chars."
author: "nama-author"
image: "featured.jpg"
categories: ["Kategori Utama"]
tags: ["tag1", "tag2"]
series: ["Series Nama"]
featured: false
editorspick: false
toc: true
---

# Intro paragraph (2-3 kalimat)

Paragraf pertama sebagai konteks pembaca.

## H2 Main Section

Isi konten di sini...

### H3 Sub-section

Details lebih detail...
```

### 3.2 Gambar: Tips

- **Format:** JPG untuk fotografi, PNG untuk screenshot. Tema handle konversi ke WebP otomatis.
- **Resolusi:** Minimal 800px lebar (akan di-resize ke 400/800px otomatis). Aspect ratio 16:9 paling baik.
- **File size:** 30-100 KB sebelum proses (tema compress via WebP).
- **Nama:** Beri nama descriptive (bukan `image.jpg`, tapi `nginx-reverse-proxy.jpg`).

### 3.3 SEO Checklist per Artikel

- [ ] `title`: Descriptive, <60 chars.
- [ ] `description`: 150-160 chars, ada keyword.
- [ ] `image`: Landscape 16:9, descriptive filename.
- [ ] `categories`: Max 1-2, exact.
- [ ] `tags`: 3-5 relevant tags.
- [ ] **First paragraph:** Clickable, summarize article.
- [ ] **Headings:** H2 untuk main sections, H3 untuk sub-sections, hierarki logical.

### 3.4 Analytics Privacy

Jika pakai Plausible atau Umami: kedua-duanya privacy-respecting (no cookies for tracking). Umami bisa self-hosted. Google Analytics track lebih aggressive.

---

## Appendix: File Reference

Key files dalam tema:

| File | Fungsi |
|------|--------|
| `themes/sinau-theme/layouts/_default/baseof.html` | Layout root (navbar, footer, CSS/JS injection) |
| `themes/sinau-theme/layouts/_default/single.html` | Single post template |
| `themes/sinau-theme/layouts/_default/list.html` | List page (categories/tags/archive terms) |
| `themes/sinau-theme/layouts/index.html` | Homepage |
| `themes/sinau-theme/layouts/partials/image.html` | Image optimizer (srcset, WebP, sizes) |
| `themes/sinau-theme/layouts/partials/follow-cta.html` | RSS + social follow section |
| `themes/sinau-theme/layouts/partials/series-nav.html` | Series navigation widget |
| `themes/sinau-theme/layouts/partials/toc.html` | Table of contents |
| `themes/sinau-theme/assets/js/main.js` | Hamburger menu, Alpine.js init |
| `themes/sinau-theme/assets/js/copy-code.js` | Copy button logic |
| `themes/sinau-theme/assets/js/progress.js` | Reading progress bar |
| `themes/sinau-theme/assets/scss/main.scss` | SCSS entry (Pipes pipeline) |
| `themes/sinau-theme/layouts/shortcodes/custom-table.html` | Table styling shortcode |
| `themes/sinau-theme/layouts/shortcodes/icon.html` | Icon shortcode |

---

Selamat menulis! Jika ada pertanyaan atau menemukan bug, silakan buka issue di repo tema.

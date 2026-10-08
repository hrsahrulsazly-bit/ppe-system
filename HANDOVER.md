# HANDOVER — Sistem Pengurusan & Serahan PPE

Dokumen serahan untuk sesiapa (atau sesi Claude Code baharu) yang akan menyambung, mengubah suai, atau menggunakan semula sistem ini dalam app lain. Semua teks antara muka dalam **Bahasa Malaysia**.

> Jangan letak kunci/rahsia dalam fail ini atau dalam repo. Repo ini **awam** buat masa ini (lihat §10).

---

## 1. Ringkasan

Aplikasi web untuk permohonan dan serahan Peralatan Perlindungan Diri (PPE) di syarikat (SR GROUP).

| Pengguna | Akses | Buat apa |
|---|---|---|
| **Pekerja** | Awam, tanpa log masuk (`/`) | Cari nama → pilih PPE yang layak ikut jawatan → hantar permohonan. Staf baru boleh daftar di `/daftar`. |
| **HR** | Log masuk Supabase Auth (`/hr/login` → `/hr/dashboard`) | Lulus/tolak permohonan (laras kuantiti), urus stok (ikut saiz), urus pekerja, lulus pendaftaran staf baru, lihat rekod, muat turun PDF serahan, import/eksport Excel. |

Status: **berfungsi dan live**. Tiada ujian automatik. Sumber keperluan asal ialah dokumen "Spesifikasi Sistem PPE" (disediakan untuk Sahrul HR, 4 Sep 2026, bukan dalam repo); bahagian §5 di bawah ialah peraturan bisnes yang telah disahkan, termasuk perubahan selepas spesifikasi itu.

## 2. Infrastruktur & akaun

| Komponen | Butiran |
|---|---|
| **Kod** | GitHub `hrsahrulsazly-bit/ppe-system`, cabang `main` (awam; dirancang jadi private, §10) |
| **Hosting** | Vercel, team **"Sahrul HR"** (`sahrul-hr`), projek `ppe-system`, sambung native ke repo di atas. Push ke `main` → auto-deploy. |
| **Pangkalan data + Auth** | Supabase projek **"PPE Track"**, ref `koqysvufxsakylxchqky`, URL `https://koqysvufxsakylxchqky.supabase.co`, region Sydney (`ap-southeast-2`) |
| **Env vars** (Vercel + `.env.local`) | Hanya dua: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (kunci anon awam, format JWT lama `eyJ...`; ambil di Supabase → Settings → API). Kod **tidak** menggunakan `service_role` key. `.env.local.example` ada dalam repo (placeholder sahaja); `.env.local` tidak (diabaikan git). |
| **Akaun HR** | Dicipta manual di Supabase → Authentication → Users → Add user (Auto Confirm). Tiada halaman jemput staf HR. **"Allow new users to sign up" mesti dimatikan** (§4, §10 isu 1). |

**Projek Vercel lama (bahan buangan):** projek `ppe-system` di akaun Vercel peribadi `sharull92` (Hobby) disambung ke repo salinan `sharull92/ppe-system`. Ia dicipta tersilap semasa persediaan awal dan **tidak lagi digunakan**; ia sentiasa "Blocked" bila saya push dari akaun `hrsahrulsazly-bit` (Hobby tak sokong collaborator). Cadangan: padam projek itu dan repo `sharull92/ppe-system` supaya tidak keliru. Remote git `vercel-deploy` dalam klon tempatan menunjuk ke repo itu dan boleh dibuang (`git remote remove vercel-deploy`).

## 3. Stack

Next.js **16.3** (App Router, Turbopack) · React 19 · TypeScript · Tailwind CSS 4 · Supabase (`@supabase/ssr` + `supabase-js`) · `jspdf` + `jspdf-autotable` (PDF) · `xlsx` / SheetJS (Excel) · `lucide-react` (ikon). Node 20.9+.

**PENTING — Next.js 16 berbeza daripada yang biasa:** `AGENTS.md` dalam repo meminta baca `node_modules/next/dist/docs/` sebelum tulis kod. Perkara yang sudah menggigit:
- `middleware.ts` ditukar nama kepada **`proxy.ts`** (fungsi `proxy`), lihat [proxy.ts](proxy.ts).
- `cookies()` mesti `await`.
- ESLint (`react-hooks/set-state-in-effect`) menandakan `setState` dalam `useEffect`; pemuatan data semasa mount ditandakan dengan `eslint-disable-next-line ... -- initial data load on mount`.

Arahan: `npm install` · `npm run dev` (port 3000) · `npm run build` · `npm run lint`. Build dan lint mesti bersih sebelum push.

## 4. Seni bina & model keselamatan

Semua halaman HR ialah **client component** yang memanggil Supabase terus dari browser (tiada API route). Keselamatan bergantung sepenuhnya pada **Row Level Security (RLS)** dan fungsi RPC.

**Pekerja (kunci anon) hanya boleh:**
- `SELECT` dari view **`employees_public`** (id, staf_id, comp_code, branch, nama, jawatan; tanpa `ic_number`) untuk carian nama. Had 10 hasil hanya di klien: sesiapa dengan kunci anon boleh memuat turun **seluruh direktori** ini melalui REST (§10 isu 8).
- `SELECT` dari view `ppe_items_public` (tanpa stok) — dibenarkan tetapi tidak digunakan kod — dan dari `settings` (nama syarikat).
- `INSERT` ke `requests` (polisi hanya `status='pending'`; lajur lain tidak dikunci, §10 isu 7) dan ke `employee_registrations` (mesti `status='pending'`, proses null, ada had panjang).
- Tidak boleh baca/ubah/padam apa-apa lain. Tiada akses langsung ke `employees`, `ppe_items` (mengandungi stok), mahupun baca balik rekod yang dihantar. Panggilan `.insert()` sengaja **tanpa `.select()`** kerana anon tiada polisi SELECT pada jadual itu.

**HR (authenticated)** — akses penuh melalui polisi `auth.role() = 'authenticated'` pada semua jadual. Tiada peranan admin vs biasa, **tiada senarai putih HR: sesiapa yang berjaya log masuk dianggap HR penuh.** Maka pendaftaran awam Supabase Auth ("Allow new users to sign up", lalai HIDUP) mesti dimatikan; jika tidak, sesiapa dengan kunci anon boleh `signUp` dan mendapat akses HR (§10 isu 1). Kod tidak dapat menetapkan ini; ia tetapan papan pemuka Supabase.

**Perlindungan laluan:** [proxy.ts](proxy.ts) (matcher `/hr/:path*`) memanggil `updateSession` dalam [lib/supabase/middleware.ts](lib/supabase/middleware.ts): `/hr/dashboard/*` tanpa sesi → `/hr/login?redirectTo=...`; `/hr/login` dengan sesi → `/hr/dashboard/inbox`. [app/hr/dashboard/layout.tsx](app/hr/dashboard/layout.tsx) menyemak semula di server.

**Fungsi RPC (`security definer`)** — lulus/tolak dilakukan dalam satu transaksi Postgres: `approve_request`, `reject_request`, `approve_employee_registration`, `reject_employee_registration`. Migrasi 0003 menarik balik `EXECUTE` daripada `public`/`anon` dan memberi kepada `authenticated` sahaja (sebelum itu pengguna tanpa log masuk boleh memanggil `approve_request`). Fungsi baharu yang `security definer` **mesti** diberi `revoke ... from public, anon` dan semakan `auth.role()` dalam badan fungsi. Perhatian: hanya dua RPC pendaftaran mempunyai semakan `auth.role()` dalaman; `approve_request`/`reject_request` bergantung sepenuhnya pada `revoke`/`grant` dalam 0003 (jika dicipta semula dengan `drop`/`create`, akses awam kembali).

## 5. Pangkalan data

Migrasi dalam `supabase/migrations/`, **dijalankan manual dalam Supabase SQL Editor mengikut urutan** (tiada Supabase CLI). Ketiga-tiganya sudah dijalankan pada projek live. 0002 dan 0003 selamat dijalankan semula. **Jangan jalankan semula 0001 selepas 0002**: 0001 mengandungi `create or replace function approve_request` versi lama (tanpa saiz) dan akan menimpa versi 0002 secara senyap; jika terlanjur, jalankan 0002 semula. Hak `EXECUTE` dikekalkan oleh `create or replace`, jadi `revoke` dalam 0003 tidak terbatal.

| Fail | Isi |
|---|---|
| `0001_init.sql` | Jadual `ppe_items`, `employees`, `requests`, `settings`; trigger `set_request_ref_no` (format `PPE-YYYY-00001`, jujukan `requests_ref_seq`); view `employees_public`, `ppe_items_public`; RLS; RPC `approve_request`/`reject_request`; seed 7 item PPE (stok 0) |
| `0002_stock_by_size.sql` | Lajur `ppe_items.stock_by_size` (jsonb); trigger `sync_ppe_item_stock_total` (jadikan `stock` = jumlah semua saiz bila `stock_by_size` bukan null); ganti `approve_request` supaya tolak stok ikut saiz |
| `0003_employee_registrations.sql` | Jadual `employee_registrations` + RLS + RPC lulus/tolak; `revoke` akses anon pada semua RPC HR |

**Jadual utama**
- `ppe_items(id, category, variant, name, unit, stock, stock_by_size, updated_at)` — `id` ialah slug teks: `helmet-putih`, `helmet-kuning`, `vest-staff`, `vest-am`, `shoes-black-hammer`, `shoes-safety-king`, `uniform-oren`.
- `employees(id, staff_id UNIQUE, comp_code, branch, name, ic_number, position CHECK in ('STAFF & PENYELIA','PEMANDU','PEKERJA AM'), created_at)`.
- `requests(id, ref_no UNIQUE, employee_id, employee_name/staff_id/comp_code/branch/ic_number/position (salinan masa hantar), items jsonb, note, status pending|issued|rejected, remark, created_at, processed_at, processed_by)`. `employee_id` ialah FK **tanpa `ON DELETE`**: pekerja yang sudah ada permohonan tidak boleh dipadam (§10 isu 11). Bentuk `items`: `[{itemId, name, category?, size|null, qtyRequested, qtyIssued}]` — `category` hanya ada pada permohonan dari borang awam, **tiada** pada rekod import lama.
- `employee_registrations(id, staff_id, name, ic_number, comp_code, branch, position, status pending|approved|rejected, created_at, processed_at, processed_by)` — indeks unik separa: satu No. Staf hanya boleh ada satu pendaftaran `pending`.
- `settings` — satu baris (`id=1`, `company_name`; kini "SR GROUP").

**Cara stok berfungsi**
- Item **tanpa saiz** (helmet, vest Pekerja Am): stok ialah `ppe_items.stock` terus.
- Item **bersaiz** (vest Staff, kasut, uniform): stok disimpan dalam `stock_by_size` (`{"S":10,"M":4,...}`); `stock` dikira automatik oleh trigger — **jangan** tulis `stock` terus untuk item ini (trigger akan menimpanya).
- `approve_request` menolak stok pada saiz yang betul (dipagar pada 0 untuk item bersaiz), atau `stock - qty` untuk item tanpa saiz (boleh negatif).
- **BAHAYA — `stock_by_size` ialah `NULL` pada item bersaiz sehingga HR menyimpan stok ikut saiz** di halaman Stok (0002 tiada nilai lalai/backfill; seed 0001 tidak mengisinya). Jika permohonan bersaiz diluluskan ketika `NULL`, RPC menetapkan `{saiz: 0}` dan trigger menetapkan `stock` kepada 0, **memadam seluruh stok agregat item itu**, manakala UI (`stockFor` jatuh balik ke `stock`) masih menunjukkan baki positif. **Isi stok setiap saiz SEBELUM meluluskan permohonan**; jangan isi stok item bersaiz melalui import Excel (§10 isu 3).

## 6. Peraturan bisnes (sumber kebenaran: [lib/ppe-config.ts](lib/ppe-config.ts))

**Kelayakan PPE ikut jawatan** (`GROUP_ITEMS`; borang pekerja hanya papar yang layak):

| Jawatan | PPE |
|---|---|
| STAFF & PENYELIA | Helmet **Putih**, Vest **Staff**, Kasut **Black Hammer** |
| PEMANDU | Helmet **Kuning**, Vest **Pekerja Am**, Kasut **Black Hammer**, Uniform **Oren** |
| PEKERJA AM | Helmet **Kuning**, Vest **Pekerja Am**, Kasut **Safety King**, Uniform **Oren** |

**Saiz** — ikut ITEM, bukan sekadar kategori (`sizeRuleForItem(itemId, category)`):
- Helmet: tiada saiz. Vest **Pekerja Am**: **free size** (tiada saiz).
- Vest **Staff**: S, M, L, XL, XXL, 3XL … **8XL**. Uniform **Oren**: S … XXL, 3XL … **5XL**.
- Kasut (kedua-dua): 5–12.

**Kuantiti** (ikut kategori, `CATEGORY_RULES.qtyEditable`): hanya **Uniform** boleh tambah kuantiti; yang lain tetap 1. Ini hanya untuk **borang pekerja**; HR boleh melaras `qtyIssued` mana-mana item (min 0, tiada had atas) semasa meluluskan.

**Aliran permohonan:** pekerja hantar → `pending`. HR buka permohonan: lihat stok semasa (ikut saiz), kuantiti diminta, input `qtyIssued`, dan **"Baki Selepas Lulus"** live (`stok − qtyIssued`; sentiasa tebal, bertukar merah dengan ikon amaran bila < 0; amaran sahaja, **tidak menghalang** kelulusan). **Lulus** → RPC atomik (tolak stok + `issued`); **Tolak** → `rejected`, stok tak berubah.

**Staf baru:** `/daftar` → `employee_registrations` (Nama, No. Staf, Comp Code, Branch ditukar huruf besar; IC tidak) → HR lulus di tab Pekerja → dimasukkan ke `employees`. Semakan pendua No. Staf ialah padanan **tepat dan sensitif huruf**: "sudah wujud" disemak pada `employees_public`; "sedang menunggu" datang daripada ralat 23505 pada indeks unik `pending`; RPC lulus menyemak semula. Tambah/import oleh HR **tidak** menukar huruf besar, jadi `s1001` dan `S1001` boleh wujud serentak. Lencana bilangan menunggu pada menu Pekerja (acara `registrations-changed`).

**Dashboard HR (tab Permohonan):** KPI Menunggu; Dikeluarkan 30 hari (= **bilangan permohonan** `issued`, bukan unit, dengan `processed_at` dalam 30 hari, termasuk rekod import yang tarikhnya dalam julat); Item Stok Rendah (bilangan item dengan jumlah `stock` **≤ 8**, `LOW_STOCK_THRESHOLD`); grid stok semasa.

**PDF serahan** ([lib/pdf/handover.ts](lib/pdf/handover.ts), dijana di browser, hanya untuk `issued`) — susunan tetap: nama syarikat + tajuk; butiran (Nama, No. Rujukan, No. Staf, IC/Passport, Comp Code, Branch, Jawatan, Tarikh, Diproses Oleh); jadual **Item/Saiz/Kuantiti sahaja** (sengaja tiada lajur stok); catatan HR; "Rekod Pengambilan PPE Tahun X" (permohonan `issued` lain pekerja sama tahun sama, atau mesej "pengambilan tahunan"); ayat pengesahan + tandatangan Pekerja dan HR (HR isi "Nama:" tangan). Nama fail `Serahan-PPE-<NoStaf>-<DDMMYYYY>.pdf`. No. IC/Passport pada PDF = `request.ic_number` jika ada; jika kosong (permohonan awam) diambil dari `employees` melalui `employee_id` (lihat [lib/pdf/downloadForRequest.ts](lib/pdf/downloadForRequest.ts)); jika tiada kedua-duanya, dipapar "-".

**Import/eksport Excel** (corak: muat turun templat → muat naik → pratonton sah/ralat → sahkan; komponen kongsi [ImportModal](components/hr/ImportModal.tsx), helper dalam `lib/excel/`). Import bukan transaksi, jadi kegagalan separuh jalan meninggalkan import separa; **jangan import fail yang sama dua kali** dan semak pratonton.
- **Pekerja:** upsert ikut No. Staf (`onConflict`), kelompok 25. Semua lajur ditimpa (sel kosong jadi `null`, termasuk IC/Comp Code/Branch sedia ada); No. Staf/Nama tidak ditukar huruf besar; satu ralat (cth. No. Staf berganda dalam fail) menggagalkan seluruh kelompok.
- **Stok:** padan ikut ID, jatuh balik Kategori+Varian; hanya menulis `stock` dan `unit`, **tidak pernah `stock_by_size`** (§10 isu 3).
- **Rekod lama:** baris dengan No. Rujukan sama digabung jadi satu rekod (tarikh/pekerja dari baris pertama); baris tanpa No. Rujukan jadi rekod berasingan dengan No. Rujukan auto (`PPE-<tahun import>-nnnnn`); No. Rujukan yang dibekalkan mesti unik; terus `issued`, `processed_by='Import Data Lama'`, **tidak menolak stok**; memuat naik semula menduplikasi rekod.

## 7. Peta fail

```
app/
  layout.tsx, globals.css   Layout akar (fon Geist, tema cerah sahaja)
  page.tsx                  Borang pekerja (server: baca nama syarikat) + <RequestForm/>
  daftar/page.tsx           Pendaftaran staf baru + <NewStaffForm/>
  hr/page.tsx               redirect → /hr/dashboard/inbox
  hr/login/page.tsx         Log masuk HR (Supabase signInWithPassword)
  hr/dashboard/             page (redirect → inbox), layout (auth + shell), inbox, stock, employees, records, settings
components/
  worker/RequestForm.tsx    Cari nama → pilih PPE (gambar, saiz, kuantiti) → hantar
  worker/NewStaffForm.tsx
  hr/RequestModal.tsx       Semak/lulus/tolak + PDF; stockFor() cari stok ikut saiz
  hr/PendingRegistrations.tsx, DashboardShell.tsx, ImportModal.tsx, KpiTile.tsx
  ui/                       Button, Card, Badge, Modal
lib/
  ppe-config.ts             Peraturan kelayakan/saiz/kuantiti + gambar + ambang stok
  types.ts, database.types.ts   Jenis tulisan tangan (bukan hasil `supabase gen types`)
  supabase/{client,server,middleware}.ts
  pdf/{handover,downloadForRequest}.ts
  excel/{employees,stock,records,shared}.ts
  hooks/useHrUser.ts
public/ppe/                 7 gambar produk (nama fail = itemId)
proxy.ts                    Perlindungan /hr/dashboard
next.config.ts, eslint.config.mjs, .claude/launch.json (preset pratonton `ppe-dev`, port 3000)
AGENTS.md, CLAUDE.md        Arahan agen (baca docs Next.js 16 sebelum menulis kod)
README.md                   Ringkasan + persediaan (dikemas kini; HANDOVER.md tetap rujukan utama)
```

## 8. Cara kerja biasa

**Tambah/ubah item PPE atau saiz:** edit `GROUP_ITEMS` (kelayakan), `ITEM_IMAGES`, `ITEM_SIZE_OVERRIDES` dalam `lib/ppe-config.ts`; letak gambar dalam `public/ppe/`; `insert` baris baharu dalam `ppe_items` (id = `itemId`) melalui migrasi SQL baharu; kemas kini `database.types.ts` jika skema berubah. Config dan DB **mesti selari**:
- `ppe_items.category` mesti sama **tepat** dengan salah satu nilai `Kategori` (`Safety Helmet`, `Safety Vest`, `Safety Shoes`, `Uniform`). Untuk kategori **baru**, edit juga jenis `Kategori`, `KATEGORI_LIST` dan `CATEGORY_RULES` — jika tidak, halaman Stok dan borang pekerja ranap (`CATEGORY_RULES[category]` undefined).
- Setiap `itemId` dalam `GROUP_ITEMS` mesti ada baris `ppe_items`; jika tidak permohonannya gagal diluluskan ("Item PPE ... tidak dijumpai").
- Kunci `stock_by_size` mesti sama dengan `sizeOptions`; menyimpan stok membuang kunci di luar `sizeOptions`.
- Senarai Jawatan juga dikodkan keras dalam SQL `CHECK` (0001 dan 0003); menukarnya perlukan migrasi.

**Migrasi baharu:** tambah `supabase/migrations/000N_*.sql` (idempotent), minta HR/pemilik jalankan dalam SQL Editor. Saya tiada akses terus ke database.

**Deploy:** `git push origin main` → Vercel auto-deploy. Semak tab Deployments (status Ready).

**Persediaan dari kosong:** projek Supabase baharu → jalankan 0001, 0002, 0003 → **matikan "Allow new users to sign up"** → cipta pengguna HR → salin `.env.local.example` ke `.env.local` (2 pembolehubah `NEXT_PUBLIC_*`) → `npm install && npm run dev` → import pekerja dan stok melalui dashboard → sambung repo ke Vercel dengan env vars yang sama.

**Windows/Git Bash:** `gh api` — tulis endpoint **tanpa** `/` pendahuluan (`gh api user/...`) kerana Git Bash menukarnya jadi laluan fail. Python tiada. Amaran "LF will be replaced by CRLF" tidak berbahaya.

## 9. Perangkap & keputusan reka bentuk

- **Salinan data pekerja dalam `requests`** (snapshot) supaya rekod kekal apabila data pekerja **diubah**. Ia tidak melindungi daripada **pemadaman**: pekerja yang ada permohonan tidak boleh dipadam (FK tanpa `ON DELETE`) dan butang Padam gagal senyap (§10 isu 11). `ic_number` sengaja `null` pada permohonan awam (view awam menyembunyikannya); PDF ambil dari `employees` semasa jana, jadi jika pekerja dipadam IC jadi "-".
- **`ppe_items_public` view wujud tetapi tidak digunakan** oleh kod (borang pekerja guna `ppe-config.ts` statik). Boleh dibuang atau digunakan jika katalog mahu dipacu pangkalan data.
- **Katalog PPE dua tempat:** `ppe-config.ts` (kelayakan/saiz/gambar) dan jadual `ppe_items` (stok). Mereka mesti selari pada `itemId`.
- **`database.types.ts` ditulis tangan** dan wajib mengandungi `Relationships: []` pada setiap jadual/view (jika tidak, jenis `supabase-js` jatuh jadi `never`). Kemas kini bila skema berubah.
- **Import rekod lama** menjana `itemId` daripada nama item bebas (slug), jadi ia tidak semestinya sepadan dengan `ppe_items.id`; ia tak menyentuh stok.
- **`next/image`** digunakan untuk gambar produk; `uniform-oren.png` (1.4 MB) dan `vest-am.png` (1 MB) besar tetapi dioptimumkan oleh Next.
- **`.env*` diabaikan git.** Jangan commit `.env.local`.

## 10. Isu diketahui & kerja tertunggak

Disahkan terhadap kod (semakan bebas, Okt 2026). Disusun mengikut keterukan.

### Kritikal / tindakan segera

1. **"Authenticated" = HR penuh; pendaftaran awam Supabase Auth mesti dimatikan.** Semua RLS dan RPC mempercayai sesiapa yang log masuk; tiada senarai putih (`hr_users`) atau tuntutan peranan. Jika **Authentication → Providers → Email → "Allow new users to sign up"** hidup (lalai Supabase), sesiapa dengan kunci anon awam boleh `auth.signUp`, mendapat JWT `authenticated`, lalu membaca/mengubah `employees` (termasuk IC), `ppe_items`, `requests`, `settings` dan memanggil RPC lulus/tolak. **Tindakan:** matikan pendaftaran dan semak Authentication → Users tiada akaun selain HR. **Pembetulan kekal:** jadual `hr_users` + fungsi `is_hr()` dan tukar semua polisi/RPC kepada `is_hr()`. Wajib dibuat sebelum berkongsi projek Supabase dengan app lain yang ada pengguna sendiri. Tetapan live tidak dapat disahkan daripada kod.
2. **Lulus permohonan boleh memadam stok item bersaiz** jika `stock_by_size` masih `NULL` (lihat §5). UI tidak memberi amaran. **Pembetulan:** dalam `approve_request`, tolak dengan ralat jika item bersaiz dan `stock_by_size` null; ubah `stockFor` (`RequestModal.tsx`) supaya item bersaiz tanpa `stock_by_size` dianggap 0.

### Penting

3. **Import Excel stok tidak sedar saiz:** `importStock` menulis `stock`+`unit` untuk **semua** item yang dipadan (teks bantuan "hanya item tanpa saiz" ialah teks UI, bukan logik). Item bersaiz yang `stock_by_size`nya sudah diisi: nilai import dibuang senyap oleh trigger tetapi dilaporkan "berjaya". Item bersaiz yang `stock_by_size` null: nilai ditulis tanpa pecahan saiz (menjurus kepada isu 2). Jangan import stok item bersaiz. **Pembetulan:** tapis item bersaiz dalam `importStock` atau tambah lajur "Saiz".
4. **`approve_request` tidak selamat serentak dan terlalu mempercayai klien:** tiada `FOR UPDATE` dan `update` akhir tiada `and status='pending'` (dua HR meluluskan permohonan sama serentak boleh menolak stok dua kali; bandingkan `approve_employee_registration` yang betul); `items = p_items` menggantikan item permohonan daripada JSON klien tanpa pengesahan; tiada semakan `auth.role()` dalaman (§4); stok tanpa saiz boleh negatif. **Pembetulan:** kunci baris, `and status='pending'`, semakan `auth.role()`, sahkan `p_items`, `check (stock >= 0)` jika perlu.
5. **Suntingan stok boleh menimpa kelulusan serentak:** halaman Stok menulis nilai mutlak berdasarkan data yang dimuat; jika permohonan diluluskan selepas halaman dibuka, simpanan menimpa tolakan itu. Muat semula sebelum edit. **Pembetulan:** RPC delta atau semakan `updated_at`.
6. **`processed_by` bukan jejak audit sebenar:** ia teks yang dihantar browser (`p_processed_by`), boleh kosong (`useHrUser` bermula `''`) atau dipalsukan oleh mana-mana pengguna log masuk. Suntingan stok manual dan edit pekerja tidak direkodkan langsung. **Pembetulan:** guna `auth.jwt()->>'email'` dalam RPC dan tambah jadual audit.
7. **Insert awam `requests` terlalu longgar:** polisi hanya `status='pending'`; anon boleh menetapkan `id`, `ref_no`, `processed_*`, `created_at`, `items` JSON bebas (termasuk `qtyIssued` besar yang dipra-isi dalam modal HR) dan teks tanpa had panjang, untuk mana-mana No. Staf. HR mesti semak kuantiti "Nak Keluar" sebelum lulus. Borang `/` dan `/daftar` juga tiada CAPTCHA/had kadar, dan penyerang boleh menduduki No. Staf pekerja baru sebelum orang itu mendaftar (HR mesti sahkan IC sebelum lulus pendaftaran). **Pembetulan:** `with check` yang mengunci lajur proses, had saiz, RPC `submit_request` yang mengesahkan di server, CAPTCHA/had kadar.
8. **Direktori pekerja awam:** `employees_public` boleh dimuat turun keseluruhannya (nama, No. Staf, Comp Code, Branch, Jawatan) oleh sesiapa dengan kunci anon, dan tiada pengesahan identiti semasa memohon (sesiapa boleh memohon atas nama pekerja lain). Terima sebagai risiko atau tambah pengesahan (cth. PIN) dan had hasil di server.

### Sederhana / kecil

9. **Rujukan `redirectTo` pada `/hr/login` tidak ditapis** (`login/page.tsx` memanggil `router.replace(redirectTo)`): `?redirectTo=https://tapak-jahat` membawa HR ke tapak luar selepas log masuk. Terima hanya nilai bermula `/hr/` dan bukan `//`.
10. **Tiada paginasi:** Rekod memuat 500 permohonan terkini dan carian di klien atas 500 itu sahaja; senarai lain bergantung pada had baris API Supabase (~1000) yang memotong senyap. Pengesahan import Rekod Lama memadan No. Staf pada senarai pekerja yang mungkin terpotong.
11. **Padam pekerja gagal senyap** jika ada permohonan (FK tanpa `ON DELETE`; `handleDelete` tidak memeriksa ralat). Tukar FK kepada `on delete set null` dan papar ralat.
12. **Amaran stok rendah berasaskan jumlah** (`stock`), bukan per saiz; satu saiz boleh kehabisan walaupun jumlah nampak cukup.
13. **Kualiti data import:** Rekod Lama tanpa No. Rujukan menduplikasi bila dimuat naik semula; import Pekerja menimpa IC/Comp Code/Branch dengan kosong; No. Staf tidak dinormalkan di sisi HR (§6).
14. **Dependensi `xlsx` 0.18.5** (versi npm terakhir) ada advisori diketahui (prototype pollution, ReDoS); pembetulan hanya dari cdn.sheetjs.com. Hanya HR memuat naik fail, jadi risiko rendah; tukar sebelum guna semula untuk fail pengguna lain.
15. **Tiada notifikasi** (emel/Telegram) untuk permohonan/pendaftaran baharu; tiada halaman urus akaun HR; **tiada ujian automatik**.

### Kerja pentadbiran tertunggak

16. **Jadikan repo private** — rancangan asal: awam dahulu, private selepas data sebenar dimasukkan ke Supabase. Belum dibuat. (Repo tiada rahsia; kunci anon bukan dalam repo.)
17. **Padam projek Vercel dan repo lama di akaun `sharull92`** (§2).

## 11. Guna semula dalam app lain

Bahagian yang mudah dipindahkan:
- **Skema + RLS + RPC** (`supabase/migrations/*`) — sasarkan projek Supabase lain. **Jangan** salin polisi `auth.role() = 'authenticated'` ke projek yang ada pengguna bukan-HR (isu 1).
- **`lib/ppe-config.ts`** — tempat utama peraturan kelayakan/saiz/kuantiti/gambar, **tetapi** mesti diselaraskan dengan: `CHECK position` dalam SQL (0001, 0003), baris `ppe_items` (id + category + kunci `stock_by_size`), dan `CATEGORY_RULES` bila kategori baharu (§8).
- **`lib/pdf/handover.ts`** — penjana PDF bebas (input: nama syarikat, permohonan, IC, rekod tahun sama).
- **`lib/excel/*` + `ImportModal`** — corak import pratonton-sebelum-sahkan boleh dipakai untuk entiti lain (ambil kira batasan isu 3, 13).
- **Corak `requests` + `approve_*` RPC** — contoh aliran "mohon → lulus → tolak stok". Atomik dari segi transaksi sahaja; **sebelum guna semula** tambah kunci baris, `and status='pending'`, semakan `auth.role()`, `processed_by` daripada JWT, pengesahan `p_items` dan `check (stock >= 0)` (isu 4, 6).

Bergantung pada Supabase Auth + RLS; jika app sasaran guna auth lain, tulis semula polisi RLS dan `lib/supabase/*`.

## 12. Prompt sedia guna untuk sesi Claude Code baharu

```
Baca HANDOVER.md di root repo ini dahulu (dan AGENTS.md — Next.js 16 berbeza).
Sistem ini ialah Sistem PPE (Next.js 16 + Supabase + Vercel). Saya mahu:

<TERANGKAN TUGAS: cth. "bina modul PPE ini ke dalam app X" / "tambah ciri Y">

Syarat:
- Kekalkan semua teks antara muka dalam Bahasa Malaysia.
- Kekalkan peraturan bisnes dalam HANDOVER.md §6 dan model keselamatan §4.
- Baca §10 (isu diketahui) dahulu; jangan tambah ciri di atas isu 1-2 tanpa memberitahu saya.
- Perubahan skema = fail migrasi baharu (idempotent); saya akan jalankan dalam Supabase SQL Editor.
- Fungsi security definer baharu mesti revoke daripada public/anon.
- Pastikan `npm run build` dan `npm run lint` bersih sebelum push ke main.
- Jangan commit rahsia atau .env*.
```

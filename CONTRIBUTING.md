# Contributing Guide — Bank Sampah Sahabat Ibu

Dokumen ini berisi standar alur kerja (workflow) dan aturan penggunaan Git untuk pengembangan platform **Bank Sampah Sahabat Ibu** (Backend & Web Admin menggunakan **Laravel 13 & MySQL**, Aplikasi Mobile menggunakan **Flutter & Dart**).

---

## 1. Branch Convention

Setiap pengerjaan fitur, perbaikan bug, atau pembaruan dokumentasi wajib dibuat di *branch* baru dari `main` terbaru dengan format:

`<type>/<short-description>`

| Type | Kegunaan | Contoh |
| :--- | :--- | :--- |
| `feature/` | Pengembangan fitur baru (Web Admin / API / Mobile) | `feature/101-deposit-verification` |
| `fix/` | Perbaikan bug pada kode | `fix/105-balance-calculation` |
| `hotfix/` | Perbaikan darurat di environment production | `hotfix/auth-token-expired` |
| `refactor/` | Perbaikan struktur kode tanpa mengubah fungsionalitas | `refactor/product-api-controller` |
| `docs/` | Penambahan atau pembaruan dokumentasi | `docs/api-endpoints` |
| `test/` | Penambahan unit test atau widget test | `test/withdrawal-flow` |
| `chore/` | Konfigurasi, dependency, atau maintenance | `chore/update-composer-deps` |

**Aturan Penamaan Branch:**
- Gunakan huruf kecil semua (*lowercase*).
- Gunakan tanda hubung (`-` / *hyphen*), **dilarang** menggunakan spasi atau *underscore* (`_`).
- Sertakan nomor *issue*/tiket jika tersedia.
- Panjang nama branch maksimal **50 karakter**.

---

## 2. Commit Convention

Seluruh pesan commit wajib mengikuti standar **Conventional Commits** dengan format:

`<type>(<scope>): <subject>`

**Daftar Type yang Diizinkan:**
`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

**Daftar Scope Proyek:**
`auth`, `warga`, `setoran`, `saldo`, `produk`, `artikel`, `api`, `mobile`, `ui`, `db`, `deps`

**Contoh Commit yang BENAR:**
```text
feat(setoran): add waste deposit verification endpoint
fix(saldo): prevent negative balance on withdrawal request
docs(readme): add laragon and flutter setup instructions
refactor(produk): simplify image upload storage logic
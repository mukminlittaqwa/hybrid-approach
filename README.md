Hybrid Approach(?) di Next.js merujuk pada kombinasi antara Clean Architecture (untuk core business logic yang ketat dan independen dari framework) dengan pendekatan lain seperti feature sliced design (FSD) atau modular/feature based architecture (untuk organisasi UI dan routing yang lebih praktis).

## 📂 Project Structure

Struktur folder ini mengadopsi prinsip **Clean Architecture** pada bagian inti dan **Feature-Sliced/Modular Organization** pada bagian antarmuka memastikan code tetap maintainable dan scalable.

```text
/src
  /core                  # Clean Architecture bagian inti
    /entities            # Domain models (e.g., User, Product – pure TS classes/interfaces)
    /use-cases           # Business logic (e.g., CreateUserUseCase, GetProductsUseCase)
    /repositories        # Interfaces repository (abstraksi data layer)
    /dtos                # Data Transfer Objects jika perlu
  /infrastructure        # Implementasi konkret (adapters)
    /repositories        # Impl repo (e.g., PrismaUserRepository, ApiProductRepository)
    /external            # Integrasi eksternal (API client, database config)
  /features              # Feature-Sliced atau Modular organization
    /auth                # Semua yang terkait fitur auth
      /ui                # Components khusus auth (LoginForm, etc.)
      /api               # Route handlers atau server actions
      /lib               # Hooks, utils lokal
      page.tsx           # Page/route untuk auth
    /dashboard
      /ui
      /components
      /page.tsx
    /products
      ... (sama seperti atas)
  /shared                # Yang dipakai bersama (mirip layer shared di FSD)
    /ui                  # Components reusable (Button, Card, etc.)
    /lib                 # Utils, hooks global
    /api                 # Shared API helpers
  /app                   # Next.js App Router (pages, layouts)
    layout.tsx
    page.tsx (home)
    ... (route groups untuk features jika perlu)
  /public
  ...
```

# 🏗️ Architecture Enforcement Guide

Dokumentasi ini menjelaskan cara kerja sistem proteksi struktur folder untuk memastikan seluruh programmer mengikuti standar **Clean Architecture** dan **Feature-Sliced Design** yang telah ditetapkan.

## 🛠️ Tools yang Digunakan

1. **Husky**: Menjalankan pengecekan otomatis saat proses `git commit`.
2. **ESLint**: Membatasi penggunaan _import_ antar layer secara mendasar.
3. **Dependency Cruiser**: Menegakkan aturan dependensi arsitektural yang lebih kompleks (Circular dependencies & Layer isolation).

---

## 🚀 Setup

Menginstal dependensi yang diperlukan:

```bash
npm install --save-dev husky dependency-cruiser lint-staged
npx husky-init
```

## 🛡️ Aturan Layer (Rules)

Setiap programmer wajib mematuhi hirarki berikut:

1. Core dilarang mengimpor dari Infrastructure (Dependency Inversion).

2. Core dilarang mengimpor dari Features atau App (UI/Framework).

3. Features dilarang saling mengimpor satu sama lain (Isolasi modul). Jika butuh fungsi bersama, pindahkan ke Shared.

4. Konfigurasi ESLint (.eslintrc.json)
   Tambahkan aturan no-restricted-imports untuk menjaga kemurnian Core.

```json
{
  "rules": {
    "no-restricted-imports": [
      "error",
      {
        "patterns": [
          {
            "group": ["@/infrastructure/*"],
            "message": "⚠️ PELANGGARAN: Core dilarang bergantung pada Infrastructure (Adapter)."
          },
          {
            "group": ["@/features/*", "@/app/*"],
            "message": "⚠️ PELANGGARAN: Core/Infrastructure tidak boleh mengambil komponen dari UI layer."
          }
        ]
      }
    ]
  }
}
```

2. Konfigurasi Dependency Cruiser (.dependency-cruiser.js)
   File ini akan memvalidasi seluruh grafik dependensi proyek.

```javascript
module.exports = {
  forbidden: [
    {
      name: "no-core-to-infrastructure",
      comment: "Core tidak boleh kenal Infrastructure.",
      severity: "error",
      from: { path: "^src/core" },
      to: { path: "^src/infrastructure" },
    },
    {
      name: "no-core-to-features",
      comment: "Core tidak boleh mengimpor dari layer UI/Features.",
      severity: "error",
      from: { path: "^src/core" },
      to: { path: "^src/features" },
    },
    {
      name: "feature-isolation",
      comment:
        "Fitur tidak boleh saling mengimpor langsung (Circular or Tight Coupling).",
      severity: "error",
      from: { path: "^src/features/([^/]+)" },
      to: {
        path: "^src/features/([^/]+)",
        pathNot: "^src/features/$1",
      },
    },
  ],
};
```

## ⚙️ Integrasi Git Hook (Husky)

Agar pengecekan berjalan otomatis sebelum commit, pastikan file .husky/pre-commit berisi:

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

echo "🔍 Checking architecture & linting..."
npx lint-staged
npx depcruise src --config .dependency-cruiser.js
```

Dan tambahkan konfigurasi ini di package.json:

```json
"lint-staged": {
  "src/**/*.{js,ts,tsx}": [
    "eslint --fix",
    "prettier --write"
  ]
}
```

## 📦 Tech Stack & Library Mapping

Setiap library memiliki tempat spesifik dalam arsitektur agar tidak terjadi kebocoran logika (logic leakage).

| Library             | Layer                  | Kegunaan                                                             |
| :------------------ | :--------------------- | :------------------------------------------------------------------- |
| **TanStack Query**  | Infrastructure / Hooks | Sync server state ke UI.                                             |
| **Zod**             | Core / DTOs            | Validasi skema data & Type Inference.                                |
| **React Hook Form** | Features / UI          | Manajemen state form yang efisien.                                   |
| **Prisma/Drizzle**  | Infrastructure         | Interface komunikasi dengan Database.                                |
| **Lucide React**    | Shared / UI            | Library icon yang ringan dan konsisten.                              |
| **Zustand**         | Shared / Lib           | Global state management untuk UI (misal: Sidebar toggle, Dark mode). |

### Contoh Alur Integrasi:

1. **Features (UI)** menggunakan `React Hook Form` untuk input.
2. Data dikirim ke **Core (Use Case)** dan divalidasi menggunakan `Zod`.
3. **Core** memanggil **Infrastructure (Repository)** yang menggunakan `Axios/Prisma` untuk simpan data.
4. **TanStack Query** mengupdate cache agar UI tersinkronisasi.

### Noted Type-Safe Server Actions (Next-Safe-Action)

Untuk menggunakan `next-safe-action` untuk menghubungkan UI dengan Use Case.

**Aliran Data:**
`UI (Features)` -> `Safe Action (Validator)` -> `Use Case (Core)` -> `Repository (Infrastructure)`

**Manfaat:**

1. **Validation First:** Action tidak akan pernah berjalan jika skema **Zod** tidak terpenuhi.
2. **Consistent Response:** Memberikan format error yang seragam untuk seluruh tim.
3. **Loading State:** Tidak perlu membuat `const [loading, setLoading] = useState(false)` secara manual di setiap form.

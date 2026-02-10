# DexCraft — Profesjonalne Usługi Programistyczne

> **Stack:** Next.js 16 + Prisma 7 + SQLite + NextAuth

---

## Jak odpalić stronę (Quick Start)

### Wymagania

- **Node.js** v20 LTS lub nowszy — [pobierz](https://nodejs.org/)
- **npm** (instaluje się razem z Node.js)

Sprawdź wersje:

```bash
node -v   # powinno wyświetlić v20.x.x lub wyżej
npm -v
```

### 1. Rozpakuj projekt

W katalogu repozytorium znajdziesz archiwum `dexcraft-all.zip`. Rozpakuj je do folderu `devcraft/`:

**Linux / macOS:**
```bash
unzip dexcraft-all.zip -d devcraft
```

**Windows:** kliknij prawym na `dexcraft-all.zip` → **Wyodrębnij wszystkie** → wskaż folder `devcraft`.

### 2. Przejdź do folderu projektu

```bash
cd devcraft
```

> **Uwaga:** Wszystkie kolejne komendy wykonuj z poziomu folderu `devcraft/`.

### 3. Skonfiguruj zmienne środowiskowe

Skopiuj przykładowy plik `.env` i uzupełnij wartości:

```bash
cp .env.example .env
```

Jeśli plik `.env` jest już dołączony w archiwum — sprawdź i uzupełnij brakujące wartości (np. `RESEND_API_KEY`).

Minimalna konfiguracja do uruchomienia lokalnie (development):

```env
DATABASE_URL="file:./prisma/dev.db"
NODE_ENV="development"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="dowolny-losowy-ciag-min-32-znaki-do-dev"
AUTH_SECRET="dowolny-losowy-ciag-min-32-znaki-do-dev"
NEXT_PUBLIC_APP_NAME="DexCraft"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
ADMIN_EMAIL="admin@example.com"
CSRF_SECRET="dowolny-losowy-ciag-min-24-znaki"
ENCRYPTION_KEY="4669072cea0f5ab79a1f5f26a38172be504aaac6bd322be2b9896ab6c14feaf7"
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=100
```

### 4. Zainstaluj zależności

```bash
npm install
```

To automatycznie:
- zainstaluje wszystkie paczki
- zbuduje natywny moduł `better-sqlite3`
- wygeneruje klienta Prisma

### 5. Przygotuj bazę danych

Uruchom migracje Prisma, aby utworzyć schemat bazy:

```bash
npx prisma migrate deploy
```

(Opcjonalnie) Zaseeduj bazę danymi testowymi:

```bash
npm run db:seed
```

### 6. Uruchom serwer deweloperski

```bash
npm run dev
```

Strona będzie dostępna pod adresem: **http://localhost:3000**

---

## Budowanie wersji produkcyjnej

```bash
npm run build    # buduje zoptymalizowaną wersję
npm run start    # uruchamia serwer produkcyjny na porcie 3000
```

---

## Przydatne komendy

| Komenda | Opis |
|---------|------|
| `npm run dev` | Serwer deweloperski (hot reload) |
| `npm run build` | Budowanie produkcyjne |
| `npm run start` | Serwer produkcyjny |
| `npm run lint` | Sprawdzenie kodu (ESLint) |
| `npm run db:migrate` | Migracje bazy danych |
| `npm run db:seed` | Seed bazy danymi |
| `npm run db:studio` | Prisma Studio (GUI do bazy) |
| `npm run config:validate` | Walidacja konfiguracji produkcyjnej |

---

## Deployment na VPS (produkcja)

Szczegółowa instrukcja wdrożenia na VPS Windows 11 z PM2 i Cloudflare znajduje się w pliku [`deploy/DEPLOYMENT.md`](devcraft/deploy/DEPLOYMENT.md) wewnątrz projektu.

---

## Licencja

Projekt prywatny. Wszelkie prawa zastrzeżone © 2026 DexCraft.

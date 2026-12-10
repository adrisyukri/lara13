# lara13

Assalamualaikum dunia tipu daya!!!

Projek permulaan **Laravel 13 + Livewire 4**, berasaskan Livewire starter kit rasmi Laravel. Sudah siap dengan:

- Daftar, log masuk, reset kata laluan dan pengesahan emel
- Two-factor authentication (2FA) dan passkey
- Halaman tetapan akaun (profil, keselamatan, rupa paparan)
- Flux UI, Tailwind CSS 4 dan Vite
- Pest, Larastan (PHPStan) dan Pint

## Keperluan

| Perisian | Versi |
| --- | --- |
| PHP | **8.4.1 ke atas** |
| Composer | 2.x |
| Node.js | 22.18+ atau 24.11+ |
| npm | ikut Node.js |
| Git | mana-mana versi terkini |

Extension PHP yang perlu: `ctype`, `curl`, `dom`, `fileinfo`, `filter`, `hash`, `iconv`, `json`, `libxml`, `mbstring`, `openssl`, `pcre`, `pdo`, `pdo_sqlite`, `session`, `simplexml`, `tokenizer`, `xml`, `xmlwriter`.

Semak apa yang anda ada:

```bash
php -v
php -m
composer -V
node -v
```

Database lalai ialah **SQLite**, jadi tak perlu pasang server database.

## Pemasangan

```bash
git clone https://github.com/adrisyukri/lara13.git
cd lara13
composer setup
```

`composer setup` akan buat semua ini:

1. `composer install`
2. Salin `.env.example` ke `.env` (kalau `.env` belum ada)
3. Jana `APP_KEY`
4. Jalankan migration (fail `database/database.sqlite` dicipta sendiri)
5. `npm install`
6. `npm run build`

> Jalankan `composer setup` sekali sahaja untuk pemasangan baru. Ia menjana `APP_KEY` baru setiap kali, dan itu akan merosakkan data yang sudah disulitkan (contohnya secret 2FA).

## Jalankan aplikasi

```bash
composer dev
```

Arahan ini hidupkan server PHP, queue worker, log viewer dan Vite serentak. Buka **http://localhost:8000**. Tekan `Ctrl+C` untuk berhenti.

## Akaun untuk cuba

```bash
php artisan db:seed
```

| Emel | Kata laluan |
| --- | --- |
| `test@example.com` | `password` |

Akaun ini untuk development sahaja. Jangan seed di server production.

## Emel (pengesahan dan reset kata laluan)

Secara lalai `MAIL_MAILER=log`, jadi emel **tidak dihantar**. Selepas daftar akaun baru, cari link pengesahan dalam `storage/logs/laravel.log`.

Untuk hantar emel betul, isi tetapan `MAIL_*` dalam `.env`.

## Guna MySQL (pilihan)

Cipta database kosong, pastikan extension `pdo_mysql` ada, kemudian ubah `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=lara13
DB_USERNAME=root
DB_PASSWORD=
```

Lepas itu jalankan:

```bash
php artisan migrate
```

## Test dan semakan kod

```bash
php artisan test                                 # test (Pest)
vendor/bin/pint                                  # kemaskan format kod
vendor/bin/phpstan analyse --memory-limit=1G     # static analysis
```

`composer test` jalankan ketiga-tiga semakan sekali gus (Pint dalam mod semak sahaja). Kalau PHPStan crash sebab had memori 128M, naikkan `memory_limit` dalam `php.ini`.

## Masalah biasa

| Masalah | Penyelesaian |
| --- | --- |
| Composer kata versi PHP tak cukup | Naik taraf ke PHP 8.4.1 ke atas |
| `could not find driver` | Pasang/aktifkan `pdo_sqlite` (atau `pdo_mysql`) |
| `Vite manifest not found` | `npm install && npm run build` |
| Passkey tak berfungsi | `APP_URL` dalam `.env` mesti sama dengan alamat di browser. Guna `localhost`, bukan `127.0.0.1` |
| Port 8000 sudah diguna | Tutup program yang guna port itu, atau tukar port dan `APP_URL` sekali |
| Ubah `.env` tapi tak jadi | `php artisan config:clear` |

## Nota untuk production

Arahan di atas untuk development. Sebelum letak di server sebenar, sekurang-kurangnya:

- Set `APP_ENV=production`, `APP_DEBUG=false` dan `APP_URL` kepada domain HTTPS anda
- Halakan web server ke folder `public/`, bukan root projek
- Pastikan `storage/` dan `bootstrap/cache/` boleh ditulis oleh web server
- Jalankan queue worker (`php artisan queue:work`) di bawah process manager seperti Supervisor
- Jalankan:

```bash
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan migrate --force
php artisan optimize
```

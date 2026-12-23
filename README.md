# Telegram AI Bot Starter — Cloudflare Workers

Template bot Telegram berbasis AI yang berjalan di Cloudflare Workers tanpa server dan tanpa dependensi npm. Seluruh logika ada di satu file (`worker.js`): verifikasi webhook, router perintah, pemanggilan AI (Groq lalu Gemini), pengambilan data dari Hacker News dan Wikipedia, serta riwayat obrolan di Workers KV.

## Fitur

- Chat teks dengan riwayat percakapan yang disimpan di KV
- Analisis gambar (diproses oleh Gemini)
- `/search`: 5 berita teknologi terbaru dari Hacker News beserta rangkuman AI
- `/build`: rancangan DIY dari berita atau dari topik bebas
- `/wiki`: ringkasan artikel Wikipedia (Bahasa Indonesia, lalu Bahasa Inggris sebagai cadangan)
- `/cek`: validasi format dan operator nomor HP Indonesia (tanpa AI)
- Akses dibatasi untuk satu ID Telegram (`ALLOWED_ID`)

## Alur Kerja

```
Pengguna Telegram
      │  webhook + header X-Telegram-Bot-Api-Secret-Token
      ▼
Cloudflare Worker (fetch)
  ├─ cek konfigurasi & secret ──gagal──▶ 500 / 403
  ├─ cek ALLOWED_ID           ──gagal──▶ diabaikan diam-diam
  ├─ dedupe update_id
  ▼
Router perintah
  ├─ /start, /reset ──▶ hapus riwayat & hasil /search di BOT_KV ──▶ kirim bantuan (tanpa AI)
  ├─ /help          ──▶ kirim bantuan (tanpa AI)
  ├─ /cek           ──▶ logika lokal (tanpa AI)
  ├─ /search        ──▶ ambil Hacker News ──▶ simpan daftar ke BOT_KV ──▶ bungkus <data_eksternal> ──▶ tanyaAI
  ├─ /wiki          ──▶ cek cache BOT_KV / ambil Wikipedia ──▶ bungkus <data_eksternal> ──▶ tanyaAI
  ├─ /build <nomor> ──▶ baca daftar /search terakhir dari BOT_KV ──▶ bungkus <data_eksternal> ──▶ tanyaAI
  └─ /build <topik>, chat biasa, dan foto ──▶ tanyaAI
                                                ├─ teks : Groq ──gagal──▶ Gemini
                                                └─ foto : langsung Gemini
                                                ▼
Markdown dibersihkan → teks polos → riwayat utuh disimpan ke KV (BOT_KV)
  → balasan dipotong per 4.000 karakter saat dikirim ke Telegram
```

Jika data tidak ditemukan atau input tidak valid (misalnya hasil `/search` kosong, artikel Wikipedia tidak ada, atau nomor `/build` di luar rentang), bot langsung membalas tanpa memanggil AI.

## Daftar Perintah

| Perintah | Fungsi | Contoh |
|---|---|---|
| `/start` | Mereset memori obrolan, lalu menampilkan daftar bantuan | `/start` |
| `/search` | 5 berita teratas Hacker News dan rangkumannya | `/search` |
| `/search <kata kunci>` | Cari kata kunci di 20 berita teratas | `/search ai` |
| `/build <nomor>` | Rancangan DIY dari hasil `/search` terakhir | `/build 2` |
| `/build <topik>` | Panduan merakit topik bebas | `/build lampu otomatis` |
| `/wiki <topik>` | Ringkasan Wikipedia | `/wiki aurora borealis` |
| `/cek <nomor>` | Format dan operator nomor HP Indonesia | `/cek 081234567890` |
| `/reset` | Menghapus riwayat obrolan dan daftar `/search` terakhir | `/reset` |
| `/help` | Menampilkan daftar perintah | `/help` |

## Environment Variables dan Binding

Nilai asli tidak disertakan di repo. Isi melalui `wrangler secret put` atau dashboard Cloudflare.

| Nama | Jenis | Wajib | Keterangan |
|---|---|---|---|
| `TELEGRAM_TOKEN` | Secret | Ya | Token bot dari @BotFather |
| `WEBHOOK_SECRET` | Secret | Ya | String acak untuk memverifikasi header `secret_token` dari Telegram |
| `ALLOWED_ID` | Secret | Ya | ID numerik Telegram pemilik bot (hanya angka) |
| `GROQ_KEY` | Secret | Salah satu | API key Groq untuk jalur teks utama |
| `GOOGLE_KEY` | Secret | Salah satu | API key Google AI Studio untuk Gemini |
| `BOT_KV` | KV binding | Tidak, tapi disarankan | Menyimpan riwayat, cache Wikipedia, dan daftar `/search` |

Minimal salah satu dari `GROQ_KEY` atau `GOOGLE_KEY` harus diisi. Foto selalu diproses oleh Gemini, jadi tanpa `GOOGLE_KEY` fitur foto tidak berfungsi.

## Prasyarat

- Akun Cloudflare (paket gratis sudah cukup)
- Node.js dan Wrangler CLI
- Bot Telegram dari @BotFather
- API key Groq dan/atau Google AI Studio

## Cara Deploy

1. Clone repo ini, lalu masuk ke foldernya.
2. Login ke Cloudflare:
   ```bash
   npx wrangler login
   ```
3. Buat namespace KV dan salin ID-nya:
   ```bash
   npx wrangler kv namespace create BOT_KV
   ```
4. Buat `wrangler.toml` (isi ID dengan hasil langkah 3):
   ```toml
   name = "telegram-ai-bot"
   main = "worker.js"
   compatibility_date = "2025-01-01"

   [[kv_namespaces]]
   binding = "BOT_KV"
   id = "GANTI_DENGAN_ID_KV_ANDA"
   ```
   > **Peringatan:** jangan meng-commit `wrangler.toml` yang berisi ID KV asli ke repo publik. Simpan file ini secara lokal, atau commit hanya versi dengan placeholder.

5. Simpan semua secret. `GROQ_KEY` dan `GOOGLE_KEY` cukup diisi minimal salah satu. Namun `GOOGLE_KEY` tetap wajib jika ingin fitur baca foto, karena foto hanya diproses oleh Gemini.
   ```bash
   npx wrangler secret put TELEGRAM_TOKEN
   npx wrangler secret put WEBHOOK_SECRET
   npx wrangler secret put ALLOWED_ID
   npx wrangler secret put GROQ_KEY
   npx wrangler secret put GOOGLE_KEY
   ```
6. Deploy:
   ```bash
   npx wrangler deploy
   ```
7. Daftarkan webhook. `secret_token` harus sama dengan `WEBHOOK_SECRET`. Karakter yang diizinkan Telegram adalah huruf, angka, `_`, dan `-`.
   ```bash
   curl -X POST "https://api.telegram.org/bot<TELEGRAM_TOKEN>/setWebhook" \
     -H "Content-Type: application/json" \
     -d '{"url": "https://<nama-worker>.<subdomain>.workers.dev", "secret_token": "<WEBHOOK_SECRET>", "allowed_updates": ["message"]}'
   ```
8. Periksa status webhook:
   ```bash
   curl "https://api.telegram.org/bot<TELEGRAM_TOKEN>/getWebhookInfo"
   ```

Jangan membagikan output perintah di atas. URL Telegram memuat token bot, jadi hapus riwayat terminal jika token pernah tertulis di sana.

Jika salah satu secret wajib kosong atau `ALLOWED_ID` bukan angka, worker membalas `500 Service Misconfigured` dan tidak memproses apa pun. Ini sengaja dibuat fail-closed.

### Alternatif Deploy Tanpa CLI

Untuk yang tidak memakai Node.js atau Wrangler CLI, deploy bisa dilakukan lewat dashboard Cloudflare. Nama menu di dashboard dapat berubah, jadi ikuti tampilan yang tersedia.

1. Push repo ini ke GitHub Anda. Pastikan tidak ada `wrangler.toml` yang berisi ID KV asli di dalamnya.
2. Di dashboard Cloudflare, buka Workers & Pages, pilih Create, lalu import repositori GitHub tersebut. Proyek ini tidak memerlukan langkah build, jadi kolom perintah build boleh dikosongkan. Jika entry point tidak terdeteksi otomatis, atur ke `worker.js`.
3. Buat namespace KV dari menu Storage & Databases → KV, lalu tambahkan binding di Settings → Bindings dengan nama variabel `BOT_KV`.
4. Di Settings → Variables and Secrets, tambahkan `TELEGRAM_TOKEN`, `WEBHOOK_SECRET`, dan `ALLOWED_ID` sebagai secret, serta `GROQ_KEY` dan/atau `GOOGLE_KEY`.
5. Deploy ulang (misalnya dengan push commit baru), lalu jalankan langkah 7 untuk mendaftarkan webhook. Langkah ini tetap perlu dilakukan sekali, misalnya dengan aplikasi API client.

## Catatan Keamanan dan Keterbatasan

- Proyek ini dibuat dengan bantuan AI-assisted development. Kode sudah ditinjau, tetapi uji ulang sebelum dipakai untuk keperluan penting.
- Perlindungan terhadap prompt injection bersifat best-effort. Data dari Hacker News dan Wikipedia dibungkus tag `<data_eksternal>`, karakter `<` dan `>` di dalamnya dinetralkan, dan AI diinstruksikan memperlakukan isinya sebagai data mentah. Ini mengurangi risiko, tetapi tidak menjamin model selalu menurutinya.
- Riwayat obrolan tidak punya masa kedaluwarsa dan tidak dikunci. Dua pesan yang dikirim bersamaan bisa saling menimpa (last write wins).
- Deduplikasi `update_id` hanya berlaku di memori satu instance Worker, jadi bersifat best-effort.
- `/search` hanya membaca judul dan metadata Hacker News, bukan isi penuh artikel.
- Rancangan `/build` dibuat oleh AI dan belum tentu akurat atau aman. Periksa sendiri bahan, tegangan, dan langkah keselamatan sebelum membangun sesuatu.
- Awalan operator di `/cek` dapat berubah seiring waktu.
- Model default acuan saat template disusun (Desember 2026):
  - Groq: `openai/gpt-oss-20b`
  - Gemini utama: `gemini-2.5-flash`
  - Gemini cadangan: `gemini-2.5-flash-lite`

  Ketersediaan model dapat berubah sewaktu-waktu. Anda bisa menggantinya lewat konstanta `DEFAULT_GROQ_MODEL`, `DEFAULT_GEMINI_MODEL`, dan `DEFAULT_GEMINI_FALLBACK_MODEL` di bagian atas `worker.js`.

### Batasan Teknis Minor (Opsional untuk Dikembangkan)

- `BOT_KV.delete` pada `/start` dan `/reset` belum dibungkus `try/catch`. Jika kuota KV sedang habis atau terjadi gangguan, balasan akan berupa pesan gangguan umum.
- `tanyaGemini` tetap mencoba model cadangan saat menerima status HTTP `401` atau `403`, padahal kesalahan API key tidak akan membaik dengan model lain.
- `unduhFotoBase64` belum memeriksa `infoRes.ok` sebelum memanggil `infoRes.json()`. Respons yang bukan JSON akan melempar error ke pemanggilnya.
- Tiga pemotongan dengan `.slice(...)` di `cariWikipediaSatuBahasa` dan `ambilBeritaHackerNews` belum memakai `potongAman(...)`, sehingga pasangan surrogate (emoji) bisa terpotong di tengah.

## Disclaimer

- Anda bertanggung jawab atas API key, kuota, dan biaya dari Groq, Google AI Studio, Cloudflare, dan Telegram. Jangan commit API key ke repo. Gunakan `wrangler secret`.
- Pastikan penggunaan layanan sesuai ketentuan masing-masing penyedia.
- Proyek ini disediakan "as is" tanpa jaminan apa pun, sesuai lisensi MIT.

## Lisensi

MIT. Lihat [LICENSE](LICENSE).

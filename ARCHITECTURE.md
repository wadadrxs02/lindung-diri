# Platform Profil Ejen — Architecture (untuk jualan sebenar)

## Gambaran Produk
Jual "laman profil ejen" kepada ejen takaful:
- Setiap ejen dapat **subdomain sendiri**: `nama.lindung-diri.today`
- Ejen **login panel** untuk kemas kini profil (foto, nama, kod, WhatsApp, bio) + tambah **artikel/isu semasa**.
- Harga: **RM49/tahun** per ejen.

## Stack Disyorkan (v1 production)
| Lapisan | Pilihan | Kenapa |
|---|---|---|
| Frontend (laman profil + panel) | **Next.js** (React) | Server-side render untuk SEO + routing subdomain |
| Backend + Auth + DB | **Supabase** (Postgres + Auth) | Free tier cukup untuk start, ada auth/RLS/Storage |
| Hosting | **Vercel** (atau Cloudflare Pages) | Support wildcard subdomain `*.lindung-diri.today` + free tier |
| Domain | `lindung-diri.today` (dah dibeli) | Setiap ejen = subdomain |
| Payment | Stripe / Paydee / billplz (atau manual transfer dulu) | RM49/tahun |
| Storage gambar | Supabase Storage (atau Vercel Blob) | Foto profil + gambar artikel |

## Aliran Data
```
Ejen daftar (nama + emel + password)
  → pilih nama subdomain (cth: murni)
  → sistem buat rekod profil dalam DB
  → render laman di murni.lindung-diri.today

Ejen login panel
  → edit profil / tambah artikel
  → simpan ke DB
  → laman profil auto-update
```

## Routing Subdomain (wildcard)
- DNS: `*.lindung-diri.today` → CNAME ke host (Vercel/Cloudflare).
- App baca `Host` header (cth `murni.lindung-diri.today`) → ambil nama ejen → query DB → render profil ejen tu.
- GitHub Pages TIDAK support wildcard subdomain — sebab tu v1 kena host Vercel/Cloudflare, bukan GitHub Pages.

## Struktur DB (Supabase)
- `agents` — id, nama, kod_ejen, whatsapp, bio, tagline, subdomain (unique), foto, email, password_hash, status (trial/aktif/mati), tarikh_expire.
- `articles` — id, agent_id, kategori, tajuk, isi, tarikh.
- `subscriptions` — id, agent_id, plan, mula, tamat, status_pembayaran.
- `analytics` (v2) — views, klik WhatsApp, lead.

## Roadmap
1. ✅ Demo statik (agent-profile.html + agent-admin.html) — untuk pitch.
2. **v1 (sekarang target):** Next.js + Supabase — login ejen, simpan profil+artikel, subdomain routing, manual payment (transfer).
3. v2: payment auto, analitik (views/klik), templat pilihan.
4. v3: multi-agent/team-lead, white-label.

## Setup yang perlu (owner buat, aku tak boleh beli/daftar sendiri)
1. Daftar akaun **Supabase** (free).
2. Daftar akaun **Vercel** (free) — atau guna Cloudflare Pages.
3. Set DNS `*.lindung-diri.today` + apex ke host.
4. (Optional) akaun payment provider bila nak auto-bayar.

## Status Domain (GitHub Pages — demo sekarang)
- `CNAME` file dah set ke `lindung-diri.today`.
- Untuk apex domain di GitHub Pages, owner kena set DNS A record:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153
- `www` → CNAME `wadadrxs02.github.io`.
- Nota: ini untuk demo sahaja (1 domain). Subdomain-per-ejen kena host lain (Vercel/Cloudflare).

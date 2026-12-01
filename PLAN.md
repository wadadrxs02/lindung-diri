# Platform Profil Ejen — Plan & Roadmap

## Visi (DIPERBETULKAN — bukan CRM)
Jual **"website profil" (landing page peribadi)** kepada ejen takaful.
Setiap ejen dapat laman profil sendiri + boleh **login update sendiri** (minimal):
- Kemas kini profil: foto, nama, kod ejen, WhatsApp, tagline, bio.
- Tambah **artikel / isu semasa** (content) — biar prospek baca & percaya.

Produk = **laman profil ejen + editor ringkas** (macam website builder khas untuk ejen takaful).

## Kenapa ejen nak bayar
1. **Nampak profesional** — ada laman web sendiri (bukan sekadar WhatsApp).
2. **Boleh update sendiri** — tak perlu bayar orang setiap kali nak tukar.
3. **Kongsi content** — artikel/isu semasa bina kredibiliti & trust.
4. **Lead form** — prospek isi borang terus masuk WhatsApp ejen.

## Produk (MVP)
| Bahagian | Fungsi |
|---|---|
| Laman profil (agent-profile) | Hero + foto + salam, manfaat, cerita, artikel, lead form, FAQ, CTA |
| Panel ejen (agent-admin) | Edit profil (foto/nama/kod/WA/bio) + urus artikel (tambah/edit/buang) |

## Business model (DIPUTUSKAN)
- **RM49 / tahun** per ejen — satu harga ringkas.
- Termasuk: laman profil + panel ejen + subdomain sendiri + artikel tanpa had.
- Free trial 14 hari (optional).

## Domain
- Daftar domain utama: **lindung-diri.my** (domain .my, ~RM50–80/tahun).
- Setiap ejen dapat **subdomain di depan**: `nama.lindung-diri.my` (contoh `wada.lindung-diri.my`, `murni.lindung-diri.my`).
- Proses: ejen daftar → pilih nama → sistem buat subdomain → render laman profil ejen ke subdomain tu.

## Tech stack
- **Sekarang (demo):** HTML statik (agent-profile.html + agent-admin.html).
- **v1 (MVP):** backend ringkas — ejen login, simpan profil & artikel ke database, render laman profil per ejen (Next.js + Supabase disyorkan).
- **v2:** domain sendiri per ejen, templat pilihan, analitik (berapa orang buka laman), WhatsApp automation.

## Roadmap
1. ✅ Demo statik — laman profil + panel ejen (agent-profile.html + agent-admin.html)
2. v0.2 — polish UI + aliran lengkap (dah boleh pitch)
3. v1 — MVP sebenar: login ejen, simpan profil + artikel
4. v2 — domain sendiri + templat + analitik
5. v3 — multi-agent / team lead + white-label

## Next steps (untuk keputusan)
- [ ] Sahkan nama produk (cadangan: AgentSite / ProfilEjen / LamanEjen?)
- [x] Harga subscription — RM49/tahun ✅
- [x] Domain — subdomain per ejen `nama.lindung-diri.my` ✅
- [ ] Pilih stack v1 (Next.js + Supabase disyorkan)
- [ ] Daftar domain `lindung-diri.my` (perlu buat di registrar .my, cth: Exabytes / Shinjiru / MYNIC)

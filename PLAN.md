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

## Business model (cadangan)
- **Subscription bulanan per ejen**:
  - Starter RM29/bulan (1 laman + 5 artikel)
  - Pro RM59/bulan (artikel tanpa had + domain sendiri)
  - Agency RM99/bulan (untuk team lead yang jual pada downline)
- Free trial 14 hari.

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
- [ ] Sahkan harga subscription
- [ ] Sahkan adakah perlu "domain sendiri" (contoh murni.takaful.my) atau cukup subfolder?
- [ ] Pilih stack v1 (Next.js + Supabase disyorkan)

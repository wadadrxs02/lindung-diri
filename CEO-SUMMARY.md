# Ringkasan CEO — Platform Profil Ejen (Lindung Diri)

**Tarikh:** 2 Dis 2026 (untuk mesyuarat pagi)

## Apa produk ni?
Platform yang jual **"laman profil peribadi"** kepada ejen takaful.
- Ejen dapat laman web sendiri (subdomain `nama.lindung-diri.today`).
- Ejen boleh **login & update sendiri** — profil (foto, nama, kod, WhatsApp, bio) + tambah **artikel/isu semasa**.

## Model perniagaan
- **RM49 / tahun** per ejen.
- Target: ejen takaful Malaysia (mula Takaful Ikhlas).
- Nilai: nampak profesional + ada lead form + content bina trust — ejen bayar untuk "ada laman web sendiri tanpa susah".

## Status semasa (dah siap)
1. ✅ **Laman profil demo** — design premium (Fraunces font, bento grid, photo cards, PDF lead magnet, motion scroll-reveal) → live: https://wadadrxs02.github.io/lindung-diri/agent-profile.html
2. ✅ **Panel ejen demo** — edit profil + urus artikel (UI siap).
3. ✅ **Domain** `lindung-diri.today` dah dibeli + CNAME diset (tunggu DNS).
4. ✅ **Architecture** penuh didokumenkan (ARCHITECTURE.md).

## Apa belum (perlu untuk jual sebenar)
1. **v1 backend** — login ejen + simpan data (Next.js + Supabase).
2. **Routing subdomain** — `*.lindung-diri.today` (perlu host Vercel/Cloudflare, bukan GitHub Pages).
3. **Payment** — boleh start manual (transfer) dulu, auto kemudian.

## Keputusan yang diperlukan dari CEO
1. Luluskan nama produk & harga RM49/tahun?
2. Luluskan build v1 (anggaran masa + kos hosting)?
3. Domain + hosting: OK untuk daftar Supabase + Vercel (free tier dulu)?

## Next step segera
- Daftar Supabase + Vercel (free) → aku scaffold v1 → uji dengan 1 ejen → buka untuk jualan.

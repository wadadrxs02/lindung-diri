# AgentPilot CRM — Plan & Roadmap

## Visi
Platform (SaaS) untuk ejen takaful urus **lead → klien → polisi → komisen** dalam satu dashboard.
Masalah ejen: lead bersepah dalam WhatsApp/nota, follow-up lupa, renewal tak dikesan, komisen tak nampak.
AgentPilot selesaikan semua tu — jadi ejen fokus jual, bukan urus admin.

## Target
- Ejen takaful Malaysia (mulakan dengan ejen Takaful Ikhlas, kemudian semua ejen).
- Yang buat lead gen sendiri (funnel, TikTok, FB ads) — sebab mereka paling perlukan follow-up sistematik.

## Produk (MVP — v0.1 demo)
| Modul | Fungsi |
|---|---|
| Dashboard | KPI (lead, follow-up, polisi, komisen), pipeline, reminder |
| Leads | Track lead + sumber + status (baru → follow-up → quote → tutup) |
| Klien | Senarai klien + polisi mereka |
| Polisi | Status aktif/hampir matang/lapsed + tarikh renewal |
| Komisen | Komisen bulanan + pecahan ikut produk |
| Follow-up | Reminder tugas harian (WhatsApp/telefon) |

## Nilai jualan (kenapa agent bayar)
1. **Tak hilang lead** — auto reminder follow-up.
2. **Renewal tak terlepas** — alert polisi hampir matang = komisen berulang.
3. **Satu dashboard** — nampak prestasi + komisen sekelip mata.
4. **Link funnel peribadi** — gabung dengan landing page (D-vibrant) yang dah siap.

## Business model (cadangan)
- **Subscription bulanan per agent** — tiered:
  - Starter RM29/bulan (sehingga 200 lead)
  - Pro RM59/bulan (500 lead + report)
  - Agency RM99/bulan (unlimited + multi-agent)
- Free trial 14 hari.

## Tech stack
- **Sekarang (v0.1):** demo statik HTML (untuk pitch).
- **v1 (MVP):** Next.js + Supabase (auth + database) + WhatsApp API untuk auto follow-up.
- **v2:** reporting lanjutan, automation, multi-agent/team.

## Roadmap
1. ✅ v0.1 — demo dashboard statik (crm.html)
2. v0.2 — polish UI + aliran lengkap (dah untuk pitch)
3. v1 — MVP sebenar: login, database lead/klien/polisi/komisen
4. v2 — WhatsApp auto follow-up + reminder push
5. v3 — multi-agent, laporan, export

## Next steps (untuk keputusan)
- [ ] Sahkan nama produk (AgentPilot? atau nama lain)
- [ ] Sahkan fokus MVP (lead-only vs full CRM)
- [ ] Sahkan harga subscription
- [ ] Pilih stack v1 (Next.js + Supabase disyorkan)

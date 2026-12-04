# Asisten UMKM Warung

AI agent untuk pemilik warung dan usaha kecil: bantu hitung harga jual, margin, stok, promo, dan pembukuan sederhana. Dibangun dengan Langflow sebagai Capstone Project program **IBM SkillsBuild x Hacktiv8 - AI Agent for Programming**.

Dibuat oleh: **Apriyudha** (NIM H1H024010) - Universitas Jenderal Soedirman, Program Studi Teknik Komputer.

## Cara kerja

Flow Langflow dengan 8 node dan 6 edge:

- **Chat Input** - pertanyaan pemilik warung (Bahasa Indonesia)
- **Agent** - menjawab singkat dan praktis, memakai model Muse Spark lewat LiteLLM
- **Tools Agent** - Web Search (DuckDuckGo), URL, Wikipedia, Kalkulator, Tanggal
- **Chat Output** - jawaban akhir

Model: `meta/muse-spark-1.3` lewat proxy LiteLLM (OpenAI-compatible API).

## Contoh

Pertanyaan: "Saya jual kopi sachet, modal Rp8.000 per bungkus. Sebaiknya jual berapa biar untung 25%?"

Jawaban agent: **Rp10.000 per bungkus**. Hitungan: Rp8.000 x 1,25 = Rp10.000, untung Rp2.000 per bungkus, plus langkah praktis (tempel label harga, catat di buku, promo 2 bungkus).

## File

- `asisten-umkm-warung-flow.json` - export flow Langflow (tanpa API key)
- `flow-canvas.png` - screenshot canvas flow
- `playground-test.png` - screenshot hasil tes di playground

## Cara pakai

1. Jalankan Langflow (lokal atau server).
2. Import `asisten-umkm-warung-flow.json` lewat menu Import.
3. Di node OpenAI Model, isi base URL LiteLLM kamu dan API key sendiri (key tidak ikut tersimpan di file ini).
4. Buka Playground, tanya soal harga, stok, atau promo warung.

## Catatan

- File JSON ini diekspor dengan opsi "save with API keys" TIDAK dicentang, jadi tidak ada kunci yang bocor.
- Jawaban agent berbahasa Indonesia, singkat, dan langsung bisa dipakai pemilik warung.

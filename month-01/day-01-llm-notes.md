# Hari 1 — Peta Konsep LLM untuk Engineer

- **Tanggal:** Selasa, 22 Desember 2026
- **Skill Target:** `#1 AI Literacy` · `#2 AI, Automation & Data Application`
- **Target Durasi:** 60 menit (`10 menit orientasi/recall – 40 menit eksplorasi & catatan – 10 menit log`)
- **Output:** Peta konsep 6 fondasi LLM dengan bahasamu sendiri + 1 estimasi biaya/latency kasus nyata FE/Mobile.

---

## 1. Rangkuman 6 Konsep Inti *(tulis ulang dengan bahasamu sendiri)*

| Konsep | Definisi Singkat (Versi Kamu) | Implikasi di FE / Mobile / Backend |
| :--- | :--- | :--- |
| **1. Token** | *(Isi: apa bedanya token vs kata, terutama di Bahasa Indonesia?)* | |
| **2. Context Window** | *(Isi: batas apa yang termasuk di dalamnya? input vs output)* | |
| **3. Temperature** | *(Isi: kapan pakai `0` vs `0.7+`?)* | |
| **4. System vs User Prompt** | *(Isi: peran & risiko keamanan masing-masing)* | |
| **5. Latency (TTFT)** | *(Isi: beda TTFT vs total latency & kenapa streaming penting)* | |
| **6. Biaya per Token** | *(Isi: beda harga input vs output token, cached token)* | |

---

## 2. Catatan Ekstra: Hal yang Sering Menjebak Engineer

- **Tokenization di Bahasa Indonesia vs Inggris:** *(Catat contoh kalimat yang kamu coba di tokenizer, berapa jumlah token-nya?)*
- **Context Rot / "Lost in the Middle":** *(Mengapa mengirim seluruh dokumen panjang mentah-mentah tidak selalu bagus meski muat?)*
- **Non-determinism:** *(Mengapa `temperature: 0` pun kadang tidak 100% identik di produksi?)*
- **Prompt Injection:** *(Mengapa input user **tidak pernah** boleh dianggap instruksi tepercaya?)*

---

## 3. Mini Hands-On (15–20 menit): Estimasi Biaya & UX untuk 1 Fitur Nyata

Pilih **1 kasus nyata** dari kerjaan FE/Mobile kamu (atau pakai contoh default: *Klasifikasi review user App Store / Play Store*).

- **Nama Fitur:** `...`
- **Model Acuan & Harga (cek pricing resmi terbaru):**
  - Model: `...`
  - Input price: `$... / 1M token`
  - Output price: `$... / 1M token`
- **Estimasi Per Request:**
  - `system prompt`: `...` token
  - `user input` (rata-rata): `...` token
  - `output` (rata-rata): `...` token
- **Estimasi Skala Bulanan:**
  - Volume request/bulan: `...`
  - Total input token/bulan: `...`
  - Total output token/bulan: `...`
  - **Estimasi biaya/bulan:** `((total_input / 1_000_000) * input_price) + ((total_output / 1_000_000) * output_price)` = `$...`
- **Keputusan Desain UX & Parameter:**
  - Perlu streaming? *(Ya/Tidak — alasan terkait TTFT)*: `...`
  - `temperature` yang dipilih & alasannya: `...`
  - Timeout / fallback di UI jika API lambat atau `429`: `...`

---

## 4. Hasil Kuis Active Recall

*(Skor awal: **2,5 / 6** → setelah re-check Q4 & Q5: **mantap, 6 konsep utama terpetakan!**)*

- [~] **Q1 (Token & biaya ID/EN):** Tahu token ID lebih boros/mahal; catatan ingat: penyebabnya adalah **fragmentasi sub-word tokenizer** (bukan LLM menerjemahkan ke Inggris dulu).
- [x] **Q2 (Context window):** Paham — seluruh riwayat chat dikirim ulang tiap turn karena LLM API *stateless*.
- [~] **Q3 (Temperature):** Tepat memilih `0` untuk JSON/triage; catatan ingat: `0` pun tidak 100% menjamin output identik di produksi (tetap wajib validasi schema).
- [x] **Q4 (System vs User prompt & keamanan):** Lulus re-check — paham `system` dan `user` sama-sama diproses sebagai token sehingga rentan **prompt injection** (tidak boleh menyimpan secret/aturan rahasia di prompt).
- [x] **Q5 (TTFT & UX streaming):** Lulus re-check — paham bedanya **TTFT** (`0.6s`, kata pertama muncul) vs **Total Latency** (`8s`, selesai semua), dan solusi UX di FE adalah **streaming response**.
- [x] **Q6 (Kalkulasi biaya input vs output):** Tepat 100%! Input `$50`, output `$100` (total `$150/bln`), komponen output mendominasi meski tokennya hanya setengah input.

---

## 5. Checklist Selesai Hari 1

- [x] Sudah bisa menjelaskan 6 konsep LLM tanpa melihat contekan.
- [ ] Sudah mengisi 1 estimasi biaya/bulan untuk kasus nyata FE/Mobile *(opsional — dilewati, bisa dilengkapi saat Hari 2–3)*.
- [x] Sudah menjawab kuis *active recall* singkat (termasuk re-check Q4 & Q5).
- [x] Sudah update status Hari 1 di [`PROGRESS.md`](../PROGRESS.md) dan commit hasil.

---

## 6. Log 10 Menit Akhir

- **Apa yang sudah jalan / paling nempel:** `context window` (*stateless* kirim ulang history), kalkulasi biaya token (`output` mendominasi), `temperature: 0` untuk JSON/triage, *prompt injection* (`system` & `user` sama-sama token), dan bedanya **TTFT** vs **Total Latency** (plus peran *streaming response* di FE/Mobile).
- **Apa yang masih perlu diingat:** Bahasa Indonesia lebih boros token karena fragmentasi *sub-word tokenizer* (bukan diterjemahkan ke Inggris dulu), dan `temperature: 0` tetap butuh validasi schema di produksi.
- **Besok lanjut dari mana (Hari 2):** Setup project Node/TypeScript + panggil LLM API dari sisi *server* + *streaming response*.

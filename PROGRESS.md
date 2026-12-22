# Achievement Checklist & Riwayat Belajar — Skills Roadmap 2032

> Tracker terpusat untuk memantau progres harian, target mingguan, milestone bulanan, indikator lulus 10 skill WEF 2032, dan riwayat belajar.
> **Tanggal Mulai:** Selasa, 22 Desember 2026 · **Komitmen:** 1 jam/hari (`10–40–10`)

---

## 1. Ringkasan Progres

| Kategori | Selesai | Total | Persentase | Status |
| :--- | :---: | :---: | :---: | :--- |
| **Persiapan Repo & Roadmap** | 1 | 1 | 100% | ✅ Selesai |
| **Checklist Harian Bulan 1** | 1 | 30 | 3% | ⏳ Berjalan (Lanjut Hari 2) |
| **Target Mingguan Bulan 1** | 0 | 4 | 0% | ⏳ Minggu 1 |
| **Milestone Bulan 2–12** | 0 | 11 | 0% | ⬜ Belum dimulai |
| **Indikator Lulus (10 Skill 2032)** | 0 | 30 | 0% | ⬜ Belum dimulai |
| **Capstone Projects** | 0 | 2 | 0% | ⬜ Belum dimulai |

- **Fokus Saat Ini:** Hari 2 — *Setup project Node/TypeScript + server-side LLM call & streaming* (`#1 AI Literacy` + `#2 AI, automation & data app`)
- **Streak Belajar:** 1 hari berturut-turut
- **Total Jam Belajar Tercatat:** 1 jam (target tahunan: ±360 jam)
- **Evaluasi Diri Kuartalan:** Baseline *Awal* sudah diisi (**18/50**, rata-rata **1.8/5**) di [Matriks Evaluasi Diri (`silabus_10_skill_2032.md`)](./silabus_10_skill_2032.md#5-matriks-evaluasi-diri-skala-15) — evaluasi berikutnya: **Bulan 3 (Mar 2027)**

---

## 2. Riwayat Belajar (Learning History)

| Tanggal | Hari | Topik / Aktivitas | Skill | Output / Artefak | Durasi | Status |
| :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| 2026-12-22 | Persiapan | Inisialisasi repo, silabus 10 skill 2032 & roadmap FE/Mobile 1 jam/hari | `#8` | Commit `77a0ba0` (`README.md`, `silabus_10_skill_2032.md`, `roadmap_fe_mobile_ai_1jam.md`) | — | ✅ Selesai |
| 2026-12-22 | Persiapan | Pengisian baseline (*Awal*) Matriks Evaluasi Diri 10 skill (18/50) | `#1`–`#10` | Kolom *Awal* di `silabus_10_skill_2032.md` | — | ✅ Selesai |
| 2026-12-22 | Hari 1 | Peta konsep LLM untuk engineer (token, context window, temperature, system/user prompt, TTFT, biaya/token) + kuis active recall | `#1`, `#2` | [`month-01/day-01-llm-notes.md`](./month-01/day-01-llm-notes.md) | 60 mnt | ✅ Selesai |

> *Cara update:* Setiap selesai sesi 1 jam (10 menit terakhir), tambahkan baris baru atau ubah status baris menjadi `✅ Selesai`, isi link file/catatan output, dan centang item terkait di bawah.

---

## 3. Achievement Badges (Milestone Utama)

### Sudah Dicapai
- [x] **Blueprint Ready** — Repo `skills-roadmap-2032`, silabus lengkap 10 skill, dan roadmap personal FE/Mobile 1 jam/hari telah dibuat (`77a0ba0`, 22 Des 2026).
- [x] **Baseline Set** — Kolom *Awal* pada Matriks Evaluasi Diri untuk semua 10 skill sudah diisi (`18/50`, rata-rata `1.8/5`, 22 Des 2026).

### Belum Dicapai
- [ ] **First 7-Day Streak** — Menyelesaikan Minggu 1 (Hari 1–7) tanpa putus.
- [ ] **Structured LLM Builder** — Punya skrip/service TypeScript yang memanggil LLM API + schema validation + tracking token/cost.
- [ ] **AI-Native UX Maker** — Demo 60 detik UI web/mobile streaming AI dengan handling error & feedback loop.
- [ ] **Product Data Analyst** — Menulis query funnel & retention SQL + membuat 1 dashboard visualisasi.
- [ ] **Automation Shipped** — 1 alur otomasi end-to-end aktif (n8n / GitHub Actions) dengan error alert & dokumentasi.
- [ ] **Month 1 Finisher** — Menyelesaikan seluruh 30 hari pertama dan retrospektif Bulan 1.
- [ ] **RAG & Eval Builder** — Menyelesaikan mini RAG + evaluasi produksi & Capstone 1 (Bulan 3).
- [ ] **Security & Infra Fluent** — Audit OWASP Web/Mobile/LLM, inspeksi jaringan, dan deploy 1 full-stack AI app (Bulan 6).
- [ ] **Systems & Product Thinker** — Menulis 2 ADR, 4 prototipe kilat, dan quarterly skill audit (Bulan 9).
- [ ] **Force Multiplier** — Memimpin 1 inisiatif/brown bag session & menyelesaikan Capstone Akhir 10 skill (Bulan 12).

---

## 4. Checklist Harian Bulan 1 (30 Hari Pertama)

### Minggu 1 — Fondasi AI Engineering & AI Literacy (`#1` + `#2`)
- [ ] **Target Mingguan:** 1 mini-service/script TypeScript yang memanggil LLM API dengan output JSON tervalidasi + cost/token tracking.
- [x] **Hari 1:** Peta konsep LLM untuk engineer: token, context window, temperature, system vs user prompt, latency (TTFT), dan biaya per token.
- [ ] **Hari 2:** Setup project Node/TypeScript (atau Bun/Deno) + panggil LLM API dari sisi *server* + *streaming response*.
- [ ] **Hari 3:** **Structured Output** dengan schema validation (Zod/JSON Schema) untuk objek `{ kategori, sentimen, urgensi, ringkasan }`.
- [ ] **Hari 4:** Uji *edge cases* (input ambigu, kosong, *code-switching* ID/EN, teks panjang) dan catat kegagalan.
- [ ] **Hari 5:** Bangun **mini evaluation script** dengan 15 *golden set* dan hitung skor akurasi.
- [ ] **Hari 6:** Optimasi *AI-assisted coding*: tulis 1 file aturan konteks/instruksi (`AGENTS.md` atau rules serupa) untuk repo FE/Mobile.
- [ ] **Hari 7:** *Weekly Review (1 jam)*: rapikan repo, catat 3 pelajaran terbesar & 1 kasus nyata di kantor.

### Minggu 2 — AI-Native UX di Frontend & Mobile (`#2` + `#6`)
- [ ] **Target Mingguan:** 1 antarmuka kecil (web/mobile) yang memanggil endpoint AI secara aman, cepat, dan enak dipakai.
- [ ] **Hari 8:** Riset pola UX untuk AI di web/mobile (streaming, skeleton/progress, *citation chips*, *retry/edit/feedback*, *graceful fallback*).
- [ ] **Hari 9:** Implementasi endpoint proxy backend tipis dengan rate-limit dasar & API key di env server.
- [ ] **Hari 10:** Bangun UI streaming di FE/Mobile (form input → analisis terstruktur + streaming ringkasan).
- [ ] **Hari 11:** Tangani kegagalan nyata: timeout, koneksi putus, rate limit (429), *exponential backoff*, dan `AbortController`.
- [ ] **Hari 12:** Tambahkan *feedback loop* (tombol akurat/kurang tepat) + log input/output dengan *masking* PII.
- [ ] **Hari 13:** *Polish UX & Creative pass*: tambahkan 1 fitur non-chatbot (*smart form autofill*, *inline rewrite*, atau *visual triage card*).
- [ ] **Hari 14:** *Weekly Review*: rekam demo singkat 60 detik & catat perbandingan latency/biaya/UX.

### Minggu 3 — Data Application & Product Analytics (`#2` + `#7`)
- [ ] **Target Mingguan:** Fasih membaca & mengolah data produk dengan SQL serta menghubungkan UI/Mobile ke metrik bisnis.
- [ ] **Hari 15:** Pahami skema data produk (*event tracking*, funnel, retention, activation, vanity vs actionable metrics).
- [ ] **Hari 16:** SQL refresh + level up: `JOIN`, `GROUP BY`, `HAVING`, `CASE WHEN` (SQLite/DuckDB lokal).
- [ ] **Hari 17:** SQL analitik tingkat lanjut: **CTE (`WITH`)** dan **Window Functions** (`ROW_NUMBER`, `LAG`, `LEAD`, running total).
- [ ] **Hari 18:** Tulis query **conversion funnel** 4 langkah (`view_product → add_to_cart → checkout → purchase`) dan **drop-off rate**.
- [ ] **Hari 19:** Hitung **Day-1 / Day-7 retention** sederhana / bandingkan 2 versi fitur (korelasi vs kausalitas).
- [ ] **Hari 20:** Buat 1 dashboard ringan (Looker Studio / Metabase / spreadsheet chart) dari hasil query.
- [ ] **Hari 21:** *Weekly Review*: pilih 1 fitur nyata dan tulis 3 event + 2 metrik keberhasilan.

### Minggu 4 — Automation End-to-End & Mini-Capstone 1 (`#2` + `#4` + `#8`)
- [ ] **Target Mingguan:** 1 alur otomasi nyata yang menghemat waktu rutin setiap minggu.
- [ ] **Hari 22:** Prinsip desain otomasi tangguh (*trigger → transform → validate → act → notify → error alert*) & **idempotency**.
- [ ] **Hari 23:** Eksplorasi alat otomasi: jalankan **n8n** atau **GitHub Actions** + webhook.
- [ ] **Hari 24:** Bangun alur otomasi pilihan (Opsi A Dev Productivity / Opsi B User Feedback / Opsi C Riset & Belajar).
- [ ] **Hari 25:** Tambahkan **error handling & notifikasi gagal** (cegah *silent failure*).
- [ ] **Hari 26:** Uji dengan data kotor & duplikat; cek batas biaya token & pastikan tidak ada secret bocor.
- [ ] **Hari 27:** Dokumentasikan otomasi dalam README 1 halaman (diagram alur, cara jalan, metrik waktu hemat).
- [ ] **Hari 28:** Latihan **Systems Thinking** (`#7`): gambar *causal loop* sederhana (skala 10× & titik rapuh).
- [ ] **Hari 29:** Tulis *decision & impact summary* (10 menit baca) untuk Tech Lead / Manager (`#9`).
- [ ] **Hari 30:** **Retrospective Bulan 1**: evaluasi hasil 30 hari, ukur progres skill `#1` & `#2`, sesuaikan target Bulan 2.

---

## 5. Checklist Milestone Bulan 2–12

- [ ] **Bulan 2 — RAG, Search & Data Pipeline (`#2` + `#1`):** Embeddings, chunking, hybrid search, bangun mini RAG + dasar Python (`pandas`/`polars`).
- [ ] **Bulan 3 — Agentic Workflows, MCP & Evaluasi Produksi (`#2` + `#1`):** Tool calling + human-in-the-loop, MCP server, observability/eval, & **Capstone 1**.
- [ ] **Bulan 4 — Web & Mobile Security + AI Security (`#3`):** OWASP Top 10 Web/Mobile/LLM + lab ringan TryHackMe/PortSwigger.
- [ ] **Bulan 5 — Jaringan Komputer & Performa End-to-End (`#3` + `#4`):** DNS, TCP, TLS 1.3, HTTP/2 vs HTTP/3, CDN, WebSocket vs SSE, inspeksi trafik lokal.
- [ ] **Bulan 6 — Backend & Infra Literacy (`#4`):** Docker, CI/CD, indexing & Redis, OpenTelemetry, deploy 1 full-stack AI app (SSL + secret hygiene + budget alert).
- [ ] **Bulan 7 — Analytical & Systems Thinking (`#7`):** *Thinking in Systems*, mapping arsitektur, & tulis 2 ADR (*Architecture Decision Record*).
- [ ] **Bulan 8 — Creative Thinking (`#6`):** 4 prototipe kilat (1 minggu/prototipe), *Design Thinking* & *Jobs-to-be-Done*.
- [ ] **Bulan 9 — Agility, Flexibility & Resilience (`#5`):** Timeboxing, *pre-mortem* proyek, protokol insiden, & *quarterly skill audit*.
- [ ] **Bulan 10 — Komunikasi Berdampak & Pengaruh Tanpa Jabatan (`#9`):** Struktur *Dampak → Angka → Opsi & Trade-off → Rekomendasi* + baca *Staff Engineer* / *The Manager's Path*.
- [ ] **Bulan 11 — Kolaborasi Lintas Disiplin (`#10`):** Pimpin 1 inisiatif / *brown bag session* 30 menit, code review konstruktif & umpan balik SBI.
- [ ] **Bulan 12 — Capstone Akhir & Transisi Peran (`#1`–`#10`):** Gabungkan 10 skill dalam 1 proyek berdampak nyata + evaluasi ulang matriks di `silabus_10_skill_2032.md`.

---

## 6. Achievement Checklist: 30 Indikator Lulus (10 Skill WEF 2032)

*Sumber indikator:* [`silabus_10_skill_2032.md`](./silabus_10_skill_2032.md)

### Technology Skills
**1. AI Literacy**
- [ ] Mampu menjelaskan keterbatasan dan risiko AI dengan bahasa awam.
- [ ] Punya alur kerja AI harian yang menghemat minimal 3–5 jam/minggu tanpa mengorbankan akurasi.
- [ ] Tahu data apa saja yang *tidak boleh* dimasukkan ke AI publik.

**2. AI, Automation and Data Application *(Prioritas #1)***
- [ ] Bisa membersihkan dan menganalisis dataset sederhana secara mandiri.
- [ ] Memiliki minimal 2 alur otomasi aktif yang benar-benar terpakai.
- [ ] Mampu membaca metrik dashboard dan mengambil kesimpulan tanpa terjebak korelasi palsu.

**3. Cybersecurity and Networks**
- [ ] Seluruh akun kritis memakai kata sandi unik + MFA + password manager.
- [ ] Memahami alur DNS, HTTPS, firewall, VPN, dan prinsip *least privilege*.
- [ ] Mampu mendeteksi pola phishing canggih dan melakukan langkah darurat saat terjadi insiden.

**4. Technological Literacy (excluding AI)**
- [ ] Tidak takut mencoba software baru dan terbiasa membaca dokumentasi resmi.
- [ ] Memahami beda lokal vs cloud, CSV vs JSON, serta fungsi API dan Git.
- [ ] Punya sistem manajemen file dan pengetahuan pribadi (*Personal Knowledge Management*) yang rapi.

### Human-Centric Skills
**5. Agility, Flexibility and Resilience**
- [ ] Mampu membuat rencana alternatif dalam waktu singkat saat rencana utama berubah.
- [ ] Punya jurnal/ritual refleksi mingguan dan tidak berlarut dalam menyalahkan keadaan.
- [ ] Berani mengubah pendapat atau metode ketika ada bukti baru yang lebih kuat.

**6. Creative Thinking**
- [ ] Terbiasa menghasilkan banyak alternatif sebelum jatuh cinta pada ide pertama.
- [ ] Berani membuat prototipe kasar dan menerima umpan balik sejak awal.
- [ ] Punya arsip ide/inspirasi lintas bidang yang rutin ditinjau.

**7. Analytical and Systems Thinking**
- [ ] Mampu memecah masalah kabur menjadi sub-masalah dan hipotesis yang bisa diuji.
- [ ] Terbiasa menanyakan "apa dampak jangka panjang dan efek samping tak diinginkan dari solusi ini?".
- [ ] Bisa memetakan *causal loop* sederhana dengan jelas.

**8. Curiosity and Lifelong Learning**
- [ ] Punya jadwal belajar rutin yang bertahan minimal 8 minggu berturut-turut.
- [ ] Tidak hanya mengonsumsi materi, tetapi rutin menguji diri dan menghasilkan catatan/karya.
- [ ] Mampu membuat peta belajar (*mini-curriculum*) sendiri saat harus masuk ke bidang baru.

**9. Leadership and Social Influence**
- [ ] Mampu menyampaikan ide kompleks secara ringkas sehingga orang lain paham dan mau bertindak.
- [ ] Pernah memfasilitasi keputusan kelompok tanpa memaksakan pendapat secara sepihak.
- [ ] Berani memberi dan menerima umpan balik sulit secara tenang dan konstruktif.

**10. Collaboration**
- [ ] Setiap proyek kelompok yang kamu ikuti punya pembagian peran dan dokumentasi jelas.
- [ ] Mampu menyelesaikan perbedaan pendapat lewat diskusi berbasis bukti dan tujuan bersama.
- [ ] Nyaman bekerja dengan orang yang keahliannya sangat berbeda darimu.

---

## 7. Arsip Artefak Mingguan (*Friday Check*)

| Minggu | Tanggal Jumat | Artefak Nyata yang Selesai | Link / Lokasi | Catatan Singkat |
| :---: | :--- | :--- | :--- | :--- |
| M1 | 2026-12-25 | *(Target: Mini-service/script TypeScript + structured LLM output + cost/token tracking)* | — | — |
| M2 | 2027-01-01 | *(Target: UI streaming AI + error handling + demo 60 detik)* | — | — |
| M3 | 2027-01-08 | *(Target: Query SQL funnel & retention + dashboard)* | — | — |
| M4 | 2027-01-15 | *(Target: Alur otomasi end-to-end + README + causal loop)* | — | — |

# Roadmap Personal: 1 Jam/Hari Menuju Engineer AI-Native (FE & Mobile Dev, 4–5 YoE)

Dengan pengalaman **4–5 tahun sebagai Frontend & Mobile Developer**, kamu tidak perlu mulai dari nol. Kamu sudah punya keunggulan kuat di *debugging*, API integration, state management, UI/UX intuition, Git, dan kolaborasi sprint.

Dengan komitmen **1 jam/hari (±360 jam/tahun)**, kita akan **melewati materi dasar yang sudah kamu kuasai** dan langsung fokus ke *high-leverage gap* — dimulai dari prioritas utamamu: **AI, Automation, and Data Application**.

---

## 1. Pemetaan Posisi: Apa yang Di-skip vs Fokus Upgrade

| # | Skill (WEF 2032) | Yang Sudah Kamu Punya (Skip) | Fokus Upgrade untuk Level Senior / 2032 |
| :-: | :--- | :--- | :--- |
| **2** | **AI, automation & data app** *(Prioritas #1)* | Konsumsi REST/JSON, logika pemrograman | Integrasi LLM API (structured output, streaming, RAG), workflow automation (n8n/GH Actions), SQL analitik, product analytics & dashboarding |
| **1** | **AI literacy** | Pemakaian chatbot AI dasar | Mekanisme LLM (token, context, eval, latency/cost), *AI-assisted engineering* tanpa menurunkan kualitas kode, risiko bias/halusinasi |
| **3** | **Cybersecurity & networks** | HTTPS, CORS, auth token dasar di client | OWASP Top 10 + Mobile MASVS, LLM/AI security (*prompt injection*, secret leakage), DNS/TLS/proxy/firewall mendalam |
| **4** | **Tech literacy (non-AI)** | Browser, CLI dasar, Git harian, build tools | Backend/infra literacy (Docker, CI/CD, caching, observability, cloud basics) agar tidak mentok di sisi *client* |
| **7** | **Analytical & systems thinking** | Debugging & tracing bug di FE/Mobile | Trade-off arsitektur, bottleneck sistem end-to-end, *product metrics*, *second-order effects*, decision memo (RFC/ADR) |
| **6** | **Creative thinking** | Eksplorasi komponen & interaksi UI | Merancang *AI-native UX* (bukan sekadar menempel chatbot), eksperimen cepat & *rapid prototyping* ide lintas produk |
| **5** | **Agility, flexibility & resilience** | Adaptasi perubahan requirement sprint | Mengelola ketidakpastian teknologi AI, *scope triage*, menjaga energi agar konsisten 1 jam/hari tanpa burnout |
| **8** | **Curiosity & lifelong learning** | Terbiasa baca docs/StackOverflow/repo | *Deliberate practice*, belajar *just-in-time*, membaca engineering blog/paper terapan, menulis *tech notes* |
| **9** | **Leadership & social influence** | Berkontribusi aktif di tim | Pengaruh tanpa jabatan: menulis RFC yang meyakinkan, mentoring dev junior, menerjemahkan nilai teknis ke dampak bisnis |
| **10** | **Collaboration** | Kerja bareng PM, QA, BE, Designer | Kolaborasi asinkron kelas atas, code review yang mendidik, *cross-functional ownership* dari ide sampai metrik produksi |

---

## 2. Arsitektur Ritme 1 Jam/Hari

Agar 1 jam tidak habis hanya untuk *scroll* tutorial, pakai pola tetap **10 – 40 – 10**:

* **10 menit pertama:** Recall singkat progres kemarin + buka target *1 output spesifik* hari ini.
* **40 menit inti:** *Hands-on* (coding, SQL query, setup automation, eksperimen prompt, atau menulis ADR/catatan arsitektur).
* **10 menit akhir:** Commit/simpan hasil + tulis 2–3 baris log (*"Apa yang jalan, apa yang error, besok lanjut dari mana"*).

```mermaid
flowchart LR
    M1["Bulan 1-3\nPrioritas Utama:\nAI, Automation & Data\n(+ AI Literacy)"]
    M2["Bulan 4-6\nKeamanan & Fondasi Infra:\nCybersecurity, Networks\n& Tech Literacy (BE/DevOps)"]
    M3["Bulan 7-9\nBerpikir Sistem & Produk:\nAnalytical/Systems, Creative\n& Resilience"]
    M4["Bulan 10-12\nDampak & Pengaruh:\nLeadership, Collaboration\n& Capstone Kantor/Portofolio"]
    M1 --> M2 --> M3 --> M4
```

---

## 3. Jadwal Harian 30 Hari Pertama (Bulan 1 — Langsung Eksekusi)

Fokus Bulan 1: **Mengubah pengalaman FE/Mobile-mu menjadi kemampuan membangun aplikasi AI, otomasi, dan analisis data yang nyata.**

> [!TIP]
> Gunakan stack yang paling cepat untukmu (rekomendasi: **TypeScript/Node.js** untuk skrip/backend tipis + **SQL** + **n8n atau GitHub Actions**). Jika ingin memperluas ke ekosistem data, **Python** bisa mulai disentuh secara ringan di Bulan 2.

### Minggu 1 — Fondasi AI Engineering & AI Literacy (#1 + #2)
*Target mingguan: Punya 1 mini-service/script TypeScript yang memanggil LLM API dengan output JSON tervalidasi + cost/token tracking.*

* **Hari 1:** Peta konsep LLM untuk engineer: token, context window, temperature, system vs user prompt, latency (TTFT), dan biaya per token.
* **Hari 2:** Setup project Node/TypeScript (atau Bun/Deno) + panggil LLM API dari sisi *server* (bukan langsung dari FE/Mobile!). Pelajari *streaming response*.
* **Hari 3:** **Structured Output** dengan schema validation (mis. Zod/JSON Schema) — ubah teks bebas (review user/bug report) menjadi objek `{ kategori, sentimen, urgensi, ringkasan }`.
* **Hari 4:** Uji *edge cases*: input ambigu, input kosong, Bahasa Indonesia campur Inggris (*code-switching*), dan teks panjang. Catat di mana output gagal.
* **Hari 5:** Bangun **mini evaluation script** sederhana: siapkan 15 contoh input + jawaban yang diharapkan (*golden set*), jalankan skrip dan hitung skor akurasinya.
* **Hari 6:** Optimasi *AI-assisted coding* di pekerjaan harianmu: tulis 1 file aturan konteks/instruksi (`AGENTS.md` atau rules serupa) agar AI coding tool mengikuti konvensi FE/Mobile repo-mu.
* **Hari 7:** *Weekly Review (1 jam)*: rapikan repo, catat 3 pelajaran terbesar & 1 kasus nyata di kantor yang bisa dibantu LLM.

### Minggu 2 — AI-Native UX di Frontend & Mobile (#2 + #6)
*Target mingguan: Membangun 1 antarmuka kecil (web/mobile) yang memanggil endpoint AI secara aman, cepat, dan enak dipakai.*

* **Hari 8:** Riset pola UX untuk AI di web/mobile (streaming teks, skeleton/progress state, *citation chips*, tombol *retry/edit/feedback thumbs*, dan *graceful fallback*).
* **Hari 9:** Implementasi endpoint proxy backend tipis (mis. route handler / serverless function) lengkap dengan rate-limit dasar & penyimpanan API key di env server.
* **Hari 10:** Bangun UI streaming di FE/Mobile (mis. form input → hasil analisis terstruktur + streaming ringkasan).
* **Hari 11:** Tangani kegagalan nyata: timeout, koneksi putus di mobile, rate limit (429), retry dengan *exponential backoff*, dan pembatalan request (*AbortController*).
* **Hari 12:** Tambahkan pencatatan *feedback loop*: tombol "Hasil akurat / kurang tepat" + simpan log input/output (dengan menyamarkan data sensitif/PII).
* **Hari 13:** *Polish UX & Creative pass*: tambahkan 1 fitur yang *bukan* chatbot (mis. *smart form autofill*, *inline rewrite*, atau *visual triage card*).
* **Hari 14:** *Weekly Review*: rekam demo singkat 60 detik & tulis catatan perbandingan latency/biaya/UX.

### Minggu 3 — Data Application & Product Analytics (#2 + #7)
*Target mingguan: Fasih membaca & mengolah data produk dengan SQL serta menghubungkan perubahan UI/Mobile ke metrik bisnis.*

* **Hari 15:** Memahami skema data produk: *event tracking* (`user_id`, `session_id`, `event_name`, `properties`, `timestamp`), funnel, retention, activation, dan vanity metrics vs actionable metrics.
* **Hari 16:** SQL refresh + level up: `JOIN`, `GROUP BY`, `HAVING`, `CASE WHEN` (pakai dataset publik e-commerce/aplikasi atau SQLite/DuckDB lokal).
* **Hari 17:** SQL analitik tingkat lanjut: **CTE (`WITH`)** dan **Window Functions** (`ROW_NUMBER`, `LAG`, `LEAD`, running total).
* **Hari 18:** Latihan kasus FE/Mobile: tulis query untuk menghitung **conversion funnel** 4 langkah (mis. `view_product → add_to_cart → checkout → purchase`) dan **drop-off rate**.
* **Hari 19:** Latihan kasus retensi: hitung **Day-1 / Day-7 retention** sederhana atau bandingkan performa dua versi fitur (*cohort / A-B test basics* — bedakan korelasi vs kausalitas).
* **Hari 20:** Visualisasi data yang bercerita: buat 1 dashboard ringan (Looker Studio / Metabase / spreadsheet chart bersih) dari hasil query-mu.
* **Hari 21:** *Weekly Review*: pilih 1 fitur di kantor/proyekmu dan tulis 3 event + 2 metrik yang membuktikan apakah fitur itu benar-benar sukses.

### Minggu 4 — Automation End-to-End & Mini-Capstone 1 (#2 + #4 + #8)
*Target mingguan: 1 alur otomasi nyata yang menghemat waktu rutinmu atau timmu setiap minggu.*

* **Hari 22:** Prinsip desain otomasi yang tangguh: *trigger → transform → validate → act → notify → dead-letter/error alert* dan konsep **idempotency** (aman jika jalan 2×).
* **Hari 23:** Eksplorasi alat otomasi: jalankan **n8n** (lokal via Docker/cloud) atau **GitHub Actions** + webhook.
* **Hari 24:** Bangun alur otomasi pilihanmu (pilih 1 yang paling terasa manfaatnya di kantor):
  * *Opsi A (Dev Productivity):* PR dibuka/merged → AI buat ringkasan perubahan + cek checklist → kirim ke Slack/Discord/email atau buat draft release notes.
  * *Opsi B (User Feedback):* Form / review App Store & Play Store masuk → AI klasifikasi bug/feature request/sentimen → simpan ke Notion/Sheets → alert jika urgensi tinggi.
  * *Opsi C (Riset & Belajar Pribadi):* RSS/artikel teknis masuk → AI ringkas 5 poin + relevansi untuk FE/Mobile → masuk ke database catatan mingguan.
* **Hari 25:** Tambahkan **error handling & notifikasi gagal** agar otomasi tidak mati diam-diam (*silent failure*).
* **Hari 26:** Uji dengan data kotor & data duplikat; pastikan biaya token terkontrol dan tidak ada rahasia/API key bocor di repo atau log.
* **Hari 27:** Dokumentasikan otomasi dalam README 1 halaman (diagram alur, cara menjalankan, metrik waktu yang dihemat).
* **Hari 28:** Latihan **Systems Thinking** (#7): gambar *causal loop* sederhana — apa yang terjadi kalau otomasi ini dipakai tim 10× lebih besar? Apa titik rapuhnya?
* **Hari 29:** Presentasikan/tulis *decision & impact summary* (10 menit baca) seolah dikirim ke Tech Lead / Manager — melatih #9 *Influence*.
* **Hari 30:** **Retrospective Bulan 1**: evaluasi hasil 30 hari, ukur progres skill #1 & #2, dan sesuaikan target Bulan 2.

---

## 4. Peta Jalan Bulan 2–12 (1 Jam/Hari)

### Bulan 2–3: Pendalaman AI, Automation & Data Application (#2 + #1)
* **Bulan 2 — RAG, Search & Data Pipeline:**
  * Embeddings, *chunking strategy*, *cosine similarity*, hybrid search (keyword + vector), dan kapan **tidak** perlu RAG (cukup long context / SQL biasa).
  * Bangun **mini RAG** untuk dokumentasi teknis / design system / FAQ produk (FE + BE tipis + vector store ringan seperti `pgvector` atau SQLite-vec).
  * Dasar **Python** secukupnya untuk data & AI (`pandas`/`polars`, Jupyter/Colab, membaca CSV/Parquet, memanggil API) — sangat mudah untukmu yang sudah paham JS/TS.
* **Bulan 3 — Agentic Workflows, MCP & Evaluasi Produksi:**
  * *Tool calling / function calling* dan alur multi-langkah dengan **human-in-the-loop** (aksi berisiko wajib ada konfirmasi user).
  * Membangun atau menggunakan server **MCP (Model Context Protocol)** untuk menghubungkan AI ke tools/data kerja.
  * *Observability & Evaluation* untuk fitur AI (latency, token cost, hallucination rate, regression eval).
  * **Capstone 1 (Bulan 3):** 1 proyek end-to-end berbasis data + AI + automation yang punya UI web/mobile bersih dan angka dampak terukur.

### Bulan 4–6: Cybersecurity, Networks & Tech Literacy Level Lanjut (#3 + #4)
* **Bulan 4 — Web & Mobile Security + AI Security:**
  * OWASP Top 10 (Web) & OWASP Mobile Top 10 (storage aman, certificate pinning, deep link hijacking, reverse engineering risiko di APK/IPA).
  * **OWASP Top 10 for LLM Apps**: *prompt injection* (langsung & tidak langsung), *excessive agency*, kebocoran PII/API key, dan sanitasi output sebelum dirender di UI (anti-XSS dari output AI!).
  * Praktik lab ringan di *TryHackMe* / *PortSwigger Web Security Academy* (2–3 jam/minggu).
* **Bulan 5 — Jaringan Komputer & Performa End-to-End:**
  * Deep dive: DNS, TCP handshake, TLS 1.3, HTTP/2 vs HTTP/3 (QUIC), CDN, reverse proxy, caching headers, WebSocket vs SSE (penting untuk AI streaming!).
  * Latihan inspeksi trafik lokal (DevTools Network, `curl -v`, Wireshark dasar / Charles Proxy / mitmproxy untuk mobile debugging).
* **Bulan 6 — Backend & Infra Literacy (Menutup Gap FE/Mobile):**
  * Docker & `docker-compose`, dasar CI/CD (build, test, lint, deploy otomatis), database indexing & caching (Redis konsep), serta logging/tracing (OpenTelemetry konsep).
  * Deploy 1 full-stack AI app milikmu sendiri lengkap dengan SSL, env secret hygiene, monitoring error, dan budget alert.

### Bulan 7–9: Systems Thinking, Creative Thinking & Resilience (#7 + #6 + #5)
* **Bulan 7 — Analytical & Systems Thinking (Level Arsitektur):**
  * Baca *Thinking in Systems* (Donella Meadows) 20 menit/hari + terapkan pada arsitektur app di kantor (mapping *dependencies, bottlenecks, feedback loops, single point of failure*).
  * Latih menulis **2 ADR (*Architecture Decision Record*)** atau *one-pager* keputusan teknis dengan *trade-off* jelas.
* **Bulan 8 — Creative Thinking (Product & AI UX Engineering):**
  * Eksperimen 4 prototipe kilat (masing-masing 1 minggu × 1 jam/hari) menggabungkan skill FE/Mobile + AI untuk masalah sehari-hari.
  * Pelajari kerangka *Design Thinking* & *Jobs-to-be-Done* agar solusi teknismu selalu berangkat dari masalah pengguna nyata.
* **Bulan 9 — Agility, Flexibility & Resilience:**
  * Latih *timeboxing*, *pre-mortem* proyek, dan protokol menghadapi insiden/perubahan requirement mendadak tanpa panik.
  * Lakukan *quarterly skill audit*: apa teknologi yang sedang naik daun vs yang hanya *hype*? Latih kemampuan membuang *sunk cost* kode/pendekatan yang tidak efektif.

### Bulan 10–12: Leadership, Social Influence & Collaboration (#9 + #10)
* **Bulan 10 — Komunikasi Berdampak & Pengaruh Tanpa Jabatan:**
  * Struktur komunikasi ke non-engineer (PM/bisnis): *Dampak → Angka/Bukti → Opsi & Trade-off → Rekomendasi*.
  * Baca *Staff Engineer* (Will Larson) atau *The Manager's Path* (pilih bab IC Senior/Tech Lead).
* **Bulan 11 — Kolaborasi Lintas Disiplin:**
  * Pimpin 1 inisiatif kecil di kantor (mis. automation PR/release notes, peningkatan performa/analytics event, atau *brown bag session* 30 menit berbagi hasil belajarmu tentang AI/automation).
  * Praktik *code review* konstruktif dan umpan balik dengan kerangka SBI (*Situation–Behavior–Impact*).
* **Bulan 12 — Capstone Akhir & Transisi Peran:**
  * Gabungkan seluruh 10 skill dalam **1 proyek berdampak nyata** di kantor atau portofolio publik (ada masalah bisnis → data/metric → arsitektur & keamanan → AI/automation → UI web/mobile → dokumentasi & presentasi ke stakeholder).
  * Evaluasi ulang skor ke-10 skill menggunakan matriks di [silabus_10_skill_2032.md](./silabus_10_skill_2032.md).

---

## 5. Daftar Sumber Fokus (Tanpa Overload)

Pilih **1 sumber utama per topik** agar 1 jam/harimu tidak pecah:

| Topik | Sumber Utama (Praktis & Berkualitas) |
| :--- | :--- |
| **AI Engineering & LLM Apps** | Kursus pendek gratis *DeepLearning.AI* (Structured Outputs, RAG, Agents, MCP) + dokumentasi resmi SDK (Vercel AI SDK / OpenAI / Gemini / Anthropic SDK) |
| **Otomasi Alur Kerja** | Dokumentasi & template resmi *n8n* + *GitHub Actions* docs |
| **SQL & Data Analytics** | *SQLBolt* (refresh cepat) → *Mode SQL Tutorial* (CTE, Window Functions) → dokumentasi *PostHog* / *DuckDB* |
| **Keamanan Web/Mobile/AI** | *PortSwigger Web Security Academy* (gratis) + *OWASP Top 10 for LLM Applications* + *TryHackMe* |
| **Jaringan & Infra** | *High Performance Browser Networking* (Ilya Grigorik, gratis daring) + *Missing Semester (MIT)* |
| **Systems & Leadership** | *Thinking in Systems* (Donella Meadows) + *Designing Data-Intensive Applications* (baca bab terpilih saja) + *The Staff Engineer's Path* (Tanya Reilly) |

---

## 6. Trik Menjaga Konsistensi 1 Jam/Hari (Pekerja Kantor)

1. **Tetapkan jam "sakral" sebelum atau sesudah kerja:** Bagi banyak developer, **06.00–07.00 pagi** jauh lebih konsisten dibanding malam hari (saat energi kognitif sudah habis untuk meeting dan debugging kantor).
2. **Aturan "Minimal 15 Menit":** Di hari lembur atau super capek, cukup buka laptop 15 menit (baca log kemarin, tulis 1 query SQL, atau rapikan 1 prompt) agar *streak* tidak putus.
3. **Bawa masalah kantor ke jam belajar:** Kalau di kantor sedang ada proses manual berulang, review user yang menumpuk, atau event analytics yang berantakan — jadikan itu studi kasus proyekmu (*double ROI*: belajar sekaligus naik nilai di kantor).
4. **Siapkan *Friday Check* (5 menit):** Setiap Jumat, jawab satu pertanyaan: *"Minggu ini apa satu artefak nyata (kode, query, workflow, diagram, atau tulisan) yang selesai?"*

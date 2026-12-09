# Tabel PDF ke Excel — Agent Skill

> **English:** PDF table extractor for AI agents: pull tables from text-based PDFs into Excel (per table or merged), fix merged headers. Instructions are in Bahasa Indonesia. Works with any AI agent that loads `SKILL.md` skill folders (Claude Code, OpenCode, and others). MIT licensed.

Skill untuk agen AI (format `SKILL.md`). Bagian dari koleksi skill **[JekDev](https://github.com/jekdev-id/JekDev)**.

## Gunanya

Skill agen AI ambil tabel dari PDF (berbasis teks) ke Excel, per tabel atau digabung.

## Fitur

- Ekstrak tabel dari PDF yang teksnya bisa dicopy
- Pilih halaman (mis. 1-3)
- Satu sheet per tabel atau digabung (--gabung)
- Perbaiki header yang tergabung
- Memberi tahu halaman tanpa teks (PDF scan)

## Contoh pakai

Minta ke agen kamu, misalnya:

> Ambil semua tabel di halaman 1–3 dokumen.pdf ke satu file Excel, gabungkan jadi satu sheet.

Perintah yang dijalankan agen (dari dalam folder skill):

```sh
python scripts/tabel_pdf_ke_excel.py dokumen.pdf hasil.xlsx --halaman 1-3 --gabung
```

Detail lengkap ada di [`SKILL.md`](SKILL.md).

## Cara pasang

Nama folder sebaiknya sama dengan nama skill (`jasa_tabel_pdf_excel`).

**Claude Code**

```sh
git clone https://github.com/jekdev-id/pdf-table-to-excel-skill.git ~/.claude/skills/jasa_tabel_pdf_excel
```

Untuk satu proyek saja: clone ke `.claude/skills/jasa_tabel_pdf_excel` di folder proyek.

**OpenCode / agen lain**

Clone atau salin folder ini ke folder skill yang dibaca agen kamu (mis. `~/.config/opencode/skills/jasa_tabel_pdf_excel/`, atau folder skill di pengaturan agen), lalu mulai ulang agen.

## Dependensi

- pdfplumber, pandas, openpyxl

```sh
pip install pdfplumber pandas openpyxl
```

## Struktur

```
jasa_tabel_pdf_excel/
├── LICENSE
├── README.md
├── SKILL.md
├── scripts/tabel_pdf_ke_excel.py
```

## Catatan

- Ini alat bantu: selalu periksa hasilnya sebelum dipakai atau dikirim.
- Tidak memakai layanan online/API berbayar.

## Lisensi

MIT — lihat [LICENSE](LICENSE). © 2026 JekDev.

Skill lain dari JekDev: https://github.com/jekdev-id/JekDev

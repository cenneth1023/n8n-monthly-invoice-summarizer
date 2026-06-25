# Monthly Invoices Summarizes

Workflow n8n untuk merangkum invoice bulanan secara otomatis dari Google Drive, mengekstrak detail dengan AI, menyimpan ke Notion, dan mengirim ringkasan via Gmail.

## Flow

```
Google Drive Trigger → Wait 2 Minutes → Search Folders → Search Files
→ Download File → Extract from File → AI Agent (cek receipt/invoice)
→ If (status = "yes") → Basic LLM Chain (ekstrak detail invoice)
→ Notion "All Invoices" → Aggregate → Edit Fields
→ AI Agent1 (hitung total) → Notion "Monthly Summary"
→ Gmail (kirim ringkasan HTML)
```

## Fitur

- **Auto-trigger** saat folder baru dibuat di Google Drive
- **AI filtering** — hanya memproses file receipt/invoice, mengabaikan file lain
- **AI extraction** — mengekstrak nama invoice, perusahaan, total, bulan, dan kategori
- **Kategorisasi otomatis** — Software & Tools, Marketing & Sales, Web & Hosting, dll
- **Penjumlahan AI** — menghitung total keseluruhan dari semua invoice
- **Simpan ke Notion** — dua database: per-invoice dan ringkasan bulanan
- **Email HTML** — ringkasan elegan dikirim via Gmail

## Setup

### 1. Prasyarat

- n8n (self-hosted atau cloud)
- Akun Google (Drive + Gmail)
- Akun Notion
- API key OpenRouter

### 2. Kredensial yang dibutuhkan di n8n

| Kredensial | Digunakan oleh |
|-----------|----------------|
| Google Drive OAuth2 | Google Drive Trigger, Search folders, Search files, Download file |
| Gmail OAuth2 | Send a message |
| Notion API | List, Create a database page |
| OpenRouter API | Semua node OpenRouter Chat Model |

### 3. Konfigurasi placeholder

Setelah import workflow, ganti placeholder berikut di node yang sesuai:

| Placeholder | Keterangan | Node |
|------------|------------|------|
| `YOUR_GOOGLE_DRIVE_FOLDER_ID` | ID folder Google Drive yang dipantau | Google Drive Trigger, Search folders |
| `YOUR_NOTION_ALL_INVOICES_DB_ID` | ID database Notion untuk per-invoice | List |
| `YOUR_NOTION_MONTHLY_SUMMARY_DB_ID` | ID database Notion untuk ringkasan bulanan | Create a database page |
| `YOUR_NOTION_PAGE_LINK` | Link halaman Notion untuk di email | Send a message |
| `YOUR_EMAIL@gmail.com` | Email tujuan pengiriman ringkasan | Send a message |

### 4. Struktur Notion yang dibutuhkan

**Database "All Invoices":**
| Property | Type |
|----------|------|
| Month | Title |
| Invoice From | Rich Text |
| Amount | Number |
| Category | Select |

**Database "Monthly Summary":**
| Property | Type |
|----------|------|
| Month | Title |
| Total Amount | Number |

### 5. Import workflow

1. Download file `workflow.json`
2. Buka n8n → **Workflows → Import from file**
3. Pilih `workflow.json`
4. Isi semua kredensial dan placeholder di atas
5. Aktifkan workflow

## Tech Stack

- **n8n** — workflow automation
- **OpenRouter + GPT-4o-mini** — AI extraction & classification
- **Google Drive** — sumber invoice PDF
- **Notion** — penyimpanan data
- **Gmail** — pengiriman ringkasan

## Lisensi

MIT — bebas digunakan dan dimodifikasi.

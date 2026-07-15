# PDF Management

A free, open-source PDF toolkit for personal use — merge, split, compress, and convert PDF files right in your browser.

## ✨ Why this project?

- **Privacy-first:** PDF processing happens client-side wherever possible. Your files never leave your machine.
- **Free forever:** No accounts, no limits, no watermarks.
- **Self-hostable:** Run it locally or deploy it anywhere Next.js runs.

## 🛠️ Tech Stack

- [Next.js](https://nextjs.org) (App Router) + React + TypeScript
- [TailwindCSS](https://tailwindcss.com) for styling
- [`pdf-lib`](https://pdf-lib.js.org) for client-side PDF manipulation
- [`pdfjs-dist`](https://mozilla.github.io/pdf.js/) for rendering and previews

## 🚧 Features

Features are being built incrementally. Current status:

| Feature      | Status     |
| ------------ | ---------- |
| Merge PDF    | 🔜 Planned |
| Split PDF    | 🔜 Planned |
| Compress PDF | 🔜 Planned |
| PDF ↔ Images | 🔜 Planned |

## 🚀 Getting Started

### Prerequisites

- Node.js 18.18+ (20+ recommended)
- npm

### Setup

```bash
git clone https://github.com/Vineeth-03-Shenoy/pdf_management.git
cd pdf_management
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Other Commands

```bash
npm run build       # Production build
npm run start       # Serve the production build
npm run lint        # ESLint checks
```

## 🔒 Privacy

All core PDF operations (merge, split, etc.) run entirely in your browser using WebAssembly/JS libraries. No file uploads, no server-side storage.

## 📄 License

Free for personal use.

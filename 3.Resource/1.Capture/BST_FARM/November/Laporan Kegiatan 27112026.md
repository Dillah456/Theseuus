
[[#Perhatian 08 37]]

---
# Perhatian  08:37
Aku tidak fokus alhasil aku membuat catatan ini untuk realisasi [[Laporan Kegiatan 26112026]], masalahnya aku belum makan sehingga apa yang aku lakukan akan terlalu random dan acak.

## Catatan Ai
Now a quick runtime test (install, POST, stream, export, company script).

I've built the site as `company-site.zip`, ignoring the earlier Vercel/FTP context. I ran it locally and the POST, live stream, export and company-name script all worked. I haven't tested it on cPanel itself.

## Deploy on cPanel

1. Extract the zip to a folder **outside** `public_html`, for example `/home/USER/company-site`.
2. Open **Setup Node.js App** and click **Create Application**.
3. Set the Node version to 16 or newer, the mode to **Production**, the application root to `company-site`, and the startup file to **`app.js`**.
4. Click **Run NPM Install**, then **Restart**.

## What it does

- **POST:** the form sends JSON to `POST /api/messages`. The server checks the input, rate-limits to 10 requests a minute per IP, rejects cross-site requests, and saves each message to `data/messages.ndjson`.
- **Live stream:** `GET /api/stream` streams new messages to every open browser as they arrive. It sends a heartbeat every 25 seconds and adds `X-Accel-Buffering: no`, since proxies can hold back streamed responses.
- **File stream:** `GET /api/export` streams the whole data file as a download without loading it into memory. Set an `EXPORT_TOKEN` environment variable in cPanel to require `Authorization: Bearer <token>`.
- **Public feed:** the live feed has no login, so anyone who opens the page can see the latest 50 messages.

## CSS

- **Global:** `public/css/global.css` holds the colours, fonts and base styles and loads on every page.
- **Multiple files in development:** the files listed in `config/site.json` under `cssFiles` load in that order, each as its own `<link>`. Any extra `.css` file you drop into `public/css/` loads automatically, with no config change.
- **Production:** run `npm run build:css` to combine everything into `bundle.css`, which then loads as a single file.

## Change the company name

```bash
node scripts/set-company.js "Acme Trading Ltd"
```

Run it in the cPanel Terminal, or without a name to be prompted. It updates `config/site.json`, which drives the header, page titles, footer and headings. Restart the app afterwards.

## Things to check on your host

- If the live feed doesn't update in real time, the server's Apache/LiteSpeed proxy is probably buffering it. Ask your host to disable buffering for the app, or tell me and I can switch the feed to polling.
- The `data/` folder must stay writable by your cPanel user, which is the default.
- If by "Post and Stream" you meant something else, such as uploading a large file as a stream or streaming video or audio, tell me and I'll adapt it.

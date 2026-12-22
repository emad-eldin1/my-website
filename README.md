# Static Web Test Page

A lightweight, dependency-free static web page for verifying web server, hosting, and deployment configurations. It confirms that HTML is served correctly, that linked stylesheets resolve and load, and shows request details useful for debugging routing and caching.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Getting Started](#getting-started)
- [Deployment Examples](#deployment-examples)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Customization](#customization)
- [License](#license)

---

## Overview

This project gives you a quick way to check that a web environment serves static content correctly. Typical uses:

- Testing a new **Nginx**, **Apache**, or **Caddy** virtual host
- Checking **reverse proxy** and **load balancer** routing
- Validating **CDN** behavior (for example, Cloudflare) and cache freshness
- Smoke-testing **container images** and **CI/CD** deployment pipelines
- Confirming **static hosting** setups (shared hosting, S3, GitHub Pages)

---

## Features

| Feature | Description |
|---|---|
| **Zero dependencies** | Plain HTML, CSS, and vanilla JavaScript. No build step needed. |
| **CSS load detection** | A visual indicator shows whether the stylesheet loaded. |
| **Request diagnostics** | Shows the serving host, request path, and load timestamp. |
| **Responsive layout** | Renders cleanly on desktop and mobile. |
| **Minimal footprint** | Two small files, easy to copy, mount, or bake into an image. |

---

## Project Structure

```
.
├── index.html   # Main test page (markup + inline diagnostics script)
├── style.css    # Stylesheet (layout, theme, CSS-load indicator)
└── README.md    # Project documentation
```

---

## How It Works

### Stylesheet Linking

`index.html` references the stylesheet with a relative path:

```html
<link rel="stylesheet" href="style.css">
```

The browser resolves `style.css` relative to the location of `index.html`, so both files must be in the same directory unless you update the path.

### CSS Load Detection

The page has two status messages:

- **Failure message:** styled red with an inline style, so it shows by default.
- **Success message:** styled green by `style.css`.

`style.css` hides the failure message (`.css-fail { display: none; }`). So:

- If the stylesheet **loads**, only the green success message is visible.
- If the stylesheet **fails to load**, the red failure message stays visible on an unstyled page.

### Request Diagnostics

A small inline script fills in:

| Field | Source | Purpose |
|---|---|---|
| **Host** | `location.host` | Shows which hostname/port served the page |
| **Path** | `location.pathname` | Shows the path the request was routed to |
| **Loaded at** | `new Date()` | Shows when the page loaded; useful for spotting cached responses |

---

## Getting Started

### Prerequisites

- Any modern web browser
- *(Optional)* A web server for testing over HTTP

### Run Locally

**Option 1: Open directly**

Open `index.html` in a browser. The host field will show `local file`.

**Option 2: Python HTTP server**

```bash
python3 -m http.server 8080
```

Then go to `http://localhost:8080`.

**Option 3: Node.js**

```bash
npx serve .
```

---

## Deployment Examples

### Nginx

```nginx
server {
    listen 80;
    server_name test.example.com;

    root /var/www/test-page;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
sudo mkdir -p /var/www/test-page
sudo cp index.html style.css /var/www/test-page/
sudo nginx -t && sudo systemctl reload nginx
```

### Apache

```apache
<VirtualHost *:80>
    ServerName test.example.com
    DocumentRoot /var/www/test-page

    <Directory /var/www/test-page>
        Require all granted
    </Directory>
</VirtualHost>
```

### Docker

**Dockerfile**

```dockerfile
FROM nginx:alpine
COPY index.html style.css /usr/share/nginx/html/
EXPOSE 80
```

**Build and run**

```bash
docker build -t static-test-page .
docker run -d -p 8080:80 --name test-page static-test-page
```

Then go to `http://localhost:8080`.

### Docker (without a Dockerfile)

```bash
docker run -d -p 8080:80 \
  -v "$(pwd)":/usr/share/nginx/html:ro \
  --name test-page nginx:alpine
```

---

## Verification

After deploying, confirm the following:

- [ ] The page loads and shows **"It works!"**
- [ ] The background is a **blue gradient** with a centered white card
- [ ] The **green** message "CSS loaded successfully" is visible
- [ ] The **red** message "CSS not loaded" is **not** visible
- [ ] **Host** shows the expected domain or IP
- [ ] **Loaded at** updates on every hard refresh (no stale cache)

### Command-Line Checks

```bash
# Check HTML response
curl -I http://test.example.com/

# Check stylesheet response and content type
curl -I http://test.example.com/style.css
```

Expected for the stylesheet:

```
HTTP/1.1 200 OK
Content-Type: text/css
```

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Red "CSS not loaded" message is visible | `style.css` is missing or the path is wrong | Make sure `style.css` is in the same directory as `index.html` |
| CSS returns `404 Not Found` | Wrong document root or file not deployed | Check the server `root` / `DocumentRoot` and the file location |
| CSS returns `200` but no styles apply | Wrong `Content-Type` header | Make sure the server sends `text/css` (check `mime.types`) |
| CSS returns `403 Forbidden` | File permission issue | Run `chmod 644 style.css` and check directory permissions |
| "Loaded at" timestamp does not change | Response is cached (browser/CDN) | Hard refresh (`Ctrl+Shift+R`) or purge the CDN cache |
| Unexpected host shown | DNS or proxy routing issue | Check DNS records and proxy/load balancer configuration |

---

## Customization

| Change | Where |
|---|---|
| Page title or heading | `index.html` (`<title>`, `<h1>`) |
| Background colors | `style.css`, `body` → `background` |
| Accent color | `style.css`, `h1` → `color` |
| Stylesheet location | `index.html` → `<link href="...">` |

To add a server identifier (useful behind a load balancer), put a unique label in each node's `index.html`, for example:

```html
<p>Served by: <strong>web-node-01</strong></p>
```

---


# Hosted On Github and this is a test manually 

## License

This project is provided as-is for testing and educational purposes. You may use, modify, and distribute it freely. 
This is a test in main after adding the footer branch
 ## This is the last test line in the Readme File 19 Dec 
# 22/12 This is a test with the rebase 

<p align="center">
  <img src="assets/logo.png" alt="Chromiumly Logo" width="128" height="auto">
</p>

![build](https://github.com/cherfia/chromiumly/actions/workflows/build.yml/badge.svg)
[![coverage](https://img.shields.io/codecov/c/gh/cherfia/chromiumly?style=flat-square)](https://codecov.io/gh/cherfia/chromiumly)
[![vulnerabilities](https://snyk.io/test/github/cherfia/chromiumly/badge.svg?targetFile=package.json&color=brightgreen&style=flat-square)](https://snyk.io/test/github/cherfia/chromiumly?targetFile=package.json)
[![Maintainability](https://qlty.sh/gh/cherfia/projects/chromiumly/maintainability.svg)](https://qlty.sh/gh/cherfia/projects/chromiumly)
[![npm](https://img.shields.io/npm/v/chromiumly?color=brightgreen&style=flat-square)](https://npmjs.org/package/chromiumly)
[![downloads](https://img.shields.io/npm/dt/chromiumly.svg?color=brightgreen&style=flat-square)](https://npm-stat.com/charts.html?package=chromiumly)
![licence](https://img.shields.io/github/license/cherfia/chromiumly?style=flat-square)

A lightweight TypeScript client for [Gotenberg](https://gotenberg.dev/)’s HTTP API. Convert URLs, HTML, Markdown and office documents to PDF, take screenshots, and post-process PDFs. Use it with your own Gotenberg container or with the **Chromiumly hosted API**: same client, different backend.

📖 **Documentation: [docs.chromiumly.dev](https://docs.chromiumly.dev/)**

|                           | Self‑hosted [Gotenberg](https://github.com/gotenberg/gotenberg) | [Chromiumly hosted API](https://chromiumly.dev)                                         |
| :------------------------ | :-------------------------------------------------------------- | :-------------------------------------------------------------------------------------- |
| **What it is**            | Official open‑source PDF stack (Docker image)                   | Managed service at [api.chromiumly.dev](https://api.chromiumly.dev)                     |
| **What Chromiumly calls** | Documented Gotenberg routes (Chromium, LibreOffice, PDF, …)     | Those same routes, **plus** [Templates](https://docs.chromiumly.dev/advanced/templates) |
| **Configuration**         | `GOTENBERG_ENDPOINT`                                            | `CHROMIUMLY_API_KEY` (no endpoint)                                                      |

## Gotenberg compatibility

| Chromiumly | Gotenberg |
| :--------- | :-------- |
| `7.x`      | `9.x`     |
| `6.x`      | `8.x`     |

Chromiumly 7 can't talk to Gotenberg 8, and Chromiumly 6 can't talk to Gotenberg 9. On Gotenberg 8, pin `chromiumly@^6` ([6.x docs](https://docs.chromiumly.dev/v6/index)). Upgrading? See [Migrating from Chromiumly 6](https://docs.chromiumly.dev/migration).

## Installation

```bash
npm install chromiumly
```

Also available with yarn, pnpm, Bun and Deno (`deno add npm:chromiumly`). Requires Node.js `^20.19.0 || >=22.12.0`.

## Configuration

**Hosted API:** get an API key at [chromiumly.dev](https://chromiumly.dev). No Docker needed.

```bash
CHROMIUMLY_API_KEY=your-api-key
```

**Self-hosted:** run Gotenberg and point Chromiumly at it.

```bash
docker run --rm -p 3000:3000 gotenberg/gotenberg:9
GOTENBERG_ENDPOINT=http://localhost:3000
```

Both can also be set in code with `Chromiumly.configure({ apiKey })` or `Chromiumly.configure({ endpoint })`, or through the `config` package. See [Configuration](https://docs.chromiumly.dev/configuration) and [Authentication](https://docs.chromiumly.dev/authentication).

## Quick start

```typescript
import { PDF, UrlConverter } from 'chromiumly';

const urlConverter = new UrlConverter();

const buffer = await urlConverter.convert({
    url: 'https://gotenberg.dev/',
    properties: { paperSize: 'A4', printBackground: true },
    stages: [{ op: 'stamp-text', text: 'DRAFT', x: 72, y: 72 }]
});

await PDF.generate('gotenberg.pdf', buffer);
```

## Features

| Feature                                                                         | What it does                                                                     |
| :------------------------------------------------------------------------------ | :------------------------------------------------------------------------------- |
| [Chromium](https://docs.chromiumly.dev/chromium/overview)                       | Convert URLs, HTML and Markdown to PDF, or take screenshots                      |
| [LibreOffice](https://docs.chromiumly.dev/libreoffice)                          | Convert Word, Excel, PowerPoint and other office documents to PDF                |
| [Stages](https://docs.chromiumly.dev/stages)                                    | Post-process in order: merge, split, stamp, encrypt, sign, PDF/A, and more       |
| [PDF](https://docs.chromiumly.dev/pdf/overview)                                 | Run a single operation on existing PDFs, or read metadata, forms and attachments |
| [Files and downloads](https://docs.chromiumly.dev/advanced/files-and-downloads) | Send files as paths, buffers or streams, archives, or remote downloads           |
| [Webhooks](https://docs.chromiumly.dev/advanced/webhooks)                       | Let Gotenberg deliver the result asynchronously                                  |
| [Request tracing](https://docs.chromiumly.dev/advanced/request-tracing)         | Set the output filename and a correlation id                                     |
| [Templates](https://docs.chromiumly.dev/advanced/templates)                     | Invoice PDFs from structured data (hosted API only)                              |

The full API is in the [SDK reference](https://docs.chromiumly.dev/reference/overview).

## Links

- [Documentation](https://docs.chromiumly.dev/)
- [Changelog](CHANGELOG.md)
- [Hosted API](https://chromiumly.dev)
- [Gotenberg](https://gotenberg.dev/)

## License

[MIT](LICENSE)

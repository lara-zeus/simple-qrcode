<p align="center">
  <a href="https://larazeus.com/simple-qrcode">
    <img src="https://larazeus.com/images/lara-zeus-simple-qrcode.webp?v=1" alt="Lara Zeus Simple QrCode" />
  </a>
</p>

<h3 align="center">An easy-to-use QR code generator wrapper for Laravel, forked from SimpleSoftwareIO/simple-qrcode.</h3>

<p align="center">
  <a href="https://demo.larazeus.com">Live Demo</a>
  ·
  <a href="https://larazeus.com/docs/simple-qrcode">Documentation</a>
  ·
  <a href="https://github.com/lara-zeus/simple-qrcode/issues">Report Issue</a>
</p>

<p align="center">

[![Latest Version on Packagist](https://img.shields.io/packagist/v/lara-zeus/simple-qrcode.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/simple-qrcode)
[![Tests](https://img.shields.io/github/actions/workflow/status/lara-zeus/simple-qrcode/run-tests.yml?label=tests&style=flat-square&branch=5.x)](https://github.com/lara-zeus/simple-qrcode/actions?query=workflow%3Arun-tests+branch%3A5.x)
[![Code Style](https://img.shields.io/github/actions/workflow/status/lara-zeus/simple-qrcode/fix-php-code-style-issues.yml?label=code-style&style=flat-square&branch=5.x)](https://github.com/lara-zeus/simple-qrcode/actions?query=workflow%3Afix-php-code-style-issues+branch%3A5.x)
[![Total Downloads](https://img.shields.io/packagist/dt/lara-zeus/simple-qrcode.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/simple-qrcode)
[![Total Stars](https://img.shields.io/github/stars/lara-zeus/simple-qrcode?style=flat-square)](https://github.com/lara-zeus/simple-qrcode)
[![Plumb score](https://plumbphp.dev/badges/lara-zeus/simple-qrcode/composite.svg)](https://plumbphp.dev/lara-zeus/simple-qrcode)

</p>

<p align="center">
  <em>If you find Simple QrCode useful, please consider giving it a star ⭐</em>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Support Filament](#support-filament)
- [Features](#features)
- [Compatibility & Requirements](#compatibility--requirements)
- [Quick Start](#quick-start)
- [Testing & Quality Checks](#testing--quality-checks)
- [Support & Community](#support--community)
- [Contributing & Security](#contributing--security)
- [Credits & License](#credits--license)

---

## Overview

**Lara Zeus Simple QrCode** is a maintained fork of [SimpleSoftwareIO/simple-qrcode](https://github.com/SimpleSoftwareIO/simple-qrcode) built on top of [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode). It provides a clean, expressive Laravel facade for generating QR codes in Blade views, emails, and files.

---

## Support Filament

<a href="https://github.com/sponsors/danharrin">
  <img alt="Sponsor Filament" src="https://larazeus.com/images/filament-sponsor-banner.webp" />
</a>

---

## Features

- **Multiple Output Formats** — Generate QR codes as `svg` (default), `png` (requires `imagick`), or `eps`.
- **Customizable Styling** — Configure size, colors, gradients, eye styles, margins, and error correction levels.
- **Logo Merging** — Embed a logo or image directly into the center of your QR code.
- **Blade & Email Ready** — Render inline in Blade templates or embed directly into Laravel mailables.

![Example 1](docs/imgs/example-1.png) ![Example 2](docs/imgs/example-2.png)

---

## Compatibility & Requirements

- **PHP**: `^8.2`
- **Extensions**: `ext-gd` (`ext-imagick` required if generating `png` format)

---

## Quick Start

> [!TIP]
> Want a pre-configured starter project? Check out the [Zeus Starter Kit](https://github.com/lara-zeus/zeus).

### 1. Install via Composer

```bash
composer require lara-zeus/simple-qrcode
```

### 2. Generate a QR Code

Use the `QrCode` facade in your PHP code or Blade views:

```php
use LaraZeus\QrCode\Facades\QrCode;

QrCode::size(200)->generate('Make me into a QrCode!');
```

Or render directly in a Blade template:

```blade
{!! QrCode::generate('Make me into a QrCode!') !!}
```

For all formatting, styling, and helper options, see the **[Full Documentation](https://larazeus.com/docs/simple-qrcode)**.

---

## Testing & Quality Checks

To run the test suite, static analysis, and code-style checks locally:

```bash
# Run test suite
composer test

# Run PHPStan / Larastan static analysis
vendor/bin/phpstan analyse

# Check & format code style with Laravel Pint
vendor/bin/pint
```

---

## Support & Community

- **Documentation**: [larazeus.com/docs/simple-qrcode](https://larazeus.com/docs/simple-qrcode)
- **Live Demo**: [demo.larazeus.com](https://demo.larazeus.com)
- **GitHub Issues**: [Open an issue](https://github.com/lara-zeus/simple-qrcode/issues)
- **Contact**: [larazeus.com/contact-us](https://larazeus.com/contact-us)

---

## Contributing & Security

- **Changelog**: See [CHANGELOG.md](CHANGELOG.md) for recent releases and changes.
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting pull requests.
- **Security**: If you discover a security vulnerability, please email `info@larazeus.com` instead of using the public issue tracker.

---

## Credits & License

- [Lara Zeus](https://github.com/atmonshi)
- [All Contributors](../../contributors)
- [All Contributors in SimpleSoftwareIO/simple-qrcode](https://github.com/SimpleSoftwareIO/simple-qrcode/graphs/contributors)

Licensed under the **MIT License**. See [LICENSE.md](LICENSE.md) for details.

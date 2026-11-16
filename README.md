# Kisan AI

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Status: Prototype](https://img.shields.io/badge/status-prototype-orange.svg)
![Languages: EN | HI | MR](https://img.shields.io/badge/languages-EN%20%7C%20HI%20%7C%20MR-blue.svg)

A mobile-first companion app for Indian farmers. Ask crop questions by text or voice, detect plant diseases from a leaf photo, and sell grain directly to customers at fair prices.

## Problem

Small farmers often lack quick expert advice, early disease detection and a fair route to market. Kisan AI puts all three in one app, in English, Hindi and Marathi.

## Features

- **AI farm assistant**: crop, soil, water, pest, storage and scheme questions, answered in short plain language, with voice input and spoken answers.
- **Crop doctor**: photograph a leaf and get the likely problem, severity, low-cost steps, chemical options (no doses) and prevention.
- **e-Bazaar**: buyers browse grain listings from farmers, add kilograms to a cart and place an order. Farmers list grain against a fair-price range, and listings above the range are blocked.
- **Multilingual**: English, Hindi and Marathi.
- **Built for low-end phones**: single-file app, large touch targets, light and dark themes.

## Screenshots

Add screenshots to `docs/screenshots/` and link them here.

## Tech stack

- HTML, CSS and vanilla JavaScript in a single file (`index.html`)
- Claude for the assistant and photo analysis
- Browser speech APIs for voice

## Getting started

```bash
git clone https://github.com/malhar1106/Kisanai.git
cd Kisanai
xdg-open index.html
```

The screens, e-Bazaar, cart and language switch work offline. The AI chat, photo check and voice typing rely on Claude's built-in AI and only work when the page runs inside Claude. To run them elsewhere, add a small backend that holds an API key and forwards requests.

## Roadmap

- [ ] Backend proxy for AI calls
- [ ] Sign-in with mobile number and OTP, farmer and buyer roles
- [ ] Database for listings and orders
- [ ] Live mandi prices (Agmarknet / eNAM) for the fair-price range
- [ ] UPI payments and order tracking
- [ ] Seller verification and ratings
- [ ] Native Android app (Flutter or React Native)

## Notes

Prices, farmers and orders are sample data. No payment is taken. AI advice is guidance only: confirm with a local KVK or agriculture officer before spraying, and follow the product label for doses.

## License

MIT, see [LICENSE](LICENSE).

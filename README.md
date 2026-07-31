<div align="center">
  <h1>💳 FaradPay - Crypto Payment Gateway SDK</h1>
  <p>Zero-fee cryptocurrency payment processing and payout integration guide for E-commerce, Web3, and Custom Backends.</p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/Fees-0%25-green.svg" alt="Zero Fees" />
    <img src="https://img.shields.io/badge/Support-BCH%20%7C%20BTC%20%7C%20ETH%20%7C%20USDT-blue.svg" alt="Supported Coins" />
    <img src="https://img.shields.io/badge/License-MIT-orange.svg" alt="License" />
  </p>

  <!-- Action Links -->
  <p>
    <a href="https://faradpay.com" target="_blank" rel="noopener noreferrer"><b>Official Website</b></a> •
    <a href="https://documenter.getpostman.com/view/46702761/2sB3BBrXqH#3bf42af3-905c-4acf-955b-59fc1a7a3b01" target="_blank" rel="noopener noreferrer"><b>Postman API Docs</b></a>
  </p>
</div>

<hr />

## 🌟 Overview

This repository provides code examples and webhook handlers for integrating **FaradPay** into your backend applications.

* **0% Transaction Fees:** direct merchant processing without per-transaction cut.
* **Fast Confirmations:** Native support for 0-conf Bitcoin Cash (BCH) and major blockchains.
* **CashAddr Native:** Uses standard `bitcoincash:q...` address formats.
* **Secure Webhooks:** Built-in HMAC SHA-256 signature verification for payment and payout callbacks.

---

## ⚡ Quick Start: Creating an Invoice

### Endpoint
`POST https://api.faradpay.com/api/v1/invoices`

### Example Payload
```json
{
  "price_amount": 49.99,
  "price_currency": "USD",
  "pay_currency": "BCH",
  "order_id": "ORDER_100234",
  "callback_url": "[https://yourdomain.com/api/webhooks/payment](https://yourdomain.com/api/webhooks/payment)",
  "success_url": "[https://yourdomain.com/checkout/success](https://yourdomain.com/checkout/success)",
  "cancel_url": "[https://yourdomain.com/checkout/cancel](https://yourdomain.com/checkout/cancel)",
  "description": "Store Order Purchase"
}



const crypto = require('crypto');
const express = require('express');
const app = express();

app.use(express.json());

app.post('/api/webhooks/payment', (req, res) => {
  const signature = req.headers['x-faradpay-signature'];
  const payload = req.body;

  // 1. Calculate HMAC SHA-256 Signature
  const expectedSignature = crypto
    .createHmac('sha256', process.env.FARADPAY_API_SECRET)
    .update(JSON.stringify(payload))
    .digest('hex');

  // 2. Validate Signature
  if (expectedSignature !== signature) {
    return res.status(401).json({ error: 'Invalid signature' });
  }

  // 3. Process Confirmed Payment
  if (payload.status === 'paid' || payload.status === 'confirmed') {
    console.log(`Payment confirmed for Order #${payload.order_id}`);
    // Fulfill order in DB
  }

  res.status(200).send('OK');
});

app.listen(3000, () => console.log('Webhook server active on port 3000'));






---

### 🛠️ How to Upload & Apply This on GitHub

1. **In your GitHub Repository:**
   * Open or create the `README.md` file in the main branch.
   * Click **Edit** (pencil icon) and paste the code above.
   * Click **Commit changes...**.

2. **Add Topic Tags (For GitHub Search):**
   * Go to your repository home page on GitHub.
   * On the right-side panel, click **⚙️ Settings** next to **About**.
   * Under **Website**, enter `[https://faradpay.com](https://faradpay.com)`.
   * Under **Topics**, add: `faradpay`, `crypto-payment-gateway`, `bitcoin-cash`, `bch`, `web3-payments`.

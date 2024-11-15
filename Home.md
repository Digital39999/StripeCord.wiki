# Stripecord Documentation

Welcome to the Stripecord documentation! Stripecord is a powerful package designed to integrate Stripe with your Discord bot for seamless subscription management. It simplifies handling premium tiers, add-ons, and Stripe webhooks, allowing you to focus on providing great features to your users.

---

## Table of Contents
- [Stripecord Documentation](#stripecord-documentation)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Core Concepts](#core-concepts)
    - [Premium Tiers](#premium-tiers)
    - [Add-ons](#add-ons)
  - [Installation](#installation)
  - [Setup \& Configuration](#setup--configuration)
  - [Manager Options](#manager-options)
    - [Premium Tiers](#premium-tiers-1)
    - [Add-ons](#add-ons-1)
  - [Advanced Options](#advanced-options)
  - [Webhook Event Handling](#webhook-event-handling)

---

## Introduction

**Stripecord** allows you to integrate Stripe's subscription system into your Discord bot, enabling the creation and management of premium tiers and add-ons. Whether you are managing user or guild subscriptions, Stripecord provides all the tools you need to integrate Stripe with minimal effort.

---

## Core Concepts

Stripecord operates around two main concepts: **Premium Tiers** and **Add-ons**. These concepts allow you to offer flexible pricing and feature sets for users or guilds, as well as customizable subscription options.

### Premium Tiers

Premium Tiers represent different subscription plans, each with its price and set of features. You can set up tiers for both guilds and individual users, making it easy to scale your offering.

### Add-ons

Add-ons are optional extras that can be added to subscriptions. Examples include additional storage, extra features, or custom perks. These can be configured on a per-subscription basis.

---

## Installation

To get started with **Stripecord**, you can install it via npm or yarn:

```bash
npm install stripecord
```

---

## Setup & Configuration

Once installed, you'll need to set up your configuration. This involves providing your **Stripe API key**, defining **premium tiers**, and configuring any **add-ons**. Here’s an example configuration:

```javascript
import { PremiumManager } from 'stripecord';
import express from 'express';

const manager = new PremiumManager({
  stripeApiKey: 'your-stripe-api-key',
  stripeWebhookUrl: 'url-on-which-you-setup-event-listener', // read the docs futher
  
  premiumTiers: [
    {
      type: 'guild',
      name: 'Guild Premium',
      priceCents: 500,
      tierId: 'guild_premium',
      isActive: true,
    },
    // Additional tiers...
  ],
  
  addons: [
    {
      type: 'guild',
      name: 'Extra Storage',
      priceCents: 200,
      addonId: 'extra_storage',
      isActive: true,
    },
    // Additional add-ons...
  ],
});

await manager.stripeManager.syncAll(); // This is important to sync all the data from stripe.

```

## Manager Options

The `PremiumManager` constructor accepts an options object with the following properties:

- `stripeApiKey` (string): Your Stripe API key.
- `stripeWebhookUrl` (string): The URL where you will set up your webhook event listener.

### Premium Tiers

The `premiumTiers` array contains objects representing the premium tiers you offer. Each object should have the following properties:

- `name` (string): The name of the tier.
- `type` (string): The type of tier, either `'guild'` or `'user'`.
- `tierId` (string): A unique identifier for the tier.
- `priceCents` (number): The price of the tier in cents.
- `isActive` (boolean): Whether the tier is currently active.

### Add-ons

The `addons` array contains objects representing the add-ons you offer. Each object should have the following properties:

- `name` (string): The name of the add-on.
- `type` (string): The type of add-on, either `'guild'` or `'user'`.
- `addonId` (string): A unique identifier for the add-on.
- `priceCents` (number): The price of the add-on in cents.
- `isActive` (boolean): Whether the add-on is currently active.

---

## Advanced Options

You can also provide additional options to the `PremiumManager` constructor:

- `options` (object): Additional options for the manager.
  - `stripe` (object): Additional options for the Stripe integration.
    - `invoiceAllOnDisputeLoss` (boolean): Whether to invoice all items on a dispute loss.
    - `deleteUnknownTiers` (boolean): Whether to delete unknown tiers from Stripe.
    - `includeTaxInPrice` (boolean): Whether the price includes tax.
    - `defaultDueDays` (number): The default number of days before payment is due for upgrades or add-on changes.
    - `redirectUrl` (string): The URL to redirect to after a successful payment.

---

## Webhook Event Handling

```javascript
const app = express();

app.post('/webhook', express.raw({ type: 'application/json' }), async (req, res) => {
  const data = await manager.stripeManager.webhookHandler(req.body, req.headers['stripe-signature']);
  return res.status(data.status).send(data);
});

app.listen(3000, () => {
  console.log('Server started on port 3000');
});
```

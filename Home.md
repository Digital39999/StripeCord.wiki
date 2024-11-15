# Stripecord Documentation

Welcome to the Stripecord documentation! Stripecord is a powerful package designed to integrate Stripe with your Discord bot for seamless subscription management. It simplifies handling premium tiers, add-ons, and Stripe webhooks, allowing you to focus on providing great features to your users.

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
```

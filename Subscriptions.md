# Subscription Management

This guide explains the main public functions available in the `Stripecord` package, including creating subscriptions, changing tiers and add-ons, and retrieving or canceling subscriptions.

## Table of Contents

- [Subscription Management](#subscription-management)
  - [Table of Contents](#table-of-contents)
  - [Creating Subscriptions](#creating-subscriptions)
    - [`createCheckoutSession`](#createcheckoutsession)
  - [Managing Subscriptions](#managing-subscriptions)
    - [Changing Subscription Tiers](#changing-subscription-tiers)
    - [`changeSubscriptionTier`](#changesubscriptiontier)
    - [Modifying Add-Ons](#modifying-add-ons)
    - [`changeSubscriptionAddons`](#changesubscriptionaddons)
  - [Retrieving Subscriptions](#retrieving-subscriptions)
    - [Getting Subscriptions for Users and Guilds](#getting-subscriptions-for-users-and-guilds)
    - [`getSubscriptionsFor`](#getsubscriptionsfor)
    - [`getUserSubscription`](#getusersubscription)
    - [`getGuildSubscription`](#getguildsubscription)
  - [Additional Subscription Functions](#additional-subscription-functions)
    - [Canceling Subscriptions](#canceling-subscriptions)
    - [`cancelSubscription`](#cancelsubscription)
    - [Refunding Charges](#refunding-charges)
    - [`refundCharge`](#refundcharge)
    - [Getting All Subscriptions](#getting-all-subscriptions)
    - [`getAllSubscriptions`](#getallsubscriptions)

---

## Creating Subscriptions

### `createCheckoutSession`

- **Description**: Creates a new checkout session for a user or guild. This session includes the subscription tier and add-ons, as well as optional trial periods and metadata.
- **Parameters**:
  - `data` (object): Includes the customer information, tier ID, guild or user ID, add-ons, and optional trial end date and metadata.
- **Returns**: A `Stripe.Checkout.Session` object.
- **Example**:
  ```javascript
  const session = await stripeManager.subscriptions.createCheckoutSession({
    customer: { userId: '12345', email: 'user@example.com' },
    tierId: 'tier_basic',
    guildId: null, // Set to a guild ID if creating a guild subscription
    guildName: null,
    addons: [{ addonId: 'addon_1', quantity: 1 }],
    trialEndsAt: new Date('2024-01-01'),
  });
  ```

---

## Managing Subscriptions

### Changing Subscription Tiers

### `changeSubscriptionTier`

- **Description**: Updates the tier of an existing subscription, allowing users or guilds to upgrade or downgrade.
- **Parameters**:
  - `subscriptionId` (string): The ID of the subscription to change.
  - `newTierId` (string): The ID of the new tier.
  - `options` (object, optional): Additional charge options, such as due days for billing.
- **Returns**: A boolean indicating success.
- **Example**:
  ```javascript
  const success = await stripeManager.subscriptions.changeSubscriptionTier('sub_ABC123', 'tier_premium', { dueDays: 7 });
  ```

### Modifying Add-Ons

### `changeSubscriptionAddons`

- **Description**: Updates the add-ons for an existing subscription.
- **Parameters**:
  - `subscriptionId` (string): The ID of the subscription to update.
  - `newAddons` (array): An array of add-ons with quantities, specifying the new add-ons to apply.
  - `options` (object, optional): Additional charge options.
- **Returns**: A boolean indicating success.
- **Example**:
  ```javascript
  const success = await stripeManager.subscriptions.changeSubscriptionAddons('sub_ABC123', [
    { addonId: 'addon_extra_storage', quantity: 1 },
    { addonId: 'addon_support', quantity: 2 },
  ], { dueDays: 5 }); // Due date to pay the invocie is 5 days from now, if failed to pay, the subscription will be canceled.
  ```

---

## Retrieving Subscriptions

### Getting Subscriptions for Users and Guilds

### `getSubscriptionsFor`

- **Description**: Retrieves both user and guild subscriptions for a specific customer, enabling you to see what subscriptions are active for a user or guild.
- **Parameters**:
  - `options` (object): Identifies the customer by `userId`, `email`, or `customerId`.
- **Returns**: An object with user and guild subscription data.
- **Example**:
  ```javascript
  const subscriptions = await stripeManager.subscriptions.getSubscriptionsFor({ userId: '12345' });
  ```

### `getUserSubscription`

- **Description**: Retrieves the active subscription for a user.
- **Parameters**:
  - `options` (object): Identifies the customer by `userId`, `email`, or `customerId`.
- **Returns**: The user’s `Stripe.Subscription` object or `null` if no subscription exists.
- **Example**:
  ```javascript
  const userSubscription = await stripeManager.subscriptions.getUserSubscription({ userId: '12345' });
  ```

### `getGuildSubscription`

- **Description**: Retrieves the active subscription for a specific guild.
- **Parameters**:
  - `guildId` (string): The ID of the guild to retrieve the subscription for.
- **Returns**: The guild’s `Stripe.Subscription` object or `null` if no subscription exists.
- **Example**:
  ```javascript
  const guildSubscription = await stripeManager.subscriptions.getGuildSubscription({ guildId: 'guild_67890' });
  ```

---

## Additional Subscription Functions

### Canceling Subscriptions

### `cancelSubscription`

- **Description**: Cancels an active subscription. You can choose whether the cancellation should happen immediately or at the end of the billing period.
- **Parameters**:
  - `subscriptionId` (string): The ID of the subscription to cancel.
  - `immediately` (boolean, optional): Whether to cancel immediately. Defaults to `false` (end of the billing period).
- **Returns**: A boolean indicating success.
- **Example**:
  ```javascript
  const wasCancelled = await stripeManager.subscriptions.cancelSubscription('sub_ABC123', true);
  ```

### Refunding Charges

### `refundCharge`

- **Description**: Issues a refund for a specific charge, with an option to specify if it’s fraud-related.
- **Parameters**:
  - `chargeId` (string): The ID of the charge to refund.
  - `isFraud` (boolean, optional): Whether the refund is for a fraudulent charge.
- **Returns**: A boolean indicating success.
- **Example**:
  ```javascript
  const wasRefunded = await stripeManager.subscriptions.refundCharge('ch_ABC123', true);
  ```

### Getting All Subscriptions

### `getAllSubscriptions`

- **Description**: Retrieves all subscriptions, filtered by customer ID, and paginated.
- **Parameters**:
  - `options` (object): Optional filters for customer ID, limit, and pagination.
- **Returns**: An array of `Stripe.Subscription` objects.
- **Example**:
  ```javascript
  const allSubscriptions = await stripeManager.subscriptions.getAllSubscriptions({ customerId: 'cus_12345', limit: 10 });
  ```
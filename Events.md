# Stripecord Events

`Stripecord` provides a robust set of events that allow you to respond to various subscription-related activities. Below is a comprehensive list of all the events `Stripecord` emits, along with explanations for each and guidance on their recommended usage.

---

### Table of Contents

- [Stripecord Events](#stripecord-events)
		- [Table of Contents](#table-of-contents)
	- [Subscription Events](#subscription-events)
		- [`subscriptionCreate`](#subscriptioncreate)
		- [`subscriptionCancel`](#subscriptioncancel)
		- [`subscriptionDelete`](#subscriptiondelete)
		- [`subscriptionUpdate`](#subscriptionupdate)
		- [`subscriptionTierChange`](#subscriptiontierchange)
		- [`subscriptionAddonsUpdate`](#subscriptionaddonsupdate)
		- [`subscriptionRenew`](#subscriptionrenew)
	- [Guild Subscription Events](#guild-subscription-events)
	- [User Subscription Events](#user-subscription-events)
	- [Other Events](#other-events)
		- [`unprocessedWebhook`](#unprocessedwebhook)
		- [`invoiceNeedsPayment`](#invoiceneedspayment)
		- [`earlyFraudWarning`](#earlyfraudwarning)
		- [`disputeWarning`](#disputewarning)
		- [`debug`](#debug)

---

## Subscription Events

Events related to general subscription management are triggered when a subscription is created, updated, or deleted. These events are useful for managing premium features and user access based on their subscription status.

Each global event starting with `subscription` corresponds to a specific action or change in the subscription status. And each event provides relevant data to help you manage the subscription effectively, such as type, source, and user or guild Id.

### `subscriptionCreate`

- **Description**: Triggered when a new subscription is successfully created.
- **Best Usage**: Use this event to grant access to premium features or services. For example, when a user subscribes to a premium tier, you might unlock features on their Discord account or guild.
  
  ```javascript
  manager.on('subscriptionCreate', (data) => {
    // Grant access to premium features based on `data.userId` or `data.guildId`
  });
  ```

### `subscriptionCancel`

- **Description**: Triggered when a subscription is marked as canceled but remains active until the end of the billing period.
- **Best Usage**: Use this to notify users about their pending subscription cancellation. This is an excellent opportunity to offer retention strategies or remind them of benefits they’ll lose.

  ```javascript
  manager.on('subscriptionCancel', (data) => {
    // Notify user about cancellation and end-date
  });
  ```

### `subscriptionDelete`

- **Description**: Triggered when a subscription is fully deleted and no longer active.
- **Best Usage**: Revoke access to premium features as the subscription is no longer valid.

  ```javascript
  manager.on('subscriptionDelete', (data) => {
    // Revoke access to premium features for `data.userId` or `data.guildId`
  });
  ```

### `subscriptionUpdate`

- **Description**: Fired when a subscription's details are modified without tier or add-on changes.
- **Best Usage**: Track minor updates to a subscription (e.g., renewal settings, billing cycle changes) and log or update internal records as needed, this is useful for advanced subscription management.

  ```javascript
  manager.on('subscriptionUpdate', (data) => {
    // Update subscription details in your records
  });
  ```

### `subscriptionTierChange`

- **Description**: Triggered when a user or guild changes their subscription tier (e.g., upgrading or downgrading).
- **Best Usage**: Update access permissions to match the new tier level and notify the user about the updated features or limitations.

  ```javascript
  manager.on('subscriptionTierChange', (data) => {
    // Adjust feature access for the new tier and notify the user
  });
  ```

### `subscriptionAddonsUpdate`

- **Description**: Fired when add-ons associated with a subscription are modified.
- **Best Usage**: Update access to any additional features granted by the new add-ons.

  ```javascript
  manager.on('subscriptionAddonsUpdate', (data) => {
    // Adjust access based on updated add-ons
  });
  ```

### `subscriptionRenew`

- **Description**: Triggered when a subscription is successfully renewed.
- **Best Usage**: Send a confirmation or thank-you message for continued support.

  ```javascript
  manager.on('subscriptionRenew', (data) => {
    // Send renewal confirmation to user
  });
  ```

## Guild Subscription Events

Guild subscription events function similarly to general subscription events, but they specifically target guild-level subscriptions. Each event corresponds to the following guild-based actions:

- **`guildSubscriptionCreate`**: Fired when a new guild subscription is created.
- **`guildSubscriptionCancel`**: Triggered when a guild subscription is marked as canceled but remains active until the end of the billing cycle.
- **`guildSubscriptionDelete`**: Fired when a guild subscription is deleted and becomes inactive.
- **`guildSubscriptionUpdate`**: Triggered when a guild subscription undergoes minor updates.
- **`guildSubscriptionTierChange`**: Fired when a guild subscription changes tiers.
- **`guildSubscriptionAddonsUpdate`**: Triggered when add-ons in a guild subscription are updated.
- **`guildSubscriptionRenew`**: Fired upon successful renewal of a guild subscription.

These events are useful for managing and tracking premium features specific to Discord guilds.

## User Subscription Events

Similarly, user subscription events focus on individual users. Each event corresponds to the following user-specific actions:

- **`userSubscriptionCreate`**: Fired when a new user subscription is created.
- **`userSubscriptionCancel`**: Triggered when a user subscription is marked as canceled but remains active until the end of the billing cycle.
- **`userSubscriptionDelete`**: Fired when a user subscription is deleted and becomes inactive.
- **`userSubscriptionUpdate`**: Triggered when a user subscription undergoes minor updates.
- **`userSubscriptionTierChange`**: Fired when a user subscription changes tiers.
- **`userSubscriptionAddonsUpdate`**: Triggered when add-ons in a user subscription are updated.
- **`userSubscriptionRenew`**: Fired upon successful renewal of a user subscription.

These events allow you to manage premium features on an individual user basis.

## Other Events

### `unprocessedWebhook`

- **Description**: Triggered when a webhook event from Stripe cannot be processed by Stripecord.
- **Best Usage**: Log or investigate unhandled webhook events to ensure they are either unnecessary or added for future handling.

  ```javascript
  manager.on('unprocessedWebhook', (data) => {
    // Log for review
  });
  ```

### `invoiceNeedsPayment`

- **Description**: Fired when a new invoice requires user payment.
- **Best Usage**: Send reminders or notifications to users, directing them to complete payment.

  ```javascript
  manager.on('invoiceNeedsPayment', (data) => {
    // Send payment reminder to user, and send them invoice details or url to pay which is in `data.hostedUrl`
  });
  ```

### `earlyFraudWarning`

- **Description**: Triggered when Stripe issues an early fraud warning.
- **Best Usage**: Flag the transaction for review, log data, and consider pausing access until the payment is verified, payments detected here will be instantly refunded so you don't have to worry about chargebacks.

  ```javascript
  manager.on('earlyFraudWarning', (data) => {
    // Flag transaction and notify admins
  });
  ```

### `disputeWarning`

- **Description**: Fired when Stripe notifies of a potential dispute.
- **Best Usage**: Monitor the dispute process, possibly issue refunds or take other actions to minimize losses and manage user expectations, you will be given a `data.dashboardUrl` to view the dispute in the Stripe dashboard and take appropriate action.

  ```javascript
  manager.on('disputeWarning', (data) => {
    // Review dispute and take appropriate action
  });
  ```

### `debug`

- **Description**: Triggered to log internal debug information.
- **Best Usage**: Use for development and troubleshooting, ensuring smooth operation by monitoring debug data.

  ```javascript
  manager.on('debug', (message) => {
    console.log('Debug Info:', message);
  });
  ```
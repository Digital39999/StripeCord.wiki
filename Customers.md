# Customer Management

This guide covers the public functions available in `Stripecord` for managing customer data. These functions allow you to create, update, retrieve, and handle customer records and payment information.

---

## Table of Contents

- [Customer Management](#customer-management)
  - [Table of Contents](#table-of-contents)
  - [Creating and Retrieving Customers](#creating-and-retrieving-customers)
    - [`createCustomer`](#createcustomer)
    - [`getCustomer`](#getcustomer)
    - [`getOrCreateCustomer`](#getorcreatecustomer)
  - [Updating Customer Information](#updating-customer-information)
    - [`updateCustomer`](#updatecustomer)
  - [Retrieving Customer Payment Information](#retrieving-customer-payment-information)
    - [`getCustomerPaymentMethods`](#getcustomerpaymentmethods)
  - [Managing Customer Invoices](#managing-customer-invoices)
    - [`getCustomerInvoices`](#getcustomerinvoices)
    - [`getAllInvoices`](#getallinvoices)
  - [Managing Billing Portal Sessions](#managing-billing-portal-sessions)
    - [`createChangePaymentMethodSession`](#createchangepaymentmethodsession)

---

## Creating and Retrieving Customers

### `createCustomer`

- **Description**: Creates a new customer in Stripe, associating it with a user ID and email.
- **Parameters**:
  - `data` (object): Contains `userId` and `email` for the new customer.
- **Returns**: A `Stripe.Customer` object representing the newly created customer.
- **Example**:
```javascript
  const newCustomer = await stripeManager.customers.createCustomer({
    userId: '12345',
    email: 'user@example.com'
  });
```

### `getCustomer`

- **Description**: Retrieves an existing customer based on `userId`, `email`, or `customerId`.
- **Parameters**:
  - `data` (object): Identifies the customer by `userId`, `email`, or `customerId`.
- **Returns**: The `Stripe.Customer` object or `null` if the customer is not found.
- **Example**:
```javascript
  const customer = await stripeManager.customers.getCustomer({ userId: '12345' });
```

### `getOrCreateCustomer`

- **Description**: Attempts to retrieve a customer based on `userId` or `email`. If no customer exists, it creates one.
- **Parameters**:
  - `data` (object): Includes `userId` and `email` for identifying or creating the customer.
- **Returns**: A `Stripe.Customer` object, either existing or newly created.
- **Example**:
```javascript
  const customer = await stripeManager.customers.getOrCreateCustomer({
    userId: '12345',
    email: 'user@example.com'
  });
```

---

## Updating Customer Information

### `updateCustomer`

- **Description**: Updates a customer’s email or user ID in Stripe.
- **Parameters**:
  - `data` (object): Identifies the customer by `userId`, `email`, or `customerId`.
  - `toUpdate` (object): Contains `newEmail` and/or `newUserId` to update the customer’s information.
- **Returns**: The updated `Stripe.Customer` object.
- **Example**:
```javascript
  const updatedCustomer = await stripeManager.customers.updateCustomer(
    { userId: '12345' },
    { newEmail: 'new-email@example.com', newUserId: '67890' }
  );
```

---

## Retrieving Customer Payment Information

### `getCustomerPaymentMethods`

- **Description**: Retrieves all payment methods associated with a specific customer.
- **Parameters**:
  - `data` (object): Identifies the customer by `userId`, `email`, or `customerId`.
- **Returns**: An array of `Stripe.PaymentMethod` objects.
- **Example**:
 ```javascript
  const paymentMethods = await stripeManager.customers.getCustomerPaymentMethods({ userId: '12345' });
 ```

---

## Managing Customer Invoices

### `getCustomerInvoices`

- **Description**: Retrieves invoices for a specific customer.
- **Parameters**:
  - `data` (object): Identifies the customer by `userId`, `email`, or `customerId`.
- **Returns**: An array of `Stripe.Invoice` objects for the customer.
- **Example**:
 ```javascript
  const invoices = await stripeManager.customers.getCustomerInvoices({ userId: '12345' });
 ```

### `getAllInvoices`

- **Description**: Retrieves all invoices with optional filters for a specific customer and pagination.
- **Parameters**:
  - `options` (object): Optional filters including `customerId`, `limit`, and `startingAfter` for pagination.
- **Returns**: An array of `Stripe.Invoice` objects.
- **Example**:
 ```javascript
  const allInvoices = await stripeManager.customers.getAllInvoices({
    customerId: 'cus_ABC123',
    limit: 5,
  });
 ```

---

## Managing Billing Portal Sessions

### `createChangePaymentMethodSession`

- **Description**: Creates a billing portal session for the customer to change their payment methods.
- **Parameters**:
  - `data` (object): Identifies the customer by `userId`, `email`, or `customerId`.
- **Returns**: A `Stripe.BillingPortal.Session` object.
- **Example**:
 ```javascript
  const billingPortalSession = await stripeManager.customers.createChangePaymentMethodSession({ userId: '12345' });
 ```

# Tonebridge Partner API and Usage Billing Files

**Tonebridge Communications, Inc.** · Version 2.4 · Updated 6 November 2026

REST API for partners to automate Tonebridge seat licences (catalog, customers, resellers, subscriptions, add-ons, users and numbers), and the specification of the monthly usage billing file and CDR file for metered calling and SMS.

Tonebridge sells with two charging models. **Seat licences** (the three editions and the add-ons) are charged at a fixed price per user or per number per month. **Metered calling and SMS** (international outbound minutes, toll-free inbound minutes and messages) are charged on usage, billed monthly in arrears on actual usage.

The Partner API covers the whole lifecycle of seat licences: read the catalog with your partner cost and MSRP, create customers and resellers, place and validate orders, change quantity and edition, suspend, resume and cancel subscriptions, manage add-ons, and assign licences and numbers to users.

> **Note:** Usage charges are not available through the API. There is no endpoint for usage records, usage rates or usage totals. Metered calling and SMS reach partners as the monthly usage billing file and the CDR detail file, downloaded from the partner portal (see Usage billing file and CDR detail file).

| Environment | Base URL |
| --- | --- |
| Production | `https://api.tonebridge.example/partner/v2` |
| Sandbox | `https://sandbox-api.tonebridge.example/partner/v2` |
| Partner portal (usage files) | `https://partners.tonebridge.example` |

## Contents

1. Getting started
2. Authentication
3. Catalog and pricing
4. Customers
5. Resellers
6. Seat subscriptions
7. Add-ons
8. Users, licences and numbers
9. Order validation and rules
10. Webhooks
11. Usage billing file
12. CDR detail file

## 1. Getting started

_Environments, conventions, pagination, idempotency and errors._

### Sandbox

Registered partners get sandbox credentials in the partner portal (Settings → API clients). The sandbox provisions simulated accounts with numbers from the reserved `+1 555 01xx` range; no calls can be placed and no charges are created. Sandbox data is reset on the first Sunday of every month.

### Conventions

- Requests and responses are JSON, UTF-8. Dates are ISO 8601 in UTC; amounts are decimal numbers in the currency stated in the response.
- Identifiers are opaque strings prefixed by type: `acc_` (customer account), `rsl_`, `sub_`, `add_`, `usr_`, `num_`.
- Lists are paginated with `limit` (max 100) and `cursor`; the response holds `next_cursor`.
- Send an `Idempotency-Key` header on every POST. A retry with the same key returns the original result for 24 hours.
- Rate limit: 300 requests per minute per API client. Exceeding it returns `429` with a `Retry-After` header.
- Phone numbers are in E.164 format, for example `+15125550142`.

### Errors

Errors use HTTP status codes and a JSON body with a machine-readable `code`.

```json
{
  "error": {
    "code": "quantity_below_minimum",
    "message": "Tonebridge Phone subscriptions require at least 3 users.",
    "field": "quantity",
    "request_id": "req_5RT2W8"
  }
}
```

| Status | Meaning |
| --- | --- |
| 400 | Malformed request or invalid field; see `code` and `field` |
| 401 | Missing, expired or revoked access token |
| 403 | Missing scope, or the resource belongs to another partner |
| 404 | Resource not found |
| 409 | Conflict with the current state (for example resuming an active subscription) |
| 422 | Business rule violated (see Order validation and rules) |
| 429 | Rate limit exceeded |
| 503 | Maintenance window; retry after the `Retry-After` delay |

## 2. Authentication

_OAuth 2.0 client credentials, scopes and credential check._

The Partner API uses the OAuth 2.0 client credentials grant. Create an API client in the partner portal to get a `client_id` and a `client_secret`. Sandbox and production clients are separate, and a client can be rotated without downtime by creating a second secret.

### Get an access token

`POST /oauth/token`

Exchange the client credentials for a bearer token valid for 3,600 seconds. Send it as `Authorization: Bearer <token>`.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| grant_type | string | yes | `client_credentials` |
| client_id | string | yes | API client ID |
| client_secret | string | yes | API client secret |
| scope | string | no | Space-separated scopes; default is every scope of the client |

**Example request**

```json
{
  "grant_type": "client_credentials",
  "client_id": "YOUR_CLIENT_ID",
  "client_secret": "YOUR_CLIENT_SECRET",
  "scope": "catalog.read customers.write subscriptions.write users.write"
}
```

**Example response**

```json
{
  "access_token": "YOUR_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "catalog.read customers.write subscriptions.write users.write"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_client | Unknown client or wrong secret |
| 400 | invalid_scope | A requested scope is not granted to the client |

| Scope | Grants |
| --- | --- |
| `catalog.read` | Seat and add-on SKUs, partner cost and MSRP |
| `customers.write` | Customers and resellers |
| `subscriptions.write` | Seat subscriptions, add-ons and order validation |
| `users.write` | Users, licence assignment and phone numbers |
| `webhooks.write` | Webhook endpoints |

### Check credentials and read the partner profile

`GET /partner`

Use this call to validate credentials when they are first configured. It returns the partner account, its type, currency and price list.

**Example response**

```json
{
  "id": "ptn_4KQ9",
  "name": "Acme Cloud Distribution",
  "type": "distributor",
  "currency": "USD",
  "price_list": "pl_distributor_usd_2026",
  "status": "active"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_token | Token missing, expired or revoked |

## 3. Catalog and pricing

_Seat editions and add-ons with units, terms, partner cost and MSRP._

The catalog lists the seat SKUs and add-ons you can order through the API, with the unit, the available terms, quantity limits, upgrade paths and your partner cost next to the manufacturer's suggested retail price (MSRP). Prices change at most once a quarter and are announced 60 days ahead by email and in the partner portal.

> **Note:** Usage SKUs (`TB-USG-INTL`, `TB-USG-TFIN`, `TB-USG-SMS`) are not returned by the catalog. Their per-country rates are published as the monthly rate card (CSV) in the partner portal under Billing → Rate cards, and the public retail rates are on the pricing page.

### List products

`GET /catalog/products`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| type | query | string | no | `edition` or `addon` |
| currency | query | string | no | `USD`, `EUR`, `GBP` or `AUD`; default is the partner currency |
| status | query | string | no | `active` (default) or `retired` |

**Example response**

```json
{
  "data": [
    {
      "sku": "TB-PH-PRO",
      "name": "Tonebridge Phone Pro",
      "family": "Tonebridge Phone",
      "edition": "Pro",
      "type": "edition",
      "unit": "user",
      "terms": [
        {
          "term": "P1M",
          "billing_frequency": [
            "monthly"
          ],
          "msrp": 26.0,
          "partner_cost": 19.5
        },
        {
          "term": "P1Y",
          "billing_frequency": [
            "monthly",
            "upfront"
          ],
          "msrp": 22.0,
          "partner_cost": 16.5
        }
      ],
      "currency": "USD",
      "min_quantity": 3,
      "max_quantity": 5000,
      "included": {
        "local_numbers_per_user": 1
      },
      "trial": {
        "available": true,
        "days": 14,
        "max_quantity": 10
      },
      "upgrade_to": [
        "TB-PH-CC"
      ],
      "downgrade_to": [
        "TB-PH-ESS"
      ],
      "compatible_addons": [
        "TB-AD-REC",
        "TB-AD-AIT",
        "TB-NUM-LOC",
        "TB-NUM-TF"
      ],
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Get a product

`GET /catalog/products/{sku}`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| sku | path | string | yes | Product code, for example `TB-AD-REC` |

**Example response**

```json
{
  "sku": "TB-AD-REC",
  "name": "Call Recording Vault",
  "family": "Tonebridge Phone",
  "type": "addon",
  "unit": "user",
  "requires": [
    "TB-PH-ESS",
    "TB-PH-PRO",
    "TB-PH-CC"
  ],
  "quantity_rule": "at_most_base",
  "terms": [
    {
      "term": "P1M",
      "msrp": 6.0,
      "partner_cost": 4.5
    },
    {
      "term": "P1Y",
      "msrp": 5.0,
      "partner_cost": 3.75
    }
  ],
  "currency": "USD",
  "status": "active"
}
```

| SKU | Type | Unit | MSRP P1M / P1Y (USD) | Partner cost P1M / P1Y (USD) |
| --- | --- | --- | --- | --- |
| `TB-PH-ESS` | edition | user | 17.00 / 14.00 | 12.75 / 10.50 |
| `TB-PH-PRO` | edition | user | 26.00 / 22.00 | 19.50 / 16.50 |
| `TB-PH-CC` | edition | user | 75.00 / 65.00 | 56.25 / 48.75 |
| `TB-AD-REC` | addon | user | 6.00 / 5.00 | 4.50 / 3.75 |
| `TB-AD-AIT` | addon | user | 9.00 / 7.50 | 6.75 / 5.63 |
| `TB-NUM-LOC` | addon | number | 5.00 / 5.00 | 3.75 / 3.75 |
| `TB-NUM-TF` | addon | number | 10.00 / 10.00 | 7.50 / 7.50 |

| Term code | Meaning |
| --- | --- |
| `P1M` | Monthly term, renews every month |
| `P1Y` | One-year term, renews every year |

## 4. Customers

_Create, look up and delete customer accounts, with emergency address._

A customer is the business that uses Tonebridge: one Tonebridge account (`acc_`). Create it before the first order. Store your own account ID in `external_ref`: it is unique per partner, so you can check whether a customer exists before creating it.

Every account needs a country and a default emergency address, used for emergency calls from users who have no location of their own. US and Canadian addresses are validated against the national address database; an address that fails validation is rejected with `emergency_address_invalid` and a suggestion.

### List the customer fields per country

`GET /customers/fields`

Returns the fields required for the account's country, so your storefront can collect them at checkout. Some countries require a business registration number before numbers can be assigned.

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| country | query | string | yes | ISO 3166-1 alpha-2 |

**Example response**

```json
{
  "country": "DE",
  "data": [
    {
      "name": "business_registration_number",
      "label": "Handelsregister number",
      "type": "string",
      "required": true
    },
    {
      "name": "emergency_address",
      "label": "Emergency address",
      "type": "address",
      "required": true
    },
    {
      "name": "time_zone",
      "label": "Time zone",
      "type": "string",
      "required": true
    }
  ]
}
```

### Create a customer

`POST /customers`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| external_ref | string | yes | Your account ID, unique per partner |
| company_name | string | yes | Legal name |
| country | string | yes | ISO 3166-1 alpha-2; sets the numbering plan and regulatory rules; cannot be changed |
| time_zone | string | yes | IANA time zone, for example `America/Chicago` |
| admin_contact | object | yes | `first_name`, `last_name`, `email`, `phone` |
| billing_address | object | yes | `line1`, `line2`, `city`, `postal_code`, `state`, `country` |
| emergency_address | object | yes | Street address used for emergency calls: `line1`, `line2`, `city`, `postal_code`, `state`, `country` |
| business_registration_number | string | per country | Required where `GET /customers/fields` says so |
| reseller_id | string | no | Reseller that owns the customer (distributors only) |

**Example request**

```json
{
  "external_ref": "ACC-3000",
  "company_name": "Harrowgate Dental Group LLC",
  "country": "US",
  "time_zone": "America/Chicago",
  "admin_contact": {
    "first_name": "Avery",
    "last_name": "Cole",
    "email": "avery.cole@harrowgatedental.example",
    "phone": "+13125550100"
  },
  "billing_address": {
    "line1": "123 Main Street",
    "city": "Chicago",
    "postal_code": "60601",
    "state": "IL",
    "country": "US"
  },
  "emergency_address": {
    "line1": "123 Main Street",
    "line2": "Floor 4",
    "city": "Chicago",
    "postal_code": "60601",
    "state": "IL",
    "country": "US"
  }
}
```

**Example response**

```json
{
  "id": "acc_7HD2LQ",
  "external_ref": "ACC-3000",
  "company_name": "Harrowgate Dental Group LLC",
  "country": "US",
  "status": "active",
  "emergency_address": {
    "status": "validated"
  },
  "created_at": "2026-10-02T09:14:00Z"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | external_ref_exists | A customer with this `external_ref` exists; its `id` is returned in the error |
| 422 | emergency_address_invalid | The emergency address could not be validated; `suggestion` holds the closest match |
| 422 | country_not_supported | Tonebridge accounts cannot be created in this country |

### Find customers

`GET /customers`

Look up a customer by your reference to check whether it exists before creating it.

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| external_ref | query | string | no | Your account ID |
| reseller_id | query | string | no | Customers of one reseller |
| status | query | string | no | `active` or `closed` |

**Example response**

```json
{
  "data": [
    {
      "id": "acc_7HD2LQ",
      "external_ref": "ACC-3000",
      "company_name": "Harrowgate Dental Group LLC",
      "country": "US",
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Get a customer

`GET /customers/{id}`

Returns the account with its addresses, subscriptions and number count.

### Delete a customer

`DELETE /customers/{id}`

Closes an account that has no active, suspended or pending-cancellation subscriptions. Numbers are released after a 30-day quarantine, unless ported out first. Usage incurred before closing still appears in the next usage billing file.

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | has_active_subscriptions | Cancel the subscriptions and wait for the end of term first |

## 5. Resellers

_Two-tier distribution: distributors create resellers and their customers._

Distributor accounts create resellers, then create customers on behalf of a reseller with `reseller_id`. Each reseller can have its own price list, and reseller users can sign in to the partner console to manage their own customers. The usage billing file of a distributor includes a `reseller_reference` column.

### Create a reseller

`POST /resellers`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| external_ref | string | yes | Your account ID for the reseller |
| company_name | string | yes | Legal name |
| country | string | yes | ISO 3166-1 alpha-2 |
| admin_contact | object | yes | `first_name`, `last_name`, `email` |
| price_list | string | no | Price list to apply; default is the distributor's reseller list |

**Example request**

```json
{
  "external_ref": "RES-4000",
  "company_name": "Bramwell IT Services",
  "country": "US",
  "admin_contact": {
    "first_name": "Morgan",
    "last_name": "Diaz",
    "email": "morgan@bramwellit.example"
  }
}
```

**Example response**

```json
{
  "id": "rsl_51KD",
  "external_ref": "RES-4000",
  "status": "active"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 403 | not_a_distributor | Only distributor accounts can create resellers |

### Find resellers

`GET /resellers`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| external_ref | query | string | no | Your account ID for the reseller |

**Example response**

```json
{
  "data": [
    {
      "id": "rsl_51KD",
      "external_ref": "RES-4000",
      "company_name": "Bramwell IT Services",
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Delete a reseller

`DELETE /resellers/{id}`

Only a reseller with no customers can be deleted.

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | has_customers | Move or delete the reseller's customers first |

## 6. Seat subscriptions

_Orders and the lifecycle: quantity, edition, suspend, resume, cancel, trial conversion._

A seat subscription is one edition for one customer, with a quantity of users, a term and a billing frequency. A customer can hold one subscription per edition, so mixed estates (for example Contact Center for agents and Pro for everyone else) are separate subscriptions. Provisioning is asynchronous and usually completes within 30 seconds: the subscription starts in `provisioning`, moves to `active` and the `subscription.activated` webhook is sent.

| Status | Meaning |
| --- | --- |
| `provisioning` | Order accepted, account being set up |
| `active` | Seats usable and billed |
| `suspended` | Paused by the partner: users can only call emergency services; seat billing continues |
| `pending_cancellation` | Cancelled, active until the end of the term |
| `cancelled` | Seats released |
| `failed` | Provisioning failed; see `failure_reason` |

### Create a seat subscription (place an order)

`POST /subscriptions`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| customer_id | string | yes | Customer account ID |
| sku | string | yes | `TB-PH-ESS`, `TB-PH-PRO` or `TB-PH-CC` |
| quantity | integer | yes | Number of users, at least 3 |
| term | string | yes | `P1M` or `P1Y` |
| billing_frequency | string | yes | `monthly`, or `upfront` on `P1Y` |
| auto_renew | boolean | no | Default `true` |
| trial | boolean | no | Start a 14-day trial (up to 10 users) instead of a paid subscription |
| addons | array | no | Add-ons provisioned with the order: `sku`, `quantity` |
| external_ref | string | no | Your subscription ID |
| dry_run | boolean | no | Validate the order without placing it (see Order validation and rules) |

**Example request**

```json
{
  "customer_id": "acc_7HD2LQ",
  "sku": "TB-PH-PRO",
  "quantity": 25,
  "term": "P1Y",
  "billing_frequency": "monthly",
  "auto_renew": true,
  "addons": [
    {
      "sku": "TB-AD-REC",
      "quantity": 25
    },
    {
      "sku": "TB-NUM-TF",
      "quantity": 1
    }
  ],
  "external_ref": "SUB-88120"
}
```

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "provisioning",
  "customer_id": "acc_7HD2LQ",
  "sku": "TB-PH-PRO",
  "quantity": 25,
  "term": "P1Y",
  "billing_frequency": "monthly",
  "start_date": "2026-10-02",
  "end_date": "2027-10-01",
  "auto_renew": true,
  "addons": [
    {
      "id": "add_77QP",
      "sku": "TB-AD-REC",
      "quantity": 25,
      "status": "provisioning"
    },
    {
      "id": "add_77QR",
      "sku": "TB-NUM-TF",
      "quantity": 1,
      "status": "provisioning"
    }
  ],
  "external_ref": "SUB-88120"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | quantity_below_minimum | Fewer than 3 users |
| 422 | subscription_exists | The customer already has a subscription of this edition |
| 422 | trial_already_used | The customer already had a trial |
| 422 | emergency_address_missing | The customer has no validated emergency address |

### Get a subscription

`GET /subscriptions/{id}`

Returns the subscription with its add-ons, status, assigned seat count and current term dates.

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "active",
  "sku": "TB-PH-PRO",
  "quantity": 25,
  "assigned": 22,
  "renewal_quantity": null,
  "term": "P1Y",
  "start_date": "2026-10-02",
  "end_date": "2027-10-01",
  "auto_renew": true
}
```

### List subscriptions

`GET /subscriptions`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| customer_id | query | string | no | Subscriptions of one customer |
| status | query | string | no | Filter by status |
| external_ref | query | string | no | Your subscription ID |

### Update quantity or auto-renewal

`PATCH /subscriptions/{id}`

Increases apply immediately and are prorated to the end of the term. On `P1M` terms a decrease is accepted at any time and applies from the next month. On `P1Y` terms decreases are not accepted mid-term: set `renewal_quantity` instead, and the quantity changes at renewal. A quantity below the number of assigned seats is rejected.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| quantity | integer | no | New quantity, effective now (increase) or next month (`P1M` decrease) |
| renewal_quantity | integer | no | Quantity from the next renewal (`P1Y`) |
| auto_renew | boolean | no | Turn auto-renewal on or off |

**Example request**

```json
{
  "quantity": 30
}
```

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "active",
  "quantity": 30,
  "proration": {
    "amount": 75.63,
    "currency": "USD",
    "from": "2026-11-12",
    "to": "2027-10-01"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | decrease_not_allowed | Decrease mid-term on a `P1Y` term; use `renewal_quantity` |
| 422 | quantity_below_minimum | Fewer than 3 users |
| 422 | quantity_below_assigned | Unassign seats from users first |

### Change the edition

`POST /subscriptions/{id}/change-edition`

Upgrades (Essentials to Pro, Pro to Contact Center) apply immediately with proration, and every assigned user moves to the new edition. Downgrades are applied at the next renewal and returned with `effective: at_renewal`. Features not available in the lower edition are switched off on that date.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| target_sku | string | yes | A SKU in `upgrade_to` or `downgrade_to` |
| quantity | integer | no | New quantity; default is the current one |

**Example request**

```json
{
  "target_sku": "TB-PH-CC",
  "quantity": 25
}
```

**Example response**

```json
{
  "id": "sub_3MZ81",
  "sku": "TB-PH-CC",
  "status": "active",
  "effective": "immediate",
  "proration": {
    "amount": 4021.88,
    "currency": "USD"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | edition_not_allowed | Target SKU is not an upgrade or downgrade of the current edition |
| 422 | subscription_exists | The customer already has a subscription of the target edition; change its quantity instead |

### Suspend a subscription

`POST /subscriptions/{id}/suspend`

Blocks calling, meetings and messaging for every user of the subscription, for example for non-payment. Emergency calls remain available. Numbers are kept and seat billing continues.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reason | string | no | `non_payment`, `customer_request` or `fraud_suspected` |

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "suspended",
  "suspended_at": "2026-11-20T08:00:00Z"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | invalid_state | Only an active subscription can be suspended |

### Resume a subscription

`POST /subscriptions/{id}/resume`

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "active"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | invalid_state | Only a suspended subscription can be resumed |

### Cancel a subscription

`POST /subscriptions/{id}/cancel`

Cancellation is effective at the end of the current term: the end of the month on `P1M`, the end of the year on `P1Y`. The subscription moves to `pending_cancellation` and can be reinstated with `POST /subscriptions/{id}/reinstate` until then. Add-ons are cancelled with it. No refunds are issued for the remaining term.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reason | string | no | Free text |

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "pending_cancellation",
  "effective_date": "2027-10-01"
}
```

### Convert a trial to a paid subscription

`POST /subscriptions/{id}/convert-trial`

Converts a running trial without interrupting service. Users, numbers and call flows are kept.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| term | string | yes | `P1M` or `P1Y` |
| billing_frequency | string | yes | `monthly` or `upfront` |
| quantity | integer | no | Default is the trial quantity, at least 3 |

**Example response**

```json
{
  "id": "sub_9TR22",
  "status": "active",
  "trial": false,
  "term": "P1M",
  "quantity": 8
}
```

## 7. Add-ons

_Attach, change and cancel Call Recording Vault, AI Transcription and extra numbers._

Add-ons attach to a seat subscription and share its term and renewal date. Per-user add-ons (`TB-AD-REC`, `TB-AD-AIT`) cannot exceed the subscription quantity. Number add-ons (`TB-NUM-LOC`, `TB-NUM-TF`) count numbers beyond the one local number included with each user.

### Add an add-on

`POST /subscriptions/{id}/addons`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| sku | string | yes | `TB-AD-REC`, `TB-AD-AIT`, `TB-NUM-LOC` or `TB-NUM-TF` |
| quantity | integer | yes | Users or numbers |

**Example request**

```json
{
  "sku": "TB-AD-AIT",
  "quantity": 25
}
```

**Example response**

```json
{
  "id": "add_80XC",
  "sku": "TB-AD-AIT",
  "quantity": 25,
  "status": "provisioning",
  "proration": {
    "amount": 132.47,
    "currency": "USD"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | addon_quantity_exceeds_base | Per-user add-on quantity above the subscription quantity |
| 422 | addon_exists | The subscription already has this add-on; change its quantity |

### Change add-on quantity

`PATCH /subscriptions/{id}/addons/{addon_id}`

Same rules as the subscription: increases are immediate and prorated; decreases on `P1Y` terms apply at renewal through `renewal_quantity`.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| quantity | integer | no | New quantity |
| renewal_quantity | integer | no | Quantity from the next renewal |

**Example request**

```json
{
  "quantity": 30
}
```

**Example response**

```json
{
  "id": "add_80XC",
  "sku": "TB-AD-AIT",
  "quantity": 30,
  "status": "active"
}
```

### Cancel an add-on

`DELETE /subscriptions/{id}/addons/{addon_id}`

The add-on stops at the end of the current term. For number add-ons, unassign or port out the extra numbers first.

**Example response**

```json
{
  "id": "add_80XC",
  "status": "pending_cancellation",
  "effective_date": "2027-10-01"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | numbers_in_use | Extra numbers are still assigned |

## 8. Users, licences and numbers

_Create users, assign and unassign seat licences and phone numbers._

Seats are consumed when a licence is assigned to a user. A user holds one edition licence and any number of per-user add-ons. Numbers are assigned to users, ring groups, queues or auto attendants.

### Create a user

`POST /customers/{id}/users`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| email | string | yes | Sign-in email, unique in Tonebridge |
| first_name | string | yes | First name |
| last_name | string | yes | Last name |
| extension | string | no | 3 to 6 digits; next free extension by default |
| emergency_address | object | no | User's own emergency location; default is the account address |

**Example request**

```json
{
  "email": "jordan.reyes@harrowgatedental.example",
  "first_name": "Jordan",
  "last_name": "Reyes",
  "extension": "214"
}
```

**Example response**

```json
{
  "id": "usr_2PL9",
  "email": "jordan.reyes@harrowgatedental.example",
  "extension": "214",
  "licences": [],
  "numbers": [],
  "status": "unlicensed"
}
```

### List users

`GET /customers/{id}/users`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| licensed | query | boolean | no | Only users with (or without) an edition licence |
| search | query | string | no | Name, email or extension |

**Example response**

```json
{
  "data": [
    {
      "id": "usr_2PL9",
      "email": "jordan.reyes@harrowgatedental.example",
      "extension": "214",
      "licences": [
        "TB-PH-PRO",
        "TB-AD-REC"
      ],
      "numbers": [
        "+13125550142"
      ],
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Assign a licence

`POST /users/{user_id}/licences`

Assigns a seat of an edition or a per-user add-on. Assigning an edition also assigns the user's included local number when `assign_number` is true.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| sku | string | yes | Edition or per-user add-on SKU |
| assign_number | boolean | no | Assign a new local number from the account's area code; default `true` for editions |

**Example request**

```json
{
  "sku": "TB-PH-PRO",
  "assign_number": true
}
```

**Example response**

```json
{
  "user_id": "usr_2PL9",
  "licences": [
    "TB-PH-PRO"
  ],
  "numbers": [
    {
      "id": "num_6YH1",
      "number": "+13125550142",
      "type": "local"
    }
  ],
  "subscription": {
    "id": "sub_3MZ81",
    "quantity": 25,
    "assigned": 23
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | no_seats_available | Every seat of the subscription is assigned; increase the quantity |
| 422 | edition_already_assigned | The user already holds an edition licence |

### Unassign a licence

`DELETE /users/{user_id}/licences/{sku}`

Frees the seat immediately; the subscription quantity does not change. Unassigning the edition also removes the user's add-on licences. The user's numbers stay with the account.

### List numbers

`GET /customers/{id}/numbers`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| status | query | string | no | `assigned`, `unassigned`, `porting` or `quarantine` |
| type | query | string | no | `local` or `toll_free` |

**Example response**

```json
{
  "data": [
    {
      "id": "num_6YH1",
      "number": "+13125550142",
      "type": "local",
      "country": "US",
      "status": "assigned",
      "assigned_to": {
        "type": "user",
        "id": "usr_2PL9"
      }
    },
    {
      "id": "num_6YH7",
      "number": "+18005550199",
      "type": "toll_free",
      "country": "US",
      "status": "assigned",
      "assigned_to": {
        "type": "queue",
        "id": "que_11B"
      }
    }
  ]
}
```

### Order numbers

`POST /customers/{id}/numbers`

Orders new numbers into the account's inventory. Numbers beyond the included ones need a number add-on with enough quantity.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | yes | `local` or `toll_free` |
| country | string | yes | ISO 3166-1 alpha-2 |
| area_code | string | no | Preferred area code (local numbers) |
| quantity | integer | yes | 1 to 50 |

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | number_addon_required | Not enough number add-on quantity |
| 422 | documents_required | The country requires address or identity documents, collected in the console |

### Assign a number to a user

`POST /users/{user_id}/numbers`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| number_id | string | yes | An unassigned number of the account |

**Example response**

```json
{
  "user_id": "usr_2PL9",
  "numbers": [
    "+13125550142",
    "+13125550177"
  ]
}
```

### Unassign a number

`DELETE /users/{user_id}/numbers/{number_id}`

Returns the number to the account's inventory.

Number porting is not available through the API. Porting orders are submitted in the console with a letter of authorisation and a recent carrier bill; the partner is notified with the `number.ported` webhook.

## 9. Order validation and rules

_Dry-run an order before placing it, and the commercial rules the API enforces._

Send any `POST /subscriptions`, `PATCH /subscriptions/{id}`, `POST /subscriptions/{id}/change-edition` or add-on request with `"dry_run": true` to check it against the rules below without placing it. The response lists every violation and, when the order is valid, the price and proration it would create.

### Validate an order (dry run)

`POST /subscriptions`

**Example request**

```json
{
  "customer_id": "acc_7HD2LQ",
  "sku": "TB-PH-ESS",
  "quantity": 2,
  "term": "P1Y",
  "billing_frequency": "monthly",
  "addons": [
    {
      "sku": "TB-AD-REC",
      "quantity": 4
    }
  ],
  "dry_run": true
}
```

**Example response**

```json
{
  "valid": false,
  "violations": [
    {
      "code": "quantity_below_minimum",
      "field": "quantity",
      "message": "Tonebridge Phone subscriptions require at least 3 users."
    },
    {
      "code": "addon_quantity_exceeds_base",
      "field": "addons[0].quantity",
      "message": "Call Recording Vault quantity cannot exceed 2."
    }
  ]
}
```

```json
{
  "valid": true,
  "violations": [],
  "quote": {
    "currency": "USD",
    "lines": [
      {"sku": "TB-PH-ESS", "quantity": 5, "term": "P1Y", "partner_cost": 10.50, "msrp": 14.00, "monthly_amount": 52.50}
    ],
    "first_invoice": 52.50
  }
}
```

| Rule | Applies to | Error code |
| --- | --- | --- |
| Minimum 3 users per subscription | All editions | `quantity_below_minimum` |
| Maximum 5,000 users per subscription without approval | All editions | `quantity_above_maximum` |
| One subscription per edition and customer | All editions | `subscription_exists` |
| Decreases only at renewal on annual terms | `P1Y` subscriptions and add-ons | `decrease_not_allowed` |
| Quantity cannot go below assigned seats | All editions | `quantity_below_assigned` |
| Cancellation effective at the end of the term, no refund | All subscriptions | returned as `effective_date` |
| Downgrades applied at renewal | Edition changes | returned as `effective: at_renewal` |
| Per-user add-on quantity at most the subscription quantity | `TB-AD-REC`, `TB-AD-AIT` | `addon_quantity_exceeds_base` |
| Validated emergency address before the first order | All editions | `emergency_address_missing` |
| One trial per customer, up to 10 users, 14 days | All editions | `trial_already_used` |

## 10. Webhooks

_Subscription, user and number events pushed to your endpoint._

Register an HTTPS endpoint to receive events. Each delivery carries an HMAC-SHA256 signature of the raw body in the `X-Tonebridge-Signature` header, computed with the endpoint secret (`YOUR_WEBHOOK_SECRET`). Deliveries that do not get a `2xx` within 10 seconds are retried with exponential backoff for 48 hours.

### Register an endpoint

`POST /webhooks`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| url | string | yes | HTTPS URL |
| events | array | yes | Event types, or `*` |

**Example request**

```json
{
  "url": "https://commerce.partner.example/hooks/tonebridge",
  "events": [
    "subscription.*",
    "number.ported"
  ]
}
```

**Example response**

```json
{
  "id": "whk_2C8N",
  "url": "https://commerce.partner.example/hooks/tonebridge",
  "events": [
    "subscription.*",
    "number.ported"
  ],
  "secret": "YOUR_WEBHOOK_SECRET",
  "status": "active"
}
```

| Event | Sent when |
| --- | --- |
| `subscription.activated` | Provisioning completed |
| `subscription.failed` | Provisioning failed |
| `subscription.updated` | Quantity, edition or auto-renewal changed |
| `subscription.suspended` / `subscription.resumed` | Status changed |
| `subscription.renewed` | Term renewed, with the renewal quantity |
| `subscription.cancelled` | Seats released at the end of the term |
| `addon.updated` | Add-on added, changed or cancelled |
| `user.licence_assigned` / `user.licence_unassigned` | Seat assignment changed |
| `number.ported` | A porting order completed |
| `trial.expiring` | A trial ends in 3 days |
| `usage_file.available` | The monthly usage billing file and CDR file can be downloaded from the portal (notification only; the files are not in the payload) |

```json
{
  "id": "evt_0F3K",
  "type": "subscription.activated",
  "created_at": "2026-10-02T09:14:31Z",
  "data": {"subscription_id": "sub_3MZ81", "customer_id": "acc_7HD2LQ", "external_ref": "SUB-88120"}
}
```

## 11. Usage billing file

_Monthly CSV of metered calling and SMS charges per customer, from the partner portal._

International outbound calling, toll-free inbound minutes and SMS are charged on usage, billed monthly in arrears on actual usage. These charges are not available through the API. Tonebridge rates the usage of every customer account and publishes one usage billing file per partner and month, which you use to invoice your customers.

### Delivery

- Download it from the partner portal under **Billing → Usage files**, on the **2nd business day** of the following month (US business days), by 12:00 UTC.
- File name: `tonebridge-usage_<partner_id>_<YYYY-MM>.csv`, for example `tonebridge-usage_ptn_4KQ9_2026-10.csv`.
- Optional: the portal can also deliver the file to an SFTP folder you provide (Settings → File delivery). There is no API download.
- The `usage_file.available` webhook and an email to the billing contact announce that the files are ready.
- Files are kept in the portal for 24 months.

### Format

CSV, UTF-8 without BOM, comma separator, double quotes around text that contains a comma, a header row, `.` as decimal separator. One row per customer per usage SKU per destination country for the period. Customers with no usage in the month have no rows.

| Column | Type | Description |
| --- | --- | --- |
| `period` | string | Billing month, `YYYY-MM` |
| `customer_reference` | string | Your `external_ref` of the customer account; empty if none was set |
| `reseller_reference` | string | Your `external_ref` of the reseller (distributors only; empty otherwise) |
| `account_id` | string | Tonebridge account ID, for example `acc_7HD2LQ` |
| `sku` | string | `TB-USG-INTL`, `TB-USG-TFIN` or `TB-USG-SMS` |
| `destination_country` | string | ISO 3166-1 alpha-2: called country (`TB-USG-INTL`), country of the toll-free number (`TB-USG-TFIN`), recipient country (`TB-USG-SMS`) |
| `line_type` | string | `landline`, `mobile` or empty (toll-free and SMS) |
| `quantity` | decimal | Billed minutes (each call rounded up to the next full minute) or messages |
| `unit` | string | `minute` or `message` |
| `unit_cost` | decimal(4) | Your partner cost per unit |
| `retail_rate` | decimal(4) | Tonebridge retail rate (MSRP) per unit |
| `amount` | decimal(2) | `quantity` × `unit_cost`, rounded half up to 2 decimals; this is what Tonebridge invoices you |
| `currency` | string | ISO 4217, the partner currency |
| `record_type` | string | `usage`, or `adjustment` for a correction to an earlier period |

### Sample

```csv
period,customer_reference,reseller_reference,account_id,sku,destination_country,line_type,quantity,unit,unit_cost,retail_rate,amount,currency,record_type
2026-10,ACC-3000,,acc_7HD2LQ,TB-USG-INTL,GB,landline,1284,minute,0.0158,0.0210,20.29,USD,usage
2026-10,ACC-3000,,acc_7HD2LQ,TB-USG-INTL,DE,landline,412,minute,0.0180,0.0240,7.42,USD,usage
2026-10,ACC-3000,,acc_7HD2LQ,TB-USG-TFIN,US,,6930,minute,0.0218,0.0290,151.07,USD,usage
2026-10,ACC-3000,,acc_7HD2LQ,TB-USG-SMS,US,,2450,message,0.0068,0.0090,16.66,USD,usage
2026-10,ACC-3017,,acc_9QW4TZ,TB-USG-INTL,MX,mobile,96,minute,0.0240,0.0320,2.30,USD,usage
2026-10,ACC-3017,,acc_9QW4TZ,TB-USG-SMS,GB,,310,message,0.0338,0.0450,10.48,USD,usage
2026-10,ACC-3017,,acc_9QW4TZ,TB-USG-INTL,GB,landline,-14,minute,0.0158,0.0210,-0.22,USD,adjustment
```

### Rules

- Usage is rated at the rate card in force on the date of the call or message. Rate cards are published in the portal on the first day of each month.
- Files are final once published. Corrections (for example a disputed call credited after review) appear as `adjustment` rows, with a negative `quantity` and `amount`, in the next month's file.
- Usage from a suspended or cancelled account is still billed for the days it occurred.
- Retail pricing to your customers is your decision; `retail_rate` is given for reference.
- The total of the file equals the usage section of your monthly Tonebridge invoice, which is issued on the 3rd business day.

## 12. CDR detail file

_Per-call and per-message records behind the usage billing file, for disputes and customer detail._

The call detail record (CDR) file lists every billable call and message summarised in the usage billing file. Use it to show customers itemised usage or to investigate disputes. It is published with the usage billing file, on the 2nd business day of the following month, in the same portal page.

- File name: `tonebridge-cdr_<partner_id>_<YYYY-MM>.csv.gz` (gzip-compressed CSV, same encoding rules as the usage billing file).
- Only billable records are included: calls inside the United States and Canada, internal calls and calls to emergency services are not.
- The last four digits of called and calling numbers outside the customer's account are masked with `XXXX` for privacy.
- Summing `billed_quantity` and `amount` by `account_id`, `sku`, `destination_country` and `line_type` gives the usage billing file rows.

| Column | Type | Description |
| --- | --- | --- |
| `record_id` | string | Unique record ID |
| `period` | string | Billing month, `YYYY-MM` |
| `customer_reference` | string | Your `external_ref` of the customer account |
| `account_id` | string | Tonebridge account ID |
| `user_email` | string | User who placed the call or sent the message; empty for queues and auto attendants |
| `start_time_utc` | datetime | Start of the call or time of the message, ISO 8601 UTC |
| `direction` | string | `outbound` or `inbound` |
| `sku` | string | Usage SKU |
| `from_number` | string | E.164, masked when outside the account |
| `to_number` | string | E.164, masked when outside the account |
| `destination_country` | string | ISO 3166-1 alpha-2 |
| `line_type` | string | `landline`, `mobile` or empty |
| `duration_seconds` | integer | Call duration; `0` for messages |
| `billed_quantity` | integer | Billed minutes (rounded up) or `1` per message segment |
| `unit_cost` | decimal(4) | Partner cost per unit |
| `amount` | decimal(4) | `billed_quantity` × `unit_cost`, unrounded |
| `currency` | string | ISO 4217 |

### Sample

```csv
record_id,period,customer_reference,account_id,user_email,start_time_utc,direction,sku,from_number,to_number,destination_country,line_type,duration_seconds,billed_quantity,unit_cost,amount,currency
cdr_01JD7Q2A,2026-10,ACC-3000,acc_7HD2LQ,jordan.reyes@harrowgatedental.example,2026-10-03T14:02:11Z,outbound,TB-USG-INTL,+13125550142,+44207946XXXX,GB,landline,437,8,0.0158,0.1264,USD
cdr_01JD7Q2B,2026-10,ACC-3000,acc_7HD2LQ,,2026-10-03T15:20:45Z,inbound,TB-USG-TFIN,+1512555XXXX,+18005550199,US,,182,4,0.0218,0.0872,USD
cdr_01JD7Q2C,2026-10,ACC-3000,acc_7HD2LQ,jordan.reyes@harrowgatedental.example,2026-10-03T15:41:09Z,outbound,TB-USG-SMS,+13125550142,+1312555XXXX,US,,0,1,0.0068,0.0068,USD
```

### Disputes

Raise a billing dispute in the partner portal (Billing → Disputes) within 60 days of the file date, quoting the `record_id` values. Tonebridge answers within 10 business days; accepted disputes are credited as `adjustment` rows in the next usage billing file.

| Topic | Contact | Response time |
| --- | --- | --- |
| Usage files and rate cards | partner-billing@tonebridge.example | 1 business day |
| API and sandbox | partner-api@tonebridge.example | 1 business day |
| Fraud or unexpected usage spikes | Partner support line in the portal, 24/7 | 30 minutes |

---

© 2026 Tonebridge Communications, Inc.. Partner API support: partner-api@tonebridge.example. Usage files and billing: partner-billing@tonebridge.example.

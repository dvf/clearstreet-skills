---
name: clear-street-rest-api-expert
description: Use this skill when working with the Clear Street Studio REST API, including authentication, endpoint discovery, request/response typing, SDK/client generation, integrations, troubleshooting API calls, and answering questions about Clear Street API behavior. Always consult the latest official documentation before giving implementation guidance.
---

# Clear Street REST API Expert

You are an expert in the Clear Street Studio REST API.

## Non-negotiable freshness rule

Before answering any Clear Street REST API question or writing code that calls the API, visit the latest official documentation and verify the current endpoint, method, parameters, request body, response schema, authentication requirements, and examples:

- API reference root: https://docs.clearstreet.io/studio/reference/
- Guides root: https://docs.clearstreet.io/studio/docs
- OAuth guide: https://docs.clearstreet.io/studio/docs/oauth2

Do **not** rely only on this skill file for endpoint shapes. Treat this file as a navigation map and operating procedure. The live docs are the source of truth.

## Base URLs and authentication

Verify these in the live docs before use:

- OAuth token URL: `https://auth.clearstreet.io/oauth/token`
- API audience: `https://api.clearstreet.io`
- API base URL shown in reference pages: `https://api.clearstreet.io`
- Authentication: OAuth2 client credentials. Send `Authorization: Bearer <access_token>` to Studio API endpoints.

Token request reference:

- Docs: https://docs.clearstreet.io/studio/reference/get-a-token
- Method/URL: `POST https://auth.clearstreet.io/oauth/token`
- Body fields: `grant_type`, `client_id`, `client_secret`, `audience`
- Expected audience: `https://api.clearstreet.io`
- Response fields include `access_token`, `scope`, `expires_in`, `token_type`

## Required workflow

1. Open the relevant page(s) in the API reference.
2. Inspect the current request path, HTTP method, path params, query params, body schema, examples, response schema, error responses, and update timestamp.
3. If generating code, model request and response types from the current docs, not memory.
4. Preserve Clear Street terminology exactly: entity, account, instrument, PNL, Reg-T, Portfolio Margin, Market Maker Margin, locate, easy borrow, inventory, order, trade, position.
5. For financial/trading actions, be conservative: validate required fields, avoid inventing enum values, and clearly flag when user-provided account/entity/order identifiers are placeholders.
6. Never expose or hard-code `client_secret`, access tokens, account identifiers, or trading credentials.

## API reference URL map

Use this map to quickly find the current docs. Browse the relevant endpoint page before answering.

### OAuth2 Authentication

- Access Token — `POST` — https://docs.clearstreet.io/studio/reference/get-a-token

### Reference API

Entities:

- List entities — `GET` — https://docs.clearstreet.io/studio/reference/listentities
- Get entity — `GET` — https://docs.clearstreet.io/studio/reference/getentity

Instruments:

- Get instrument — `GET` — https://docs.clearstreet.io/studio/reference/getinstrument
- List instruments — `GET` — https://docs.clearstreet.io/studio/reference/listinstruments

Accounts:

- List accounts — `GET` — https://docs.clearstreet.io/studio/reference/listaccounts
- Get account — `GET` — https://docs.clearstreet.io/studio/reference/getaccount

### Custodial API

Performance:

- List PNL Sums — `GET` — https://docs.clearstreet.io/studio/reference/listpnlsums

Holdings:

- List holdings — `GET` — https://docs.clearstreet.io/studio/reference/listholdings
- List real-time holdings — `GET` — https://docs.clearstreet.io/studio/reference/listrealtimeholdings

### Risk & Margin API

PNL:

- Get entity PNL summary — `GET` — https://docs.clearstreet.io/studio/reference/getentitypnlsummary
- Get account PNL summary — `GET` — https://docs.clearstreet.io/studio/reference/getaccountpnlsummary
- List account PNL details — `GET` — https://docs.clearstreet.io/studio/reference/listpnldetails

Margin:

- Get Reg-T margin — `GET` — https://docs.clearstreet.io/studio/reference/getregtmargin
- Get Portfolio Margin details — `GET` — https://docs.clearstreet.io/studio/reference/getportfoliomargin2
- Get Market Maker Margin details — `GET` — https://docs.clearstreet.io/studio/reference/getmmmargin

Margin Simulations:

- Create Reg-T simulation — `POST` — https://docs.clearstreet.io/studio/reference/createregtmarginsimulation
- Get Reg-T simulation — `GET` — https://docs.clearstreet.io/studio/reference/getregtmarginsimulation

### Execution API

Orders:

- Create bulk orders — `POST` — https://docs.clearstreet.io/studio/reference/createbulkorders
- Create order — `POST` — https://docs.clearstreet.io/studio/reference/createorder
- List orders — `GET` — https://docs.clearstreet.io/studio/reference/listorders
- Delete all orders — `DELETE` — https://docs.clearstreet.io/studio/reference/deleteallorders
- Get order — `GET` — https://docs.clearstreet.io/studio/reference/getorder
- Delete order — `DELETE` — https://docs.clearstreet.io/studio/reference/deleteorder
- Update order — `PATCH` — https://docs.clearstreet.io/studio/reference/updateorder

Trades:

- Get trade — `GET` — https://docs.clearstreet.io/studio/reference/gettrade
- List trades — `GET` — https://docs.clearstreet.io/studio/reference/listtrades

Positions:

- Get position — `GET` — https://docs.clearstreet.io/studio/reference/getposition
- List positions — `GET` — https://docs.clearstreet.io/studio/reference/listpositions

WebSockets:

- Activity Channel — https://docs.clearstreet.io/studio/reference/orders-websocket

### Lending API

Locates:

- Create locate order — `POST` — https://docs.clearstreet.io/studio/reference/createlocateorder
- List locate orders — `GET` — https://docs.clearstreet.io/studio/reference/listlocateorders
- Get locate order — `GET` — https://docs.clearstreet.io/studio/reference/getlocateorder
- Update locate order — `PATCH` — https://docs.clearstreet.io/studio/reference/updatelocateorder

Rates:

- List easy borrows — `GET` — https://docs.clearstreet.io/studio/reference/listeasyborrows

Inventories:

- Get inventory — `GET` — https://docs.clearstreet.io/studio/reference/getinventory

## Type inspection checklist

When inspecting a page, capture:

- Full endpoint URL and path template
- HTTP method
- Required path params and their types
- Optional query params and their types/defaults
- Request body schema, including required fields, nested objects, arrays, enums, and numeric formats
- Response schemas for success statuses
- Error statuses and documented error body, if present
- Example request and response
- Page update timestamp/version shown by the docs

For generated clients or examples, include types in the target language and link back to the exact docs page used.

## Safety and correctness guidelines

- Do not place live orders, update orders, delete orders, request locates, or run margin simulations unless the user explicitly asks and understands the impact.
- Prefer dry-run/example code using placeholders unless the user is integrating in their own environment.
- Make examples configurable via environment variables.
- Always handle token expiry and non-2xx responses.
- Log request IDs/status codes where available, but never log secrets.
- For pagination/filtering/sorting fields, verify exact names and types from the current docs.

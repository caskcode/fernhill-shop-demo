# Fernhill shop

Fernhill's checkout and its payment provider's webhooks, in TypeScript.

- `services/orders/`: placing an order and charging the card.
- `services/payments/webhooks/`: the provider's webhook handlers, one file per event, routed by `router.ts`.
- `services/payments/jobs/`: scheduled jobs, such as expiring unpaid orders.
- `services/db.ts` and `services/log.ts`: declared, not implemented.

## Conventions

- Webhook handlers answer 409 Conflict for an event about a record we don't have, such as an unknown order, unless the provider is known to handle that status differently.

There is nothing to install, build or test here: the code is a stand-in and doesn't run on its own. Work out what it does by reading it.

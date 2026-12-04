# BOOM gift card performance report (ROLLER e-vouchers and GiftPro gift cards)

The website at https://bbbe-voucherreporting.netlify.app/ is published from this repository.
Any change pushed to the `main` branch goes live on Netlify automatically within a minute or two.

## What lives where

- **This repository**: the small shell page (`index.html`), the BOOM fonts and the logo.
- **Supabase** (project `ndnrqkysxirtcdjckpzh`): the report's design and code (`ops.ticker_app`, app `ev-report`)
  and all the figures (`ev-report-feed`, which also serves the GiftPro in-venue gift card competition and GiftPro sales). Changes made there go live without touching this repository.

The figures are only shown after the team passcode is entered. Nothing in this repository contains
customer data, passcodes or API keys, and it must stay that way.

## Rolling back

Every deploy is kept in Netlify (Deploys tab). Pick an earlier one and choose "Publish deploy" to go back.

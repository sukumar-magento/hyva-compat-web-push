# Mage2Expert Web Push Notifications – Hyvä Compatibility

Makes [Mage2Expert Web Push Notifications](https://magentoexpert.co.in/extensions/web-push.html) work on stores that use the
[Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: Firebase setup, the service worker, subscribers,
templates, campaigns, order and review triggers and admin settings. This module only replaces the
storefront opt-in script, which the base module loads through RequireJS, with a small vanilla script.

Without it, the "Enable Push Notifications?" prompt never appears on Hyvä, so shoppers cannot subscribe.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Web Push Notifications](https://magentoexpert.co.in/extensions/web-push.html) (`mage2expert/module-web-push`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`
- HTTPS storefront (browsers only allow push notifications on secure sites)

## Installation

```bash
composer require mage2expert/hyva-compat-web-push
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Web Push Notifications**:

- The opt-in prompt with your title, message and button labels, after the configured delay, for guests
  (when enabled) and customers
- Allow: asks the browser for permission, registers the base module's service worker, gets the Firebase
  token and saves the subscriber
- Disallow: the prompt stays hidden for 7 days; shoppers who already subscribed get their token refreshed
  silently
- Notifications received while the tab is open are shown too
- Content Security Policy entries for the Firebase hosts, for Hyvä's strict CSP mode

## How it works

On Hyvä themes the base module's opt-in template is replaced by a version that reads the same
configuration and runs a vanilla script. The Firebase SDK is loaded with plain script tags (Hyvä has no
RequireJS), so no `eval` is needed. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com

---
title: Non-unique hostnames
category: script-settings
permalink: /non-unique-hostnames
created_at: 2022-07-26
last_modified_at: 2023-02-28
---

Suppose you redirect your visitors to a payment provider, and after they complete the payment, they return to your website. Because of the nature of not tracking visitors in Simple Analytics, we count their return as a new visit. To prevent this from happening, you can specify the hostname of that payment provider to tell us that a pageview coming from it does not start a new visit.

You can specify a list of hostnames (without `https://`) in the `data-non-unique-hostnames` setting of our embed script:

```html
<script
  data-non-unique-hostnames="checkout.stripe.com"
  src="https://scripts.simpleanalyticscdn.com/latest.js"
></script>
```

In the above example, a pageview with `checkout.stripe.com` as referrer does not start a new visit.

## Multiple non-unique hostnames

You can separate hostnames with a comma. For example:

```html
<script
  data-non-unique-hostnames="checkout.stripe.com,checkout.adyen.com,checkout.mollie.com"
  src="https://scripts.simpleanalyticscdn.com/latest.js"
></script>
```

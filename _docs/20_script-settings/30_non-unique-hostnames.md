---
title: Unwanted referrers
category: script-settings
permalink: /unwanted-referrers
redirect_from:
  - /non-unique-hostnames
created_at: 2022-07-26
last_modified_at: 2023-02-28
---

Suppose you redirect your visitors to a payment provider, and after they complete the payment, they return to your website. Because of the nature of not tracking visitors in Simple Analytics, we count their return as a new visit. To prevent this from happening, you can specify the hostname of that payment provider to tell us that a pageview coming from it does not start a new visit. Other analytics tools call this unwanted referrals or referral exclusion.

You can specify a list of hostnames in the `data-non-unique-hostnames` setting of our embed script. Leave out `https://` and a first part like `www.`, `www2.`, `m.` or `l.`, because we remove those from referrers. For `https://m.example.com`, add `example.com`:

```html
<script
  data-non-unique-hostnames="checkout.stripe.com"
  src="https://scripts.simpleanalyticscdn.com/latest.js"
></script>
```

In the above example, a pageview with `checkout.stripe.com` as referrer does not start a new visit. We still store the referrer of that pageview, so `checkout.stripe.com` stays visible in your referrers.

## Your own hostnames

You don't need this setting for pages on the same hostname: a pageview with your own hostname as referrer does not start a new visit. A pageview that comes from another hostname of yours, like `shop.example.com` when your website is `example.com`, does start a new visit. Add that hostname to the list if both belong to the same visit.

## Multiple hostnames {#multiple-non-unique-hostnames}

You can separate hostnames with a comma. For example:

```html
<script
  data-non-unique-hostnames="checkout.stripe.com,checkout.adyen.com,checkout.mollie.com"
  src="https://scripts.simpleanalyticscdn.com/latest.js"
></script>
```

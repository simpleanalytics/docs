---
title: Allow query parameters
category: script-settings
permalink: /allow-params
created_at: 2022-07-26
last_modified_at: 2026-11-13
---

By default, we collect all UTM parameters (with and without the `utm_` prefix) and the `ref` (which is short for `utm_source`) parameter:

- `utm_source` / `source` / `ref`
- `utm_medium` / `medium`
- `utm_campaign` / `campaign`
- `utm_content` / `content`
- `utm_term` / `term`

> If you use [strict UTMs](/strict-utms), you can only use the query parameters that start with `utm_`.

We don't store the values of the other query parameters. From script version 12, we do collect their names. But some customers have non-personal data in their query parameters—for example, `product-id` or `article-slug`. We allow collecting those parameters as long as they are specified via our script settings.

If you want to capture `product-id` and `article-slug` from your website's URLs, you can specify the following `data-allow-params`-setting:

```html
<script
  data-allow-params="product-id,article-slug"
  src="https://scripts.simpleanalyticscdn.com/latest.js"
></script>
```

From script version 12, parameter names in `data-allow-params` are case-insensitive, so `product-id` also allows `Product-ID`. In older versions they are case-sensitive.

Read more on [how to use query parameters](/how-to-use-query-parameters) on your website.

---
title: Metrics
category: general
permalink: /what-we-collect
hidden: true
excerpt: "Simple Analytics only collects privacy-insensitive data. Here is a list of what we do and don’t collect from your visitors."
last_modified_at: 2026-10-29
---

Not collecting any information would be silly and unrealistic for an analytics tool. We do collect information that is necessary to show you _simple_ analytics, but unlike other analytics tools, we don't collect more than absolutely necessary. Here is a list of what we **do and don't** collect from your visitors.

> [Visit our importance overview](/data-points) for a detailed list of the data we collect

### Cookies

> We **do NOT set** any cookies (or use similar technologies)

<img loading="lazy" src="https://assets.simpleanalytics.com/images/drawings/cookie.png" style="float: right; margin-left: 1rem; transform: rotate(260deg); width: 150px;">

We care a great deal about the privacy of your visitors. Cookies are something that can track visitors across multiple pages or even multiple websites. For us this is a hard no. This goes for all similar technologies like (but not limited to) [local storage](https://en.wikipedia.org/wiki/Web_storage#Local_and_session_storage), [session cookies](https://en.wikipedia.org/wiki/HTTP_cookie#Session_cookie), [fingerprinting](<https://en.wikipedia.org/wiki/Fingerprint_(computing)>), and IP address hashing.

### IP addresses

> We **do NOT collect or store** IP addresses

We drop the IP address from every single request. Period. We don't save or collect them. We don't hash them with cryptography.

<blockquote class="note">
  <p markdown="1">Update: Nov 21, 2019. Just to be completely transparent: we found IPs in our logs when requests on our server were failing. We fixed this by filtering all log messages and replacing IPs with zeros using [mmanon](https://www.rsyslog.com/doc/v8-stable/configuration/modules/mmanon.html). From now on, all IPs (like `1.1.1.1` or `2606:4700:4700::1111`) will become `0.0.0.0` or `0:0:0:0:0:0:0:0` before they enter our logs.</p>
</blockquote>

### Visits and entrances {#unique-views}

> We **do collect and store** whether a pageview starts a visit

<img loading="lazy" src="https://assets.simpleanalytics.com/images/drawings/chart.png" style="float: right; margin-left: 1rem; width: 150px;">

Our way of counting visits is quite unique itself. Most services use cookies or IP addresses to see if a visitor has visited the website in the past, except we don't use cookies or IP addresses at all. In the UK, for example, websites can't use IP addresses (even hashed) without an active opt-in from each user. This is why Simple Analytics is compatible with all existing privacy laws, including GDPR. You don't need an opt-in for our service.

We detect the start of a visit based on the hostname of the _referrer_ of the page. When a user comes from one domain to another, their browser shares the previous domain with the next. If the current page's domain is the same as the one in the _referrer_, we know the pageview belongs to a visit that already started. The pageview that starts a visit is called an entrance.

[Read more](/explained/visits-and-entrances) on how we count visits.

### Timestamps

> We **do collect and store** timestamps

We use timestamps to generate the graphs you see on your dashboard, which allows you to analyze changes in your website's performance over various lengths of time.

### User agents

> We **do collect and store** user agents anonymized

We detect and exclude bots and spiders, mostly based on the visitor's User Agent. [Read how we detect bots](/bots#how-we-detect-bots-on-your-website). We **don't** use User Agents for fingerprinting, only for counting **operating systems, device types, and browsers** in your dashboard. We allow customers to download these counts alongside the User Agent string itself. We do anonymize the User Agent string. For example, when it has a very detailed version number we truncate it from `Chrome/78.0.3904.108` into `Chrome/78.0.0.0`.

Browsers or devices identify themselves to websites. They give themselves some kind of name. For example, a user agent can look like this ([wiki][1]):

```
Mozilla/5.0 (iPad; U; CPU OS 3_2_1) AppleWebKit/531.21.10 (KHTML, like Gecko) Mobile/7B40598
```

It's not needed, privacy-wise, but we replace long numbers with zeros. After cleanup, it looks like this:

```
Mozilla/5.0 (iPad; U; CPU OS 3_2_0) AppleWebKit/531.21.0 (KHTML, like Gecko) Mobile/7B40000
```

In some browsers we collect browser name and operating system name without the user agent but via the [user agent client hints](https://wicg.github.io/ua-client-hints/).


<details>
  <summary>Technical explanation of anonymize function</summary>
  <div markdown="1">

We drop certain information from the User Agent. Below is the function we use to anonymize the User Agent. Facebook for example sends way more information than just the normal User Agent. We drop all FB related information from the string. The same goes for `V1_AND_...`.

```js
const truncate = (number) =>
  (number + "").slice(0, 5) + (number + "").slice(5).replace(/[0-9]/g, "0");

const anonymizeAgent = (ua) =>
  ua
    .replace(/( \[FB(.*))$/g, "")
    .replace(/( V1_AND_(.*))$/g, "")
    .replace(/([0-9]{5})([0-9]+)/g, (full, first, second) => {
      return `${truncate(first)}${second.replace(/[0-9]/g, "0")}`;
    })
    .replace(/([0-9]+)\.([0-9]+)(\.[0-9]+){1,9}/g, (full, first, second) => {
      return `${truncate(first)}.${truncate(second)}${".0".repeat(
        (full.match(/\./g) || []).length - 1
      )}`;
    });
```

</div>
</details>

<blockquote class="note">
  <p>Update: Jan 14, 2019. Previously, we didn't store the User Agents, but now we save failed requests to our logs, so we added this as a clarification to the paragraph above.</p>
</blockquote>

<blockquote class="note">
  <p>Update: July 1, 2020. We now store User Agents anonymized. We drop possible identifiers from the User Agents.</p>
</blockquote>

### Country

> We **collect** and **store** country of visitor

In contrast with most services that collect countries based on IP address, we collect them based on the visitors time zone. This way we don't have to touch their IP address and still are able to define their country. Every country has their own time zone and modern devices automatically update the time zone when the device travels. The time zone is limited to a country, so we can't get data about a city or region within a country. [Test this for yourself](https://www.simpleanalytics.com/tools/timezone).

### Language

> We **collect** and **store** the language of the visitor

Devices are set to a certain language. We collect the language of the device being used by a visitor. We don't show this in our dashboard, but advanced users can get this data out of our [APIs](/api). Some languages have a different region. For example English is used in the US and in the UK. We also store the region of the language.

### IDs

The first ID, data point ID, is a technical ID. When a visitor lands on a page, we send a request to our server. When we measure [time on page](/explained/time-on-page) we need to send a request at the end of a pageview. To link those two requests together we match them with an ID. The data point ID. If time on page is not relevant, we can drop this ID.

The second ID, page ID, is used to link multiple events (if a customer collects them) together. Let's say you have 2 events on the same page, you can then combine them together. This is not used by most customers. This page ID will be reset after every page.

The third ID, page-load ID, is a random in-memory ID used to link events and pageviews sent during one actual page load. On a SPA (Single Page Application), History API route changes do not reload the document, so consecutive virtual pages share the same page-load ID. Reloading, navigating to a new document, or closing the page ends the page load. On a website without SPA or History API navigation, every page gets a new page-load ID.

We previously called this value a session ID. That name can suggest a conventional analytics session that continues across page loads, while this ID does not. Its field is still named `session_id` in exports and APIs, and the [ignore metrics](/ignore-metrics) setting still uses `session`.

None of these IDs are linked to a person or personal data, and none are stored on the device. Reloading the page resets all of them.

### URLs

> We **partially collect** and **partially store** URLs

Too much information in the URL can be confusing and can make your stats messy. We only collect and store the first part of the URL. If an URL looks like this `https://example.com/index.html?search=keyword#top` we will only store `https://example.com/index.html`, also known as the protocol (`https`), hostname (`example.com`), and pathname (`/index.html`). From script version 12, we also collect the names of query parameters that have a value, like `search`. We don't collect their values, except for [UTM codes](#utm-parameters) and [allowed parameters](/allow-params). Read more on [using query parameters](/how-to-use-query-parameters).

### Referrers

> We **do collect** and **partially store** referrers

Referrers answer the question _"Where did this visitor come from?"_. We have two ways of checking the source of a user visiting your website.

In most cases, browsers send the URL of the previous website as a referrer. We store the referrer the same as URLs (see above). You can find a list of the most popular referrers in your analytics dashboard.

Secondly we check the source of the customer with the UTM-parameters.

### UTM-parameters

> We **do collect** and **store** UTM-codes 

UTM codes are bits of text you can add to a link that tell Simple Analytics (as well as other analytics tools) a little bit more information about each link. Here's a sample of what one looks like:

```
https://example.com/landing-page?utm_source=company-x&utm_medium=newsletter&utm_campaign=march
```

[Read the UTM guide](https://buffer.com/library/utm-guide/) at Buffer.

We track these UTM codes:

- `utm_source` (e.g.: `duckduckgo.com`)
- `utm_medium` (e.g.: `search`)
- `utm_campaign` (e.g.: `get_customers_02`)
- `utm_content` (e.g.: `sidebar`)
- `utm_term` (e.g.: `shoes`, don't use it for personal data like search terms that visitors typed themselves)

Website owners can add a query parameter to links to their website, like `ref=...`, `source=...` or `utm_source=...`. These are all saved as the `utm_source`. Read more on [using query parameters](/how-to-use-query-parameters).

<blockquote class="note">
  <p>Added: July 20, 2020. We now store all UTM-parameters and not just the <code>utm_source</code>. UTM-parameters are not privacy invasive as they are being used for groups of visitors and not for individuals.</p>
</blockquote>

### Device dimensions

> We **do collect and store** device dimensions

Collecting the dimensions of a user's browser window (`innerWidth` and `innerHeight` as viewport) and device dimensions (`screen.width` and `screen.height`) allows us to show you the most popular screen sizes. This is useful for making sure your website works great on all screens: phones, tablets, desktops, etc.

<blockquote class="note">
  <p>Updated: July 20, 2020. Previously, we didn't store the device dimensions, but we think they are useful for certain accessibility and design tools, so we added this as a clarification to the paragraph above.</p>
</blockquote>

### Time on page

> We **do collect and store** how long a page is being viewed

<img loading="lazy" src="https://assets.simpleanalytics.com/images/drawings/magnifying-glass.png" style="float: right; margin-left: 1rem; width: 150px;">

When a visitor is on a page we collect the amount of seconds a page is viewed. If the page is hidden, we don't count those seconds. [Read this page](/explained/time-on-page) to learn more about how we measure time on page.

### Scroll depth {#scrolled-percentage}

> We **do collect and store** how far a visitor scrolls on the page

When a visitor scrolls on a page we record how far they scrolled. We do store this in a percentage with increments of 5%.

### Script settings

We send some script settings along with the pageview. To identify the embed script and check if the pageview comes from a bot. The script settings include things like `version: script_version_2`, `robot: true`. From script version 12, we also send the URL of the embed script without its query string.

### Do Not Track

> By default we **do NOT collect or store** any data **if a visitor has Do Not Track** enabled

<img loading="lazy" src="https://assets.simpleanalytics.com/images/drawings/cctv.png" style="float: right; margin-left: 2rem; width: 150px;">

The <a href="https://en.wikipedia.org/wiki/Do_Not_Track">Do Not Track</a> browser setting asks a web application to disable either its own tracking or third-party tracking of an individual user. <a href="https://simpleanalytics.com/no-tracking">We never track</a> your users anyway, but by default we also ignore visits with Do Not Track enabled and do not add them to your dashboard. Read more on [how to disable](/dnt) this behavior.

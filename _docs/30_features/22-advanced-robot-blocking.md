---
title: Advanced bot blocking
menu: Bot blocking
category: features
permalink: /bot-blocking
redirect_from:
  - /robot-blocking
last_modified_at: 2026-10-17
---

By default, we block bots based on their user agent and some traces they leave in the browser. For most bots, this works great, but some slip through the cracks. We added *advanced bot blocking* to prevent those bots from polluting your data.

It works by having an extensive list of known IPs of data centers (from Udger, Google Cloud, Amazon AWS,  Microsoft Azure). This list does not contain the IPs of your visitors. Before we store a data point, we check if the IP matches this list of IPs of data centers. If it does, we tag the data point as being from a bot. We never store (not even a hashed version of) the IPs of your visitors.

The advanced bot blocking setting works for all websites in your account.

> You need a plan that includes advanced bot blocking. See our [pricing page](https://www.simpleanalytics.com/pricing).

Here is how it looks in your account settings when it's enabled:

<img class="border" src="/images/advanced-robot-blocking.png" alt="Advanced robot blocking in Simple Analytics account settings" />

Go to [your account](https://simpleanalytics.com/account#advanced-robot-blocking) to enable *Advanced bot blocking*.

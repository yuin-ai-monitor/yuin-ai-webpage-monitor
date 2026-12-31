<div align="center">

# Yuin AI Webpage Monitor

**24/7 AI Webpage Monitor & Deep Scraper on Telegram**

Watch any webpage. Get a message only when *your* condition is met — price drops, restocks, documentation or announcement changes — with the ad noise filtered out.

[![Open in Telegram](https://img.shields.io/badge/Telegram-@Yuin_Ai_bot-26A5E4?logo=telegram&logoColor=white)](https://t.me/Yuin_Ai_bot)
![Free trial](https://img.shields.io/badge/7--day%20free%20trial-no%20credit%20card-2ea44f)
![Platform](https://img.shields.io/badge/platform-Telegram-1f6feb)
![Plans](https://img.shields.io/badge/plans-USDT%20(BEP20)%20optional-orange)

</div>

---

## Why another page monitor?

Most monitors (and most RSS/IFTTT tricks) are either **too noisy** or **too dumb**: they kick you a message every time a page's HTML changes — a rotating banner, a "related products" carousel, a cooldown timestamp — until you mute them and stop caring.

Yuin reads the page, understands the text with AI, and **only pings you when your exact condition becomes true**.

| | Classic page monitors | **Yuin AI Webpage Monitor** |
|---|---|---|
| Trigger logic | Raw HTML diff | Semantic condition written in plain English |
| Noise (ads, banners, cart widgets) | Pinged constantly | Filtered out |
| Price tracking | Exact number only | "under $200" / "cheaper than last week" |
| Restock | Often missed by scripts or noisy | "back in stock on specific size" |
| Doc / announcement changes | Whole-page diff noise | Only meaningful content changes |
| Where it lives | Another dashboard & account | A chat with a Telegram bot |
| Setup | Extensions, selectors, XPath | One `/watch` command |
| Cost to try | Upsells | **7-day free trial, no credit card** |

---

## What it does

- **AI webpage monitor** — watches any public URL around the clock and checks your condition on every cycle.
- **Deep scraper** — goes past the visible page: reads rendered content and pulls out the part you actually care about.
- **Semantic alerts** — you describe the condition in plain language, the bot judges whether it is met.
- **Noise filter** — ads, promo banners, rotating widgets and unrelated sections are ignored.
- **Telegram delivery** — each alert lands in your chat with the matched snippet and a direct link.
- **Restock & price alerts** — limited stock, size-specific restocks, price drops and "new coupon" cases.
- **Docs & announcements** — changelog entry published, policy updated, new version released.

---

## Quick start

1. Open **[t.me/Yuin_Ai_bot](https://t.me/Yuin_Ai_bot)** in Telegram (mobile, desktop or web).
2. Press **Start**. Your 7-day free trial begins automatically — no credit card needed.
3. Send a `/watch` command for the page you want to monitor.

### `/watch` usage

```text
/watch https://example.com/product/widget | price under $180
```

The first part is the page, after the `|` comes the condition in plain English. The bot confirms the watch and replies with an alert only when that condition is true.

**More examples**

```text
# Price drop
/watch https://shop.example.com/item/42 | alert me when the price is below $99

# Restock — a specific variant only
/watch https://shop.example.com/t-shirt | notify me when size L is back in stock

# Documentation or changelog update
/watch https://docs.example.com/changelog | tell me about any new version entry

# Announcement / policy page
/watch https://example.com/newsroom | ping me when a new announcement is published

# Coupon / discount page
/watch https://example.com/deals | tell me when a new promo code appears
```

The bot replies with a short confirmation, then only messages you when that condition is true. When the trial or a plan is involved, the bot tells you your remaining days inside the chat.

---

## Plans

- **Free 7-day trial** — every new user gets full monitoring for 7 days, no credit card, no sign-up form. Just press Start.
- **Paid plans (optional)** — after the trial you can keep it running with a subscription paid in **USDT on BEP20 (BNB Smart Chain)**. No card required; the bot shows the address and amount when you choose a plan.

Nothing is charged by accident: the trial ends by itself and you are never auto-billed.

---

## Frequently asked questions

**Do I need to install anything?**
No. It is a Telegram bot — any Telegram client works.

**Can it watch pages behind a login?**
Public pages work out of the box. Anything behind a personal login is out of scope.

**Does it spam me?**
No. It is built to send one alert per condition, and only when the condition is true — ad slots, carousels and rotating widgets are filtered out.

**What about pages that change every second (live stock counters, clocks)?**
Describe the condition by what actually matters to you (for example "tell me when the button says Pre-order") instead of relying on the whole page.

**Are payments mandatory?**
No. The trial is free; USDT plans are optional and only for keeping monitors running after day 7.

---

## Contact

- Bot: **[@Yuin_Ai_bot](https://t.me/Yuin_Ai_bot)**
- Developer: Eugene Lee
- Feedback, bugs, feature requests: open an issue in this repository or send them from inside the bot chat.

If you find it useful, a star on this repo or a short note in your Telegram group helps other people discover it.

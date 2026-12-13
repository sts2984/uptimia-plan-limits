# Uptimia Free Plan: What You Actually Get, What Survives the Trial Ending, and When $9 a Month Is the Real Answer (All Four Plans Compared)

The Uptimia free plan is one website monitor and one API monitor, each checked as often as every 5 minutes, with 7 days of readable history, one status page and one user seat. It costs nothing, asks for no card, and runs on the same 171+ checkpoints across 70+ countries as the paid tiers. SSL, domain expiry, page speed, browser transactions, real user monitoring, security scanning and heartbeat checks all sit at zero on Free.

What decides whether Free is enough is day 31. When the 30-day trial expires, Uptimia keeps the oldest monitor in each family running and suspends everything above the Free ceiling. Your monitors are not deleted, but the check intervals get rewritten to Free limits permanently, so an upgrade later restores the monitors and not your original cadence.

> **Quick pick:** one site plus one API endpoint, and 5-minute detection is acceptable → Free at $0. Need certificate or domain expiry warnings → Basic at **$9/month on yearly billing** ($10 monthly). Need 30-second checks, ten seats and escalation policies → Professional at **$39/month yearly** ($45 monthly). 👉 [See the current plan pricing and flip the yearly/monthly toggle](https://uptimia.com/pricing?via=li-dcdd2a)

## All four Uptimia plans at a glance

| Plan | Core allowance | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| **Free** | 1 uptime + 1 API monitor, 5-minute checks, 7-day history, 1 seat, 1 status page | $0 | — | [Start on the free plan](https://uptimia.com/signup?via=li-dcdd2a) |
| **Basic** | 10 uptime checks, 1-minute interval, 1 advanced check, 1 SSL, 10 domains, 90-day history, 1 seat | **$9/mo** yearly · $10/mo monthly | Yearly or monthly | [Check out Basic](https://uptimia.com/pricing?via=li-dcdd2a) |
| **Professional** | 100 uptime checks, 30-second interval, 10 advanced checks, 10 SSL, 100 domains, 10 seats, escalation policies, 12-month history | **$39/mo** yearly · $45/mo monthly | Yearly or monthly | [Check out Professional](https://uptimia.com/pricing?via=li-dcdd2a) |
| **Enterprise** | 1,000 uptime checks, 30-second interval, 100 advanced checks, 100 SSL, 1,000 domains, 100 seats, 24-month history | **$199/mo** yearly · $229/mo monthly | Yearly or monthly | [Check out Enterprise](https://uptimia.com/pricing?via=li-dcdd2a) |

Prices are in USD, billed through Visa, Mastercard, American Express or PayPal. Yearly billing runs $108, $468 and $2,388 a year for the three paid tiers against $120, $540 and $2,748 month to month. Uptimia advertises "up to 13%"; by that arithmetic Basic saves 10% and the two larger tiers about 13%.

The detail that the headline numbers hide:

| Quota | Free | Basic | Professional | Enterprise |
| --- | --- | --- | --- | --- |
| Uptime | 1 | 10 | 100 | 1,000 |
| API | 1 | 1 | 10 | 100 |
| SSL | 0 | 1 | 10 | 100 |
| Domain | 0 | 10 | 100 | 1,000 |
| DNS zones | 0 | 1 | 10 | 100 |
| Blacklist | 0 | 1 | 10 | 100 |
| Heartbeat | 0 | 10 | 100 | 1,000 |
| Server | 0 | 1 | 10 | 100 |
| Advanced checks (speed + transaction, one shared pool) | 0 | 1 | 10 | 100 |
| Security | 0 | 1 | 10 | 100 |
| Real User sites | 0 | 1 | 10 | 100 |
| Team seats | 1 | 1 | 10 | 100 |
| Status pages | 1 | 1 | 10 | 999 |
| Readable history | 7 days | 90 days | 12 months | 24 months |
| SMS credits per month | 0 | 50 | 150 | 500 |

## What the free plan includes, item by item

Two monitor families are open on Free: uptime and API. One monitor each.

An uptime check covers one HTTP endpoint, TCP port, ping, DNS record or mail server, all drawn from the same allowance, so you cannot split the single Free check into "one URL plus one ping". The API monitor watches a JSON or XML response and can assert on status code or body content. Both run on the 5-minute floor.

Alerts reach you by email and by chat: Slack, Telegram, Discord and Microsoft Teams work on every plan, Free included. Text messages are a paid feature, and the Free row for SMS credits is a flat zero. By default a failure has to be confirmed from 3 checkpoints in different regions before anyone gets paged, and you can drop that to 1 if you would rather be woken early and occasionally wrong.

Free also carries one public status page, one team seat and 7 days of queryable history. Everything older than a week is outside the window even though the rows sit in storage.

## The 30-day trial is not the free plan

Every new Uptimia account opens on a 30-day trial ranked as the highest plan the company sells. No card is requested at signup, and no feature is gated inside the trial: status pages, seats, escalation policies, branded reports, branded alert emails and 30-second check intervals are all switched on.

Trial quantities are counted per family and are not a shared pool. You get **500 uptime monitors and 50 of each other monitor type**, 50 team seats, 10 status pages, 30 days of history and **20 SMS credits granted once at signup**. Real User Monitoring runs to 500,000 pageviews a month.

The clock runs 30 days from registration. If day 30 lands on a weekend, on 24–26 December or on 1 January, expiry slides to the next business day, capped at 35 days. The avatar menu and the Plan Usage panel both show the countdown, so there is no guessing about the date.

The sensible way to spend those 30 days is testing the checks you would otherwise pay for: an SSL expiry warning, a page-speed monitor, a Chrome transaction through your checkout. Building a 40-monitor setup you intend to keep on the free tier only produces a long list of suspended monitors on day 31.

Some trial-built features outlive the downgrade. An escalation policy attached to a monitor keeps firing its ladder and stays editable. A branding theme keeps rendering on the reports and alert emails already using it. An availability impact override set on an incident keeps applying to your downtime figures. You just cannot create new ones; the editor returns "Escalation policies are available on the Professional plan and above." Owner-only Security checks are the exception in the other direction: they are validated against your current plan on every scan, so they stop the moment the trial ends and come back only on Professional or higher.

👉 [Open a trial account and run the checks you would otherwise pay for](https://uptimia.com/signup?via=li-dcdd2a)

## What happens at the moment the trial ends

Uptimia scans for expired trials every 10 minutes. One pass does four things: the account moves to Free and the SMS balance goes to zero; every monitor above the Free limit in its family is suspended; the account owner gets an email; and any uptime monitor faster than 5 minutes is rewritten to 5 minutes, with Speed monitors faster than 10 minutes rewritten to 10.

The retention rule is oldest-first. On Free that means the first uptime monitor you created and the first API monitor keep running, and everything else stops. If your oldest uptime monitor happens to be a staging URL you forgot about, that is the one that survives.

**What the downgrade does:**

- Suspends rather than pauses. Stopped monitors carry a Suspended status, keep their configuration, alert recipients, monitoring locations and history, and are simply pulled from the check queue. Nothing is deleted.
- Rewrites intervals permanently. The new value is written into the stored setting. Upgrading lifts the floor but does not restore what you had, so you reopen each monitor and set the frequency again.
- Cuts readable history from 30 days to 7. Days 8 to 30 stay in storage and stop being served; upgrading widens the window immediately and the older days come back with it.
- Leaves seats and status pages alone. They are not disabled, you just cannot add more. A second team member on Free gets "You exceeded the maximum number of users. Please upgrade your plan to create more users."

The notification email lands with the subject "ACTION REQUIRED | Uptimia.com trial ended - subscribe to continue monitoring your websites" and lists every stopped monitor grouped by family, with a "Turn my monitors on" button that opens the plan page. Billing is reachable from the avatar menu under Plans & Billing, and only for the account owner and Accounting/Billing seats. Admins, Editors and Read-only members have no route to it.

On upgrade, suspended monitors come back oldest-first up to the new plan's limit in each family, and anything you paused yourself stays paused.

## The free status page has more limits than the marketing page suggests

The public status page is included on Free, but read the help center before you plan a customer-facing page around it. On Free it always shows the "Powered by Uptimia" link and the footer toggle is locked on. Custom CSS, HTML and JavaScript are not applied. There is no Subscribe button and no subscriber emails. The page stays public while at least one of its monitors is being checked, and returns a **404** when every monitor on it is paused or suspended.

Custom domain and your own logo do work on Free. Password-protected and private status pages do not.

Uptimia's small-business page describes the status page as taking your own CSS, dropping the badge with one toggle and keeping 90 days of history. The plan limits documentation, last updated 16 June 2026, says the badge is locked and custom CSS is ignored on Free, and both the trial documentation and the quota table put Free history at 7 days. When you are deciding what customers will see, trust the help center.

## When $9 a month is the honest answer

The free plan cannot see your certificate. SSL monitoring, domain expiry monitoring, blacklist scanning, page-speed monitoring and transaction monitoring are all at zero, and those are the failure modes that produce the ugliest outages: a lapsed certificate, a domain nobody renewed, a malware flag that reaches your search results before it reaches you.

Basic at **$9/month on yearly billing** ($10 monthly, $108 against $120 a year) adds 10 uptime checks, 1-minute intervals, one advanced check for either a speed monitor or a Chrome transaction, 1 SSL monitor, 10 domain monitors, 1 DNS zone, 1 blacklist monitor, 1 server, 1 Real User site up to 150,000 pageviews, 90 days of history, 50 SMS credits a month and a single seat. The SSL and domain warning window is a slider from 1 to 90 days ahead, starting at 7.

What Basic does not include: escalation policies and branded reports or alert emails. Those start at Professional. If you are a one-person shop watching a shop site and an API, that gap costs you nothing. If a client-facing report with your logo is the deliverable, it does.

👉 [Compare Basic at $9/month with the higher tiers](https://uptimia.com/pricing?via=li-dcdd2a)

## Two things that trip people up

**Confirm the email address before you trust the alerts.** A November 2026 review on getcostiq describes a trial account where the address was never verified; the monitor page carried a banner saying notifications were paused until the address was confirmed, and the account logged three outages totalling 15 minutes with no alert sent for any of them. The same review noted that one monitor page reported 96.79% availability while the incident page showed 95.91%, with no window labelled on either figure. Uptimia's own documentation does not spell out the verification gate, so treat it as a reviewer's observation rather than a documented rule. Either way, confirming the address and firing a test alert takes two minutes and removes the question.

**Reset your intervals after upgrading.** The expiry rewrite is a stored value, not a display setting. Upgrading lifts the minimum but leaves every monitor at 5 minutes until you edit it. One more quirk: a Speed monitor set below 60 seconds on Professional or Enterprise resets to 60 the next time the subscription renews or changes plan. That is why the plan comparison table lists 1-minute speed even on tiers that allow 30 seconds for uptime checks.

## How the free allowance compares with other tools

Uptimia's two monitors are the smallest standing free allowance among the tools usually named in the same breath. HetrixTools gives 15 monitors for nothing. Hyperping gives 20 and includes a status page. Better Stack's free allowance is larger than Uptimia's.

What the two Uptimia monitors buy that the count does not show: the same probe network as the Enterprise tier, three-region confirmation before an alert, a public status page, and email plus four chat integrations on the free tier. If you want maximum free check count, the others win. If you want one site and one API watched from the same 171+ checkpoints that page a thousand-monitor customer, Free does that.

## FAQ

**Does the free plan need a credit card?**
No. Signup takes no payment details, and the plan is described as free forever.

**How many monitors do I get on the free plan?**
One uptime monitor and one API monitor. Not two uptime monitors, and not two of each.

**Are my monitors deleted when the trial ends?**
No. They are suspended, with configuration, alert recipients and history intact. They come back oldest-first when you upgrade.

**Can I get 30-second checks on a paid plan below Professional?**
No. Basic tops out at 1-minute intervals. Thirty-second checks start at Professional, and the same tier restriction applies to escalation policies and full branding.

**How much does yearly billing actually save?**
Basic $108 against $120 (10%), Professional $468 against $540 (about 13%), Enterprise $2,388 against $2,748 (about 13%). Uptimia's own wording is "up to 13%".

## Which plan to pick

One site, one API, 5-minute detection is acceptable, and email or Slack is where you live → **Free**. It costs nothing and the two monitors are permanent.

You want certificate and domain expiry warnings, blacklist scanning or speed data, and one site is enough → **Basic at $9/month yearly**. That is $108 a year for the checks the free plan cannot perform at all.

You need 30-second detection on a noisy endpoint, more than one person in the account, escalation policies, or branded client reports → **Professional at $39/month yearly**. Ten seats and 100 checks is the tier where an agency or a small product team stops improvising.

Before you commit to either, open the account, confirm the email address, send yourself a test alert, and check the trial countdown so day 31 does not surprise you.

👉 [Pick your plan and billing cycle on the Uptimia pricing page](https://uptimia.com/pricing?via=li-dcdd2a)

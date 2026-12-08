# Trucking Email Playbook v8: two sequences, property and workflow spec

**Status:** draft. Nothing here is compliance approved. Nothing is loaded in HubSpot.
**This file is the single source of truth.** Export the PDF from it. Do not edit the PDF.
**What is not in this file on purpose:** pool sizes, alert counts and dates. Those live in a HubSpot dashboard, so this file does not go stale.

---

## 1. Scope

| Code | Group | Status |
|---|---|---|
| R | Renewal, 1 to 5 trucks, any insurer | Launch first |
| NA | New applicant, authority pending | Launch with R |
| Y2 | Year two | Parked until 100 sends of R and NA are measured |
| NG | Just granted | Parked, same rule |
| SN | Suspension notice | Off. No email for forced moves. Never say why a notice was filed |

R replaces v7's R1, R2 and PG. Fleet size and insurer are tags (section 4), not separate sequences. If reply rates differ by tag after 100 sends, split then, not before.

A contact is in one sequence at a time. If both fit, NA wins.

## 2. Rules (the whole playbook, short)

- Timing beats copy. No trigger, no email.
- Give something useful, ask for a one-word reply. Never ask for a meeting first.
- 3 or 4 sentences, under 80 words, trucking words. Checklist emails may carry a list of up to 5 lines.
- One line about you, never first: "I'm on R&R's trucking-only team in Waukesha."
- Subjects: 2 to 4 words, no numbers, no fake "Re:".
- Plain text, no links, no images. Business days only, 6 to 8 AM their time.
- Batches of 25 at a time. One contact per company enrolled at once.
- Count replies, positive replies and quote requests. Ignore opens.
- Answer replies inside an hour. Send what you promised the same day.
- Never promise coverage, price or savings. Never say "cheaper" or "save." Never say why a filing changed.
- Every token has a fallback. Never type braces by hand. Use Insert > Contact > field.

## 3. Sequences

Tokens: First name (fallback "there"), Contact > Company name (fallback "your company" in the body, "your" in a subject).
Steps marked "reply" are threaded replies to the step before. Any reply stops that contact's sequence.
Signature is HubSpot's default: name, title, phone, street address, and: Reply "no thanks" and I won't follow up.

### R: Renewal (renewal 90 to 120 days out)

| Step | Business day | Type |
|---|---|---|
| R1 | 1 | new email |
| R2 | 4 | reply |
| R3 | 9 | new email |
| R4 | 14 | reply |
| R5 | 21 | new email |

**R1.** Subject: [Company] renewal

Hi [First name],

Looks like [Company]'s renewal is coming up in the next few months. With a small fleet, a gap in coverage can park the whole business, so about 90 days out is the time to look.

I'm on R&R's trucking-only team in Waukesha. I can put together a report card from your FMCSA record that shows what an underwriter sees first.

Want it?

**R2.** Reply in thread

[First name], one tip whether we ever work together or not.

Underwriters can see the same inspections you can, going back 24 months. If one was recorded wrong, you can challenge it through DataQs at no cost.

Reply "card" and I'll send [Company]'s record with anything worth a second look marked.

**R3.** Subject: renewal checklist

Hi [First name],

Here's what usually gets asked for at renewal:

1. MVRs for you and any drivers
2. Loss runs, 3 to 5 years if you have them
3. Driver list with hire dates
4. Truck and trailer VINs and values
5. Any dash cam or ELD safety data

Loss runs can take a couple weeks, so ask now.

Want a hand pulling it together?

**R4.** Reply in thread

[First name], if it's easier than a call:

Reply with your dec pages and I'll send back a plain-English summary of what's listed and what to ask about before you renew.

Yours to keep either way. Want to send them?

**R5.** Subject: [Company] renewal

[First name], I'll leave it here.

Keep my email. If your renewal lands and something looks off, or a broker or shipper asks for something your COI doesn't show, reply here.

Glad to give a second opinion.

Removed from v7: the W-2 vs 1099 workers' comp email (R2-4) and the contract check (PG-3). Both touch coverage or classification questions and need compliance before they return.

### NA: New applicant (authority pending, no insurance filed)

Enroll the same day the applicant shows in the Register.

| Step | Business day | Type |
|---|---|---|
| NA1 | 1 | new email |
| NA2 | 2 | reply |
| NA3 | 5 | new email |
| NA4 | 10 | reply |
| NA5 | 15 | new email |

**NA1.** Subject: [Company] authority

Hi [First name],

Congrats on filing for your authority. FMCSA expects your insurance filing and BOC-3 on record soon after your application shows in the Register, and an application can be dismissed if they don't arrive. Don't wait.

I'm on R&R's trucking-only team in Waukesha. I have a one-page startup kit covering the filing and what new carriers often miss.

Want it?

Hold: the exact deadline wording needs compliance sign-off (see the facts box). If it is not confirmed, cut the second sentence down to "Don't wait on the insurance filing and BOC-3."

**NA2.** Reply in thread

[First name], one more thing.

Make sure your name, address, trucks and drivers match on your FMCSA application and your insurance application. Mismatches can slow a quote down.

Reply "check" and I'll look at [Company]'s record and tell you what I see.

**NA3.** Subject: startup checklist

Hi [First name],

Before your first load, check these:

1. Insurance filing and BOC-3
2. UCR, plus IRP and IFTA if they apply
3. Form 2290 at 55,000 lbs or more
4. Drug testing and Clearinghouse for CDL drivers
5. ELD and driver files, if required

Want me to look at where you stand?

**NA4.** Reply in thread

[First name], heads up for after you're running.

New interstate carriers get a safety audit, usually in the first year. Some things fail it automatically, like no drug testing program, a driver without a valid CDL, or no required insurance.

Want the list to check against?

**NA5.** Subject: [Company] authority

[First name], I'll leave it here.

If you get stuck on the filing, a quote, or a COI a broker is asking for, reply to this email.

Removed from v7: "I work with new carriers every week" (unsupported).

### What you give away (must exist before launch)

| Name | Used in | Who it goes to |
|---|---|---|
| Fleet Report Card | R2, R replies | Anyone who replies "card" |
| Renewal Ready Checklist | R3 | Renewal fleets |
| Plain-English Dec Page Review | R4 | Anyone who replies |
| New Authority Startup Kit (one page) | NA1 | New applicants |
| Safety Audit List | NA4 | New applicants |

Same freebies for everyone, never tied to buying. Compliance must OK this (Wisconsin inducement rule question).

## 4. HubSpot contact properties

Create under a property group named "Trucking outreach". Internal names start with `trk_`. Check whether a renewal season property already exists before creating a duplicate.

| Label | Internal name | Type | Values or notes |
|---|---|---|---|
| DOT number | trk_dot | Single-line text | From FMCSA data |
| MC number | trk_mc | Single-line text | |
| Power units | trk_units | Number | Eligible range 1 to 5 |
| Current insurer | trk_insurer | Dropdown | Acuity, GEICO, Northland, West Bend, Western National, Sentry, Progressive, Other, Unknown. A tag only, never named in copy |
| Renewal date (estimated) | trk_renewal | Date | Inferred from filing history. Never put a month in copy |
| Authority application date | trk_applied | Date | NA trigger |
| Authority granted date | trk_granted | Date | Y2 and NG later |
| Authority status | trk_auth_status | Dropdown | Pending, Active |
| Mid-term refile flag | trk_midterm | Single checkbox | True means skip R |
| Hazmat flag | trk_hazmat | Single checkbox | True means exclude |
| Excluded cargo | trk_excl_cargo | Single checkbox | Household goods, passenger, garbage, auto/towaway, chemical or liquid. Set at import |
| Safety rating | trk_rating | Dropdown | Satisfactory, Conditional, Unsatisfactory, None |
| Email status | trk_email_status | Dropdown | Verified, Invalid, Unverified |
| Suppress | trk_suppress | Single checkbox | True means never enroll. Set on opt-out, "no thanks", hard bounce |
| Batch approved | trk_approved | Single checkbox | You tick this for the day's 25. The workflow only enrolls ticked contacts |
| Sequence code | trk_seq | Dropdown | R, NA. Set by the workflow, used for reporting |
| Outcome | trk_outcome | Dropdown | In sequence, No reply, Replied, Positive, Quote requested, Bound, Lost, No thanks |
| Import batch | trk_batch | Single-line text | File name and date, for tracing bad data |

Companies: use Contact > Company name. The import put company names on the contact, not on company records.

## 5. HubSpot workflows

Each workflow is built once and then runs. Names: `TRK W1 Enroll R`, and so on.

**W1 Enroll R**
- Trigger (contact): trk_approved is checked AND trk_renewal is between 90 and 120 days from now.
- Also require: trk_units 1 to 5, trk_email_status = Verified, trk_suppress not checked, trk_midterm not checked, trk_hazmat not checked, trk_excl_cargo not checked, trk_rating not Unsatisfactory or Conditional, lifecycle stage not Customer, open deals = 0, not currently in a sequence, trk_seq not NA.
- Actions: set trk_seq = R, set trk_outcome = In sequence, enroll in sequence R.
- Why the approval tick: it caps the day at 25 and gives you a bounce check before volume. Remove the gate only after 100 sends with bounces under 1%.
- One contact per company: when you tick trk_approved, tick one contact per company. Do not rely on a company-wide stop (see open items).

**W2 Enroll NA**
- Trigger: trk_approved is checked AND trk_auth_status = Pending AND trk_applied is in the last 3 days.
- Same exclusions as W1 where they apply (email status, suppress, hazmat, excluded cargo).
- Actions: set trk_seq = NA, trk_outcome = In sequence, enroll in sequence NA.
- Feed: a daily import of new applicants. Manual CSV at first. If it is worth automating, this is the one script worth building.

**W3 On reply**
- Trigger: contact replied to a sequence email.
- Actions: set trk_outcome = Replied, create a task for the owner "Answer in 1 hour, send what was promised same day", send an internal notification.
- You then move trk_outcome by hand to Positive, Quote requested, Bound or Lost. That is what the dashboard reads.

**W4 Suppress**
- Trigger: trk_outcome = No thanks, OR unsubscribed, OR hard bounced.
- Actions: check trk_suppress, set trk_email_status = Invalid on a bounce, unenroll from all sequences.

**W5 Sequence finished, no reply**
- Trigger: sequence finished with no reply.
- Actions: set trk_outcome = No reply. Come back next renewal at 120 days.
- Open item: how trk_renewal rolls forward a year. Either the admin builds a date calculation, or the list is refreshed by a yearly import in January. Decide before launch. Do not promise "back next year" in any email.

Parked workflows (copy exists in v7, build after the 100-send check): Y2 (trk_granted 18 to 24 months ago, clean record) and NG (authority just went active, policy bound).

## 6. Dashboard (replaces all counts in the document)

One HubSpot dashboard filtered by trk_seq, grouped by trk_insurer and trk_units: enrolled, replies, positive replies, quote requests, binds, bounces, opt-outs, replies by sequence step.

| Watch | Bad | Good | If bad, fix |
|---|---|---|---|
| Reply rate | under 4% | 6%+ | The trigger, then R1 or NA1 |
| Positive replies | under 2% | 3%+ | The offer |
| Quote requests | under 1% | 2%+ | Your reply speed |
| Bounces | over 2% | under 1% | Stop. Re-verify the list |

The thresholds are lower than v7's 5% bad and 8% good. The one independent benchmark found was about 4.5% for cold email overall, and the 8% figure was vendor data. These are estimates. Reset them to your own rates after 100 sends.

Decision rule: after about 100 sends, fix the single weakest step, in this order: list, offer, subject, first sentence, send time. Change one thing at a time. If four tests lose in a row, move on.

## 7. After they reply

Send by hand, the only email with a link: "[First name], here's [Company]'s report card: [link or PDF]. Three things stood out: [1], [2], [3]. [One line on what an underwriter will make of it.] When does the policy renew, and who are you with now?"

| They say | You say | Never say |
|---|---|---|
| "Send it" | Send it today. Ask renewal date and carrier | A price |
| "How'd you get my info?" | "Your DOT record is public on FMCSA. I'm not with your insurer, I just work trucking accounts." | Anything vague |
| "I have an agent" | "Good. Did they explain why the last renewal moved? If not, I'll give it a second look." | "Your agent only quotes one company" |
| "I just renewed" | "Don't change anything mid-term. Can I check back 120 days before next year's?" | Cancel and rewrite |
| "Just send a quote" | "Happy to. Send dec pages and loss runs and I'll tell you what else I need." | A number |
| "Cheaper elsewhere" | "Could be. I'd compare limits, deductibles and cargo line by line. Then you decide." | "We'll beat it" |
| "How much?" | "Depends on drivers, record, radius and what you haul. Send those over." | Any estimate |
| "Not now" | "No problem. When does it renew?" Set the date | Pressure |
| "No thanks" | Nothing. Set trk_outcome = No thanks | Another email |

Pick up the phone only after they reply, and only if they give a number or say call.

## 8. Facts box (the only place dated facts live)

Check each against the primary source. Review quarterly. If a fact changes, change it here and in the template that uses it, nowhere else.

| Fact | Used in | Status | Owner |
|---|---|---|---|
| Insurance filing and BOC-3 deadline after the application posts, and the dismissal rule | NA1 | Not confirmed. v7 notes FMCSA allows more time before dismissal. Compliance to confirm the wording | Compliance |
| Form 2290 applies at 55,000 lbs or more | NA3 | Checked against secondary sources only | Compliance |
| Inspections visible to underwriters go back 24 months | R2 | Not confirmed with an underwriter | Great West or small fleet market |
| DataQs challenge is free | R2 | Not rechecked | You |
| New Entrant Safety Audit in the first year, with automatic fail items | NA4 | Not rechecked | Compliance |

Underwriter questions still open: which groups they will look at, especially 1 truck and brand new authority.

## 9. Before anything sends

Compliance
- How to label a plain-text email as an ad (CAN-SPAM).
- Are the free report card, checklist and dec page review OK under Wisconsin's inducement rule?
- Does cold email count as insurance advertising? What records are kept?
- Any limit on naming a prospect's insurer or inspections?
- Phone and voicemail rules, before any call or ringless voicemail.

HubSpot admin
- Do sequences to FMCSA or ZoomInfo contacts break HubSpot's anti-spam policy? **Ask this first. If the answer is no, this whole plan needs a different sending method.**
- Can email tracking be turned off?
- Can a workflow stop other contacts at the same company on a reply? If not, the one-contact-per-company rule stands.
- Create the properties in section 4 and the five workflows in section 5.

IT
- SPF, DKIM and DMARC on R&R's domain.
- Microsoft outbound limits before passing 25 emails a day.

## 10. Launch

| By | Task |
|---|---|
| Dec 12 | HubSpot admin and compliance questions out. Ask Great West about appetite |
| Dec 19 | Properties and workflows built. Test-send to your phone with a real prospect and a fallback test contact |
| Jan 5 | First batch: 25 renewal contacts with April and May renewals |
| Feb 6 | 30-day check. Fix the weakest step only |
| Apr 14 | Day 100: keep, fix or drop |

Every day, 45 minutes: answer overnight replies, send requested report cards, tick today's 25, add new authorities to NA, log positive replies as deals, set "no thanks".
Every Friday, 20 minutes: bounce rate, opt-outs, replies by step, quote requests. Pause any batch over 2% bounces.

## 11. How this stays out of your way

1. Edit this file only after 100 sends of data, one change at a time.
2. Numbers and dates stay out. The dashboard owns them.
3. Lists come from properties and workflows, not from CSVs in a project folder.
4. Facts are reviewed once a quarter in section 8.
5. Add Y2 or NG only after R and NA have a measured baseline.

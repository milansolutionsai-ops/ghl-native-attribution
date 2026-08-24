# Keeping GoHighLevel's native attribution on custom-built pages

**The problem:** GoHighLevel only attaches native attribution to contacts its own tracking script creates. Build your landing pages in React instead of GHL's builder and every lead arrives with `attributionSource: null`, permanently, with no way to backfill it and nothing to tell you it happened.

This documents a working solution. No code here, the implementation is in a private production repo, but the mechanism, the constraints and the six approaches that don't work are all below. As far as I can tell this isn't documented anywhere else.

---

## Why it happens

GHL's external tracking script creates and attributes a contact only on a **real, top-level, native `<form>` submit that follows its rules**. The rule that breaks everything: **no JavaScript may be bound to the form's submit or to the submit button's click.**

A React SPA calls `preventDefault()` on submit, because otherwise the page reloads and the wizard dies. So the SPA's form submits only ever reach GHL's "Form Analytics", which never creates a contact. Your API then creates one, and an API-created contact has no attribution source. That field is read-only and there is no endpoint for it.

So you get the trade every agency running custom funnels eventually hits: **pages that convert, or attribution that proves which channel paid for it. Pick one.**

---

## What doesn't work

Every one of these was tried before the one that worked.

| Attempt | Result |
|---|---|
| Write `attributionSource` through the API | Not possible. Read-only field, no endpoint. |
| React form plus an API upsert | The API wins the create race, so `attributionSource` is null. |
| Deliberately slow the API so the tracker wins | Coin flip, and it doesn't matter: a non-compliant submit never creates a contact at all. |
| Main-page form targeting a hidden iframe | Tracker fires, GHL creates nothing. The create path needs the tracker's *own document* to navigate. |
| `requestSubmit()` on a compliant form | Updates an existing contact's last touch. Does not create a fresh one, because it needs a real user gesture. |
| **Compliant form plus tracker, both inside an iframe, real user submit** | **Works.** |

---

## The mechanism

Put step one of the funnel in an iframe. Inside that iframe, a plain HTML form that obeys every GHL rule, plus GHL's tracking script loaded in the same document.

A real user submit navigates **the iframe**, which from the tracker's point of view is a genuine top-level navigation. GHL creates the contact and stamps it with native attribution: the Attribution Source panel, and the Activity journey showing page visited, form submitted, contact created, classified as Paid Search or whatever the source actually was. The parent SPA never reloads.

The iframe then `postMessage`s the lead up to the parent, which advances the wizard and enriches **the same contact, matched by email**, with custom fields for Google and Meta conversion tracking plus the funnel-step journey notes.

Net result on one clean contact: native attribution, plus custom fields, plus journey notes. No duplicates.

**The fallback matters as much as the mechanism.** Between 15% and 40% of traffic blocks the tracker. When that happens the API still creates the contact with every click ID in custom fields, so paid conversions still fire. You lose the native panel for that slice and nothing else. Degrade, never drop a lead.

---

## The invariants

These are not style preferences. Break any one and the contact stops being created, silently. They are worth enforcing with a test, which is what I did.

The lead-frame document must:

1. Be a real `<form>`.
2. Contain `<input type="email">`.
3. Contain a real submit control.
4. Submit **natively to itself**: `action=""` and **no `target`**. An iframe or parent target stops GHL creating the contact.
5. Bind **no** JavaScript to the form's submit or the button's click. No `onsubmit`, no `onclick`, no `preventDefault`, no `addEventListener` on submit or click. Load-time script that fills hidden fields is fine.
6. Load the GHL external tracking script.

And one that cost real debugging time: the parent must build the iframe `src` in a **client-side effect**, never in a `useState` initializer. The initializer runs during server-side rendering, where `window` and `localStorage` are empty, so the UTMs never reach the iframe and GHL logs every lead as direct traffic instead of paid.

---

## Why write this down

The failure is silent and permanent. Nothing errors, nothing warns, the lead arrives, the form works, and the attribution is simply gone. You find out weeks later when someone asks which campaign produced the revenue.

If you are running custom funnels on GoHighLevel, this is worth an hour of your attention before you ship.

---

Built and running in production at [Web My Money](https://webmymoney.com). Source is private.
More of my work: [milan-solutions.vercel.app](https://milan-solutions.vercel.app) · [LinkedIn](https://www.linkedin.com/in/milan-veljkovikj)

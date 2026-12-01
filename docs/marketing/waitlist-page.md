# Waitlist section for bumpity.app

**Status: already added to `site/index.html` (not deployed).** It goes live only when the owner commits to `main` (the workflow publishes on every push).

## What it does
- A "Be the first to know" card under the hero. Two buttons open a pre-filled email to `support@bumpity.app`: one for iPad/iPhone, one for Android.
- No form, no third party, no tracking, nothing added to the game. Consent is the person's own email, with the consent sentence shown beside it.
- The line "Coming soon for iPad, iPhone and Android" now says "iPad and iPhone. Android to follow", because Android needs the 14-day closed test first.

## Text (as written)
> **Be the first to know**
> One short email when Bumpity is out, and a rare note after that when something new arrives. Nothing else, and never anything aimed at children.
> [Tell me when it is out (iPad or iPhone)] [Android, please]
> Sending the email means you agree to hear from us this way. Reply "stop" at any time and we delete your address. We use it for nothing else.

## How to run it by hand (until there is a form)
1. Keep a plain list: address, date, "iPad/iPhone" or "Android". Keep the original emails as the record of consent ([CRTC advisory on consent records](https://www.canada.ca/en/radio-television-telecommunications/news/2016/07/enforcement-advisory-notice-for-businesses-and-individuals-on-how-to-keep-records-of-consent.html)).
2. Send the launch email from a mail tool with a working unsubscribe (see [launch-email.md](launch-email.md)).
3. If the list passes about 100, open an account with a small mailing-list tool (**owner's account, owner's choice**) and paste its form embed over the two buttons.

## Before / on release day (owner)
- Change the "Coming soon" line to the store badges the day the app is live (`site/index.html`, `.soon`).
- Switch the web to the taster (`WEB_EDITION=taster`) before the first big public share, or every link gives away all 100 levels.

## Privacy page
`public/privacy.html` was out of scope. It says no data is collected; a waitlist email is data the *website* holds. Suggested line is in [launch-email.md](launch-email.md), "Privacy page line".

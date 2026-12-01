# Bumpity: marketing and pricing plan

Written 20 November 2026, updated 22 November for 100 levels and ten rooms, refreshed 30 November for the submission of version 1.0. A first plan, to revisit after the first 100 sales. Ready-to-use drafts (calendar, videos, posts, email, outreach, ASO, press kit, Android testers) are in [marketing/](marketing/README.md).

**Where things stand (30 November 2026):** 100 levels in ten rooms, toy box, puzzle maker and sticker book are done. Version 1.0 (TestFlight build 29) has been submitted to Apple, with **manual release**: it goes on sale only when the owner presses "Release This Version". Android is not started on the store side (the Play account and the 12-tester, 14-day closed test are still open). Version 2 (100 new levels, recorded voices) is planned in [v2.md](v2.md). The web version still has all 100 levels free until it is switched to the taster.

## The short version
- **Charge once, up front, for the whole game.** No ads, no purchases inside, no subscription. Launch at **US$2.99 / CA$3.99**, settle at **US$3.99 / CA$4.99** after launch week.
- **Say "pay once, nothing else, ever" loudly.** It's the reason a careful parent picks Bumpity over the free kids' apps, so it goes in the first line of the store page, in every video and on the icon's screenshot.
- **Keep the web version, but make it a taster.** Today all 100 levels are free on GitHub Pages, which nobody will pay $4 to get again. Switch to the taster (`WEB_EDITION=taster`) before the first big public share, not after. Make the web version the Workshop room plus the toy box, with a link (behind the PIN) to the stores.
- **The machines sell themselves on video.** A 10-second clip of a chain reaction is the cheapest ad there is. Most of the effort goes into short videos and a parent's story ("I built a calm game for my son").
- **Launch before Christmas, not in February.** (Changed 30 November: the safety work, play timer and parental gate are finished and 1.0 is in review.) Parents load new tablets on 24 and 25 December, the best week of the year for a kids' app. Aim for release on **Tuesday 15 December** (the owner's call), and spend the days before it building a waiting audience.
- **Don't wait for approval to start.** A waitlist on bumpity.app, short videos, and pitches to reviewers with the TestFlight link can all start this week.

## 1. Who buys it, and why

| | The child (5–8) | The parent (the buyer) |
|---|---|---|
| Wants | Make things go, see a funny result, do it "by myself" | Screen time they don't feel bad about; something to play together |
| Fears | Being stuck, being told off | Ads, tricks to spend money, data collection, a game built to be addictive |
| Hears about it from | Doesn't: the parent picks | Other parents, a school, a review site, a short video, the App Store's Kids pages |

Three groups of parents are worth aiming at, in this order:
1. **Careful parents** of 5–8 year olds, who read reviews and pick apps by what they *don't* do. They pay for trust.
2. **Nostalgic parents** who played 90s contraption puzzles on a family PC. They want to share that with their child. (Describe it as "a chain-reaction puzzle game, like the ones we played in the 90s". Never use another game's name in the store page, ads or keywords: it's a trademark and Apple rejects it.)
3. **Teachers and home-schoolers** looking for cause-and-effect and early-engineering play. Fewer buyers, but one teacher tells thirty families.

## 2. What we promise (positioning)

**One line:** *A calm chain-reaction puzzle game for 5 to 8 year olds. Pay once. No ads, no purchases, no data. Ever.*

The three things only Bumpity says together:
1. **Calm by design.** No score, no timer pushing the child, no fail state, and a play timer that winds the room down to sleep. Most kids' apps are built to keep children playing; this one is built to let them stop.
2. **Safe to hand over.** Grown-ups' PIN, nothing leaves the device, works offline, Guided Access guide built in. Apple label: "Data Not Collected".
3. **Thinking, not tapping.** Guess the path, film strip, puzzle maker: the child plans, tries, looks and explains. Parents get talk cards for each room.

Plus the story, which is the best hook we have: **a parent built it for their own son, and he playtested every room.** Tell it plainly and often.

## 3. Pricing

### Why paid up front is right here
- It matches the promise. "No ads, no purchases" is only believable if the money comes in somewhere obvious.
- Parents who search for calm, ad-free kids' apps expect to pay a few dollars and are relieved to see a single price.
- It keeps the Kids category paperwork simple: no purchase gates, no subscriptions to explain.
- A paid app works with **Apple Family Sharing**: one purchase covers up to six family members. Say so on the store page; it's a real reason to pay.

### The cost of it
A price tag cuts downloads hard. Most parents scroll past anything that isn't free unless something (a review, a friend, a video, the web taster) already convinced them. That's why the web taster and videos matter so much: the store page has to close a sale someone else started.

### What to charge
Paid kids' apps from small studios usually sit between $2.99 and $6.99, with $3.99–$4.99 the most common. Bumpity has 100 levels in ten rooms, a toy box, a puzzle maker and a sticker book: more than most of them.

| Price | Use |
|---|---|
| **US$2.99 / CA$3.99** | Launch price for the first week. Gives the launch posts a reason to act now ("launch price"). Also the sale price later: a weekend, back to school, or after a big update. |
| **US$3.99 / CA$4.99** | The normal price after that. In the common range for paid kids' apps, under CA$5, which is what we would pay ourselves, and it still says "made with care", not "cheap". |
| **Free for a day** | Hold back. Use it once, later, only if sales have stalled and you want a burst of reviews. |

Set the US price as the base and let the stores convert it for other countries, **except Canada: set CA$4.99 (and CA$3.99 for launch week) by hand.** US$3.99 converts to about CA$5.49–5.99, which is over the CA$5 we want to stay under. App Store Connect lets you change one country's price after picking the base; the Play Console lets you edit each country's price. Store prices in the US and Canada are shown before sales tax.

### Money in your pocket
- Join **Apple's App Store Small Business Program** (and Google's equivalent, which is automatic for the first $1M). Then the store keeps **15%**, not 30%.
- At US$3.99, that's about **$3.39 a sale** (CA$4.99 → about CA$4.24). At the US$2.99 launch price it's about **$2.54**. A bit less in countries where the price includes VAT.
- The fixed costs are small: Apple's developer account is **$99 a year**, Google's is **$25 once**, the domain (bumpity.app) is about $15 a year. Around **35 sales a year** covers them.
- The trademark lawyer and filing (a few hundred dollars, once) is the biggest cost. It's worth doing before spending anything on ads.

### Schools
Turn on Apple's **volume purchase discount for education** in App Store Connect: schools buying 20 or more copies pay half. It costs nothing and helps the teacher channel.

### An option to think about: try first, then buy once
You said no purchases inside the app, and the plan above respects that. One alternative is worth knowing about, because it's how many ad-free kids' apps solve the "parents won't pay for something they haven't tried" problem:
- The app is **free to download** with the Workshop room and the toy box.
- **One single unlock** (US$3.99 / CA$4.99, once, behind the grown-ups' PIN) opens every room. Nothing else is ever for sale.

It usually gets far more people to try the game, and so more sales. The costs: technically it is an in-app purchase, so Apple's privacy label and our "no purchases" line both get a little more complicated, and the store page shows "In-App Purchases". **My view:** start paid up front, because it keeps the promise clean and simple. If after two or three months the store page gets visits but few sales, switch to try-then-buy-once. The web taster does much of the same job meanwhile.

## 4. Where to find buyers

### Free channels (the main ones)
1. **Short videos: TikTok, Instagram Reels, YouTube Shorts.** Two a week. Ideas that need no editing skill:
   - A machine running, start to finish, ending on the confetti (vertical, 10–15 s, the game's own sounds).
   - "My son made this puzzle for me and I can't solve it."
   - Your child's guess (red crayon) vs. the real path (teal dots).
   - A machine that plays a tune in the Music room.
   - "Things this kids' game doesn't do": no ads, no purchases, no score, no data. One per second, on screen.
   - Show the child's hands only, never their face or name (see section 7).
2. **The maker's story.** One honest long post: why you built it, the first playtest ("he asked *why?*"), the safety features you added when he wandered into other apps. Post it on:
   - **Hacker News** as a "Show HN" (the web taster link), and **Product Hunt** on launch day.
   - **Reddit**, reading each group's rules first (statuses and sources in [marketing/post-copy.md](marketing/post-copy.md)): r/iosgaming allows developer posts on Saturdays only (per a mirror of its sidebar; verify); r/AppHookup is for real price drops with moderator pre-approval, so keep it for a later sale, never the launch; r/Parenting and r/homeschool prohibit promotion (per mirrors), so comment but don't post; r/daddit, r/Teachers and r/indiegames are unverified, so message the mods first.
   - Parent Facebook groups and local parenting forums you're already a member of.
3. **The App Store's own pages.**
   - Fill in Apple's **"Featuring Nominations"** in App Store Connect now: Apple asks for **at least two weeks' notice** and accepts nominations **up to three months ahead** ([Apple](https://developer.apple.com/app-store/getting-featured/)); repeat for each big update. (This replaces the old "6–8 weeks" advice.)
   - Consider a **pre-order** (Apple: a first release date 2 to 180 days ahead). With manual release, the pre-order page goes live when you press "Release This Version", and the app arrives on the pre-order date. It can be set up before approval, but you cannot add a pre-order in a country where the app is already on sale ([Apple](https://developer.apple.com/help/app-store-connect/manage-your-apps-availability/publish-for-pre-order)). Check in App Store Connect how the launch price is held for pre-order buyers.
   - Google's "pre-registration" and the "Teacher Approved" badge only matter once Android is closer; check Google's current terms before counting on either.
4. **Reviewers parents trust.** Send them a free code and a short, personal note:
   - **Common Sense Media has paused new edtech reviews** (from early 2026), so it is no longer a "submit for review" route. [marketing/press-outreach.md](marketing/press-outreach.md) lists outlets that do take submissions, and how each one works.
   - Children's Technology Review, GeekDad, parenting and education bloggers, home-school YouTubers.
   - Apple and indie-game sites (iMore, Pocket Gamer).
   - Offer the TestFlight link now and a free copy after release, and ask them to say it was free. Never pay for a review.
   - Ask for honesty, not a positive review.
5. **Teachers.** A one-page "Bumpity in class" sheet: which rooms suit which age, the talk cards, the puzzle maker as a pair activity. Offer it free from the website. One free code per teacher who asks.
6. **The game itself.** Share links already let a child send a puzzle to grandparents. If the link opens the web taster with a small "Get Bumpity" button (behind the PIN), every shared puzzle is an invitation. Ask for a review once, gently, in the grown-ups' corner only (never to the child, never in play).

### Paid channels (small, later, and only if the free ones work)
- **Apple Search Ads**, exact-match keywords like "kids puzzle game", "physics game for kids", "chain reaction game". Start at $5–10 a day for two weeks and keep only keywords that sell for less than one sale's income.
- Boosting the one or two short videos that already did well on their own.
- Skip big ad networks. Kids' apps can't target children anyway, and broad parent ads cost more than a $4 app earns.

**Suggested budget for the first three months:** $0–300 on ads, after the free channels have shown which message works. The trademark comes first.

## 5. What the store page needs

- **Name:** Bumpity. **Subtitle (30 characters):** "Calm chain-reaction puzzles". Keyword changes for 1.0.1 are in [marketing/aso-review.md](marketing/aso-review.md): drop "toddler" and "preschool", and the words the subtitle already uses.
- **First line of the description:** "Pay once. No ads, no purchases, no data collected."
- **Screenshots:** the ones in [store/screenshots](../store/screenshots) (to be retaken with the ten rooms), with a short caption on each (captions are read by parents, so words are fine here). Lead with a machine running, not the menu.
- **A 15–30 second preview video**, made from the same clips as the social videos.
- **Age rating:** 4+ (Apple), Kids category, age band 6–8 or 5 and under to match the 5–8 target (pick the one that fits best; the band can't be changed easily later). Google Families: 5–8.
- **Still missing:** a support email and the lawyer's clearance of the name. The store icon and Google's feature graphic are in [store](../store), and the listing text is in [store-listing.md](store-listing.md). The full to-do list is [launch-checklist.md](launch-checklist.md).
- **A simple website at bumpity.app:** the one-line promise, a video, the "pay once" list, the parents' safety page, the privacy page, the teacher sheet, a mailing-list sign-up and the store badges.

## 6. Timeline

### The decision to make first: pre-order or straight release
Version 1.0 is in review with manual release. Two ways to use that:
1. **Straight release.** Press "Release This Version" on the day you want. Simple. The store page appears that day.
2. **Pre-order.** Set the pre-order in App Store Connect (Pricing and Availability > Publish as Pre-Order, a date 2 to 180 days out) before you press Release. Once approved, pressing Release publishes the pre-order page at once, so there is a real App Store link to share before sales start. It is a one-way door: it can't be set up in a country once the app is on sale there.

**Recommendation:** pre-order with a date of Tuesday 15 December if approval comes by about 8 December, otherwise release straight. It gives the waitlist and reviewers a link and a countdown. This needs the owner's App Store Connect account.

### Dated plan (release R = Tuesday 15 December 2026)
Shift every date after R if the release moves. Day-by-day detail: [marketing/content-calendar.md](marketing/content-calendar.md). Every row needs the owner's accounts or approval, because nothing is posted or sent for them.

| When | What |
|---|---|
| **Mon 30 Nov** | Decide pre-order or straight release. Reserve social handles. Read the live rules of any group before posting |
| **Tue 1 Dec** | Commit and deploy the waitlist section already drafted in `site/index.html`. First short video ([concepts](marketing/video-concepts.md)) |
| **Wed 2 – Fri 4 Dec** | Pitch about 20 outlets and educators with the TestFlight link, five a day ([outreach](marketing/press-outreach.md)). Apple Featuring Nomination. Add the privacy-page line for the email list |
| **5 – 14 Dec** | Three videos a week; the maker's story on the owner's own profile; helpful comments in communities that allow them; r/iosgaming developer post on a Saturday if the live rules confirm it. Start Android tester recruitment ([text](marketing/android-testers.md)) once the paid-app question there is settled |
| **Mon 14 Dec** | Final checks: price set (US$2.99 / CA$3.99; Canada by hand), store page, web switched to the taster, reviewer copies ready, launch email scheduled |
| **Tue 15 Dec (R)** | Release. Email the waitlist ([draft](marketing/launch-email.md)). Launch-day video and story post. Show HN |
| **16 – 21 Dec** | Send App Store links to every reviewer. Reply to everything. Ask the first happy parents for ratings. Day 7: "last day of the launch price" email |
| **Tue 22 Dec** | Move to US$3.99 / CA$4.99 (Canada by hand) |
| **24 – 26 Dec** | "Before you hand over the new iPad" posts; reply to reviews; otherwise rest |
| **29 Dec – 14 Jan** | Two or three videos a week; teacher sheet; repost the best video; **day-30 review on Thu 14 Jan** |
| **January onward** | Android: the 14-day closed test (paid-app wrinkle in [android-testers.md](marketing/android-testers.md)); Android email; version 2 teasers; a small Search Ads test only after reviews exist |
| **Every 2–3 months after** | A free update with something new (version 2: ten new rooms and recorded voices). Each update is a reason to post, email and nominate again. Sales around back-to-school and Christmas, but only real ones ("was US$3.99, now US$2.99" is true only after it has really been US$3.99) |

## 7. Being careful, because it's a kids' game

- **Never show your son's face, name, voice or photo** in marketing, and don't post his school or where you live. Hands and the screen tell the story just as well. Ask the same of any parent whose video you share.
- **Marketing talks to parents, never to children.** No "ask your mum to buy it". Apple's and Google's kids' rules, and the US and UK children's advertising codes, require this.
- **The app stays clean.** No tracking links, no analytics, no ad SDKs added "just for marketing". Measure with the stores' own dashboards (App Store Connect and the Play Console count visits and sales without anything in the app).
- **Only promise what the game does.** "Learn coding" or "builds STEM skills" sound good but invite scrutiny. "Plan, try, look, explain" is true and shows on screen.

## 8. What to watch

The stores' own dashboards give all of these, with nothing added to the app:

| Number | Where | Good sign |
|---|---|---|
| Store page views | App Store Connect, Play Console | Rises after each video or post |
| Page view → purchase | Same | 3–5% or better for a paid app is healthy; under 1% means the page or price is the problem |
| Sales per week | Same | Steady after launch, not just a spike |
| Ratings and reviews | Store pages | 4.5 stars or more; read every one |
| Refunds | Same | Low. A rise means the page promised something the game doesn't deliver |
| Web taster visits | GitHub Pages has none; a privacy-friendly counter on the *website* only (not the game) is an option | |
| Mailing list size | Your email tool, or the waitlist inbox | 50–100 before a mid-December launch is a realistic start; 200+ is a stretch |

**Decide at three months:** if people visit but don't buy, test try-then-buy-once. If few people visit, it's a reach problem: more videos, more reviewers, maybe ads. If both are fine, keep going and plan the next room.

# Rule: Lookalike Apps
- **Guideline**: 4.3(b)
- **Severity**: REJECTION
- **Category**: design

## What to Check

"Don't submit apps that are indistinguishable from what's already widely available." Since June 2026 this covers every category, not only the ones Apple names. An app that works and looks fine is still rejected when a reviewer cannot tell it from the others for the same job.

- **Apps for the same job**: how many of the first 25 search results already have 1,000+ ratings, and how many came out in the last 6 months
- **Differences that a reviewer can see**: at least three, each on a screen of its own, in this build
- **First minute**: one of the differences shows before sign-in and before the paywall
- **Store page**: the subtitle and the first two screenshots show the difference, not the category
- **Categories Apple names** (dating, flashlight, sound effects, wallpaper, simple timers, fortune telling): the review notes must say what is meaningfully different or better

This is the cheapest check to run **before** building: it needs a search term, not a project.

## How to Detect

### Count the apps for the same job

Ask the developer for the one search that should find this app, then run it in the main storefront:

```bash
TERM="cups to grams"; COUNTRY=us
curl -sG "https://itunes.apple.com/search" --data-urlencode "term=$TERM" \
  -d entity=software -d country=$COUNTRY -d limit=25 | jq '
  (now - 183*86400) as $half_year |
  { strong: [.results[] | select(.userRatingCount >= 1000)] | length,
    new_in_6_months: [.results[] | select((.releaseDate | fromdate) > $half_year)] | length,
    leaders: [.results | sort_by(-.userRatingCount)[:5][] | {name: .trackName, ratings: .userRatingCount, id: .trackId}] }'
```

| Result | Meaning |
|--------|---------|
| `new_in_6_months` ≥ 8 | ⚠️ Many people are building the same app. The differences have to be obvious. |
| `strong` ≥ 12 | ⚠️ The job is well served. Look for a narrower one. |
| Both low | ✅ Room for another app, if it works. |

The same two numbers, with what people complain about in the leaders' reviews, are free at [appopportunity.com/check](https://appopportunity.com/check).

### Compare with the leaders

Read the description of each leader (`https://itunes.apple.com/lookup?id=<ID>&country=us`, field `description`) and list what this app does that none of them does. Then find each difference in the code:

```bash
# A difference that exists only in the metadata is a 2.3.1 problem on top of 4.3
asc metadata pull --app "<APP_ID>" --version "<VERSION>" --dir ./metadata
jq -r '.subtitle // empty' ./metadata/app-info/*.json
jq -r '.description // empty' ./metadata/version/<VERSION>/*.json
```

- No difference, or only colors, icons and wording → ❌
- Differences that are behind a flag, a paywall or "coming soon" → ❌
- Three differences that work in this build → ✅ put them in the review notes

## Resolution

1. **Fix what people hate about the leaders.** Read their newest 1 and 2 star reviews. A complaint that many people share is a difference that reviewers and customers both understand.
2. **Narrow the job.** "Timer" is saturated. "Timer for debate rounds with prep time" is not.
3. **Show it first.** Move the difference to the first screen and the first screenshot.
4. **Write it in the review notes**, one line each, with the screen:
   ```
   What is different from other apps for this job:
   1. Reads a recipe from a photo (Home > Scan)
   2. Knows US, UK, Australian and Japanese cups (Settings > Cups)
   3. Works without an account or a network
   ```
5. **After a rejection**, reply in App Store Connect with the same list and a screen recording, or change the concept. A new bundle ID for the same app breaks 4.3(a).

## Example Rejection
> *Illustrative wording; Apple's message may differ.*
>
> **Guideline 4.3(b) - Design - Spam**
>
> Your app primarily features a unit converter. Apps with this concept are already widely available on the App Store, and the app does not appear to offer a meaningfully different or improved experience.
>
> **Next Steps**: We encourage you to review your app concept and submit a unique app with distinct content and functionality.

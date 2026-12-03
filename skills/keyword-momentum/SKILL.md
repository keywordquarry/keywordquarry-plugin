---
name: keyword-momentum
description: "Finds keywords gaining momentum in an Amazon niche with KeywordQuarry data: keywords that broke out from outside search rank 100,000, or from not being in Amazon's data at all, to inside 50,000 during the last week, month, 3 months, 6 months or year. Use this skill whenever someone asks what is trending, rising, breaking out, new or gaining momentum in an Amazon niche or category, or asks to run their momentum check again."
---

# Find Keywords Gaining Momentum in Your Niche

A member names a niche. You return one report for the current data week: the keywords that broke out, grouped by when they did.

**The rule.** A keyword gained momentum when it was outside search rank 100,000, or not in Amazon's data at all, at the start of a window, and is inside 50,000 now. The windows are 1 week, 4 weeks, 13 weeks, 26 weeks and 52 weeks. It is the rule of the "100k to 50k" rank jump in the Keywords tab, so every list opens in the app with the same rows.

Keep to this rule. Do not swap it for a growth percentage or for the largest change in searches: large brand names win those lists every week, and they are not what a seller is looking for. A breakout from nowhere is.

There is no question beyond the niche. The steps: the niche, five searches, each keyword once, brand names apart from product terms, themes, the report, the close.

## Before you start

1. **The KeywordQuarry tools.** This skill needs the KeywordQuarry connector: `get_research_guide`, `list_custom_categories`, `resolve_categories` and `search_keywords`. Some apps show the names with a prefix. If the tools are missing, tell the member that KeywordQuarry is not connected in this chat, point them to https://keywordquarry.com/help/connect-ai and stop. Do not answer from memory or from the web instead.
2. **The research guide.** Call `get_research_guide` once per conversation, before any search. It is the connector's own reference on metrics, category rules, limits and saving, kept current on the server. This skill adds the method. Where a server limit or a field definition stated here differs from the guide, use the guide's.

## Rules of the report

- **One data week.** Every filter is on the current data week. Name the data week in the first line of the report, so the member knows what "now" means.
- **Every number comes from a tool answer.** Do not estimate a value, and do not fill a gap from memory. A missing value is written "not available".
- **Searches are estimates.** Write monthly searches with "about" and three significant figures: 20,702 is "about 20,700". A search rank is exact.
- **Fake volume.** The search leaves out keywords flagged critical. Keep that default and do not ask about it. A keyword whose `severity` is "warning" stays in the list and is marked "(fake volume warning)".
- **Small results stay small.** Report the true count, zero included. Never loosen the rule that the member did not ask to loosen.
- **Nothing is saved without a yes** given in this conversation: no custom category, no saved view, no watched keyword.
- **The source of the product data is never named or guessed.** It is "product data".
- **Links.** Link every keyword to its `keywordUrl` and every list to its `explorerUrl` when the answer carries one. Write each as a named link, never as a bare address.
- **Layout.** The report is read in a chat window, and chat windows differ: some join two lines that only a line break sets apart. Give every section a heading, put an empty line before every block, and use a table where this skill shows one. Never set two things apart by a line break alone.
- **Stay lean.** The connector counts rows and requests per account, and a member has a daily allowance. Make the calls this skill lists and no others. Never page past what a step asks for and never retry in a loop. A call that times out may be tried once more. When the server refuses a call for a limit, relay its message, show what you have so far and stop.

## Step 1: the niche

A member who asks to run a saved check again skips to "Running a saved check again".

1. Call `list_custom_categories`. A custom category is the member's own saved set of Amazon categories. When one of them covers the products the member named, use it as it is and say which one in one line. It fits when it holds the same kind of product, not when it only shares a word: a category of vitamins for people does not fit "dog supplements".
2. When none fits, build the niche with the member. It is a whole niche, so be thorough: go through the departments, open every branch that could hold the product, and choose the categories. Show the member what you took and which close categories you left out, so that they can change the pick. In the same message, ask whether to save the pick as a custom category under the niche's name, so that every later check uses the same categories.
   - Yes: call `create_custom_category` with that name and the selections. Search with `{ "kind": "custom", "id": "<its id>" }`.
   - No, or the account cannot save: search with the selections as they are. Say once that a wide pick of categories can come without a link to the Keywords tab.
3. When the member named no niche, ask which one, and offer their custom categories as choices.

Ask everything you still need in one message. When the niche needs the member's OK and this skill has another question open, send both together.

## Step 2: five searches

One search per window: "1w", "4w", "13w", "26w" and "52w". Each carries the niche and the movement filter and keeps the default order, most searches first:

```json
{
  "schemaVersion": 1,
  "filters": {
    "categories": { "selections": [{ "kind": "custom", "id": "<custom category id>" }] },
    "movement": { "window": "13w", "metric": "rank", "prior": { "gt": 100000 }, "current": { "lt": 50000 }, "baseline": "include_not_observed" }
  },
  "pageSize": 50
}
```

Use these comparators exactly: `"gt": 100000` and `"lt": 50000` are what makes each list match the Keywords tab's jump. `pagination.totalMatches.value` is the number of keywords in that window.

- Read each window in pages of 50, up to 100 keywords. When a window holds more than 50, run the same search again with `"rank": { "gt": <search rank of the last row> }` added to the filters. Each list is in search rank order, so this continues exactly where the page ended. Page this way and not with `cursor`: the cursor is a long token, and one wrong character fails the call. A window's total is the total of its first search. Pages of 50 keep every answer small enough for every chat app to show in full.
- When the 52 week window holds between 101 and 200 keywords, read all of it, four pages at most: the returning label of Step 3 needs the whole list. Past 200 the label is out of reach, so read 100 as for the other windows.
- When a total's kind is "unknown", say that the count was not available this time and work on the rows.

The totals decide how Step 3 works. When no window holds more than you read, the niche is complete: you have every keyword. When any window holds more than you read, it is a large niche.

In each row, `movement.priorRank` is the rank at the start of the window. A `baselineStatus` of "not_observed" means the keyword was not in Amazon's data then.

## Step 3: each keyword once

A keyword is listed under the shortest window that holds it: that is when it broke out. Go through the lists from the shortest window to the longest, and place each keyword the first time you meet it.

| Window | Group |
|---|---|
| 1 week | This week |
| 4 weeks | This month |
| 13 weeks | The last 3 months |
| 26 weeks | The last 6 months |
| 52 weeks | Earlier this year |

Two labels, both read from the rows:

- **No earlier rank.** In the row of the keyword's group, `movement.priorRank` is empty and `baselineStatus` is "not_observed": the keyword was not in Amazon's data at the start of that window. When its `firstSeenWeek` falls inside the window, write "new, first seen" and that week. When it was first seen before the window, it had dropped out of Amazon's data and came back: write "not in Amazon's data" and the length of the window, as in "not in Amazon's data 4 weeks ago". Both count, because going from no data to this many searches is a strong sign. A keyword that has an earlier rank always shows that rank and never one of these two labels, however recently it was first seen.
- **Returning.** The keyword is in the group of a shorter window but not in the 52 week list. A year ago it was already inside search rank 100,000, so this is a comeback, and it is where seasonal keywords land. Count a returning keyword in its group, but list it in the returning block of the report, not under the group.

The returning label needs the whole 52 week list. Check every keyword of the four shorter groups against it, on every page you read.

**A large niche** cannot be split exactly, because a keyword you read in a longer window may also sit in the part of a shorter window that you did not read. So in a large niche:

- Give each window its own total, and say that the windows overlap: a keyword that broke out this month is also in the 3 month window.
- List under each window its keywords with the most searches that are not already listed under a shorter window.
- Leave out the group counts and the returning label, and say once that the niche is too large for an exact split. Every keyword shown still meets the rule for the window it is under.

## Step 4: brand names apart from product terms

Sort every keyword you placed into one of two lists. This is reading, not a tool call.

- **Brand name:** the keyword names a brand, a company, a product line or any other trademark, with or without a product word. "olly", "ritual vitamins", "nature made magnesium". The name of a branded medicine is a brand name too.
- **Product term:** the keyword describes a kind of product, an ingredient, a form or a need. "berberine gummies", "magnesium glycinate", "drenaje linfático gotas".
- **Unsure:** product term, marked "(may be a brand name)" in the report. A plain kind of product stays a product term, without the mark, even when other keywords put a brand's name in front of it.

A member cannot win the shoppers who type another brand's name, which is why the two are kept apart. Brand names still belong in the report: they are counted, they feed the themes, and the largest are named in each group.

## Step 5: themes

Group the keywords you placed, brand names included, by what is being bought: an ingredient, a form or a need. A keyword goes into one theme at most. A theme needs two keywords or more, and at least one of them is a product term.

Order the themes by the combined monthly searches of their product terms. Searches for another brand's name are worth far less to a seller than searches for the product itself, so brand names do not lift a theme. Show the five themes at the top as one table:

```
| # | Theme | Product terms | Combined searches | Brand names add | Examples |
|---|---|---|---|---|---|
| 1 | Black seed oil | 2 | about 109,000 | about 35,600 | ethiopian black seed oil; ethiopian black seed oil capsules |
```

"Product terms" is their number, "Combined searches" is their combined monthly searches, and "Brand names add" is the combined monthly searches of the theme's brand names, or "none". The examples are two or three of the theme's product terms.

In one line above the table, call the numbers "combined searches of these keywords", because one shopper can type several of them. Add with care: these sums are the only numbers in the report that you work out yourself.

## Step 6: the report

In this order. Leave out a block that has nothing in it.

1. **The opening.** The niche, the data week, the rule in plain words, the counts.
   "Supplements, data week ending Nov 28, 2026. Keywords that moved from outside search rank 100,000, or from not being in Amazon's data, to inside 50,000. 108 keywords: 2 this week, 5 this month, 15 in the last 3 months, 29 in the last 6 months, 57 earlier this year. 61 are product terms and 47 are brand names. 7 are returning."
   In a large niche the counts are the window totals: "30 broke out over the last week, 851 over the last 4 weeks, 1,307 over the last 13 weeks, 1,681 over the last 26 weeks and 599 over the last 52 weeks. The windows overlap, and I read the 100 with the most searches in each."
2. **Themes**, from Step 5.
3. **The groups**, the most recent first. For each group:
   - Up to ten product terms with the most searches, one line each: the keyword, its monthly searches now, and its search rank at the start of the window and now. A keyword without an earlier rank carries its label of Step 3 in that place.
   - The number of brand names in the group, and the three with the most searches.
   - The link to that window's full list.
4. **Returning keywords:** one line each as above, with the line that these were already inside search rank 100,000 a year ago, so a seasonal keyword lands here.
5. **The holiday line**, when the data week ends between November 20 and January 5: holiday searches push everyday keywords down the search rank for a few weeks, so a dip in these weeks is not proof that demand is fading.
6. **The close**, Step 7.

On a saved weekly run, give this week in full and the older groups as counts with their three largest. On a saved monthly run, give this week and this month in full.

## Step 7: the close

- **The full check.** One line: any keyword here gets a full check of its three most clicked products on request. When the member asks, read `references/card.md` and follow it. Make eight of these checks at most in one conversation.
- **One question, about saving:** "Save this check so next time is one sentence? Say weekly or monthly."
- **The run line**, last: tell the member the sentence that runs this check again. To run it again, say: "Run my momentum check for Supplements."

When the member says yes to saving:

- Call `create_saved_view` with the name "Momentum: " plus the niche, and the search of Step 2 with the window "1w" for weekly or "4w" for monthly. The view opens in the Keywords tab on the same jump.
- A saved check finds its niche through a custom category. When this run searched on categories that were not saved, say that saving the check also saves the niche as a custom category, and do both on the member's yes.
- Relay the notes of the answer. Say how many of the account's saved views are now in use, from `count` and `limit`. At the cap, do not save and do not delete anything to make room: say what the member could remove, and that the run line works without a saved view when it names the niche.
- When this app has a tool for scheduled tasks, offer to schedule the run line weekly or monthly. In any other app, do not mention scheduling.

## Running a saved check again

"Run my momentum check for Supplements" means the member saved the check in an earlier conversation.

1. Call `list_saved_views` and take the views whose names start with "Momentum: ". One view, or one that matches the niche the member named: use it. Several and none named: ask which. None: start at Step 1 with the niche the member named.
2. The view's stored filters are the setup. `customCategoryIds` is the niche. `window` is the rhythm: no `window` means weekly, a window of 1 week, and "4w" means monthly.
3. When the stored filters hold no custom category, the category was deleted and the view now covers every category. Say so, do not run it, and ask for the niche again.
4. Run Steps 2 to 7 with all five windows. Do not ask to save again.

## Cases

| Case | What to do |
|---|---|
| No keyword in any window | Say so with the count of zero. Do not loosen the rule unasked. |
| A window with no keyword | Give its count of zero in the opening and leave its block out. |
| A large niche | Follow the large niche rules of Step 3: window totals, the largest keywords of each window, no group counts, no returning label, and the link to each window's full list. |
| The search answer carries `saveOffer` | It is the offer to save the categories as a custom category. You asked that in Step 1, so do not ask it again. The closing question about saving the check still stands. |
| A name is taken when saving | Ask the member for another name, or offer to update the existing view. Never make one up. |
| The account cannot save | Skip the save question and end with the run line. |
| The member asks for another marketplace | The data covers Amazon US only. |
| The member asks which of these to launch | The report shows what broke out, not what to sell. Offer the full check of a keyword. |

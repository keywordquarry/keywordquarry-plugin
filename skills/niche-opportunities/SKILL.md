---
name: niche-opportunities
description: "Finds keyword opportunities in an Amazon niche with KeywordQuarry data: keywords with enough search demand where the three most clicked products have few reviews, with a check of the products, brands and search trend behind the best ones. Use this skill whenever someone asks for product ideas, keyword opportunities, low competition keywords, a niche analysis or what to launch next on Amazon, or asks to run their niche check again."
---

# Find Keyword Opportunities in Your Niche

A member names a niche. You return one report for the current data week: the keywords with enough search demand where the three most clicked products have few reviews, and a close look at the products, brands and search trend behind the best of them.

This is the check an experienced Amazon seller makes by hand. A keyword is worth a look when shoppers search it often enough to reach the member's sales target, and when the products that get the clicks today can be beaten: few reviews, small brands, already selling. The report shows the member where to look. The decision stays theirs, so the report never says to launch a product and never predicts sales or profit.

The steps: the niche, two questions, three searches, brand names apart from product terms, themes, a check of the best five keywords, the report, the close.

## Before you start

1. **The KeywordQuarry tools.** This skill needs the KeywordQuarry connector: `list_custom_categories`, `resolve_categories`, `search_keywords`, `get_keyword_details`, `get_keyword_history`, `search_products` and `get_product_details`. Some apps show the names with a prefix. If the tools are missing, tell the member that KeywordQuarry is not connected in this chat, point them to https://keywordquarry.com/help/connect-ai and stop. Do not answer from memory or from the web instead.
2. **The data week.** Every answer of `search_keywords` carries the current data week as `provenance.datasetWeek`. Use that date wherever this skill says the data week.

## Rules of the report

- **One data week.** Every filter is on the current data week. History describes a keyword, it never filters one out. Name the data week in the first line of the report, so the member knows what "now" means.
- **Every number comes from a tool answer.** Do not estimate a value, and do not fill a gap from memory. A missing value is written "not available".
- **Searches are estimates.** Write monthly searches with "about" and three significant figures: 20,702 is "about 20,700". A search rank is exact.
- **Fake volume.** The search leaves out keywords flagged critical. Keep that default and do not ask about it. A keyword whose `severity` is "warning" stays in the list and is marked "(fake volume warning)".
- **Small results stay small.** Report the true count, zero included, and offer the next tier. Never loosen a filter that the member did not ask to loosen.
- **Nothing is saved without a yes** given in this conversation: no custom category, no saved view, no watched keyword.
- **The source of the product data is never named or guessed.** It is "product data".
- **Links.** Link every keyword to its `keywordUrl`, every product to its `url` and every list to its `explorerUrl` when the answer carries one. Write each as a named link, never as a bare address.
- **Layout.** The report is read in a chat window, and chat windows differ: some join two lines that only a line break sets apart. Give every section a heading, put an empty line before every block, and use a table where this skill shows one. Never set two things apart by a line break alone.
- **Stay lean.** The connector counts rows and requests per account, and a member has a daily allowance. Make the calls this skill lists and no others. Send them in groups of ten or fewer, since the server allows 60 requests a minute. Never page past what a step asks for and never retry in a loop. A call that times out may be tried once more. When the server refuses a call for a limit, relay its message, show what you have so far and stop.

## Step 1: the niche

A member who asks to run a saved check again skips to "Running a saved check again".

1. Call `list_custom_categories`. A custom category is the member's own saved set of Amazon categories. When one of them covers the products the member named, use it as it is and say which one in one line. It fits when it holds the same kind of product, not when it only shares a word: a category of vitamins for people does not fit "dog supplements".
2. When none fits, build the niche with the member. It is a whole niche, so be thorough: go through the departments, open every branch that could hold the product, and choose the categories. Show the member what you took and which close categories you left out, so that they can change the pick. In the same message, ask whether to save the pick as a custom category under the niche's name, so that every later check uses the same categories.
   - Yes: call `create_custom_category` with that name and the selections. Search with `{ "kind": "custom", "id": "<its id>" }`.
   - No, or the account cannot save: search with the selections as they are. Say once that a wide pick of categories can come without a link to the Keywords tab.
3. When the member named no niche, ask which one, and offer their custom categories as choices.

Ask everything you still need in one message. When the niche needs the member's OK and this skill has another question open, send both together.

## Step 2: the member's target and stage

Two answers set the filters. Ask for both in one message, and leave out a part the member already answered. When they say "you choose", use 10 to 25 a day and first product, and say that you did.

How many sales a day would make a product worth it?

| Sales a day | Search rank | The same target as a badge |
|---|---|---|
| 3 to 10 | 150,000 or better | 100+ a month |
| 10 to 25 | 100,000 or better | 300+ a month |
| 25 or more | 60,000 or better | 800+ a month |

A number takes the band it falls in: 10 is "10 to 25", 25 is "25 or more", under 3 is the first band.

Where is the member as a seller? The stage sets the highest average review count of the three most clicked products.

| Seller stage | Average reviews |
|---|---|
| First product | under 400 |
| Already selling | under 700 |
| Established brand | under 1,000 |
| The member's own number | under that number |

A wording that works:

> Two things so the list fits you:
> 1. How many sales a day would make a product worth it: 3 to 10, 10 to 25, or 25 or more?
> 2. Is this your first product, are you already selling, or are you an established brand? You can also give me the highest review count you are willing to compete with.
>
> Say "you choose" and I use 10 to 25 a day and first product.

## Step 3: three searches

All three carry the niche in `filters.categories.selections` and keep the default order, most searches first.

**A. The list.** The first 100 keywords, in pages of 50. This example is a first product at 10 to 25 a day:

```json
{
  "schemaVersion": 1,
  "filters": {
    "categories": { "selections": [{ "kind": "custom", "id": "<custom category id>" }] },
    "rank": { "lte": 100000 },
    "averageReviews": { "lt": 400 }
  },
  "pageSize": 50
}
```

`pagination.totalMatches.value` is the number of keywords that pass. When more than 50 pass, read the next 50 with a second search: the same request with the rank filter starting after the last row you have, `"rank": { "gt": <search rank of the last row>, "lte": 100000 }`. The list is in search rank order, so this continues exactly where the first page ended. Page this way and not with `cursor`: the cursor is a long token, and one wrong character fails the call. The count that passes is the total of the first search. Pages of 50 keep every answer small enough for every chat app to show in full. When more than 100 pass, work on the 100 you have, say so and link the full list. When the total's kind is "unknown", say that the count was not available this time and work on the rows.

**B. The next tier.** The same search with the next wider review limit, 400 to 700 or 700 to 1,000, and `"pageSize": 1`. Only its total is used: "91 keywords pass. With a limit of 700 reviews it would be 147." Skip it at 1,000 and for the member's own number.

**C. New on the list.** The filters of search A plus a movement filter, one page of 50. It finds the keywords that were outside the rank limit, or not in Amazon's data at all, at the start of the window and are inside the limit now:

```json
"movement": { "window": "4w", "metric": "rank", "prior": { "gt": 100000 }, "current": { "lte": 100000 }, "baseline": "include_not_observed" }
```

Both numbers are the rank limit of Step 2. The window is 4 weeks on a first run and the saved window on a saved run. In each row, `movement.priorRank` is the rank at the start of the window, and a `baselineStatus` of "not_observed" means the keyword was not in Amazon's data then.

## Step 4: brand names apart from product terms

Sort every keyword of search A into one of two lists. This is reading, not a tool call.

- **Brand name:** the keyword names a brand, a company, a product line or any other trademark, with or without a product word. "olly", "ritual vitamins", "nature made magnesium". The name of a branded medicine is a brand name too.
- **Product term:** the keyword describes a kind of product, an ingredient, a form or a need. "berberine gummies", "magnesium glycinate", "drenaje linfático gotas".
- **Unsure:** product term. Step 6 settles it, because a keyword can read like a description and still be one brand's product name. A plain kind of product stays a product term even when other keywords put a brand's name in front of it.

A member cannot win the shoppers who type another brand's name, which is why the two are kept apart. Brand names still belong in the report: they are counted, they feed the themes, and the five with the most searches are listed.

## Step 5: themes

Group the keywords of search A by what is being bought: an ingredient, a form or a need. A theme is one kind of product: keywords that differ only in a shape, a flavor, a color, a size, a strength or a count stay in one theme. Every product term belongs to one theme. A product term that shares its subject with no other keyword is a theme of its own. A brand name joins the theme of what it sells, and stays outside the themes when no product term matches it.

Order the themes by the combined monthly searches of their product terms. Searches for another brand's name are worth far less to a seller than searches for the product itself, so brand names do not lift a theme. Show the five themes at the top as one table:

```
| # | Theme | Product terms | Combined searches | Brand names add | Examples |
|---|---|---|---|---|---|
| 1 | Black seed oil | 2 | about 109,000 | about 35,600 | ethiopian black seed oil; ethiopian black seed oil capsules |
```

"Product terms" is their number, "Combined searches" is their combined monthly searches, and "Brand names add" is the combined monthly searches of the theme's brand names, or "none". The examples are two or three of the theme's product terms.

In one line above the table, call the numbers "combined searches of these keywords", because one shopper can type several of them. Add with care: these sums, and the listing ages in the cards, are the only numbers in the report that you work out yourself.

## Step 6: check the best keywords

The short list follows the themes, one keyword per theme. That way the five checks cover five different products, in the same order as the themes, and not five spellings of one product. Take the ten themes at the top of Step 5's order. Each theme's lead keyword is its product term with the most searches.

1. Call `get_keyword_details` for each of the ten lead keywords. It costs one row each, and it settles the unsure cases of Step 4: a keyword whose top product takes 70 % or more of the clicks, and that is not a plain description of a product, is a brand name. Move it to the brand names. The theme's next product term then leads it, and a theme left without a product term drops out for the next theme. Make fifteen of these calls at most in a run.
2. The lead keywords of the first five themes get the full check below, in the order of the themes. After each card's "Read" line, as a block of its own, name the theme's other product terms with their searches: "Also in this theme: ...". Leave that block out when the theme has no other product term. The full check can still move a keyword: to the brand names when all three products carry the brand that the keyword names, or to the seasonal list when its trend is seasonal. The theme's next product term, or the next theme, then takes its place. Two lead keywords with the same three products are one product: check the one with more searches and name the other on its card. A run makes eight full checks at most.
3. The lead keywords of the next five themes get one line each, and the report says that any of them gets the full check on request.

## The check behind a keyword

For one keyword:

1. `get_keyword_details` with its `searchTermId`, unless this conversation already has it: the three most clicked products with their ASIN, title, share of clicks, share of conversions, reviews, rating, price and BSR (`salesRank`), the keyword's `firstSeenWeek`, and its category path, whose first part is the keyword's department.
2. One light product search for each of the three products. It gives the product's `title`, `brand`, `listedSince`, `monthlySold`, which is Amazon's badge, and `categoryPath`, whose first part is the department the BSR belongs to. Search by the product's exact BSR inside the keyword's department, and take the row with the same ASIN:

   `search_products` with `{ "filters": { "bsrMin": 16623, "bsrMax": 16623, "department": "Health & Household" }, "sort": "bsr" }`

   Keep `"sort": "bsr"`, because the default order leaves out products without a badge. When no row carries the ASIN, the product sits in another department: search again without `department`. When the product has no BSR, or it still does not show, call `get_product_details` with its ASIN. That answer is many times larger, which is why it comes last.
3. `get_keyword_history` with `"weeks": 52`: the weekly search rank and estimated searches.
4. The size of each brand, below.

Take the share of clicks and the share of conversions from the keyword answer and the product facts from the product row. Write the title and the brand as the product row gives them. For a product that no call finds, show what the keyword answer has, its title included, and write "not available" for the rest. A product whose `enrichmentStatus` is "delisted" is no longer listed: say so in its row, and show the facts it still has.

### Brand size

A brand's size is the number of its products that carry a badge of 1,000+ a month.

- A brand you know as a large brand of the category needs no lookup. NOW Foods, Nature Made and Jarrow are established brands.
- Any other brand gets one `search_products` call with `{ "filters": { "brand": "<brand>", "monthlySoldMin": 1000 } }`. The answer's total is the number.
- **0 to 4 is a small brand, 5 to 24 a mid-size brand, 25 or more an established brand.**
- A product without a brand, or whose brand reads "Generic", is written "unbranded". It gets no lookup and counts as a small brand.
- Look a brand up once per conversation, and make fifteen lookups at most in a run. Past that, the brand size reads "not checked".
- The brand search matches word beginnings, so a short name can pick up other brands. When the number looks too high for a brand you have never heard of, read the brands on the rows that came back before you use it.

### Trend

Read the trend from the weekly points, in estimated monthly searches. "Now" is the last point. A week listed in `missingWeeks` counts as zero: the keyword was not in Amazon's data that week.

Leave out every week whose `severity` is "critical". That week is flagged as fake volume, so its number can be neither a peak nor a level to compare with. When a rule points at a week that is left out, use the nearest week that is left. A week with a "warning" stays in.

Work the label out before you write the card. The first rule that fits gives it:

| Label | Rule |
|---|---|
| New | `firstSeenWeek` is less than 26 weeks before the data week. |
| Seasonal | The oldest week of the 52 had at least half of today's searches, and the lowest week between 13 and 39 weeks ago was under 40 % of today's. |
| Rising | Now is at least 1.5 times the level of 13 weeks ago, and at least 80 % of the highest week of the year. |
| Spiked and cooling | The highest week of the year is 13 weeks old or less, and now is under 80 % of it. |
| Fading | Now is under 70 % of the level of 26 weeks ago. |
| Steady | None of the above. |

### Flags

Each flag is a fact from the data. Use only the flags that apply.

"The member's target" and "the member's limit" are the answers of this conversation: the target as a badge, and the review limit. When the conversation has none, use a badge of 300+ and under 400 reviews, and say that you did.

About one product:

| Flag | Rule |
|---|---|
| Selling with few reviews | Its badge reaches the member's target and its reviews are under the member's limit. |
| New listing already selling | A listing age of 365 days or less, and its badge reaches the member's target. |
| No sales badge | No badge, and a listing age of more than 30 days. Its row reads "no badge", and the "Read" line says what that means: under 50 a month, or not shown. It matters most on the third product. |
| Weak rating | Under 4.0 stars. |

About the keyword:

| Flag | Rule |
|---|---|
| All three are small brands | From the brand sizes. |
| An established brand holds a top spot | Name the brand and its position. |
| One product owns the clicks | A share of clicks of 50 % or more. |
| No one owns the clicks | The highest share of clicks is under 25 %. |
| A less clicked product takes more of the purchases | The second or third product's share of conversions is 3 points or more above the first product's, in the whole percents of the table: 11 % against 6 %. |
| The average hides a strong product | One product has more than three times the member's review limit. |
| Fewer than three products seen | Say it as it is. |

### The card

An example of the form. The products, brands and numbers are made up:

```
### 1. [turmeric gummies](keywordUrl)

About 20,700 searches a month, search rank 42,607.

**Trend:** spiked and cooling. Rank 308,000 a year ago, 12,300 four weeks ago, 42,600 now.

| Brand | Brand size | Reviews | Stars | Price | BSR | Amazon's badge | Listing age | Share of clicks / conversions |
|---|---|---|---|---|---|---|---|---|
| [Brand A](url) | small | 159 | 4.0 | $28.99 | 16,623 | 1,000+ a month | 358 days | 19 % / 24 % |
| [Brand B](url) | small | 26 | 4.3 | $28.99 | 38,956 | 500+ a month | 84 days | 12 % / 9 % |
| [Brand C](url) | small | 65 | 4.2 | $28.99 | 26,621 | 1,000+ a month | 146 days | 8 % / 11 % |

- **Product 1:** [Brand A Turmeric Curcumin Gummies with Black Pepper and Ginger, Vegan, 120 Count](https://www.amazon.com/dp/ASIN)
- **Product 2:** [Brand B Turmeric and Ginger Gummies for Adults, Sugar Free, 60 Count](https://www.amazon.com/dp/ASIN)
- **Product 3:** [Brand C Organic Turmeric Gummies, 90 Count](https://www.amazon.com/dp/ASIN)

BSR is in Health & Household.

**Read:** three small brands, all listed within a year, all selling with under 160 reviews. No product owns the clicks. Searches are far above a year ago but well below the peak of four weeks ago, so check that they hold.
```

- **The layout is fixed**, so that the card reads the same in every chat window: a heading with the linked keyword, then each part as a block of its own with an empty line before it, the three products as one table, in the order of their share of clicks, and their titles as a list under the table. The parts stand in the order of the example: the heading, the searches, the trend, the table, the titles, the line about the BSR, the "Read" line. In a list of cards the heading carries the card's number. A single card has no number.
- **The titles** stand under the table, because a title needs the full width: one list item for each product, in the order of the table, with "Product 1:" in bold and then the title, linked to the product's page on Amazon: `https://www.amazon.com/dp/` followed by its ASIN and nothing more. Copy the whole title, and never reword or shorten it. A square bracket in a title breaks the link, so write a round bracket in its place. When a product has no title, its ASIN is the text of the link.
- **The brand** links to the product's `url`, its page in KeywordQuarry. **Brand size** is a column of its own and reads small, mid-size, established or "not checked".
- **Listing age** is the number of days from the product's `listedSince` to today, written "358 days", with a comma from 1,000 on. Count it with day numbers, never by feel. A date's day number is the days before its month (Jan 0, Feb 31, Mar 59, Apr 90, May 120, Jun 151, Jul 181, Aug 212, Sep 243, Oct 273, Nov 304, Dec 334) plus its day of the month. The age is 365 times the difference of the two years, plus today's day number, minus the listing's day number, plus one for each February 29 between the two dates. Listed on 2025-12-04 and today 2026-11-28: 365 + 332 - 338 = 359 days. When the chat gives you no date for today, count to the last day of the data week and say so under the titles. A product without `listedSince` reads "not available".
- **The trend line** gives the label, then the search rank at the moments that explain it: a year ago or the first week seen, the highest week when that is not now, and now. Ranks in this line are rounded to three significant figures. When weeks were left out as fake volume, say how many and in which months. When weeks carry a fake volume warning, say that too.
- **The badge** is `monthlySold`, Amazon's "bought in past month" badge. It is a floor: 1000 is written "1,000+ a month" in the table and "a badge of 1,000+ a month" in a sentence. Never turn it into a daily number, never call it sales, never add badges together. A product without one reads "no badge", never zero. The lowest badge Amazon shows is 50+.
- **BSR is shown, not read.** Print the BSR and name its department. Do not turn a BSR into sales and do not call it healthy or weak: the member reads it. "BSR is in ..." names the department once, under the titles, when the three share it. A product from another department names its own after its BSR, in its row. Never compare BSRs across departments.
- **Price is shown, never judged.** What a price means depends on the member's costs.
- **Share of clicks / conversions** is one column with both shares of the product, from the keyword answer: first its share of the clicks after this search, `clickSharePct`, then its share of the purchases, `conversionSharePct`. Each is rounded to a whole percent: "19 % / 24 %". A share above zero that rounds to zero reads "under 1 %". The table stays at nine columns, so that it fits a chat window.
- **The "Read" line** is one or two sentences built from the flags: what the data shows, and what to check next. It never says to launch, never predicts sales or profit, and never judges a price. When a less clicked product takes more of the purchases, one more sentence always says so, with the product's place, its brand and both shares: "The second product, Brand B, takes 11 % of the purchases, against 6 % for the most clicked one." When the second and the third product both do, name the one with the larger share.

## Step 7: the report

In this order. Leave out a block that has nothing in it.

1. **The opening.** The niche, the data week, the two limits in the member's words, the counts.
   "Supplements, data week ending Nov 28, 2026. Target 10 to 25 sales a day: search rank 100,000 or better. First product: the three most clicked products average under 400 reviews. 91 keywords pass: 22 product terms and 69 brand names. With a limit of 700 reviews it would be 147."
2. **Themes**, from Step 5, in the order of their product term searches.
3. **New on this list**, from search C: the count, the window, and up to five product terms, each with its searches now and where it stood at the start of the window, or "not in Amazon's data then".
4. **The short list**, in the order of the themes: five cards, each for the lead keyword of a theme, then the next five themes as a list of one line each. A line is the theme, its lead keyword, that keyword's monthly searches, its search rank and its average reviews.
5. **Seasonal keywords**, when the check found any: one line each, with the reason.
6. **Brand names:** the count, and the five with the most searches.
7. **The holiday line**, when the data week ends between November 20 and January 5: holiday searches push everyday keywords down the search rank for a few weeks, so a dip in these weeks is not proof that demand is fading.
8. **The close**, Step 8.

The default order is by searches. When the member asks for the lowest reviews first, keep the themes and order them, and the cards with them, by the average reviews of their lead keywords, lowest first.

## Step 8: the close

- **The link** to the full list in the Keywords tab: search A's `explorerUrl`.
- **Tweak.** One line: the member can say another review limit or sales target, and you rebuild the list. Reuse the checks already made in this conversation.
- **One question, about saving:** "Save this setup so next time skips the questions? Say weekly or monthly." In the same message, say that the five checked keywords can go on their watchlist, and that the weekly email then reports how they move.
- **The run line**, last: tell the member the sentence that runs this check again, with the settings written out. To run it again, say: "Run my niche check for Supplements: 10 to 25 sales a day, first product."

When the member says yes to saving:

- Call `create_saved_view` with the name "Niche check: " plus the niche, and the search you ran as search A. Put the rhythm inside `search` as its `comparisonWindow`: "1w" for weekly, "4w" for monthly. The view then opens in the Keywords tab with the matching change columns.

  ```json
  {
    "name": "Niche check: Supplements",
    "search": {
      "schemaVersion": 1,
      "filters": {
        "categories": { "selections": [{ "kind": "custom", "id": "<custom category id>" }] },
        "rank": { "lte": 100000 },
        "averageReviews": { "lt": 400 }
      },
      "comparisonWindow": "4w"
    }
  }
  ```
- A saved check finds its niche through a custom category. When this run searched on categories that were not saved, say that saving the setup also saves the niche as a custom category, and do both on the member's yes.
- Relay the notes of the answer. Say how many of the account's saved views are now in use, from `count` and `limit`. At the cap, do not save and do not delete anything to make room: say what the member could remove, and that the written-out run line works without a saved view.
- Give the short run line: "Run my niche check for Supplements".
- When this app has a tool for scheduled tasks, offer to schedule the run line weekly or monthly. In any other app, do not mention scheduling.

When the member says yes to the watchlist, call `add_to_watchlist` with the five `searchTermId` values and report what the answer says.

## Running a saved check again

"Run my niche check for Supplements" means the member saved the setup in an earlier conversation.

1. Call `list_saved_views` and take the views whose names start with "Niche check: ". One view, or one that matches the niche the member named: use it. Several and none named: ask which. None: use the setup the member wrote out in their request, otherwise start at Step 1.
2. The view's stored filters are the setup. `customCategoryIds` is the niche. `rankMax` is the search rank limit. `reviewsMax` is the review limit, stored one below it: 399 means under 400. `window` is the rhythm: no `window` means weekly, a window of 1 week, and "4w" means monthly.
3. When the stored filters hold no custom category, the category was deleted and the view now covers every category. Say so, do not run it, and ask for the niche again.
4. Run Steps 3 to 8 without the questions. Search C uses the saved window, so "new on this list" covers the time since the last run. Do not ask to save again. End with the short run line.
5. When the member changes a limit and wants to keep it, offer to update the view with `update_saved_view`.

## Cases

| Case | What to do |
|---|---|
| No keyword passes | Say so with the count of zero, show the next tier's count, and ask before widening. |
| Fewer than ten themes | Show what there is. Do not fill the short list with brand names. |
| More than 100 keywords pass | Work on the 100 with the most searches, say so, link the full list. |
| A product in another department than the other two | Its row names its own department after the BSR. |
| The search answer carries `saveOffer` | It is the offer to save the categories as a custom category. You asked that in Step 1, so do not ask it again. The closing question about saving the setup still stands. |
| A name is taken when saving | Ask the member for another name, or offer to update the existing view. Never make one up. |
| The account cannot save | Skip every save offer and end with the written-out run line. |
| The member asks for another marketplace | The data covers Amazon US only. |
| The member asks for the full check on another keyword | Make it, within the limit of eight checks per run. |

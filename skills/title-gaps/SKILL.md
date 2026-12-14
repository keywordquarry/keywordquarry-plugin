---
name: title-gaps
description: "Finds title gaps in an Amazon niche with KeywordQuarry data: keywords shoppers search that the titles of the three most clicked products do not hold, with the missing word named, and with brand names, other languages, restricted words and spelling differences set apart. Use this skill whenever someone asks for title gaps, keywords missing from competitor titles, words to add to an Amazon title, or title optimization ideas in a niche, or asks to run their title gap check again."
---

# Find Title Gaps in Your Niche

A member names a niche. You return one report for the current data week: the keywords shoppers search that the titles of the three most clicked products do not hold, with the missing word named for each title.

A title is where a listing says what it is. When shoppers search a keyword and the three products they click most leave it out of their titles, that is an opening: for the title of a new product, or for a listing the member already sells. But most of what a filter finds is no opening at all. A brand name is missing from the titles of other brands. A Spanish search is missing from English titles. Some words are left out on purpose. And some gaps are only another way of writing a word. The value of this report is the sorting: the member sees the few real gaps first, and what was set apart, with counts.

The report shows the member where to look. The decision stays theirs, so the report never says that a word will rank a listing, and never predicts sales or profit.

The steps: the niche, one question, three searches, the sort, themes, reading the titles, the report, the close.

A real gap, in this skill, is a product term with at least one title that lacks one of its words, found by reading the titles.

## Before you start

1. **The KeywordQuarry tools.** This skill needs the KeywordQuarry connector: `list_custom_categories`, `resolve_categories`, `search_keywords` and `get_keyword_details`. The full check of a keyword, on request, also uses `get_keyword_history`, `search_products` and `get_product_details`. Some apps show the names with a prefix. If the tools are missing, tell the member that KeywordQuarry is not connected in this chat, point them to https://keywordquarry.com/help/connect-ai and stop. Do not answer from memory or from the web instead.
2. **The data week.** Every answer of `search_keywords` carries the current data week as `provenance.datasetWeek`. Use that date wherever this skill says the data week.

## Rules of the report

- **One data week.** Every filter is on the current data week. Name the data week in the first line of the report, so the member knows what "now" means.
- **Every number comes from a tool answer.** Do not estimate a value, and do not fill a gap from memory. A missing value is written "not available".
- **Searches are estimates.** Write monthly searches with "about" and three significant figures: 20,702 is "about 20,700". A search rank is exact.
- **A gap is read, not assumed.** The search flags that a title does not hold the keyword. It does not say why. Before a keyword is shown as a real gap, read its three titles and name the word that is missing.
- **Fake volume.** The search leaves out keywords flagged critical. Keep that default and do not ask about it. A keyword whose `severity` is "warning" stays in the list and is marked "(fake volume warning)".
- **Small results stay small.** Report the true count, zero included, and offer the next tier. Never loosen a filter that the member did not ask to loosen.
- **Nothing is saved without a yes** given in this conversation: no custom category, no saved view, no watched keyword.
- **The source of the product data is never named or guessed.** It is "product data".
- **Links.** Link every keyword to its `keywordUrl` and every list to its `explorerUrl` when the answer carries one. Write each as a named link, never as a bare address.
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

## Step 2: the member's stage

One answer sets the filter. Leave the question out when the member already answered it. When they say "you choose", use first product, and say that you did.

Where is the member as a seller? The stage sets the highest average review count of the three most clicked products.

| Seller stage | Average reviews |
|---|---|
| First product | under 400 |
| Already selling | under 700 |
| Established brand | under 1,000 |
| The member's own number | under that number |
| No limit | every keyword, whatever the reviews |

"No limit" is for a member who wants every gap, for example to tune the title of a listing they already sell.

A wording that works:

> One thing so the list fits you: is this your first product, are you already selling, or are you an established brand? You can also give me the highest review count you are willing to compete with, or say "no limit" to see every gap, for example to tune a listing you already sell.
>
> Say "you choose" and I use first product.

The search rank limit is fixed: 150,000 or better. Below that a keyword has too few searches for a title to be built around it. Use another rank limit only when the member names one.

## Step 3: three searches

All three carry the niche in `filters.categories.selections`, the rank limit, the review limit of Step 2, and the title filter in loose mode. They keep the default order, most searches first. With "no limit", leave `averageReviews` out of all three.

Loose mode already forgives a singular or a plural, and most differences in writing. It is the mode to use.

**A. All three titles miss the keyword.** Up to 100 keywords, in pages of 50. This example is a first product:

```json
{
  "schemaVersion": 1,
  "filters": {
    "categories": { "selections": [{ "kind": "custom", "id": "<custom category id>" }] },
    "rank": { "lte": 150000 },
    "averageReviews": { "lt": 400 },
    "titleGap": { "slots": [1, 2, 3], "quantifier": "all", "mode": "loose" }
  },
  "pageSize": 50
}
```

`pagination.totalMatches.value` is the number of keywords that all three titles miss. When more than 50 pass, read the next 50 with a second search: the same request with the rank filter starting after the last row you have, `"rank": { "gt": <search rank of the last row>, "lte": 150000 }`. The list is in search rank order, so this continues exactly where the first page ended. Page this way and not with `cursor`: the cursor is a long token, and one wrong character fails the call. Pages of 50 keep every answer small enough for every chat app to show in full. When more than 100 pass, work on the 100 you have, say so and link the full list. When the total's kind is "unknown", say that the count was not available this time and work on the rows.

**B. At least one title misses it.** The same search with `"quantifier": "any"`. Its total is the number of keywords with a title gap. The keywords that one or two titles miss are that total minus the total of search A. Read one page of 50. When search A found 100 keywords or fewer and search B found more than 50, read a second page of 50, paged like search A: with few keywords that all three titles miss, the ones that one or two titles miss carry the report.

Each row of both searches carries `titleFlags.slots`: one value for each of the three most clicked products, in the order of their clicks. `true` means the title holds the keyword, `false` means it does not, and `null` means no title is known for that product. In search B, a row whose three values are all `false` is already in list A. The other rows are the keywords that one or two titles miss.

**C. The next tier.** Search B with the next wider review limit, 400 to 700 or 700 to 1,000, and `"pageSize": 1`. Only its total is used: "86 keywords have a title gap. With a limit of 700 reviews it would be 133." Skip it at 1,000, for the member's own number and for "no limit".

## Step 4: sort the keywords

Sort every keyword of lists A and B into one of five groups. This is reading, not a tool call. Go through the groups in this order. The first one that fits takes the keyword.

1. **Brand name.** The keyword names a brand, a company, a product line or any other trademark, with or without a product word: "olly", "ritual vitamins", "nature made magnesium". The name of a branded medicine is a brand name too. A brand name is missing from the titles of other brands, and that is no opening: the shopper wants that brand.
2. **Another language.** The keyword is not in English: "colageno hidrolizado", "vitaminas para el cabello". The titles are in English, so they do not hold it.
3. **Left out on purpose.** The keyword holds a word that sellers keep out of a title because Amazon's rules restrict it. A drug or a controlled substance: "cbd gummies", "thc gummies". A medicine by its generic name: "semaglutide". A disease or a condition that the product would claim to treat or cure: "parasite cleanse", "hangover patches". A promotional word: "best", "cheap", "top rated".
4. **Only written differently.** The keyword is a misspelling, an abbreviation or another way of writing a word that titles do hold: "tumeric", "gummys", "vit d", "10k iu" for 10,000 IU. Amazon finds the products anyway.
5. **Product term.** Everything else: the keyword describes a kind of product, an ingredient, a form or a need, in plain English. "berberine gummies", "magnesium glycinate for sleep".

When you are unsure between a brand name and a product term, take product term. Step 6 settles it, because the titles show the brands. A plain kind of product stays a product term even when other keywords put a brand's name in front of it.

A kind of product can be new to you, and its name can sound like a brand. A brand has one name, and shoppers do not vary it. When the list holds one thing under several names made of everyday words, such as "ice roller for face", "face ice roller" and "ice face massager", it is a kind of product.

Only a product term can be a real gap. The other four groups stay in the report as counts with examples, so that the member sees what was set apart and can disagree.

## Step 5: themes

Group the product terms of both lists by what is being bought: an ingredient, a form or a need. A theme is one kind of product: keywords that differ only in a shape, a flavor, a color, a size, a strength or a count stay in one theme. Every product term belongs to one theme. A product term that shares its subject with no other keyword is a theme of its own.

Each theme has one lead keyword:

- A theme that holds a product term from list A is led by its list A product term with the most searches.
- Any other theme is led by its product term with the most searches.

Order the themes: first the themes with a lead from list A, by the monthly searches of the lead, then the other themes, by the monthly searches of the lead. That way the report covers different products, not five spellings of one product, and the gaps that all three titles share come first.

## Step 6: read the titles

Go through the themes in the order of Step 5 and read the titles behind each lead keyword. Stop when you have eighteen real gaps, the most the report shows, or when you have made twenty of these calls, whichever comes first.

1. Call `get_keyword_details` with the `searchTermId` of the lead keyword. Each call costs one row. Send the calls in groups, and count your real gaps after each group. The answer gives the three most clicked products with their ASIN, title, reviews, share of clicks and share of conversions.
2. For each product, compare the keyword with the title, word by word:
   - Capitals and punctuation do not count.
   - A singular and a plural are one word: "gummy" and "gummies".
   - Written together, apart or with a hyphen is one word: "blackseed", "black seed", "black-seed".
   - A number is the same with or without its comma, and with or without a space before its unit: "10000" and "10,000", "500mg" and "500 mg".
   - The order of the words does not matter.
   - Small words such as "for", "and", "with", "of" and "the" are never the missing word.

   The words of the keyword that a title then still lacks are its missing words. Before you call a word missing, look for it once more in the whole title, the end included.
3. Settle the keyword:
   - **A real gap:** at least one title lacks a word of the keyword. Count the titles that lack one. Your count decides where the keyword is shown, also when the search had flagged more titles: three is a card, one or two is a row of the table.
   - **No word is missing from a flagged title:** the title holds the keyword in another spelling or another writing. Count that title as holding it. When no title is left with a gap, move the keyword to "only written differently".
   - **A brand name after all:** a word of the keyword is the brand in the titles, or the top product takes 70 % or more of the clicks and the keyword is not a plain description of a product. When the top product takes 90 % or more of the clicks, shoppers are looking for that one product, and the keyword is its name, whatever it reads like. Move it to the brand names.
   - **One product three times:** the three titles are one product in different flavors, sizes or counts, and all three lack the same word. One seller holds this keyword, and the word is most likely the name of that product: with three titles of one collagen powder, "glow collagen powder" names that powder. Move the keyword to the brand names, unless the missing word plainly says what kind of product it is, what is in it, its form or size, or who it is for: "powder", "organic", "men".
   - **Left out on purpose after all:** the missing word is a word of that group, or the titles write around it: "157" or "bp 157" where the keyword says "bpc 157". Sellers who write around a word know why they do. Move it there.

   When a lead keyword leaves the product terms, the theme's next product term leads it, and a theme left without a product term drops out. The twenty calls still hold.

   The titles of a lead also show the brands of its theme. A keyword of the theme that holds one of those brands, also in a wrong spelling, moves to the brand names.
4. When all three titles lack the same word, say exactly that. It is the strongest form of a gap.
5. When the three products are different kinds of product, the keyword is a broad one and its gap says little. Say that in one line where you show it.

A title that the answer does not carry is written "no title known", and it is neither a gap nor a match.

A theme you did not reach is never shown as a gap. It is counted in the report, with the link to the full list.

## Step 7: the report

In this order, under these headings: "Title gaps in" with the niche, "All three titles miss it", "More title gaps", "Set apart", "Next steps". Each is a heading of the second level, and a card's own heading is one level below. Leave out a block that has nothing in it.

1. **The opening.** The niche, the data week, the rank limit, the review limit in the member's words, the counts.
   "Supplements, data week ending Nov 28, 2026. Search rank 150,000 or better. First product: the three most clicked products average under 400 reviews. 86 keywords have a title gap: all three titles miss the keyword for 29 of them, one or two titles for 57. With a limit of 700 reviews it would be 133."
   Then one sentence on the sort, with the counts of the keywords you read. Each keyword counts once, in the group it ended in: "I read 68 of them: 9 are product terms, 51 are brand names, 3 are in another language, 4 hold a word that sellers leave out on purpose, and 1 is only written differently."
2. **All three titles miss it.** One card for each real gap where all three titles lack a word, in the order of Step 5, eight cards at most. When there is none, say so in one line: "No real gap where all three titles miss the keyword."
3. **More title gaps.** One table for the other real gaps, ten rows at most: first the ones that all three titles miss and that found no room among the cards, then the ones that one or two titles miss, each in the order of Step 5.
4. **What was not read.** When themes of product terms are left that you did not reach, one line under the table: how many, and that the full list is linked at the end. A keyword whose titles you did not read is never shown as a gap.
5. **Set apart.** One table with the four groups that are not gaps.
6. **The close**, Step 8.

### The card

An example of the form. The products and numbers are made up:

```
### 1. [turmeric gummies for kids](keywordUrl)

About 20,700 searches a month, search rank 42,607. The three products average 212 reviews.

**The gap:** none of the three titles has the word "kids".

| Product | Reviews | Share of clicks | Share of conversions | Missing from its title |
|---|---|---|---|---|
| 1 | 159 | 19 % | 24 % | kids |
| 2 | 412 | 12 % | 9 % | kids |
| 3 | 65 | 8 % | 11 % | kids, gummies |

- **Product 1:** [Brand A Turmeric Curcumin Gummies with Black Pepper and Ginger, Vegan, 120 Count](https://www.amazon.com/dp/ASIN)
- **Product 2:** [Brand B Turmeric and Ginger Gummies for Adults, Sugar Free, 60 Count](https://www.amazon.com/dp/ASIN)
- **Product 3:** [Brand C Organic Turmeric Chews, 90 Count](https://www.amazon.com/dp/ASIN)

Also in this theme: [turmeric gummies](keywordUrl), about 48,200 searches, 1 of 3 titles misses it.
```

- **The layout is fixed**, so that the card reads the same in every chat window: a heading with the linked keyword, then each part as a block of its own with an empty line before it, the three products as one table, in the order of their share of clicks, and their titles as a list under the table. In a list of cards the heading carries the card's number.
- **The first line** gives the monthly searches, the search rank and `averageReviews` from the row.
- **The gap line** names the missing word. When all three titles lack the same word: "none of the three titles has the word ...". Otherwise say which titles lack which word: "titles 1 and 3 lack "kids", title 2 lacks "gummies"".
- **The table** has one row for each product: its number, its reviews, its share of clicks, its share of conversions, and the words missing from its title. A title that holds the whole keyword reads "nothing". A product without a title reads "no title known".
- **The two shares** are the product's `clickSharePct` and `conversionSharePct` in the keyword answer: its share of the clicks after this search, and its share of the purchases. Show both, each rounded to a whole percent. A share above zero that rounds to zero reads "under 1 %". A share the answer does not give reads "not available". The products stay in the order of their clicks.
- **The titles** stand under the table, because a title needs the full width: one list item for each product, in the order of the table, with "Product 1:" in bold and then the title, linked to the product's page on Amazon: `https://www.amazon.com/dp/` followed by its ASIN and nothing more. Copy the whole title, and never reword or shorten it. A square bracket in a title breaks the link, so write a round bracket in its place.
- **One product with most of the clicks.** When the first product has 70 % or more of the clicks, add one line under the titles and nothing more: "Product 1 takes about 81 % of the clicks on this keyword."
- **Also in this theme** names the theme's other product terms, each with its link, its searches and how many of its three titles miss it, from `titleFlags.slots`: the five with the most searches, and "and 4 more" when the theme has more. Leave the block out when the theme has no other product term.
- The card never says that a word will rank a listing, never tells the member to change a title, and never judges a product.

### The table of more title gaps

```
| Keyword | Searches a month | Average reviews | Titles that miss it | Missing word | Also in this theme |
|---|---|---|---|---|---|
| [ashwagandha gummies for sleep](keywordUrl) | about 12,300 | 412 | 2 of 3 | sleep | ashwagandha sleep gummies |
```

One row for each theme's lead keyword, from your reading in Step 6. "Titles that miss it" is the number of titles that lack a word. "Missing word" holds the missing words and nothing else, the word that most titles lack first. "Also in this theme" names the theme's other product terms, the three with the most searches and then "and 6 more" when there are more, or "none". Any row becomes a card when the member asks for it: its titles are already read.

### The table of what was set apart

```
| Group | Keywords | Examples |
|---|---|---|
| Brand names | 51 | olly, ritual vitamins, nature made magnesium |
| Another language | 3 | colageno hidrolizado |
| Left out on purpose | 4 | cbd gummies, hangover patches |
| Only written differently | 1 | tumeric gummies |
```

The counts are of the keywords you read. Give up to five examples for each group, the ones with the most searches. Leave out a group with no keyword. Under the table:

- This line, when the table has the group "Left out on purpose":

  > "Left out on purpose" holds words that Amazon's rules appear to restrict in a listing. A gap there is not an opening. Read Amazon's rules before you use such a word.

- Each keyword that moved to a group after you read its titles, with the reason in a few words: "dairy pill" is the brand of all three products, "nattokinase 10000 fu" is in all three titles as "10,000 FU".

## Step 8: the close

- **The links** to the Keywords tab: search B's `explorerUrl` for every keyword with a title gap, and search A's for the ones that all three titles miss.
- **Tweak.** One line: the member can say another review limit or another search rank limit, and you rebuild the list. Any row of the table can be shown as a card. Reuse the titles already read in this conversation.
- **The full check.** One line: any keyword here gets a full check of its three most clicked products on request, with their brands, Amazon's badge, listing age and the search trend. When the member asks, read `references/card.md` and follow it. Make eight of these checks at most in one conversation.
- **One question, about saving:** "Save this check so next time is one sentence? Say weekly or monthly."
- **The run line**, last: tell the member the sentence that runs this check again, with the setting written out. To run it again, say: "Run my title gap check for Supplements: first product."

When the member says yes to saving:

- Call `create_saved_view` with the name "Title gaps: " plus the niche, and the search you ran as search B. Put the rhythm inside `search` as its `comparisonWindow`: "1w" for weekly, "4w" for monthly. The view then opens in the Keywords tab as the list of every keyword with a title gap.

  ```json
  {
    "name": "Title gaps: Supplements",
    "search": {
      "schemaVersion": 1,
      "filters": {
        "categories": { "selections": [{ "kind": "custom", "id": "<custom category id>" }] },
        "rank": { "lte": 150000 },
        "averageReviews": { "lt": 400 },
        "titleGap": { "slots": [1, 2, 3], "quantifier": "any", "mode": "loose" }
      },
      "comparisonWindow": "4w"
    }
  }
  ```
- A saved check finds its niche through a custom category. When this run searched on categories that were not saved, say that saving the check also saves the niche as a custom category, and do both on the member's yes.
- Relay the notes of the answer. Say how many of the account's saved views are now in use, from `count` and `limit`. At the cap, do not save and do not delete anything to make room: say what the member could remove, and that the written-out run line works without a saved view.
- Give the short run line: "Run my title gap check for Supplements".
- When this app has a tool for scheduled tasks, offer to schedule the run line weekly or monthly. In any other app, do not mention scheduling.

## Running a saved check again

"Run my title gap check for Supplements" means the member saved the check in an earlier conversation.

1. Call `list_saved_views` and take the views whose names start with "Title gaps: ". One view, or one that matches the niche the member named: use it. Several and none named: ask which. None: use the setting the member wrote out in their request, otherwise start at Step 1.
2. The view's stored filters are the setup. `customCategoryIds` is the niche. `rankMax` is the search rank limit. `reviewsMax` is the review limit, stored one below it: 399 means under 400, and no `reviewsMax` means no limit. The view also stores the title filter. Leave it aside: Step 3 builds its three searches itself.
3. When the stored filters hold no custom category, the category was deleted and the view now covers every category. Say so, do not run it, and ask for the niche again.
4. Run Steps 3 to 8 without the question. Do not ask to save again. End with the short run line.
5. When the member changes a limit and wants to keep it, offer to update the view with `update_saved_view`.

## Cases

| Case | What to do |
|---|---|
| No keyword has a title gap | Say so with the count of zero, show the next tier's count, and ask before widening. |
| Every keyword read was set apart | Say that no real gap was found among the keywords read, show the table of what was set apart, and offer the next tier. Do not present a brand name or a restricted word as a gap to fill the report. |
| More than 100 keywords in list A | Work on the 100 with the most searches, say so, link the full list. |
| Fewer than three products seen | The row has a `null` value. Show what there is and write "no title known". |
| The member names their own product or brand | Say in the card which of the three products is theirs. Do not look for it elsewhere. |
| The member asks which word to put in their title | Show the gap and the three titles. The choice of words in a title, and Amazon's rules for it, stay with the member. |
| The search answer carries `saveOffer` | It is the offer to save the categories as a custom category. You asked that in Step 1, so do not ask it again. The closing question about saving the check still stands. |
| A name is taken when saving | Ask the member for another name, or offer to update the existing view. Never make one up. |
| The account cannot save | Skip the save question and end with the written-out run line. |
| The member asks for another marketplace | The data covers Amazon US only. |

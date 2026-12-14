# The look behind one product

Read this when a member names a product of the radar and asks how it got there. It reads four things in KeywordQuarry's data: the keywords the product wins, the searches for its own name, older listings that carry the name, and its reviews and price since it was listed. It ends in one card. The rules of the report in SKILL.md still apply.

This look sees Amazon search data and product data only. It does not see ads, social posts, deals or anything else outside Amazon search. Say so in the last line of the card, and never guess at them.

## The calls

1. `get_product_details` with the product's ASIN. One answer holds `product`, the facts; `history`, up to 60 readings of the product, oldest first; `keywords`, up to 100 keywords on which the product is one of the three most clicked products, most searched first; and `keywordsTotal`, the number of all of them.
2. `get_keyword_history` with `"weeks": 52` for one keyword: the most searched keyword that is the product's own name, as defined below. Look for it in the whole of `keywords`, not only among the first five. Skip the call when no keyword of the answer is an own name.
3. `search_products` with `{ "filters": { "titleWords": "the name" }, "sort": "listed", "dir": "asc" }`: the oldest listings whose title holds the name. Make it only when call 2 was made: when call 2 is skipped, skip this call too. The section "Older listings with its name" says which words to send.
4. The brand check of Step 5, when this conversation does not hold it for this brand yet.

Make these calls and no others. One look is one product.

## Own name or product term

Sort each of the five most searched keywords of the answer, the first five of `keywords`:

- **Own name:** the keyword holds a name that belongs to this product alone: the word that sets its brand apart, or a made-up product name that its title opens with, in any spelling. For a product of the brand "Brand A": "brand a", "branda drops", "brand a cayenne pepper".
- **Product term:** every other keyword, the names of other brands included. Words that describe the kind of product are never a name, wherever they stand. For the brand "Brand A Cayenne Pepper Softgels" the name is "brand a", and "cayenne pepper softgels" is a product term. A title that opens with a description, such as "Christmas Gift Exchange Dice Game", holds no name.

How the five sort gives the label:

| Own names among the five | Label |
|---|---|
| Three or more | found by name |
| Two | both |
| One or none | found by search |

A product with fewer than five keywords is judged on the ones it has, by the larger group, and "both" when they are equal. A product with no keyword gets the label "not in search": it is among the three most clicked products on no keyword this week.

## The searches for its name

From the history of the most searched own name, wherever it stands in `keywords`. A product found by search can have one further down its list, and its history still tells whether the name is older than the listing. When no keyword of the answer is an own name, this block is one sentence: "**Searches for its name:** none of the keywords it wins holds its own name." Then make neither call 2 nor call 3, leave the block of the older listings out, and never put a product term or a phrase of the title in the name's place.

The points are weeks, each named by its last day, `weekEndDate`, a Saturday. A week listed in `missingWeeks` means the keyword was not in Amazon's data that week. The **week of the listing** is the first week whose last day is on or after the product's `listedSince`.

- **Now:** the search rank of the last point.
- **When it was listed:** the search rank of the week of the listing. When that week is missing, the keyword was not in Amazon's data then: say so.
- **Before it was listed:** look at ALL the points older than the week of the listing, not only the oldest one, and take the best rank among them, the lowest number, with its week.

| Before the listing | The name was |
|---|---|
| No point | not searched before the listing |
| The best rank is a number above 500,000 | barely searched before the listing |
| The best rank is 500,000 or a lower number | already searched before the listing |

A name that was already searched before the listing is the most telling fact of this look: the product is new as a listing, and its name is not new to shoppers. Give the best rank and its week whenever there is a point before the listing.

The history holds 52 weeks at most. For a product listed longer ago than that, the weeks before the listing are outside it: say that the data does not reach back that far, and use no line of the table.

Ranks in this block are rounded to three significant figures.

## Older listings with its name

From call 3. A name that shoppers searched before the listing was on Amazon before this product was. Often the catalog holds the older listing, under the same brand or under another one, and its title carries the name.

This block is about the name, never about the product's age. A listing with its own ASIN is a new listing, whatever name it carries. Only shared reviews make a product an older one, and the radar's list checks those.

The words to send are the name itself, as the most searched own name spells it, without the product words: for the keyword "branda magnesium gummies" send "branda". A name of two or more words goes inside double quotes, so that its words match side by side: "\"brand a\"".

The answer lists the products whose title holds the name, the oldest listing first, with `total`.

- When `total` is above 50, the name is too common a word to tell anything. Leave this block out of the card.
- The **older listings** are the rows of this product's own department, the first part of `categoryPath`, whose `listedSince` is before this product's `listedSince`. A name can belong to an unrelated product in another part of Amazon, so a row of another department is never counted. The product itself is never one of them.
- Count them, and count how many of them carry another brand than this product's. Keep the oldest one: its listing date, its brand and its badge now. A row without `monthlySold` has no badge.

| Older listings | The block reads |
|---|---|
| None | "none. No older listing in the catalog carries "brand a" in its title." |
| One, under the same brand | "1 older listing carries "brand a" in its title, under the same brand. It was listed Mar 29, 2026, and has a badge of 10,000+ a month now." |
| One, under another brand | "1 older listing carries "brand a" in its title, under another brand. It was listed Jul 18, 2026, under the brand Brand A Labs, and has a badge of 300+ a month now." |
| Two or more | "4 older listings carry "brand a" in their title, 3 of them under another brand. The oldest was listed Nov 19, 2025, under the brand Brand C, and has a badge of 10,000+ a month now." When all stand under the same brand, the first sentence ends "all under the same brand", and the second names no brand. When all stand under another brand, it ends "all under another brand". |

An older listing without a badge reads "and has no badge now".

The data shows that these listings carry the name. It does not show who runs them: never call an older listing the same seller, a reseller or a copy. And never call the product old, a relaunch or not new because of them.

## Reviews, price and badge

From `history.points`, oldest first. Each point carries the day of the reading, `fetchedOn`.

- **Reviews:** the count at the first reading that carries one and at the last reading, each with its day.
- **Price:** the lowest and the highest `currentPriceCents` of the readings, and the price now. One price reads as one price. Prices are shown, never judged.
- **Badge:** `monthlySold` at the first reading that carries one, with its day, and now.
- **A jump in reviews:** compare the `reviewCount` of each reading with the reading before it, and take the pair with the largest rise. It is a jump when the rise is above 100 and above 30 + badge × days ÷ 300, where the badge is the product's badge now and the days are the days between the two readings: the difference of their days of the month when both fall in one month, and counted with the day numbers of Step 4 when they do not. A rise of 326 in 3 days at a badge of 4,000+: 30 + 4,000 × 3 ÷ 300 = 70, so it is a jump. A jump gets one more sentence in this block: "The reviews jumped from 27 on Oct 14 to 353 on Oct 17, more than its own sales can have brought in 3 days. Most often that means reviews came over from another listing." Without a jump, say nothing about it.

A product with one reading has no path: give the reading and say that it is the only one so far.

## The card

An example of the form. The product, the keywords and the numbers are made up:

```
### How Brand A got there

[Brand A Cayenne Pepper Softgels, 12-in-1 Botanical Formula, 30 Count](https://www.amazon.com/dp/ASIN)

Listed Oct 5, 2026. A badge of 10,000+ a month, 104 reviews, 4.0 stars, $19.99.

**How shoppers find it:** found by name. It is one of the three most clicked products on 46 keywords, and four of its five most searched hold its own name.

| Keyword | Searches a month | Its place | Share of clicks / conversions | In the top three since |
|---|---|---|---|---|
| [brand a cayenne pepper](keywordUrl) | about 148,000 | 1 | 71 % / 80 % | Oct 24, 2026 |
| [cayenne pepper softgels](keywordUrl) | about 41,300 | 2 | 18 % / 22 % | Nov 7, 2026 |

**Searches for its name:** "brand a cayenne pepper" stands at search rank 7,470 now. In the week it was listed, the week ending Oct 10, 2026, it stood at 121,000. Before the listing its best rank was 101,000, in the week ending Aug 8, 2026, so the name was already searched before the listing.

**Older listings with its name:** 2 older listings carry "brand a" in their title, 1 of them under another brand. The oldest was listed Jul 18, 2026, under the brand Brand A Labs, and has a badge of 300+ a month now.

**Reviews, price and badge:** 8 reviews on Oct 21, 104 on Dec 2. The price moved between $14.99 and $24.99 and is $19.99 now. The badge read 1,000+ a month on Oct 28 and reads 10,000+ now.

**The brand:** no older seller. This is the brand's only product with a badge.

**Read:** shoppers search for this product by name, and they knew the name before this listing went up. Two older listings already carried it, the oldest since Jul 18, 2026. So the listing is new, and the demand for its name is not. Who runs those listings is outside this data.

This look reads Amazon search data and product data only. Ads, social posts and deals are outside it.
```

- **The layout is fixed:** the heading with the brand, the linked title, the facts line, then each part as a block of its own with an empty line before it, in the order of the example: how shoppers find it with its table, the searches for its name, the older listings with its name, the reviews, price and badge, the brand, the Read, and the last line. A block that is left out leaves the order of the others as it is.
- **The facts line** takes its facts from `product`: `listedSince` written as a date, the badge, the reviews, the stars and the price. It gives no count of days since the listing.
- **The table** holds the five most searched keywords, fewer when the product has fewer. Each keyword links to its `keywordUrl`. Searches are `estimatedMonthlySearches`, written with "about" and three significant figures. "Its place" is `slot`. The shares are `clickSharePct` and `conversionSharePct`, each rounded to a whole percent, and a share above zero that rounds to zero reads "under 1 %". "In the top three since" is `streakStartedWeek`, the first week of its current run.
- **Older listings with its name** stands only when call 3 was made and its `total` is 50 or lower. With no older listing it reads: "**Older listings with its name:** none. No older listing in the catalog carries "brand a" in its title."
- **The brand** line is the brand check, with the brand's best older seller when it has one: its badge and its listing date.
- **The "Read" line** is one to five sentences built from the label, the name's searches, the older listings and the brand check: what the data shows, and nothing it does not show. It never names a cause that the data cannot see, never says to copy the product, never predicts sales or profit, and never says that the product is old or not new.
  - The first sentence follows the label. Found by name: shoppers search for this product by name. Found by search: the product wins shoppers who search for the kind of product, with its most searched product term and its place there. Both: one sentence for each half, the name first. Not in search: its badge does not show in the keywords of this week.
  - When the name was already searched before the listing, the next sentence says what was there before, from the first of these that applies: the older listings with the name in their title, with their count and the oldest listing date; the brand's older sellers; or neither, and then: "No older listing here carries the name, so shoppers learned it somewhere this data does not see." One fixed sentence follows in all three cases: "So the listing is new, and the demand for its name is not."
  - When the name was not searched or barely searched before the listing, and the product is found by name or both, the next sentence depends on the brand check. The brand has an older seller: "The name is new, but the brand already sold: its best older seller is a 60,000+ product listed Nov 3, 2025." The brand has none: shoppers learned the name within weeks. Where they learned it is outside this data.
  - When the reviews jumped, one sentence says so: "Its reviews jumped within days, so not all of them came from this listing's own sales."
  - When older listings stand under another brand, the last sentence is: "Who runs those listings is outside this data."
  - When none of these applies, the Read is the first sentence alone, or one more sentence that repeats a fact of the blocks above.
- **The last line** always stands, as in the example.

After the card, offer the look for another product of the list in one line.

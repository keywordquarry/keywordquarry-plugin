# The full check of one keyword

Read this when a member asks for the full check of a keyword from the momentum report. It looks at the three most clicked products behind the keyword and ends in one card. The rules of the report in SKILL.md still apply.

Send the calls in groups of ten or fewer, since the server allows 60 requests a minute.

## The check behind a keyword

For one keyword:

1. `get_keyword_details` with its `searchTermId`, unless this conversation already has it: the three most clicked products with their ASIN, share of clicks, reviews, rating, price and BSR (`salesRank`), the keyword's `firstSeenWeek`, and its category path, whose first part is the keyword's department.
2. One light product search for each of the three products. It gives the product's `brand`, `listedSince`, `monthlySold`, which is Amazon's badge, and `categoryPath`, whose first part is the department the BSR belongs to. Search by the product's exact BSR inside the keyword's department, and take the row with the same ASIN:

   `search_products` with `{ "filters": { "bsrMin": 16623, "bsrMax": 16623, "department": "Health & Household" }, "sort": "bsr" }`

   Keep `"sort": "bsr"`, because the default order leaves out products without a badge. When no row carries the ASIN, the product sits in another department: search again without `department`. When the product has no BSR, or it still does not show, call `get_product_details` with its ASIN. That answer is many times larger, which is why it comes last.
3. `get_keyword_history` with `"weeks": 52`: the weekly search rank and estimated searches.
4. The size of each brand, below.

Take the share of clicks from the keyword answer and the product facts from the product row. Write the brand as the product row gives it. For a product that no call finds, show what the keyword answer has and write "not available" for the rest. A product whose `enrichmentStatus` is "delisted" is no longer listed: say so in its row, and show the facts it still has.

### Brand size

A brand's size is the number of its products that carry a badge of 1,000+ a month.

- A brand you know as a large brand of the category needs no lookup. NOW Foods, Nature Made and Jarrow are established brands.
- Any other brand gets one `search_products` call with `{ "filters": { "brand": "<brand>", "monthlySoldMin": 1000 } }`. The answer's total is the number.
- **0 to 4 is a small brand, 5 to 24 a mid-size brand, 25 or more an established brand.**
- A product without a brand, or whose brand reads "Generic", is written "unbranded". It gets no lookup and counts as a small brand.
- Look a brand up once per conversation, and make fifteen lookups at most in a run. Past that, write "brand size not checked".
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
| New listing already selling | Listed within the last 12 months, and its badge reaches the member's target. |
| No sales badge | No badge, and listed more than 30 days ago. Its row reads "no badge", and the "Read" line says what that means: under 50 a month, or not shown. It matters most on the third product. |
| Weak rating | Under 4.0 stars. |

About the keyword:

| Flag | Rule |
|---|---|
| All three are small brands | From the brand sizes. |
| An established brand holds a top spot | Name the brand and its position. |
| One product owns the clicks | A share of clicks of 50 % or more. |
| No one owns the clicks | The highest share of clicks is under 25 %. |
| The average hides a strong product | One product has more than three times the member's review limit. |
| Fewer than three products seen | Say it as it is. |

### The card

An example of the form. The brands and numbers are made up:

```
### 1. [turmeric gummies](keywordUrl)

About 20,700 searches a month, search rank 42,607.

**Trend:** spiked and cooling. Rank 308,000 a year ago, 12,300 four weeks ago, 42,600 now.

| Brand | Reviews | Stars | Price | BSR | Amazon's badge | Listed | Share of clicks |
|---|---|---|---|---|---|---|---|
| [Brand A](url), small brand | 159 | 4.0 | $28.99 | 16,623 | 1,000+ a month | Dec 2025 | 19 % |
| [Brand B](url), small brand | 26 | 4.3 | $28.99 | 38,956 | 500+ a month | Sep 2026 | 12 % |
| [Brand C](url), small brand | 65 | 4.2 | $28.99 | 26,621 | 1,000+ a month | Jul 2026 | 8 % |

BSR is in Health & Household.

**Read:** three small brands, all listed within a year, all selling with under 160 reviews. No product owns the clicks. Searches are far above a year ago but well below the peak of four weeks ago, so check that they hold.
```

- **The layout is fixed**, so that the card reads the same in every chat window: a heading with the linked keyword, then each part as a block of its own with an empty line before it, and the three products as one table, in the order of their share of clicks. In a list of cards the heading carries the card's number. A single card has no number.
- **The trend line** gives the label, then the search rank at the moments that explain it: a year ago or the first week seen, the highest week when that is not now, and now. Ranks in this line are rounded to three significant figures. When weeks were left out as fake volume, say how many and in which months. When weeks carry a fake volume warning, say that too.
- **The badge** is `monthlySold`, Amazon's "bought in past month" badge. It is a floor: 1000 is written "1,000+ a month" in the table and "a badge of 1,000+ a month" in a sentence. Never turn it into a daily number, never call it sales, never add badges together. A product without one reads "no badge", never zero. The lowest badge Amazon shows is 50+.
- **BSR is shown, not read.** Print the BSR and name its department. Do not turn a BSR into sales and do not call it healthy or weak: the member reads it. "BSR is in ..." names the department once, under the table, when the three share it. A product from another department names its own after its BSR, in its row. Never compare BSRs across departments.
- **Price is shown, never judged.** What a price means depends on the member's costs.
- **Share of clicks** is rounded to a whole percent.
- **The "Read" line** is one or two sentences built from the flags: what the data shows, and what to check next. It never says to launch, never predicts sales or profit, and never judges a price.

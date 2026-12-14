# The full check of one keyword

Read this when a member asks for the full check of a keyword from the title gap report. It looks at the three most clicked products behind the keyword and ends in one card. The rules of the report in SKILL.md still apply.

Send the calls in groups of ten or fewer, since the server allows 60 requests a minute.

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

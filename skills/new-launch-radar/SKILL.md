---
name: new-launch-radar
description: "Finds the new products in an Amazon niche that are already selling, with KeywordQuarry data: products listed in the last 90, 180 or 365 days that carry at least the sales badge the member names, most sold first, with the fastest starts called out, a check of the brand behind each of the ten best sellers, and the products that only look new set apart. Use this skill whenever someone asks for new products that are selling, recent launches, new competitors, fast growing or trending new products, what launched lately in a niche, or asks to run their launch radar again."
---

# New Launch Radar

A member names a niche. You return one report: the products listed on Amazon in the last 90, 180 or 365 days that already carry the sales badge the member asks for, most sold first, with the fastest starts called out and a check of the brand behind each of the ten best sellers.

Sellers watch new launches because a product that sells well within weeks shows where demand is moving, and what a launch that works looks like today. The report shows the member which launches deserve a look. The decision stays theirs, so the report never says to copy a product or to launch one, and never predicts sales or profit.

The steps: the niche, two questions, the search, the ranking, the brand check, the report, the close.

## Before you start

1. **The KeywordQuarry tools.** This skill needs the KeywordQuarry connector: `list_custom_categories`, `resolve_categories`, `search_products`, `get_product_details` and `get_keyword_history`. Some apps show the names with a prefix. If the tools are missing, tell the member that KeywordQuarry is not connected in this chat, point them to https://keywordquarry.com/help/connect-ai and stop. Do not answer from memory or from the web instead.
2. **Today's date.** The window is counted back from today. Take the date from the chat. When the chat gives you none, ask the member for it.

## Rules of the report

- **Every number comes from a tool answer.** Do not estimate a value, and do not fill a gap from memory. A missing value is written "not available". The only things you work out yourself are the two dates and the review limits of Step 4.
- **The badge.** `monthlySold` is Amazon's "bought in past month" badge. It is a floor: 1000 is written "a badge of 1,000+ a month" in a sentence, and "1,000+" in the tables of this report, whose column is headed "Amazon's badge, a month". Never turn it into a daily number, never give it as an exact count, never add badges together. The lowest badge Amazon shows is 50+.
- **The listing date** is `listedSince`, the earliest listing date the product data holds for the product. A product can be older than this date says. It is never newer. Copy it from the product's own row and write it "Sep 10, 2026". The report shows the date, never a count of days since it.
- **Product facts are each product's latest reading.** They are not all from one day, so the report gives no date for them.
- **Small results stay small.** Report the true count, zero included, and offer the next wider search. Never loosen a filter that the member did not ask to loosen.
- **Nothing is saved without a yes** given in this conversation.
- **The source of the product data is never named or guessed.** It is "product data".
- **Links.** Link every brand to the product's `url`, its page in KeywordQuarry, and every title to the product's page on Amazon. Write each as a named link, never as a bare address.
- **Layout.** The report is read in a chat window, and chat windows differ: some join two lines that only a line break sets apart. Give every section a heading, put an empty line before every block, and use a table where this skill shows one. Never set two things apart by a line break alone.
- **Stay lean.** The connector counts rows and requests per account, and a member has a daily allowance. Make the calls this skill lists and no others. Send them in groups of ten or fewer, since the server allows 60 requests a minute. Never retry in a loop. A call that times out may be tried once more. When the server refuses a call for a limit, relay its message, show what you have so far and stop.

## Step 1: the niche

1. Call `list_custom_categories`. A custom category is the member's own saved set of Amazon categories. When one of them covers the products the member named, use it as it is. Say which one in the message with your questions, when you ask any. The opening of the report names it in any case. It fits when it holds the same kind of product, not when it only shares a word: a category of vitamins for people does not fit "dog supplements".
2. When none fits, build the niche with the member. It is a whole niche, so be thorough: go through the departments, open every branch that could hold the product, and choose the categories. Show the member what you took and which close categories you left out, so that they can change the pick. In the same message, ask whether to save the pick as a custom category under the niche's name, so that every later check uses the same categories.
   - Yes: call `create_custom_category` with that name and the selections. Search with `{ "kind": "custom", "id": "<its id>" }`.
   - No, or the account cannot save: search with the selections as they are.
3. When the member named no niche, ask which one, and offer their custom categories as choices.

Ask everything you still need in one message. When the niche needs the member's OK and Step 2 is still open, send both together.

## Step 2: how new, and selling how much

Two answers set the search. Ask for both in one message, and leave out a part the member already answered. When they say "you choose", use 90 days and 1,000+, and say that you did.

How new should the products be?

| The member says | `listedWithinDays` | A fast start was listed in the last |
|---|---|---|
| The last 90 days | 90 | 45 days |
| The last 180 days | 180 | 90 days |
| The last 365 days | 365 | 183 days |

The search takes no other window than these and 60 days, whose fast start is the last 30 days. Another number of days takes the smallest window that covers it, and you say so: 120 days becomes 180. The radar looks back one year at most.

What should a product sell at least? The answer is a badge, and it goes into `monthlySoldMin` as a number.

| The member says | `monthlySoldMin` |
|---|---|
| 500+ a month | 500 |
| 1,000+ a month | 1000 |
| 5,000+ a month | 5000 |
| The member's own number | that number |

Amazon's badges move in steps: 50, 100, 200 and so on up to 900, then 1,000, 2,000 and so on. A number between two steps finds the badges above it: 1,500 finds 2,000+ and up. A number per day is multiplied by 30 and a number per week by 4: 50 a day is 1,500 a month. The largest badge is 100,000+, so a larger number becomes 100,000, and you say so.

A wording that works:

> Two things so the list fits you:
> 1. How new should the products be: listed in the last 90 days, 180 days or 365 days?
> 2. What should a product sell at least: Amazon's "bought in past month" badge of 500+, 1,000+ or 5,000+? You can also give me your own number.
>
> Say "you choose" and I use 90 days and 1,000+.

## Step 3: the search

One search, made only once the niche and both answers of Step 2 are settled. It carries the niche in `filters.categories.selections` and sends no `sort`, because the default order is most sold first. This example is 90 days and 1,000+:

```json
{
  "filters": {
    "categories": { "selections": [{ "kind": "custom", "id": "<custom category id>" }] },
    "listedWithinDays": 90,
    "monthlySoldMin": 1000
  }
}
```

`total.value` is the number of products that pass. A total whose `kind` is "at_least" is written "at least 10,000". A page holds 50 products. Read page 1. Read a further page, with `"page": 2`, only when Step 4 asks for it, and never more than three pages in a run.

## Step 4: the ranking

Work this step out before you write the report. It turns the rows of the search into two lists: the **ranked list**, 25 products at most, and the products that are **listed recently, but not a launch**.

### The order

The answer comes most sold first. The badge moves in steps, so many products share one badge, and the answer puts those in no order that means anything. Among products with the same badge, put the better BSR first: `salesRank`, the lower number. A product without a BSR stands last among its badge.

BSRs compare only inside one department, the first part of `categoryPath`. When the rows of a badge come from more than one department, leave that badge in the order of the answer.

### The two dates

Work out two dates once, before anything else. They are the only dates this skill has you work out.

- The **first day of the window** is today minus the days of the window.
- The **fast start day** is today minus the days of a fast start, from the table of Step 2.

Count with day numbers, never by feel.

A date's day number is its day of the month plus the days before its month. Find the month in this table by its two digits in the date:

| Month in the date | Days before it |
|---|---|
| 01 | 0 |
| 02 | 31 |
| 03 | 59 |
| 04 | 90 |
| 05 | 120 |
| 06 | 151 |
| 07 | 181 |
| 08 | 212 |
| 09 | 243 |
| 10 | 273 |
| 11 | 304 |
| 12 | 334 |

2026-06-30 has the day number 151 + 30 = 181. 2026-12-09 has 334 + 9 = 343.

To go back from today, take the days from today's day number and turn the result into a date: the last row of the table whose number is below the result is the month, and what is left is the day of the month. A result under 1 lies in the year before: add 365 to it. For 365 days the first day of the window is today's date one year back.

Today 2026-12-09 and a window of 90 days: 343 - 90 = 253. The last number below 253 is 243, the month 09, and 253 - 243 = 10, so the first day of the window is 2026-09-10. A fast start is 45 days: 343 - 45 = 298. The last number below 298 is 273, the month 10, and 298 - 273 = 25, so the fast start day is 2026-10-25.

### Months listed

The review check needs to know how long a product has been listed, in whole months, rounded up. It is a working number, and the report never shows it.

Count the months from the listing's month to today's month, with 12 for each year between them. Then add one when today's day of the month is after the listing's day of the month. Today is 2026-12-09 in these examples:

- Listed on 2026-09-28: September to December is 3. The 9th is not after the 28th, so 3 months.
- Listed on 2026-09-05: September to December is 3. The 9th is after the 5th, so 4 months.
- Listed on 2026-12-01: the same month is 0. The 9th is after the 1st, so 1 month.
- Listed on 2025-12-20: one year is 12. The 9th is not after the 20th, so 12 months.

A product with an earlier listing date never has fewer months than a product with a later one.

### Versions of one listing

Amazon lists the sizes, flavors and pack counts of one product as products of their own, and they share one pool of reviews. Left alone, one launch fills several places of the list. So a row that is a **version** of an earlier row takes no place of its own.

Go down all the rows you read, in their order. A row is a version of an earlier row when all four hold:

- the two rows have the same brand;
- each has 100 reviews or more;
- their stars are the same;
- their review counts differ by less than a tenth of the larger count.

7,118 and 6,846 reviews, the same brand, both 4.4 stars: the difference is 272, and a tenth of 7,118 is 712, so the second row is a version of the first. 2,831 and 2,499 reviews: the difference is 332, and a tenth of 2,831 is 283, so they are two products.

Compare a row only with the earlier rows of its brand that are not versions themselves, the first of them first. A brand that stands once among the rows needs no comparison. The earlier row stands for the product: its badge, its listing date and its reviews are the product's. A version gets no review check and no place in either list. Keep its badge for the product's title line.

Versions are found among the rows of the search only. A brand's answer in Step 5 is read for the brand check and the twin, and for nothing else.

### The review check

A new listing earns its reviews from its own sales. A product with far more reviews than its sales can have brought is usually an older product under a new listing: its reviews came over from a listing that was there before. It is not a launch, so it takes no place in the ranking.

The limit is 30 reviews, plus one review for every ten units the product can have sold since it was listed, with its badge taken as the sales of each month:

`limit = 30 + badge × months listed ÷ 10`

A badge of 1,000+ and 2 months listed: 30 + 1,000 × 2 ÷ 10 = 230. A badge of 3,000+ and 3 months listed: 30 + 3,000 × 3 ÷ 10 = 930, so a product with 2,555 reviews fails.

- A product with more reviews than its limit goes to the list "Listed recently, but not a launch".
- A product with 30 reviews or fewer passes without a calculation, and so does a product without a review count.
- A product that fails gets its limit worked out a second time, from its own row, before it goes on the second list. The report shows that limit.

### The two lists

Go down the rows that are not versions, in their order, and check each one, until 25 products have passed or the rows end. The products that passed are the ranked list: the first ten are the **ten best sellers**, the rest are **the next 15**. Every product that failed on the way is on the second list, in the same order. Rows after the 25th product that passed get no review check. A version among them still counts as a version of its product.

Two cases need the next page, while the search found more products than you have read:

- The rows you read end before 25 have passed. Read the next page and go on.
- The last product of the ranked list has the same badge as the last row you read: the page cut that badge in two. Read the next page.

After a further page, order all the rows again, find the versions again and take the two lists again.

## Step 5: the brand behind each of the ten

A launch reads differently when its brand already sells: older products bring shoppers who know the brand. So each of the ten best sellers gets a brand check. The next 15 get none. The same check finds a product of the ten that is only a new version of an older one, and takes it off the list.

The check reads against the first day of the window, from Step 4.

Make one call for each brand among the ten, with the brand inside double quotes, so that its words match exactly and in this order:

`search_products` with `{ "filters": { "brand": "\"Brand Name\"" } }`

The answer lists the brand's products that carry a badge, most sold first, 50 at most. It can hold other brands whose name holds the same words: count only the rows whose `brand` is this brand, whatever the capitals. Of those, the **older sellers** are the rows whose `listedSince` is before the first day of the window, and the rows without a `listedSince`. A row listed on the first day itself is inside the window, so it is not an older seller.

| What the answer shows | The brand check reads |
|---|---|
| No older seller | no older seller |
| One or more older sellers | the count: "1 older seller", "16 older sellers" |
| Older sellers, and `total` is above 50 | the count of the page with "at least": "at least 44 older sellers" |
| No older seller, and `total` is above 50 | no older seller in its top 50 |

- The answer is most sold first, so the first older row of a brand is its best older seller. Keep its badge and its `listedSince`. When it has no `listedSince`, give its badge alone.
- Look every brand up, a famous one too, and send the brand exactly as the product row writes it, even when it reads like a product name. The brand check is a count from the data, never what you know about a brand.
- "No older seller" is what the data shows: no product of this brand with a badge was listed before the window. Never write "new brand" for it. A name can be older than its first listing here, and the data does not show that in this step.
- A product without a brand, or whose brand reads "Generic", is "unbranded" and gets no lookup.
- Look a brand up once per conversation, and make 15 lookups at most in a run. Past that, the brand check reads "not checked".

### A product that shares its reviews with an older listing

The same answer shows one more thing. Amazon shows one pool of reviews on every version of a product. So when an older listing of the brand carries the same reviews as a product of the ten, that product is a new version of an older one. It is not a launch.

For each product of the ten, look through its brand's rows for a **twin**: a row whose `listedSince` is before the first day of the window, and for which all three hold:

- the product and the row each have 100 reviews or more;
- their stars are the same;
- their review counts differ by less than a hundredth of the larger count.

8,620 and 8,620 reviews, both 4.4 stars: a twin. 2,048 and 2,035 reviews, both 4.4 stars: the difference is 13, and a hundredth of 2,048 is 20, so a twin. 1,134 and 1,153 reviews: the difference is 19, and a hundredth of 1,153 is 11, so no twin. This test is stricter than the one for versions, because a brand's answer holds up to 50 products, and two that have nothing to do with each other can have counts that are close.

A product with a twin leaves the ranked list and goes on the second list. Keep the twin's listing date for the report. When several rows are twins, keep the first of the answer. The second list stays in the order of the rows: a product that stood before another in Step 4 stands before it there too.

The next product of the ranked list then moves up into the ten and gets its own brand check, twin included. The ranked list is one product shorter for each product that left, and no further page is read to fill it.

## Step 6: the report

In this order. Leave out a block that has nothing in it.

### 1. The opening

The heading of the report is "New Launch Radar: " and the niche. Under it one line: the niche, the window with its first day, the badge, the count. A niche that is one of the member's custom categories is written with its name and "your custom category". A niche built in this conversation is written with its name alone: "Dog supplements. Listed on or after Jun 12, 2026, the last 180 days, with a badge of 500+ a month: 39 products."

```
## New Launch Radar: Supplements

Supplements, your custom category. Listed on or after Sep 10, 2026, the last 90 days, with a badge of 1,000+ a month: 41 products.
```

### 2. The ten best sellers

One table, then the titles as a list, then one paragraph of notes. An example of the form. The products, brands and numbers are made up:

```
## The ten best sellers

| # | Brand | Brand check | Amazon's badge, a month | Listed | Reviews / stars | Price | BSR | Keywords |
|---|---|---|---|---|---|---|---|---|
| 1 | [Brand A](url) | no older seller | 10,000+ | Oct 5, 2026 | 104 / 4.0 | $19.99 | 3,244 | 46 |
| 2 | [Brand B](url) | 3 older sellers | 2,000+ | Sep 16, 2026 | 197 / 4.5 | $26.09 | 2,081 | 2 |

- **Product 1:** [Brand A Cayenne Pepper Softgels, 12-in-1 Botanical Formula, 30 Count](https://www.amazon.com/dp/ASIN)
- **Product 2:** [Brand B Aged Garlic Extract Softgels, Odorless, 300 Count](https://www.amazon.com/dp/ASIN). Another version of it passes this search too, with a badge of 1,000+.

Brand check counts the brand's other products with a badge that were listed before this window. BSR is in Health & Household. Keywords is the number of keywords on which the product is one of the three most clicked products this week. Versions are other sizes, flavors or pack counts of one product. They share its reviews, which is how the radar tells them, and they take no place of their own.
```

- **The layout is fixed**, so that the report reads the same in every chat window: the heading, the table in the order of the ranking, the titles as a list under it, then the notes. Those are four blocks, each with an empty line before it. The notes are ONE paragraph, its sentences in the order of the example: the brand check, the BSR, the keywords, then the sentences that apply only sometimes.
- **Fewer than ten.** When the ranked list holds fewer than ten products, the heading reads "The best sellers", the table holds them all, and "What stands out" reads from them.
- **The brand** links to the product's `url`. A product without a brand reads "unbranded" there. **Brand check** is the result of Step 5. When a brand check reads "at least", add one sentence to the end of the notes: "A count with "at least" means the check read only the first 50 products of the brand search, so the brand can have more."
- **Listed** is the product's `listedSince`, copied from its own row and written "Oct 5, 2026".
- **Reviews / stars** is `reviewCount`, then `averageRatingX10` divided by ten: "104 / 4.0". A missing value reads "not available". When both are missing, the cell reads "not available" once.
- **Price** is `currentPriceCents` as dollars. A product whose `enrichmentStatus` is "no_price" reads "none": the listing has no offer with a price at the moment. When a row reads so, add one sentence to the end of the notes: "A price of none means the listing has no offer with a price right now."
- **BSR is shown, not read.** Print `salesRank` and name its department once, in the notes. A product from another department names its own after its BSR, in its row. Do not turn a BSR into sales and do not call it healthy or weak.
- **Price is shown, never judged.**
- **Keywords** is `keywordCount`.
- **The titles** stand under the table, because a title needs the full width: one list item for each product, in the order of the table, with "Product 1:" in bold and then the title, linked to the product's page on Amazon: `https://www.amazon.com/dp/` followed by its ASIN and nothing more. Copy the whole title, and never reword or shorten it. A square bracket in a title breaks the link, so write a round bracket in its place. When a product has no title, its ASIN is the text of the link.
- **Versions.** A product of the ranked list that has versions gets one more sentence at the end of its list item, with their badges, largest first: "- **Product 1:** [title](link). Other versions of it pass this search too, with badges of 20,000+, 20,000+, 10,000+ and 9,000+." One version reads: "Another version of it passes this search too, with a badge of 7,000+." The badges are listed, never added up. The first list of titles that holds such a sentence says once what a version is: "Versions are other sizes, flavors or pack counts of one product. They share its reviews, which is how the radar tells them, and they take no place of their own." Under the ten best sellers these two sentences end the notes, as in the example. Under the next 15 they are a paragraph of their own under the titles.

### 3. What stands out

A short list under the heading "What stands out". Each line is a fact from the ten. An example of the form, for a window of 90 days:

```
## What stands out

- **Fast starts, listed on or after Oct 25, 2026:** Product 7, Brand G, 2,000+, listed Nov 4, 2026.
- **No older seller:** Product 1, Brand A, 10,000+. Product 7, Brand G, 2,000+. None of these brands had a product with a badge before the window.
- **Brands that already sell:** Product 2, Brand B, has 3 older sellers. Its best is a 6,000+ product listed Aug 22, 2026.
- **Few keywords:** Product 2, Brand B, 2,000+, is among the three most clicked products on 2 keywords. It carries that badge while it wins almost no keyword.
```

Use only the lines that apply, in this order. Each product is written as in the example, with commas and without brackets:

| Line | Rule |
|---|---|
| **Fast starts** | The label names the fast start day of Step 4: "Fast starts, listed on or after Oct 25, 2026". Every product of the ten whose listing date is that day or a later one, each with its badge and its listing date. When none is, the line names the newest of the ten in the same way: "none. The newest is Product 2, Brand B, 2,000+, listed Sep 16, 2026." |
| **No older seller** | Every product of the ten whose brand check reads "no older seller", each with its badge. One sentence then says what the fact is: none of these brands had a product with a badge before the window. |
| **Brands that already sell** | Every product of the ten whose brand has one to four older sellers: the brand, and its best older seller's badge and listing date. Larger brands are not named here. |
| **Few keywords** | Every product of the ten with two keywords or fewer, each with its badge. One sentence then says what the fact is: the product carries that badge while it is among the three most clicked products on almost no keyword. Do not say where its sales come from. |

When two products of the ten share a brand, the lines "No older seller" and "Brands that already sell" name the brand once, with both numbers: "Products 1 and 4, Brand A, have 1 older seller."

### 4. The next 15

One line of introduction: "These products got no brand check, so a new version of an older product can still stand among them." Then the same table without the "Brand check" column, numbered on from 11, and the titles as a list under it in the same form. When fewer than 15 products follow the ten, the heading gives their true count: "The next 8". The notes are not repeated. Only when a price of none or a version shows here and the notes under the ten do not hold its sentence yet, that sentence stands as a paragraph under these titles.

### 5. Listed recently, but not a launch

Only when the second list holds a product. One line of introduction: "These products were listed inside the window, but their reviews did not start with this listing. Most often the listing is new and the product is not." Then one table, the first five of the second list at most, in its order:

```
| Brand | Amazon's badge, a month | Listed | Reviews | Why |
|---|---|---|---|---|
| [Brand C](url) | 1,000+ | Sep 11, 2026 | 76,026 | a launch could have 330 at most |
| [Brand D](url) | 10,000+ | Feb 17, 2026 | 8,620 | shares its reviews with a listing of Feb 14, 2024 |
```

"Why" is the reason the product stands here. A product that failed the review check reads "a launch could have 330 at most", with its limit. A product with a twin reads "shares its reviews with a listing of Feb 14, 2024", with the twin's listing date.

The titles follow as a list in the order of the table. These products have no number, so each title is led by its brand in bold: "- **Brand C:** " and then the linked title. When the second list holds more than five, one line under the titles says how many more it holds: "17 more products that sell as much as the ones in this report were set apart for the same reasons." One more reads: "1 more product that sells as much as the ones in this report was set apart for the same reasons."

### 6. The close

Step 7.

## Step 7: the close

Under the heading "What next", a list of up to four lines with these labels, in this order. An example of the form:

```
## What next

- **The full list:** all 72 products are in the Products tab of KeywordQuarry. Under "Leaf categories", choose your custom category Supplements, then set "Listed within 90 days" and "Monthly sold (at least)" to 1,000+.
- **Another setting:** name another window or another badge, and I run it again.
- **A closer look:** want to see how one of these got there? Name a product, and I look at the keywords it wins, the searches for its name, older listings that carry the name, and its reviews and price since it was listed.
- **Run it again:** say "Run my launch radar for Supplements: 90 days, 1,000+ a month."
```

- **The full list** stands only when the search found more products than the report shows. It gives the count of the search. Do not work out how many are missing from the report. A niche that was built in this conversation and not saved reads "choose the categories of this niche" in the place of the custom category. Never name a wider category than the niche holds.
- **Another setting** always stands. In the two small cases of the table "Cases" it gives the count of a wider search.
- **A closer look** stands whenever a product is ranked. It is the one question of the report. When the member names a product, read `references/launch-story.md` and follow it.
- **Run it again** always stands, last, with the niche and both settings written out, so that the sentence alone runs this radar again. Add nothing after the list.
- When the member says they are done, thank them and stop. Make no further offer.

## Running it again

"Run my launch radar for Supplements: 90 days, 1,000+ a month" holds the whole setup. Find the niche in Step 1, skip the questions of Step 2, and run Steps 3 to 7. When the request names only the niche, ask the two questions.

## Cases

| Case | What to do |
|---|---|
| One to nine products are ranked | Show what there is. Then make one more search: the same one with the next longer window, so 90 days becomes 180 and 180 becomes 365. At 365 days, keep the window and take the next lower badge of 5,000+, 1,000+ and 500+. Read only its `total`. Give that count in the close, in the line "Another setting": "**Another setting:** the last 180 days hold 7 products with a badge of 10,000+. Say so and I run that, or name another window or badge." At 365 days and 500+ or lower there is nothing wider, so the line stays as it is. Never widen without the member's word. |
| No product is ranked | The report is the opening with its count, the block "Listed recently, but not a launch" when the search found products and all of them failed the check, and the close without the line "A closer look". The line "Another setting" gives the count of the wider search, found as in the case above. The products of that wider search are not shown. |
| A niche where Amazon shows few badges | Books, music and video carry the badge on few products, so the radar finds little there. Say so. |
| A category fails with CATEGORY_NOT_AVAILABLE | Leave that category out, say which one, and search with the rest. |
| The search answer carries `saveOffer` | It is the offer to save the categories as a custom category. You asked that in Step 1, so do not ask it again. |
| The member asks for products older than a year | The radar looks back 365 days at most. Say so and offer 365 days. |
| The member asks for another marketplace | The data covers Amazon US only. |
| The member asks for the look behind a product that is not on the list | Make it, when the product has an ASIN: `references/launch-story.md`. |

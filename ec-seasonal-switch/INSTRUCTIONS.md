# EC Seasonal Campaign Switch Skill

A checklist-based workflow for switching seasonal campaigns on Amazon (and other e-commerce platforms) without missing any steps. Based on real campaign data from Valentine's → White Day → Mother's Day transitions.

## Seasonal Switch Timeline

Count back from the event's D-Day:

| Timing | Tasks |
|--------|-------|
| D-30 | Keyword research, strategy planning |
| D-21 | Draft product title changes, test upload |
| D-14 | Apply bulk title changes, swap ad keywords, create new campaigns |
| D-7 | Launch ads at full scale, begin bid adjustments |
| D-3 | Apply peak-period budget boost |
| D-Day | Intensive monitoring |
| D+1 to D+3 | Handle last-minute demand surge |
| D+7 | Begin prep for next seasonal event |

## Phase 1: Research & Preparation (D-30 to D-21)

### 1-1. Keyword Research
- Pull Amazon autocomplete suggestions (type the event name in the search bar)
- Categorize keywords by intent:
  - Purchase intent: "gift for mom", "Mother's Day present"
  - Target audience: "wife", "girlfriend", "boss"
  - Use case: "chocolate box", "gift set", "luxury"
  - Price: "under $30", "premium"

### 1-2. Analyze Previous Year Data
- Amazon Ads: Check ROAS and keyword performance from the same event last year
- **Important**: Search by last year's campaign name to reference structure

### 1-3. Product Title Strategy
Decide the replacement rules for seasonal keywords.

Example (Valentine's → Mother's Day):
- "Valentine's" → "Mother's Day"
- "for him/her" → "for Mom"
- "romantic" → remove or replace with "heartfelt"
- Prepend: "Mother's Day Gift | [Brand Name]"

## Phase 2: Amazon Product Title Bulk Update (D-21 to D-14)

### 2-1. Get the Template
1. Seller Central → Catalog → "Download a spreadsheet"
2. Download the template (.xlsx or .xlsm) for your product category
3. **Keep only the columns you're changing — leave others blank** (prevents errors)

### 2-2. Edit Product Titles
- Edit only the `item_name` column
- Keep required columns (SKU, product-id, etc.) unchanged
- Leave all other columns blank

### 2-3. Upload & Verify
1. Seller Central → Catalog → "Upload a spreadsheet"
2. After processing, download the Listing Quality Report to verify all titles updated
3. **Verify by**: grep/filter the report's `item-name` column for the new seasonal keyword

### Lessons Learned
- Use templates provided by the seller when possible — custom templates may cause format errors
- Browse node changes should be done in a separate file from title changes
- Verify via report download, not the "Manage Inventory" screen (can be delayed)

## Phase 3: Amazon Ads Campaign Switch (D-14 to D-7)

### 3-1. Pause Old Campaigns
- Pause campaigns that were specific to the previous event
- Keep evergreen/always-on campaigns running
- **Campaigns with an end date set can be left alone** — they'll end automatically

### 3-2. Create New Campaigns
Use bulk sheets or the UI. Refer to `amazon-sp-bulk-ads-en` skill.

Recommended structure (based on real results):
- **Auto campaign**: Discovery — find new converting keywords, lower budget
- **Manual campaign**: Performance — use top ROAS keywords from last year

### 3-3. Bidding Strategy
- Launch: Use "Dynamic bids — up and down" (not enough data yet for rules-based)
- After 1 week: Switch to "Rules-based bidding" once data accumulates
  - Set ROAS target at ~80% of last year's result to start conservatively

### Bid Guidelines (adjust by category)
- Normal period: $0.30–$0.50 CPC
- Event peak: $0.50–$0.70 CPC
- Hard cap: $1.00 CPC

## Phase 4: Budget Management & Monitoring (D-7 to D+3)

### 4-1. Budget Boost
- Amazon Budget Rules: Increase budget by 50% starting 1 week before the event
- Set a daily budget cap to avoid overspending on peak days

### 4-2. Monitoring Schedule
- Amazon: Check performance every 1–2 hours on peak days
- ROAS thresholds:
  - ROAS ≥ 1.2x target → consider increasing budget/bids
  - ROAS ≤ 1.0x target → hold or reduce

### 4-3. Negative Keywords
- Add competitor brand names if they generate clicks but zero sales
- Add clearly irrelevant terms discovered in Search Term Report

## Phase 5: Post-Event Review (D+7)

### 5-1. Record Results
Save to your memory/notes:
- Total ROAS, revenue, ad spend for the event period
- Top 10 and worst 10 keywords by ROAS
- Best and worst SKUs by CVR
- Budget utilization rate

### 5-2. Hand Off to Next Event
- Save high-performing keyword list for reuse
- Document what failed and why
- Set a reminder/cron for the next event's D-30

## Annual Seasonal Calendar (US/Global)

| Event | Peak Date | Prep Start |
|-------|-----------|-----------|
| Valentine's Day | Feb 14 | Jan 15 |
| Mother's Day | 2nd Sun in May | Mid-April |
| Father's Day | 3rd Sun in June | Mid-May |
| Back to School | Aug–Sep | Mid-July |
| Halloween | Oct 31 | Early Oct |
| Thanksgiving / Black Friday | Late Nov | Early Nov |
| Christmas | Dec 25 | Mid-Nov |
| New Year | Jan 1 | Mid-Dec |

## Related Skills
- `amazon-sp-bulk-ads-en` — SP Ads bulk sheet creation
- `amazon-seller-central` — Amazon product listing & advertising

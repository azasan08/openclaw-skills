# Amazon SP Ads Bulk Upload Skill

Create Sponsored Products campaigns, ad groups, product ads, keywords, and negative keywords using Amazon Advertising bulk sheets — all in one workflow.

## Critical Rules (Breaking these causes 100% upload errors)

1. **Two-phase upload is mandatory** — Create campaigns + ad groups first → get real IDs → then add products/keywords
2. **Never use placeholder IDs** — Campaign IDs and ad group IDs must be real numeric values from Amazon
3. **Always include parent entity rows** — Child rows (product ads, keywords) require a parent "update" row in the same sheet
4. **Match type values must be exact** — See table below

## Match Type Reference

| Type | Correct Value |
|------|--------------|
| Exact | `Exact` |
| Phrase | `Phrase` |
| Broad | `Broad` |
| Negative Exact | `Negative exact` |
| Negative Phrase | `Negative phrase` |

> ⚠️ Always verify match type strings by downloading an existing bulk sheet from your account — field values can differ by marketplace.

## Step-by-Step Workflow

### Phase 1: Create Campaigns + Ad Groups

Build a bulk sheet (.xlsx) with the following rows and upload:

```
Row 1: Campaign (Operation = Create)
  Required: Campaign Name, Daily Budget, Start Date (YYYYMMDD), End Date,
            Targeting Type (Manual / Auto), Bidding Strategy, State (enabled)

Row 2: Ad Group (Operation = Create)
  Required: Campaign ID (same row reference), Ad Group Name,
            Default Bid, State (enabled)
```

After upload, **download the bulk sheet** to retrieve real Campaign IDs and Ad Group IDs.

### Phase 2: Add Products & Keywords

Using real IDs from Phase 1, build a second sheet:

```
Row order (keep this sequence):
1. Campaign row (Operation = Update)   ← parent row required
2. Ad Group row (Operation = Update)   ← parent row required
3. Product Ad rows (Operation = Create) × number of SKUs
4. Keyword rows (Operation = Create) × keywords × match types  ← Manual campaigns only
5. Negative Keyword rows (Operation = Create) × negative keywords
```

For Auto + Manual campaign combo, repeat this block once per campaign.

## Bid Strategy Guidelines

| Match Type | Relative Bid | Example (base $1.00) |
|-----------|-------------|----------------------|
| Exact | 100% | $1.00 |
| Phrase | 80% | $0.80 |
| Broad | 55% | $0.55 |

Run Broad match at low bids paired with negative keywords.

## Key Column Names

```
Record ID, Record Type, Campaign ID, Campaign Name,
Campaign Daily Budget, Campaign Start Date, Campaign End Date,
Campaign Targeting Type, Ad Group ID, Ad Group Name,
Ad Group Default Bid, SKU, Keyword or Product Targeting,
Match Type, Keyword Bid, Operation, State
```

When column names are unclear, download an existing campaign's bulk sheet for reference.

## Pre-Upload Checklist

- [ ] Campaign IDs and Ad Group IDs are real numeric values (not placeholders)
- [ ] Parent rows (Campaign + Ad Group "Update" rows) are present
- [ ] Match type values are spelled correctly
- [ ] Dates are in `YYYYMMDD` format
- [ ] Bid amounts follow Exact > Phrase > Broad order
- [ ] Negative keywords are added to both Auto and Manual campaigns
- [ ] No typos in SKUs
- [ ] **State column (`enabled`) is filled for ALL rows** — including negative keywords; empty = upload error

## Post-Launch Follow-Up

- **Week 1**: Pull Search Term Report — check Broad match for irrelevant queries → add negatives
- **Week 2**: Review ROAS, adjust bids
- **1 week before end date**: Check budget pacing

## Common Errors & Fixes

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| All rows rejected | Missing parent "Update" rows | Add Campaign + Ad Group update rows above child rows |
| "Invalid ID" | Using placeholder or wrong ID | Re-download bulk sheet to get real IDs |
| Match type error | Wrong string (e.g. "exact match" instead of "Exact") | Check exact string from downloaded bulk sheet |
| State error | Empty State column | Fill `enabled` in all rows including negatives |

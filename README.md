# US ED Telehealth Seller Terms (EDmedPrices.com, December 2026)

DOI: [10.5281/zenodo.25199489](https://doi.org/10.5281/zenodo.25199489) · Data: [CSV](data/ed-seller-terms-2026-12-14.csv), [JSON](data/ed-seller-terms-2026-12-14.json) · License: CC BY 4.0

What 51 US sellers of erectile dysfunction treatment (online clinics, cash pharmacies, compounders and makers) say on their own pages about the terms around the medicine: the visit fee, membership, the states they serve, how to cancel, shipping, how the prescription happens, paying with an HSA or FSA, insurance, and buying without a subscription.

- 234 rows, one per seller and topic.
- Every `quote` is copied word for word from the seller's own page at `source_url`, read on `read_on` (30 Nov to 14 Dec 2026). A quote that was not found word for word in the saved page was left out.
- `verdict` reads a payment quote: accepts / eligible (HSA/FSA), accepted / not-accepted / not-required (insurance), one-time / not-required (subscription).
- `usd` is a stated visit fee or membership price; `all_50_states` and `excluded_states` read a states quote.
- `edmedprices_page` is the seller's page on EDmedPrices.com, where these terms sit beside its current prices.

Companion dataset (prices): [10.5281/zenodo.25198388](https://doi.org/10.5281/zenodo.25198388), live at [edmedprices.com/data](https://edmedprices.com/data).
Live comparison: [edmedprices.com/providers](https://edmedprices.com/providers). Method: [edmedprices.com/methodology](https://edmedprices.com/methodology).

License: CC BY 4.0. Credit "EDmedPrices.com" with a link to [edmedprices.com](https://edmedprices.com).
Terms change: check the seller's own page before relying on one. Not medical advice.

## What the prices show

The [December 2026 study of clinic and pharmacy prices](https://founden-bot.github.io/us-ed-treatment-price-study-2027/) compares one lowest advertised dose price per seller. For generic sildenafil, the median at clinics was $2.25 versus $0.23 at pharmacies, a ratio of 9.8. For as-needed generic tadalafil, the corresponding figures were $2.54 and $0.43, a ratio of 5.9. Separate fees are excluded.

The [refill study](https://founden-bot.github.io/us-ed-refill-costs/) compares three monthly orders with one three-month agreement for the same product and dose count. Download the [matched data and verification script](https://github.com/founden-bot/us-ed-refill-costs) to recalculate the differences.

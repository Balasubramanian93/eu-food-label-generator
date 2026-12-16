# EU Food Label Generator

A free browser tool for drafting and checking EU packaged-food labels.

## What it does

- Search 2,887 generic foods from McCance & Widdowson's Composition of Foods Integrated Dataset (CoFID) 2021.
- Cross-check a product or ingredient across CoFID, live Open Food Facts branded products, manual supplier/lab values, and optionally USDA FoodData Central using your own API key (BYOK). Sources are shown side by side with ranges, disagreement flags, a reasoned recommendation, and explicit user choice — nothing auto-applies.
- Build a recipe from ingredient weights and finished yield weight to estimate nutrition per 100 g.
- Enter supplier or laboratory nutrition values manually instead.
- Generate a back-of-pack label in Regulation (EU) No 1169/2011 order.
- Emphasise EU-14 allergens in the ingredients list.
- Check common problems such as missing mandatory nutrients, saturates exceeding fat, sugars exceeding carbohydrate, and implausible values such as fibre declared as 0.0 g for chick peas.
- Export the label as SVG or text.

Everything runs in the browser. No account is required and entered recipe or label data is not sent to a server by this tool. Cross-check searches send only the search term/barcode to Open Food Facts, and to USDA only if you add your own USDA API key. No shared or embedded API key is included; a BYOK key is stored only in your browser and sent only to USDA. Protect that key, especially on a shared browser profile, and clear it when finished.

## Important limitation

This is a drafting and sanity-checking aid, **not legal certification and not a substitute for supplier specifications, laboratory analysis, or advice from a food-labelling specialist**. Database and recipe-calculated values are estimates. Verify the final artwork, allergen controls, claims, QUID, date marking, business details, language requirements, and product-specific rules before printing or selling food.

## Data source

Ingredient data: McCance & Widdowson's Composition of Foods Integrated Dataset (CoFID) 2021, Public Health England / Office for Health Improvement and Disparities. Contains public sector information licensed under the Open Government Licence v3.0.

Source: https://www.gov.uk/government/publications/composition-of-foods-integrated-dataset-cofid

Branded-product cross-check data: Open Food Facts, available under the Open Database License (ODbL). Crowd-sourced values can be wrong and must be verified. https://world.openfoodfacts.org

Optional USDA cross-check data: U.S. Department of Agriculture, Agricultural Research Service, FoodData Central (CC0), accessed only with the user's own API key. https://fdc.nal.usda.gov

## Live site

https://balasubramanian93.github.io/eu-food-label-generator/

# Protein Price Tracker (India)

Daily-updated protein powder prices scraped from Indian D2C brand stores and
Nutrabay via a [GitHub Actions](.github/workflows/daily-price-check.yml) cron
job. Data sources and rationale: see [SOURCES.md](SOURCES.md).

**Last checked:** 2026-12-22 15:49 IST

Full history: [`data/history.csv`](data/history.csv) &middot; latest snapshot:
[`data/latest.json`](data/latest.json)

<details>
<summary>Run it yourself / add more sources</summary>

```bash
pip install -r requirements.txt
python -m scraper.main
```

Add or remove sites in [`scraper/config.py`](scraper/config.py) — Shopify D2C
brands just need a store URL added to `SHOPIFY_STORES`, no code changes.
See [SOURCES.md](SOURCES.md) for why each current source was chosen (and
why Amazon/Flipkart/HealthKart/BigBasket aren't scraped).

</details>

---

## AS-IT-IS Nutrition

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| AS-IT-IS ONE Brown Rice Protein - 27g Protein per Serving - Plant Protein - Single-Ingredient, Unflavoured (35g) | ₹175 | ₹122 | 30% | - | ✅ | [view](https://asitisnutrition.com/products/as-it-is-nutrition-brown-rice-protein-80-designed-as-meal-supplement-lab-tested-unflavoured) |
| AS-IT-IS ONE Pea Protein Isolate - 29g Protein per Serving - Plant Protein - Single-Ingredient, Unflavoured (36g sachet) | ₹175 | ₹122 | 30% | - | ✅ | [view](https://asitisnutrition.com/products/as-it-is-nutrition-pea-protein-isolate-powder) |
| AS-IT-IS ONE Soy Protein Isolate - 30g Protein per Serving - Plant Protein - Single-Ingredient, Unflavoured (35g) | ₹175 | ₹122 | 30% | - | ✅ | [view](https://asitisnutrition.com/products/as-it-is-nutrition-buy-soy-protein-isolate-powder-in-india) |
| AS-IT-IS ATOM NXT Yeast Protein - 31g Protein per Serving - 2.8g Leucine - DigeZyme® Enzymes & 1 Billion CFU Probiotics (40g / Dubai Kunafa) | ₹1,715 | ₹131 | 92% | ₹327.50 | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-nxt-protein) |
| AS-IT-IS ATOM NXT Yeast Protein - 31g Protein per Serving - 2.8g Leucine - DigeZyme® Enzymes & 1 Billion CFU Probiotics (40g / Cafe Mocha) | ₹1,715 | ₹131 | 92% | ₹327.50 | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-nxt-protein) |
| AS-IT-IS ATOM NXT Yeast Protein - 31g Protein per Serving - 2.8g Leucine - DigeZyme® Enzymes & 1 Billion CFU Probiotics (40g / Double Rich chocolate) | ₹1,715 | ₹131 | 92% | ₹327.50 | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-nxt-protein) |
| AS-IT-IS ATOM NXT Yeast Protein - 31g Protein per Serving - 2.8g Leucine - DigeZyme® Enzymes & 1 Billion CFU Probiotics (40g / Irish Chocolate) | ₹1,715 | ₹131 | 92% | ₹327.50 | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-nxt-protein) |
| AS-IT-IS ATOM NXT Yeast Protein - 31g Protein per Serving - 2.8g Leucine - DigeZyme® Enzymes & 1 Billion CFU Probiotics (40g / Kesar Kulfi) | ₹203 | ₹131 | 36% | ₹327.50 | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-nxt-protein) |
| AS-IT-IS ATOM NXT Yeast Protein - 31g Protein per Serving - 2.8g Leucine - DigeZyme® Enzymes & 1 Billion CFU Probiotics (42g / Double Rich chocolate) | ₹1,715 | ₹131 | 92% | ₹311.90 | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-nxt-protein) |
| AS-IT-IS ATOM Beginners Whey Protein - 15g Protein per Serving - With DigeZyme® Enzymes (Choco Hazel Fusion / 37g) | ₹203 | ₹131 | 36% | - | ✅ | [view](https://asitisnutrition.com/products/atom-beginners-whey-protein) |
| AS-IT-IS ATOM Performance Whey - 25g Protein per Serving - With Safed Musli, Mucuna & DigeZyme® Enzymes (Double Rich Chocolate / 45g) | ₹220 | ₹140 | 36% | - | ✅ | [view](https://asitisnutrition.com/products/as-it-is-atom-performance-whey-1kg-with-safed-musli-for-faster-recovery-highly-bioavailable) |
| AS-IT-IS ATOM Performance Whey - 25g Protein per Serving - With Safed Musli, Mucuna & DigeZyme® Enzymes (Pista Fusion / 45g) | ₹2,485 | ₹140 | 94% | - | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-performance-whey-1kg-with-safed-musli-for-faster-recovery-highly-bioavailable) |
| AS-IT-IS ATOM Performance Whey - 25g Protein per Serving - With Safed Musli, Mucuna & DigeZyme® Enzymes (Cafe Latte / 45g) | ₹2,485 | ₹140 | 94% | - | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-performance-whey-1kg-with-safed-musli-for-faster-recovery-highly-bioavailable) |
| AS-IT-IS ATOM Performance Whey - 25g Protein per Serving - With Safed Musli, Mucuna & DigeZyme® Enzymes (Cookie delight / 45g) | ₹2,485 | ₹140 | 94% | - | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-performance-whey-1kg-with-safed-musli-for-faster-recovery-highly-bioavailable) |
| AS-IT-IS ATOM Performance Whey - 25g Protein per Serving - With Safed Musli, Mucuna & DigeZyme® Enzymes (Choco hazel fusion / 45g) | ₹2,485 | ₹140 | 94% | - | ❌ | [view](https://asitisnutrition.com/products/as-it-is-atom-performance-whey-1kg-with-safed-musli-for-faster-recovery-highly-bioavailable) |

## Fast&Up

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| Plant Protein - Rich Chocolate - Single Serving Sachet Combo Pack (Rich Chocolate / Pack of 5) | ₹450 | ₹225 | 50% | - | ✅ | [view](https://in.fastandup.com/products/plant-protein-rich-chocolate-single-serving-sachet-combo-pack) |
| 100% Pure & Natural Moringa Powder | ₹250 | ₹225 | 10% | - | ✅ | [view](https://in.fastandup.com/products/100-pure-natural-moringa-powder) |
| Plant Protein - Rich Chocolate - Single Serving Sachet Combo Pack (Rich Chocolate / Pack of 10) | ₹900 | ₹450 | 50% | - | ✅ | [view](https://in.fastandup.com/products/plant-protein-rich-chocolate-single-serving-sachet-combo-pack) |
| Lean Protein - 20G Plant Protein + 1000MG Carnitine - Chocolate (Chocolate / 5 Day Pack) | ₹699 | ₹664 | 5% | - | ✅ | [view](https://in.fastandup.com/products/lean-protein-20g-plant-protein-1000mg-carnitine-chocolate) |
| Plant Protein - Rich Chocolate - Single Serving Sachet Combo Pack (Rich Chocolate / Pack of 15) | ₹1,350 | ₹675 | 50% | - | ✅ | [view](https://in.fastandup.com/products/plant-protein-rich-chocolate-single-serving-sachet-combo-pack) |
| Lean Protein - 20G Plant Protein + 1000MG Carnitine - Chocolate (Chocolate / 10 Day Pack) | ₹1,398 | ₹1,258 | 10% | - | ✅ | [view](https://in.fastandup.com/products/lean-protein-20g-plant-protein-1000mg-carnitine-chocolate) |
| Lean Protein - 20G Plant Protein + 1000MG Carnitine - Chocolate (Chocolate / 15 Day Pack) | ₹2,097 | ₹1,782 | 15% | - | ✅ | [view](https://in.fastandup.com/products/lean-protein-20g-plant-protein-1000mg-carnitine-chocolate) |
| Daily Fiber + Plant Protein Rich Chocolate Combo | ₹3,715 | ₹1,858 | 50% | - | ✅ | [view](https://in.fastandup.com/products/daily-fiber-plant-protein-rich-chocolate-combo) |
| Plant Protein Rich Chocolate - 1kg pouch+ Plant Protein Cookies Cream- 1kg Pouch | ₹6,230 | ₹3,115 | 50% | ₹311.50 | ❌ | [view](https://in.fastandup.com/products/plant-protein-rich-chocolate-1kg-pouch-plant-protein-cookies-cream-1kg-pouch) |
| Fast&Up Whey Essentials - Premium Whey Isolate + Concentrate - Chocolate | ₹5,100 | ₹4,590 | 10% | - | ✅ | [view](https://in.fastandup.com/products/essential-whey-protein-chocolate-25-servings) |
| Fast&Up Whey Advanced - Isolate + Hydrolyzed Whey - Rich Chocolate | ₹6,300 | ₹5,670 | 10% | - | ❌ | [view](https://in.fastandup.com/products/whey-protein-powder) |
| Whey Isolate - Rich Chocolate - 30 Servings | ₹7,100 | ₹6,390 | 10% | - | ✅ | [view](https://in.fastandup.com/products/whey-protein-isolate) |
| Fast&Up Whey Essentials - Premium Whey Isolate + Concentrate - Chocolate | ₹10,200 | ₹9,690 | 5% | - | ✅ | [view](https://in.fastandup.com/products/essential-whey-protein-chocolate-25-servings-pack-of-2) |

## GNC India

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| Whey Protein Wafer Bar Mini (Chocolate / 20 gm) | ₹60 | ₹28 | 53% | ₹140.00 | ✅ | [view](https://gnc.in/products/pp-protein-wafer-bar-mini-20gm) |
| Whey Protein Wafer Bar Mini (Coffee / 20 gm) | ₹60 | ₹28 | 53% | ₹140.00 | ✅ | [view](https://gnc.in/products/pp-protein-wafer-bar-mini-20gm) |
| Whey Protein Wafer Bar Mini (Peanut Butter / 20 gm) | ₹60 | ₹28 | 53% | ₹140.00 | ✅ | [view](https://gnc.in/products/pp-protein-wafer-bar-mini-20gm) |
| GNC High Protein Oats Dark Bliss (Chocolate) (40g) | ₹45 | ₹44 | 2% | ₹110.00 | ❌ | [view](https://gnc.in/products/gnc-high-protein-oats-dark-bliss-chocolate) |
| Protein Crunch Wafer Bar Cookies & Cream 40gm | ₹80 | ₹49 | 39% | ₹122.50 | ✅ | [view](https://gnc.in/products/protein-crunch-wafer-bar-cookies-cream-40gm) |
| GNC Protein Wafer Bar (Chocolate) (Pack of 1 / Chocolate) | ₹59 | ₹58 | 2% | - | ✅ | [view](https://gnc.in/products/gnc-protein-wafer-bar-chocolate) |
| GNC Protein Wafer Bar (Peanut butter) (Pack of 1 / Peanut Butter) | ₹59 | ₹58 | 2% | - | ✅ | [view](https://gnc.in/products/gnc-protein-wafer-bar-peanut-butter) |
| GNC Protein Wafer Bar (Coffee) (Pack of 1 / Coffee) | ₹59 | ₹58 | 2% | - | ✅ | [view](https://gnc.in/products/gnc-protein-wafer-bar-coffee) |
| GNC Protein Popped Chips (40g / Peri Peri) | ₹60 | ₹59 | 2% | ₹147.50 | ✅ | [view](https://gnc.in/products/gnc-protein-popped-chips) |
| GNC Protein Popped Chips (40g / Chilli and Cumin) | ₹60 | ₹59 | 2% | ₹147.50 | ✅ | [view](https://gnc.in/products/gnc-protein-popped-chips) |
| GNC Protein Popped Chips (40g / Garlic Bread) | ₹60 | ₹59 | 2% | ₹147.50 | ✅ | [view](https://gnc.in/products/gnc-protein-popped-chips) |
| GNC Protein Wafer Bar (40g / Chocolate) | ₹60 | ₹59 | 2% | ₹147.50 | ✅ | [view](https://gnc.in/products/gnc-protein-wafer-bar-upsell) |
| Protein Crunch Wafer Bar 40gm (Peanut Butter) | ₹80 | ₹69 | 14% | ₹172.50 | ✅ | [view](https://gnc.in/products/protein-crunch-wafer-bar-40gm) |
| Protein Crunch Wafer Bar 40gm (Cookies & Cream) | ₹80 | ₹69 | 14% | ₹172.50 | ✅ | [view](https://gnc.in/products/protein-crunch-wafer-bar-40gm) |
| Protein Crunch Wafer Bar 40gm (Chocolate) | ₹80 | ₹69 | 14% | ₹172.50 | ✅ | [view](https://gnc.in/products/protein-crunch-wafer-bar-40gm) |

## MyFitness

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| Pro.Fitness High Protein Chocolate Oats - Dark Chocolate - Healthy Oats With Nuts, Seeds & Added Whey (375g) | ₹339 | ₹219 | 35% | ₹58.40 | ✅ | [view](https://myfitness.co.in/products/high-protein-oats-900g-27g-protein) |
| Pro.Fitness High Protein Chocolate Peanut Butter Oats - Made with MyFitness Chocolate Peanut Butter - 27% Protein - No Added Refined Sugar (375g) | ₹349 | ₹249 | 29% | ₹66.40 | ✅ | [view](https://myfitness.co.in/products/pro-fitness-high-protein-chocolate-peanut-butter-oats-made-with-myfitness-chocolate-peanut-butter-27-protein-no-added-refined-sugar) |
| MyFitness Peanut Butter - Classic Zero - 28% Protein - Extra Crunchy - Zero Sugar Peanut Spread (510 g) | ₹349 | ₹275 | 21% | ₹53.92 | ✅ | [view](https://myfitness.co.in/products/myfitness-zero-peanut-butter-crunchy-510g) |
| MyFitness Peanut Butter - Chocolate - 26g Protein - Crunchy - Chocolate Peanut Butter Spread (510 g) | ₹319 | ₹275 | 14% | ₹45.08 | ✅ | [view](https://myfitness.co.in/products/myfitness-chocolate-peanut-butter-crunchy) |
| MyFitness Peanut Butter - Natural Unsweetened - 31% Protein - Crunchy - Zero Sugar Peanut Butter Spread (510 g) | ₹319 | ₹275 | 14% | ₹45.08 | ✅ | [view](https://myfitness.co.in/products/myfitness-all-natural-peanut-butter-crunchy) |
| MyFitness Peanut Butter - Natural Unsweetened - 25% Protein - Smooth - Zero Sugar Peanut Butter Spread (510 g) | ₹319 | ₹275 | 14% | ₹45.08 | ✅ | [view](https://myfitness.co.in/products/myfitness-all-natural-peanut-butter-smooth) |
| MyFitness Peanut Butter - Chocolate - 26g Protein - Crispy - Chocolate Peanut Butter Spread (510 g) | ₹319 | ₹275 | 14% | ₹45.08 | ✅ | [view](https://myfitness.co.in/products/myfitness-chocolate-peanut-butter-crispy) |
| MyFitness Peanut Butter - Chocolate - 27g Protein - Smooth - Chocolate Peanut Butter Spread (510 g) | ₹319 | ₹275 | 14% | ₹45.08 | ✅ | [view](https://myfitness.co.in/products/myfitness-chocolate-peanut-butter-smooth) |
| MyFitness Peanut Butter - Original - 29% Protein - Crunchy - Classic Peanut Butter Spread (510 g) | ₹319 | ₹275 | 14% | ₹45.08 | ✅ | [view](https://myfitness.co.in/products/myfitness-original-peanut-butter-crunchy) |
| MyFitness Peanut Butter - Original - 29% Protein - Smooth - Classic Peanut Butter Spread (510 g) | ₹319 | ₹275 | 14% | ₹45.08 | ✅ | [view](https://myfitness.co.in/products/myfitness-original-peanut-butter-smooth) |
| MyFitness x Wonder Woman - Original Peanut Butter Smooth 510g - 29% Protein - High Protein (510g) | ₹379 | ₹279 | 26% | ₹54.71 | ✅ | [view](https://myfitness.co.in/products/myfitness-x-wonder-woman-original-peanut-butter-smooth-510g-29-protein-high-protein) |
| MyFitness Peanut Butter - Chocolate - 25% Protein - Almond Crunch - Chocolate Peanut Butter Spread (510 g) | ₹379 | ₹279 | 26% | ₹54.71 | ✅ | [view](https://myfitness.co.in/products/myfitness-chocolate-peanut-butter-with-almond-crunch) |
| Pro.Fitness Creatine Monohydrate Powder (Unflavoured) - 3g Creatine per Serving - Supports Strength & Performance (100g) | ₹699 | ₹299 | 57% | ₹299.00 | ✅ | [view](https://myfitness.co.in/products/micronised-creatine-monohydrate-unflavoured-100-creatine) |
| MyFitness x Batman - Chocolate Zero Peanut Butter Extra Crunchy - 27% Protein - Zero Added Sugar - High Protein (510 g) | ₹369 | ₹299 | 19% | ₹58.63 | ✅ | [view](https://myfitness.co.in/products/myfitness-zero-chocolate-peanut-butter-crunchy-zero-sugar-extra-crunch-510g-27g-protein-10g-fiber-tasty-healthy-nut-butter-spread-cholesterol-free-zero-trans-fat-crunchy-peanut-butter) |
| MyFitness Peanut Butter - Dark Chocolate - 30% Protein - Smooth - Rich Chocolate Peanut Butter Spread (510 g) | ₹399 | ₹299 | 25% | ₹49.02 | ✅ | [view](https://myfitness.co.in/products/myfitness-olympia-edition-dark-chocolate-peanut-butter-with-added-whey-smooth) |

## Naturaltein

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| The Protein Dessert E-Cook Book by Naturaltein | ₹599 | ₹399 | 33% | - | ✅ | [view](https://naturaltein.in/products/the-protein-dessert-e-cook-book-by-naturaltein) |
| Natural Plant Protein (Chocolate / 1 Box (500 g)) | ₹3,000 | ₹1,112 | 63% | ₹222.40 | ✅ | [view](https://naturaltein.in/products/plant-protein) |
| Natural Plant Protein (Mango / 1 Box (500 g)) | ₹3,000 | ₹1,112 | 63% | ₹222.40 | ✅ | [view](https://naturaltein.in/products/plant-protein) |
| Natural Plant Protein (Berry / 1 Box (500 g)) | ₹3,000 | ₹1,112 | 63% | ₹222.40 | ✅ | [view](https://naturaltein.in/products/plant-protein) |
| Natural Plant Protein (Pista / 1 Box (500 g)) | ₹3,000 | ₹1,112 | 63% | ₹222.40 | ✅ | [view](https://naturaltein.in/products/plant-protein) |
| Natural Plant Protein (Coffee / 1 Box (500 g)) | ₹3,000 | ₹1,112 | 63% | ₹222.40 | ✅ | [view](https://naturaltein.in/products/plant-protein) |
| Natural Whey Protein Concentrate (Italian Ice Cream / 1 Box (300 g)) | ₹1,424 | ₹1,299 | 9% | ₹433.00 | ❌ | [view](https://naturaltein.in/products/whey-protein-concentrate) |
| Natural Whey Protein Concentrate (Chocolate Biscoff / 1 Box (300 g)) | ₹1,424 | ₹1,399 | 2% | ₹466.33 | ❌ | [view](https://naturaltein.in/products/whey-protein-concentrate) |
| Natural Whey Protein Isolate (Pista Kulfi / 1 Box (300 g)) | ₹1,780 | ₹1,775 | 0% | ₹591.67 | ❌ | [view](https://naturaltein.in/products/whey-protein-isolate) |
| Natural Whey Protein Isolate (Vanilla / 1 Box (300 g)) | ₹1,780 | ₹1,775 | 0% | ₹591.67 | ❌ | [view](https://naturaltein.in/products/whey-protein-isolate) |
| Natural Whey Protein Isolate (Unflavoured / 1 Box (300 g)) | ₹3,000 | ₹1,775 | 41% | ₹591.67 | ✅ | [view](https://naturaltein.in/products/whey-protein-isolate) |
| Natural Whey Protein Isolate (Strawberry Blast / 1 Box (300 g)) | ₹4,805 | ₹1,775 | 63% | ₹591.67 | ❌ | [view](https://naturaltein.in/products/whey-protein-isolate) |
| Natural Whey Protein Isolate (Belgian Chocolate / 1 Box (300 g)) | ₹4,805 | ₹1,775 | 63% | ₹591.67 | ❌ | [view](https://naturaltein.in/products/whey-protein-isolate) |
| Natural Whey Protein Isolate (Mango Delight / 1 Box (300 g)) | ₹4,805 | ₹1,775 | 63% | ₹591.67 | ❌ | [view](https://naturaltein.in/products/whey-protein-isolate) |
| Natural Plant Protein (Chocolate / 2 Boxes (1 kg)) | ₹6,000 | ₹1,800 | 70% | ₹180.00 | ✅ | [view](https://naturaltein.in/products/plant-protein) |

## Nutrabay

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| Nutrabay Gold Hydrolyzed Pea Protein | ₹69 | ₹69 | 0% | ₹172.50 | ✅ | [view](https://nutrabay.com/product/nutrabay-gold-hydrolyzed-pea-protein/?pId=3302532) |
| Nutrabay Gold Hydrolyzed Pea Protein | ₹99 | ₹69 | 30% | ₹172.50 | ✅ | [view](https://nutrabay.com/product/nutrabay-gold-hydrolyzed-pea-protein/?pId=3302532) |
| TruNativ Plant Based Everyday Protein - Protein You Can Cook With! | ₹699 | ₹599 | 14% | ₹363.03 | ✅ | [view](https://nutrabay.com/product/trunativ-plant-based-everyday-protein-protein-you-can-cook-with/?pId=9485223) |
| Nutrabay Pure Pea Protein Isolate | ₹799 | ₹649 | 19% | ₹129.80 | ✅ | [view](https://nutrabay.com/product/nutrabay-pure-100-pea-protein-isolate/?pId=4537768) |
| Nutrabay BioAbsorb™ Whey Protein Powder - Clinically Tested 54% Better Protein Absorption - 26g Protein/Scoop - India's 1st Protein with ProDiFi™ for No Bloating - No Added Sugar | ₹859 | ₹699 | 19% | ₹386.19 | ✅ | [view](https://nutrabay.com/product/nutrabay-bioabsorb-whey-protein/?pId=8042444) |
| Nutrabay Gold Hydrolyzed Pea Protein | ₹1,099 | ₹899 | 18% | ₹179.80 | ✅ | [view](https://nutrabay.com/product/nutrabay-gold-hydrolyzed-pea-protein/?pId=3302532) |
| Nutrabay Gold Hydrolyzed Pea Protein | ₹1,099 | ₹899 | 18% | ₹179.80 | ✅ | [view](https://nutrabay.com/product/nutrabay-gold-hydrolyzed-pea-protein/?pId=3302532) |
| Nutrabay Gold Hydrolyzed Pea Protein | ₹1,099 | ₹899 | 18% | ₹179.80 | ✅ | [view](https://nutrabay.com/product/nutrabay-gold-hydrolyzed-pea-protein/?pId=3302532) |
| Nutrabay Gold Hydrolyzed Pea Protein | ₹1,099 | ₹899 | 18% | ₹179.80 | ✅ | [view](https://nutrabay.com/product/nutrabay-gold-hydrolyzed-pea-protein/?pId=3302532) |
| Nakpro Nutrition Soy Protein Isolate | ₹2,300 | ₹899 | 61% | ₹89.90 | ✅ | [view](https://nutrabay.com/product/nakpro-vegan-soy-protein-isolate-90-raw-pure-natural-vegetarian-plant-protein-supplement-powder/?pId=3990475) |
| OSOAA Pea Protein Hydrolysate – Unflavoured | ₹2,499 | ₹949 | 62% | ₹94.90 | ✅ | [view](https://nutrabay.com/product/osoaa-pea-protein-hydrolysate-unflavoured-29g-protein-531g-bcaa-180g-fiber-per-serve/?pId=8064183) |
| Nutrabay Pure Pea Protein Isolate | ₹1,349 | ₹999 | 26% | ₹99.90 | ✅ | [view](https://nutrabay.com/product/nutrabay-pure-100-pea-protein-isolate/?pId=4537768) |
| Nutrabay Pure Soy Protein Isolate | ₹1,349 | ₹999 | 26% | ₹99.90 | ✅ | [view](https://nutrabay.com/product/nutrabay-pure-100-soy-protein-isolate/?pId=4186049) |
| Optimum Nutrition (ON) Gold Standard Whey Protein Powder | ₹1,079 | ₹1,008 | 7% | ₹650.32 | ✅ | [view](https://nutrabay.com/product/optimum-nutrition-on-100-whey-gold-standard-2/?pId=4471481) |
| OSOAA Pea Protein Hydrolysate | ₹2,499 | ₹1,039 | 58% | ₹103.90 | ✅ | [view](https://nutrabay.com/product/osoaa-pea-protein-hydrolysate-26g-protein-478g-bcaa-486g-fiber-per-serve/?pId=7613837) |

## OZiva

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| Plant Protein + Pro-Digest - Strawberry Bliss | ₹139 | ₹139 | 0% | - | ❌ | [view](https://oziva.in/products/plant-protein-pro-digest-malabar-vanilla-copy) |
| Plant Protein + Pro-Digest - Malabar Vanilla | ₹139 | ₹139 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-mango-delight-copy) |
| Plant Protein + Pro-Digest - Mango Delight | ₹139 | ₹139 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-rich-chocolate-copy) |
| Plant Protein + Pro-Digest - Rich Chocolate | ₹139 | ₹139 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-copy-2) |
| Plant Protein + Pro-Digest (Chocolate) | ₹139 | ₹139 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest) |
| Plant Protein + Pro-Digest (Mango) | ₹139 | ₹139 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest) |
| Plant Protein + Pro-Digest (Vanilla) | ₹139 | ₹139 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest) |
| Plant Protein + ACV | ₹338 | ₹338 | 0% | - | ✅ | [view](https://oziva.in/products/protein-acv) |
| Plant Protein + Pro-Digest Assorted flavour - Sachets of 5 | ₹699 | ₹433 | 38% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-copy-1) |
| Vegan Collagen, Clinically Proven (Watermelon / Starter Pack-125g) | ₹499 | ₹459 | 8% | ₹367.20 | ✅ | [view](https://oziva.in/products/plant-based-collagen) |
| Plant Protein + Pro-Digest (Assorted / Starter Pack) | ₹699 | ₹689 | 1% | - | ✅ | [view](https://oziva.in/products/oziva-bioactive-plant-protein-with-25g-vegan-protein-5-5-bcaas-100-rda-vitamins-minerals-ayurvedic-herbs-for-better-endurance-stamina-muscle-recovery-1-kg) |
| Plant Protein Trial Pack - 100% Money Back | ₹699 | ₹699 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-buy-try) |
| Plant Protein + Pro-Digest Assorted flavour - 5 Sachets | ₹699 | ₹699 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-assorted-flavour-sachets-of-5-copy) |
| Plant Protein + Pro-Digest | ₹699 | ₹699 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-copy) |
| Plant Protein + Pro-Digest - Assorted Flavours (Pack of 1 (5 Sachets)) | ₹699 | ₹699 | 0% | - | ✅ | [view](https://oziva.in/products/plant-protein-pro-digest-1) |

## Wellbeing Nutrition

| Product | MRP | Price | Discount | ₹/100g (pack) | Stock | Link |
|---|---:|---:|---:|---:|:---:|---|
| Kids Protein Vanilla Free Sachet | ₹79 | ₹79 | 0% | - | ✅ | [view](https://wellbeingnutrition.com/products/kids-protein-vanilla-free-sachet) |
| Kids Protein Chocolate Sachet | ₹79 | ₹79 | 0% | - | ✅ | [view](https://wellbeingnutrition.com/products/kids-protein-chocolate-sachet) |
| Kids Protein Vanilla Sachet | ₹79 | ₹79 | 0% | - | ✅ | [view](https://wellbeingnutrition.com/products/kids-protein-vanilla-sachet) |
| Vegan Protein Dark Chocolate Hazelnut Sachet | ₹150 | ₹150 | 0% | - | ✅ | [view](https://wellbeingnutrition.com/products/vegan-protein-dark-chocolate-hazelnut-sachet) |
| Creatine Monohydrate - 100g - 300mg Taurine - Unflavoured (Pack of 1) | ₹549 | ₹494 | 10% | ₹494.00 | ✅ | [view](https://wellbeingnutrition.com/products/creatine-monohydrate-unflavored) |
| Creatine Monohydrate + HCL - 100g - 300mg Taurine - Unflavoured (Pack of 1) | ₹649 | ₹584 | 10% | ₹584.00 | ✅ | [view](https://wellbeingnutrition.com/products/creatine-monohydrate-hcl-100g-unflavored) |
| Creatine Monohydrate - 100g - 300mg Taurine - Unflavoured (Pack of 2) | ₹1,098 | ₹988 | 10% | ₹988.00 | ✅ | [view](https://wellbeingnutrition.com/products/creatine-monohydrate-unflavored) |
| Creatine Monohydrate + HCL - 100g - 300mg Taurine - Unflavoured (Pack of 2) | ₹1,298 | ₹1,168 | 10% | ₹1168.00 | ✅ | [view](https://wellbeingnutrition.com/products/creatine-monohydrate-hcl-100g-unflavored) |
| Biofermented Yeast Protein Isolate 31g - 500g - Unflavoured (Pack of 1) | ₹1,799 | ₹1,230 | 32% | ₹246.00 | ✅ | [view](https://wellbeingnutrition.com/products/unflavoured-yeast-protein-powder-500g) |
| Biofermented Yeast Protein Isolate 24g- 500g -2B CFU Probiotics- 3 Digestive Enzymes - French Vanilla (Pack of 1) | ₹1,899 | ₹1,299 | 32% | ₹259.80 | ✅ | [view](https://wellbeingnutrition.com/products/yeast-protein-powder-french-vanilla-500g) |
| Biofermented Yeast Protein Isolate 24g- 500g -2B CFU Probiotics- 3 Digestive Enzymes -Mixed Berry (Pack of 1) | ₹1,899 | ₹1,299 | 32% | ₹259.80 | ✅ | [view](https://wellbeingnutrition.com/products/yeast-protein-powder-mixed-berry-500g) |
| Biofermented Yeast Protein Isolate 24g- 500g -2B CFU Probiotics- 3 Digestive Enzymes -Dark Chocolate (Pack of 1) | ₹1,899 | ₹1,299 | 32% | ₹259.80 | ✅ | [view](https://wellbeingnutrition.com/products/yeast-protein-powder-dark-chocolate-500g) |
| Biofermented Yeast Protein Isolate 24g- 500g -2B CFU Probiotics- 3 Digestive Enzymes - Cold Coffee (Pack of 1) | ₹1,899 | ₹1,299 | 32% | ₹259.80 | ✅ | [view](https://wellbeingnutrition.com/products/yeast-protein-powder-cold-coffee-500g) |
| Plant Protein 22g - 500g - 3B CFU Probiotics - Italian Cafe Mocha (Pack of 1) | ₹1,799 | ₹1,529 | 15% | ₹305.80 | ❌ | [view](https://wellbeingnutrition.com/products/vegan-protein-italian-cafe-mocha) |
| Plant Protein 22g - 500g - 3B CFU Probiotics - Dark Chocolate Hazelnut (Pack of 1) | ₹1,799 | ₹1,529 | 15% | ₹305.80 | ✅ | [view](https://wellbeingnutrition.com/products/vegan-protein-dark-chocolate-hazelnut) |


*₹/100g is price per 100g of product weight, not per gram of protein (macros aren't available from these feeds). Prices are snapshots at check time and may have changed since — always verify on the retailer's site.*

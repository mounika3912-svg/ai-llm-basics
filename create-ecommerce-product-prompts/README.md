# Create Ecommerce Product Prompts

## Overview
This repository compares **three versions** of ecommerce product description prompts tested on the same product input to show how providing verified product specs and strict accuracy constraints prevents the AI from inventing fake features or certifications. No private or personal data is included.

## Input Product Specs (Same for All Versions)
- **Product:** Insulated Stainless Steel Travel Mug (500 ml)
- **Verified Specs Only:**
  - Double-wall vacuum-insulated 304 stainless steel
  - Keeps drinks hot up to 6 hours and cold up to 12 hours
  - Leak-resistant flip lid with silicone seal
  - Fits standard car cup holders; hand-wash recommended
  - **No** FDA, ISO, or eco-certifications claimed

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)
**Prompt:**
> Write an ecommerce product description for a stainless steel travel mug.

**Output:**
- Produced generic sales hype ("Best travel mug ever!").
- Invented unverified claims like "dishwasher-safe," "100% BPA-free certified," and "keeps drinks hot for 24 hours" that were never in the specs.

---

### Version 2: Improved Prompt
**Prompt:**
> Write an ecommerce product listing for a 500 ml double-wall stainless steel travel mug for daily commuters. Include a product title, short overview paragraph, and 4 bullet points covering temperature retention and lid design.

**Output:**
- Better structure with a clean title, overview, and 4 scannable bullet points.
- Still risked adding minor assumptions (like warranty details or safety certifications) unless explicitly restricted.

---

### Version 3: Spec-Locked, Accurate Ecommerce Prompt (Best)
**Prompt:**
> Write an accurate, scannable ecommerce product description for daily commuters and students using **only** the verified specs below. Do **not** invent any extra features, warranties, or certifications that are not listed.
>
> **Verified Product Specs:**
> - Capacity: 500 ml
> - Material: Double-wall vacuum-insulated 304 stainless steel
> - Temperature retention: Hot up to 6 hours, cold up to 12 hours
> - Lid & fit: Leak-resistant flip lid with silicone seal; fits standard car cup holders
> - Care: Hand-wash recommended
>
> **Output Format:**
> 1. Clear SEO-friendly product title (under 70 characters)
> 2. 2-sentence benefit-led summary
> 3. 4–5 concise feature bullets grounded strictly in the specs above

**Output:**
- Generated an accurate, trustworthy product title, crisp summary, and scannable bullets using only the real specs—with zero invented features or fake certifications.

---

## What Worked Best and Why
- **Version 3 worked best** because it supplied exact verified product specs and explicitly instructed the AI not to invent features or certifications.
- Moving from Version 1 to Version 3 eliminated hallucinated claims (like fake 24-hour retention or certifications) and produced listing copy ready for an online store.

## How to View This Work
1. Open this public GitHub repository in a normal or private/incognito browser window.
2. Read `README.md` to view all three prompt versions, outputs, and comparison notes.

## What I Learned
- AI product descriptions can easily invent features or certifications if not constrained by verified specs.
- Locking the prompt to real product facts produces safer, more accurate ecommerce copy.
-

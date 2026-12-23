# Mstaml UX Redesign

A redesign study of Mstaml (مستعمل), a Saudi marketplace for second-hand goods. The goal was to make browsing faster: fewer clicks, less text, and bigger images.

Team project for CPCS 381 (Human-Computer Interaction) at King Abdulaziz University, 2026. **My part was the personas, the user scenarios, and the presentation.** My teammates did the competitor comparison and built the prototype screens shown here.

![Redesigned home screen with items grouped by category](images/home.png)

## The problem

The current site shows listings as long rows of text with small images, and its categories are deeply nested. Three competitors have similar gaps:

| Platform | What works | What slows the user down |
|---|---|---|
| Haraj | Very large base of buyers and sellers | Text-heavy lists and few filters |
| OpenSouq | Visual home page with big icons | Nested categories, then a text-heavy results page |
| Dubizzle | Clear grid on the home page | Details crammed into titles, and few filters |

## Who we designed for

| | Salem, 54 | Mazin, 19 |
|---|---|---|
| **Role** | Accountant buying a used car for his son | Student buying a used iPad for his lectures |
| **Device** | Desktop and laptop | Phone only |
| **Needs** | Filter by year, price and mileage without reading every ad | Clear photos and a nearby seller |
| **Loses patience with** | Long, vague descriptions | Dated design and too many clicks |

Salem and Mazin are personas, not real people. Each one has three scenarios, which you can read in [personas-and-scenarios.md](personas-and-scenarios.md).

## The redesign

### Search

Results stay in the same image grid as the home page. The sidebar shows general filters and the ones that fit the category, such as brand, year and mileage for cars.

![Search results for Toyota Avalon with a filter sidebar](images/search.png)

### Post an ad

Titles stop at 35 characters and descriptions at 1,000, so listings stay easy to scan. After the seller picks a category, the form asks for the details that buyers filter by.

<p>
  <img src="images/post-ad.png" width="49%" alt="Empty form for posting an ad">
  <img src="images/post-ad-electronics.png" width="49%" alt="The same form with extra fields for electronics">
</p>

### Product page

Photos come first, with the key details and the contact button beside them.

<img src="images/product.png" width="70%" alt="Product page for a Toyota Camry">

## Design principles used

- **Recognition over recall:** filters, tags and categories are visible, so nobody has to remember a menu path.
- **Consistency:** one card layout across home, search and product pages.
- **Error prevention:** character limits, required fields and at least one photo.
- **Minimalist design:** each card shows only what a buyer needs to compare.

These follow Nielsen's usability heuristics and Norman's design principles.

## Note

This was coursework and has no connection to Mstaml. The site's name belongs to its owner.

# Ahrefs: Organization Schema Fix

**Website:** https://www.anissaanastdmd.com/

## Issue

Ahrefs flags the homepage for “Organization schema missing or incomplete.” The existing JSON-LD already declares a `Dentist` entity with `name`, `url`, `logo`, and `sameAs` properties. `Dentist` is a subtype of `Organization`, so the warning is likely an Ahrefs detection limitation rather than missing organization information.

## Recommended changes

### 1. Explicitly declare both schema types

In the existing dental practice JSON-LD entity, replace:

```json
"@type": "Dentist",
```

with:

```json
"@type": ["Dentist", "Organization"],
```

Preserve the existing entity identifier:

```json
"@id": "https://www.anissaanastdmd.com/#dentist",
```

Keep all other properties and existing references to this entity intact. Do not create a separate Organization entity or replace the more specific `Dentist` type.

### 2. Add the Google Business Profile to `sameAs` (optional)

If the existing Google Maps URL correctly identifies the dental practice, update its `sameAs` array to:

```json
"sameAs": [
  "https://www.instagram.com/anissaanastdmd/",
  "https://www.yelp.com/biz/anissa-anast-dmd-chicago",
  "https://maps.google.com/?cid=158399381652956609"
],
```

Keep the existing `hasMap` property. Verify that all three links identify the same practice. No Wikipedia, LinkedIn, or Facebook profile is required.

### 3. Validate and recrawl

- [ ] Deploy the updated JSON-LD to the homepage and any shared templates that define the same entity.
- [ ] Validate the markup with the [Schema.org Markup Validator](https://validator.schema.org/).
- [ ] Test the homepage with the [Google Rich Results Test](https://search.google.com/test/rich-results).
- [ ] Run a new Ahrefs Site Audit crawl and check whether the warning clears.

## Priority and expected outcome

**Low priority — parser compatibility improvement.** The existing `Dentist` type already inherits from `Organization`. Explicitly adding `Organization` is valid but semantically redundant. Ahrefs' internal detection logic has not been independently confirmed, so clearing the warning is not guaranteed. There is no demonstrated ranking, indexing, or AI visibility penalty from this warning alone.

## References

- [Schema.org — Dentist](https://schema.org/Dentist)
- [Google — Organization structured data](https://developers.google.com/search/docs/appearance/structured-data/organization)
- [Google — Local business structured data](https://developers.google.com/search/docs/appearance/structured-data/local-business)

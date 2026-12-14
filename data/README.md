# Catalog snapshot

`catalog.json` holds every dataset from the backend's final domain catalogs
(`New prompt datasets/Final/<Domain> Data (final).csv` and
`<Domain> Data (100 datasets).csv`), one record per study, in CKAN
`package_show` format. The site reads it by default;
`NEXT_PUBLIC_DATA_SOURCE=ckan` switches to the live CKAN at `NEXT_PUBLIC_DMS`.

Rebuild after new domains are finished:

    python3 scripts/build_catalog_snapshot.py "<path to New prompt datasets/Final>"

Notes
- Each domain lists 100 datasets. A study is stored once: `domain_name` is its
  home domain (the one-domain catalog), `domain_names` every domain whose
  top 100 includes it. Domains are exposed as CKAN groups
  (`/groups/<domain>`, home domain first), so the "Research domain" filter
  and the domain pages show all 100.
- `keywords` is a short display list (up to 25) chosen from the study's PubMed
  keywords; `keywords_all_count` is the size of the full list in the CSV.
- `age_range` is numeric (`min-max`, `150` = open-ended) for filtering;
  `age_range_text` is the source wording shown on the page.
- "Not published" values are left empty.
- The field names match `ckan-docker/stockton_schema.json`, so these records
  can go to CKAN `package_create` once the schema's `domain_name` choices
  include every domain and the extra fields are added.

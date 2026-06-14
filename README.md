# BodyReset-KnowledgeBundle

Open food-composition database powering the **BodyReset** app — a derivative database built from open food-data sources, published under the **Open Database License (ODbL) v1.0**.

This repository exists to satisfy the ODbL share-alike obligation for OpenFoodFacts-derived data: the derived database is published openly here under ODbL, while the BodyReset app consumes it as a read-only catalog. Keeping the share-alike data in this separate public repository keeps that obligation off the application itself.

## Attribution

This database contains information from:

- **OpenFoodFacts** — <https://world.openfoodfacts.org> — made available under the **Open Database License (ODbL)**. Individual contents of the database are available under the Database Contents License (DbCL).
- *(Additional sources are listed here as they are added — e.g. USDA FoodData Central (public domain / CC0), UK CoFID (Open Government Licence v3.0). Public-domain and non-share-alike sources are attributed but carry no ODbL obligation.)*

## License

The **derived database** in this repository is licensed under the **Open Database License (ODbL) v1.0** — see [`LICENSE`](LICENSE). You are free to share and adapt it, provided you:

1. **Attribute** — keep the attribution above intact;
2. **Share-Alike** — keep any derived/adapted database open under ODbL; and
3. **Keep open** — do not use technical measures that restrict others from using the database under ODbL.

## Structure

```
contents/
  foods/        food-composition records (one file/shard per source)
```

## How this is built

Records here are generated from upstream open databases by the BodyReset import toolchain and rebuilt by CI — they are **not hand-edited**. Do not edit `contents/` manually.

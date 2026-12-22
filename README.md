![Gadget Commerce — Order and inventory management coursework archive](docs/assets/cover.png)

# B2B Order & Inventory Management (*Stampe Gadget*)

Academic *Informatics Laboratory* (*Laboratorio d'Informatica*) coursework archive describing a command-line B2B gadget-printing inventory and order management program in **C** (University of Bari Aldo Moro, 2022).

[Original Project Specification & Report (DOCX, Italian)](G1Documentazione.docx) · [Doxygen Configuration](Doxyfile) · [MPL-2.0 License](LICENSE)

---

## Overview

Co-authored by **Emanuele Russo** and **Nicola Mastromarino**, this coursework project specifies a role-based console application (*Stampe Gadget*) supporting two actor workflows persisted on fixed-width binary files:

- **Customers (`clienti.bin`):** Account registration/login, substring product search, order placement (immediate fulfillment when stock is available or pending approval when out of stock), order comments, order history, and top-selling product statistics.
- **Sellers (`venditori.bin`):** Catalog management (`gadget.bin`, `gadget_ricerca.bin` — add, update, soft-delete items across categories such as shirts, mugs, caps, pens, keychains, and bottles), full order history inspection (`ordini.bin`), and registered customer listings.

---

## Repository Archive Status

This repository is preserved as a **documentation and test-fixture archive** rather than a buildable source tree:

- **Present in `HEAD`:** Eclipse CDT project metadata (`.project`, `.cproject` configured for MinGW GCC and `CUnit`), [`Doxyfile`](Doxyfile), five binary struct fixture files (`clienti.bin`, `venditori.bin`, `gadget.bin`, `gadget_ricerca.bin`, `ordini.bin`), [`G1Documentazione.docx`](G1Documentazione.docx), and [`LICENSE`](LICENSE).
- **Omitted from `HEAD`:** The `src/` directory containing the `.c` and `.h` implementation files referenced by `.cproject` and `Doxyfile` was not included in the repository upload; consequently, no compilation or execution commands apply to the current tree.

---

## Security & Data Privacy Note

- **Binary Fixture Inspection:** Structural decoding of the five `.bin` files against the C record definitions in `G1Documentazione.docx` (`MAX = 100` fixed-length `char` arrays) confirms they contain fictional coursework test records (`20` synthetic company accounts, `25` test seller entries, `19` catalog items, and `22` sample orders) with no third-party customer PII, emails, phone numbers, or tax identifiers.
- **Academic Scope:** User records store toy plaintext test passwords inside fixed C `char[100]` buffers without cryptographic hashing; this archive is strictly historical coursework and not a secure authentication or commerce implementation.

---

## License

Distributed under the [Mozilla Public License 2.0 (MPL-2.0)](LICENSE).

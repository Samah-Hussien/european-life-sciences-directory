# European Life Sciences Directory

An interactive directory of European organisations across the medical, pharmaceutical and biotechnology sectors.

**Developed by Samah Hussien**  
Medicinal Chemistry Researcher | Theodor Bilharz Research Institute (TBRI)

[Report an Issue](../../issues)

## Overview

The European Life Sciences Directory is an independent research and information-organisation project. It brings together publicly available information about organisations operating across Europe's medical, pharmaceutical and biotechnology sectors in a searchable, structured interface.

The directory can be explored by country, sector and research-related characteristics, including Industrial PhD relevance.

### Directory at a Glance

| Metric | Result |
|---|---:|
| Organisations | **67** |
| European countries | **18** |
| Official-source review date | **23 December 2026** |
| Confirmed without changes | 15 |
| Records corrected following review | 48 |
| Unconfirmed records | 4 |
| Industrial PhD-related flags | 14 |
| Documented Industrial PhD relevance | 7 |
| Potential Industrial PhD relevance | 7 |

## Features

- **Search:** Find organisations using searchable directory records.
- **Filters:** Explore organisations by country, sector, inbox type, verification status and Industrial PhD relevance.
- **Table and card views:** Browse the same records in a structured table or a visual card layout.
- **Organisation details:** Open a record to see its website, public source, contact route, address and classification notes.
- **Import and export:** Import supported CSV or JSON data and export directory records for further review.
- **Local persistence:** Saves, stars and outreach statuses are stored locally in the browser.

## Data Verification and Quality

All 67 organisations were reviewed against official sources on **23 December 2026**. The review checked organisational identity, country and city, sector, website, public contact details, source links and Industrial PhD classification.

| Review outcome | Organisations | Meaning |
|---|---:|---|
| Confirmed | 15 | Existing details matched the reviewed official sources. |
| Corrected | 48 | Existing details were updated to align with official sources. |
| Unconfirmed | 4 | Details could not be sufficiently confirmed and are explicitly labelled **Unconfirmed**. |
| **Total** | **67** | |

Unconfirmed information is not presented as established fact. Unconfirmed and named-person email addresses, unsupported contact details and obsolete source references have been excluded.

The classification describes the outcome of the review on 23 December 2026. It is not a guarantee that every organisational detail will remain current.

## Industrial PhD Classification

Fourteen organisations are flagged for Industrial PhD-related relevance:

| Classification | Number | Meaning |
|---|---:|---|
| Documented | 7 | Public information documents a relevant Industrial PhD programme, doctoral arrangement or comparable industrial research pathway. |
| Potential | 7 | The organisation's research activities or institutional context suggest possible relevance, without sufficient evidence of a specific programme or arrangement. |
| **Total** | **14** | |

A **Potential** classification must not be interpreted as confirmation that an organisation offers Industrial PhD positions. Neither classification indicates a current vacancy, available supervision, funding or eligibility.

## Methodology

1. **Organisation identification:** European medical, pharmaceutical, biotechnology, diagnostics and research organisations were identified for inclusion.
2. **Public-source research:** Information was examined using publicly accessible sources, prioritising official organisational websites.
3. **Information review:** Each record was compared with official sources to identify outdated, inconsistent or unsupported information.
4. **Record correction:** Where reliable official information supported an update, the record was corrected.
5. **Uncertainty classification:** Information that could not be sufficiently confirmed was retained only where appropriate and explicitly labelled Unconfirmed.
6. **Industrial PhD classification:** Relevant organisations were classified as Documented or Potential according to the availability and strength of supporting public information.

**Last official-source review: 23 December 2026.**

## Screenshots

![Directory overview](docs/screenshot-overview.png)

![Search and filters](docs/screenshot-search-filters.png)

![Organisation details](docs/screenshot-organisation-details.png)

![Mobile view](docs/screenshot-mobile.png)

## Technology

The project is a standalone web application built with HTML, CSS and JavaScript. It uses structured organisational records, client-side search and filtering, table and card presentation, organisation detail views, and CSV/JSON import and export. No account or backend service is required.

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Samah-Hussien/european-life-sciences-directory.git
cd european-life-sciences-directory
```

Then either open `index.html` directly in a modern web browser, or serve the folder locally:

```bash
python -m http.server 8000
```

and visit `http://localhost:8000`.

## Limitations and Disclaimer

This directory is an independent research and information-organisation project based on publicly available organisational information reviewed on 23 December 2026.

- It is not an official European Union publication, government register or institutional database.
- Inclusion does not imply endorsement, partnership or affiliation.
- Inclusion does not indicate that an organisation currently has vacancies, internships, research positions or doctoral opportunities.
- Industrial PhD classifications describe documented or potential relevance, not guaranteed opportunities.
- Four organisations remain explicitly labelled Unconfirmed.
- Organisational information, research activities, contact details and programme availability may change after the review date.
- Users should consult the relevant organisation's official website before relying on information for professional, academic or application-related decisions.

## Responsible Use

- Consult original official sources before making decisions or making contact.
- Respect the terms and conditions of external websites.
- Use organisational information responsibly and individually.
- Do not interpret potential classifications as confirmed opportunities.
- Independently verify information before contacting an organisation.

This directory is intended for exploratory research and informational purposes.

## Data and Privacy

The published project contains organisational information intended for public exploration. Personal contact information that could not be appropriately confirmed or justified for publication has been excluded. The directory is not a collection of private correspondence, application records or personal contact histories, and it does not claim to represent the organisations included.

## Contributing and Corrections

Corrections and updates are welcome through GitHub Issues. Please include a link to an official source and the date the information was checked. Proposed changes that add personal contact details or unsupported Industrial PhD claims will not be accepted.

## Licensing

### Source Code

The original source code in this repository is licensed under the MIT License. See the `LICENSE` file for the applicable terms.

### Directory Data

The MIT License applies to the original code, not automatically to third-party information or the compiled directory data. Organisational names, trademarks, source materials and other third-party information remain subject to their respective rights and applicable terms. The availability of information on a public website does not automatically grant permission to reproduce or redistribute all associated content. Users are responsible for consulting original sources and respecting applicable copyright, database rights, privacy requirements and website terms. No ownership of third-party organisational information is claimed.

## About the Developer

**Samah Hussien** is a Medicinal Chemistry Researcher at Theodor Bilharz Research Institute (TBRI). Her professional interests include medicinal chemistry, natural products chemistry and pharmaceutical research. This project reflects her interest in combining scientific knowledge, structured information and practical digital tools to make research-related information more accessible and organised.

GitHub: [@Samah-Hussien](https://github.com/Samah-Hussien)

---

**Independent research. Structured information. Better exploration.**

## Related Projects

- [European PhD Opportunities Explorer](https://github.com/Samah-Hussien/european-phd-opportunities-explorer)


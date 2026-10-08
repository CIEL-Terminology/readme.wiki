# Content

CIEL content lives in the **CIEL organization** on [Open Concept Lab](https://app.v3.openconceptlab.org/#/orgs/CIEL/). It has two kinds of resources: **sources** (code systems) and **collections** (value sets). Both are available through the OCL API and the [OCL FHIR API](Using-FHIR).

## Sources (Code Systems)

| Source | What it is |
|---|---|
| **CIEL** | The main terminology: 55,500+ active concepts and 330,000+ active mappings, in 23 locales. See [Locales](Locales). |
| SNOMED-UK, SNOMED-MVP | SNOMED CT extension namespaces kept for reference. They hold no active concepts. |
| GenEpioTest | A small test source. Not for production use. |

## Collections (Value Sets)

Ready-made subsets of CIEL that can be imported into your own dictionary or used directly.

| Collection | Concepts | Mappings | Description |
|---|---|---|---|
| **COVID-19 Starter Set** | 548 | 2,306 | Concepts for COVID-19 care and reporting |
| **Monkeypox starter set** | 104 | 379 | Concepts for mpox care and reporting |

Starter sets are versioned, so you can pin a version and upgrade when you choose.

## How to use them

- **Import into your dictionary:** add a collection's concepts to your own source in OCL, or to OpenMRS through the OCL module.
- **Use directly:** read a collection as a FHIR ValueSet and a source as a FHIR CodeSystem. See [Using FHIR](Using-FHIR).

Need a new starter set? See [Concept and Mapping Proposals](Concept-and-Mapping-Proposals).

_Counts from the HEAD versions, October 2026._

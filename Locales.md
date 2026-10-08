# Locales

CIEL supports **23 locales**, some fully and some partially. Support is measured as the share of active concepts whose Fully Specified Name is translated into the locale.

![Locale coverage](https://raw.githubusercontent.com/CIEL-Terminology/readme/main/assets/locales.svg)

## Fully supported (more than 95%)

| Locale | Language | Coverage |
|---|---|---|
| `en` | English | 100% |
| `es` | Spanish | 100% |
| `fr` | French | 100% |
| `ru` | Russian | 99.7% |
| `pt` | Portuguese | 98.2% |

## Partially supported

Examples: `nl` Dutch (21%), `pt_BR` Brazilian Portuguese (11.6%), `vi` Vietnamese (6.7%), `ht` Haitian Creole (3.4%), `sw` Swahili (0.4%). Other locales have minimal coverage. Coverage grows with each release.

_Coverage from the HEAD version, October 2026. Current numbers are in the [CIEL Lab](https://ciellab.filipelopes.med.br/) and on [OCL](https://app.v3.openconceptlab.org/#/orgs/CIEL/)._

## How to use locales

Always request your **most specific locale** and let fallback do the rest:

```
pt_BR  →  pt  →  en
```

1. Use your specific locale, for example `pt_BR`.
2. If a concept has no name there, fall back to the language root, `pt`.
3. If that is also missing, fall back to `en`.

`en` always has **100% coverage**, so every concept always has a name.

Locale codes are written one way only: `pt_BR`, not `pt-BR` or `pt_br`.

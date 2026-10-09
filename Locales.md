# Locales

CIEL supports many locales, some fully and some partially. ![locales](https://img.shields.io/endpoint?url=https%3A%2F%2Fciellab.filipelopes.med.br%2Fapi%2Fv2%2Fstats%2Fbadges%2Flocales) ![locales-full](https://img.shields.io/endpoint?url=https%3A%2F%2Fciellab.filipelopes.med.br%2Fapi%2Fv2%2Fstats%2Fbadges%2Flocales-full)

Support is measured as the share of active concepts whose Fully Specified Name is translated into the locale. A locale is **fully supported** above 95%.

## Coverage

Locales above 50% coverage:

![Locale coverage](https://raw.githubusercontent.com/CIEL-Terminology/readme/main/assets/locales.svg)

![updated](https://img.shields.io/endpoint?url=https%3A%2F%2Fciellab.filipelopes.med.br%2Fapi%2Fv2%2Fstats%2Fbadges%2Fupdated)

Coverage for any other locale is available on [OCL](https://app.v3.openconceptlab.org/#/orgs/CIEL/) and grows with each release.

## How to use locales

Always request your **most specific locale** and let fallback do the rest:

```
pt_BR  →  pt  →  en
```

1. Use your specific locale, for example `pt_BR`.
2. If a concept has no name there, fall back to the language root, `pt`.
3. If that is also missing, fall back to `en`.

Current coverage of this example: ![pt_BR](https://img.shields.io/endpoint?url=https%3A%2F%2Fciellab.filipelopes.med.br%2Fapi%2Fv2%2Fstats%2Fbadges%2Flocale%2Fpt_BR) ![pt](https://img.shields.io/endpoint?url=https%3A%2F%2Fciellab.filipelopes.med.br%2Fapi%2Fv2%2Fstats%2Fbadges%2Flocale%2Fpt) ![en](https://img.shields.io/endpoint?url=https%3A%2F%2Fciellab.filipelopes.med.br%2Fapi%2Fv2%2Fstats%2Fbadges%2Flocale%2Fen)

`en` always has **full coverage**, so every concept always has a name.

Locale codes are written one way only: `pt_BR`, not `pt-BR` or `pt_br`.

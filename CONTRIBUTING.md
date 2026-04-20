# Contributing to Taiwan Health Standards

This repository transcribes official health reference values from Taiwan government publications into machine-readable JSON. Contributions must be grounded in verifiable official sources.

## Scope

This repo covers **official reference values** only — not clinical guidelines, drug dosages, or therapeutic protocols. If you're unsure whether something belongs here, open an issue first.

## How to Contribute

1. Fork the repository
2. Add or update values in the relevant file under `data/`
3. Update the `_meta.source` and `_meta.updated` fields if the source document has changed
4. Submit a pull request with a link to the official source document

## Acceptable Sources

- 衛生福利部 (MoHW) official publications
- 國民健康署 (HPA) guidelines
- 食品藥物管理署 (TFDA) publications
- 台灣糖尿病學會, 台灣高血壓學會, 台灣肥胖醫學會 — consensus guidelines
- WHO, IDF, ACSM — for comparison data only (clearly marked)

## Not in Scope

- Individual supplement recommendations
- Drug interaction data
- Diagnostic criteria that require clinical judgment
- Data from non-peer-reviewed sources

## Updating Outdated Values

Taiwan's DRIs are updated approximately every 5 years. If you notice that a source document has been superseded by a newer edition, please open an issue with a link to the new publication.

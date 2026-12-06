# KFE-012: Neoclassical Transport, Poloidal Flows, and Impurity Screening in a Compact Spherical-Tokamak Breeder: The Collisional Baseline Beneath Turbulent Transport

- **Paper:** [10.5281/zenodo.24546760](https://doi.org/10.5281/zenodo.24546760)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The collisional neoclassical baseline of Hyperion, a compact negative-triangularity spherical-tokamak breeder, computed from first principles with a drift-kinetic NEO solve. The parallel bootstrap current is 0.81 to 0.87 times the Sauter analytic value across the mid-radius (0.811, 0.843, 0.873 at r/a 0.5, 0.6, 0.7), reproducing the de-risking register's roughly 83 percent-of-Sauter anchor; the offset is the expected banana-regime correction at nu\*\_e ~ 0.012 and shrinks monotonically toward unity as collisionality rises outward. The same solve returns the trapped fractions (f_t 0.685 to 0.727), the neoclassical poloidal flows (k_i ~ 1.17), and the temperature-screening mechanism, placing the core in the screening-favorable banana regime; coupling to ADAS collisional-radiative cooling curves bounds the tolerable core tungsten to a few parts per million. The integrated bootstrap fraction f_bs = 0.155 is carried as a deferred strengthening item awaiting a full-profile free-boundary NEO run. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`neoclassical-transport-poloidal-flows-and-impurity-screening-in.pdf`](neoclassical-transport-poloidal-flows-and-impurity-screening-in.pdf) | The paper, print-clean PDF |
| [`neoclassical-transport-poloidal-flows-and-impurity-screening-in.html`](neoclassical-transport-poloidal-flows-and-impurity-screening-in.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-012%20%E2%80%94%20neoclassical-transport-and-impurity-screening/neoclassical-transport-poloidal-flows-and-impurity-screening-in.html)) |
| [`KFE-012_package/`](KFE-012_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-012_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-012_LICENSE-DATA`](KFE-012_package/KFE-012_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-012_package
sh KFE-012_verify.sh       # check every file against its SHA-256 checksum
sh KFE-012_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-012_REPRODUCE.md`](KFE-012_package/KFE-012_REPRODUCE.md).
Provenance and validation: [`KFE-012_PROVENANCE.md`](KFE-012_package/KFE-012_PROVENANCE.md).
Field definitions: [`KFE-012_DATA_DICTIONARY.md`](KFE-012_package/KFE-012_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Neoclassical Transport, Poloidal Flows, and Impurity Screening in a Compact Spherical-Tokamak Breeder: The Collisional Baseline Beneath Turbulent Transport*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546760

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).

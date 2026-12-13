# Neutrinoless Double-Beta Decay (0nu beta beta) and the Majorana-Neutrino Mass Search

- **Date**: 2026-12-13 17:18 (Asia/Shanghai)
- **Field**: Physics (particle physics / rare-event search; lepton-number violation; the Majorana nature of the neutrino; ultra-low-background underground experiments)
- **Status**: Open — formal statement, NOT proved (open-goal placeholder, proof unfinished)
- **Track**: Nobel Physics Prize candidate tracking

> This repository is a Nobel-candidate dossier, not a paper, not an award prediction, and not original research.

## 1. Research Background

The neutrino is the lightest and hardest-to-detect fermion in the Standard Model. In 1930 Pauli proposed the neutrino to rescue energy and angular-momentum conservation in beta decay, and in 1934 Fermi built the quantitative weak-interaction theory. In 1935 Maria Goeppert-Mayer, building on Fermi's theory, gave the quantitative theory of double-beta decay: when a single beta decay is suppressed by energy level or spin, two neutrons can decay simultaneously into two protons, emitting two electrons and two antineutrinos (2nu beta beta).

In 1937 the Italian theorist Ettore Majorana (1906, born in Catania, Sicily; a core member of Fermi's Roman school) published "A Symmetric Theory of Electrons and Positrons," proposing that an uncharged fermion can be its own antiparticle (a Majorana fermion), unlike Dirac fermions such as the electron (particle distinct from antiparticle). In 1939 W. H. Furry reasoned that if the neutrino is a Majorana particle, the two electron antineutrinos can annihilate inside the nucleus, producing neutrinoless double-beta decay (0nu beta beta), (A,Z) -> (A,Z+2) + 2e-, emitting only two electrons and **changing lepton number by two units (Delta L = 2)**, which is forbidden in the Standard Model and is the cleanest experimental channel for probing the Majorana nature and lepton-number violation.

The 2nu beta beta mode was first observed in 1987 by Moe, Elliott, Cowan and colleagues at UC Irvine (UCI) on Se-82 under atmospheric-background control; it is a genuine rare decay, whereas 0nu beta beta has never been observed. A discovery of 0nu beta beta would prove the neutrino to be a Majorana fermion, show that lepton number is not conserved, support the seesaw mechanism for light-neutrino mass origin, and supply key evidence for leptogenesis (the early-universe lepton asymmetry converted by sphalerons into the matter-antimatter asymmetry), making it a flagship probe of physics beyond the Standard Model.

Major active/planned underground 0nu beta beta searches worldwide:

1. **GERDA** (German-led, Laboratori Nazionali del Gran Sasso, LNGS, Italy): enriched Ge-76 high-purity germanium detectors immersed in liquid argon to suppress background; the 2020 final dataset (127.2 kg.yr exposure, Agostini et al.) set a strong limit.
2. **MAJORANA DEMONSTRATOR** (USA, Sanford Underground Research Facility, South Dakota): enriched Ge-76 HPGe array; Arnquist et al. 2023 PRL 130:061801 final result, half-life limit >8.3e25 yr (90% CL).
3. **EXO-200** (USA, WIPP, New Mexico): liquid-xenon (Xe-136) time-projection chamber; Anton et al. 2019 full-dataset limit.
4. **CUORE** (LNGS, Italy): a ton-scale cryogenic bolometric array of about 1000 TeO2 crystals operating at millikelvin, searching Te-130; a 2022 Nature result gave a 2.2e25 yr lower bound, and the 2025 Science (adp6474) result with over 2 ton.yr exposure gives 3.5e25 yr (90% credibility).
5. **KamLAND-Zen** (Kamioka underground, Gifu, Japan): enriched Xe-136 dissolved in a large liquid-scintillator volume with an onion-style multilayer shield; the 2023 report set T_half(0nu beta beta) > 2.3e26 yr (90% CL), the strongest half-life limit at the time.
6. **LEGEND** (international merger of GERDA and MAJORANA technology): LEGEND-200 at LNGS uses Ge-76 inverted-coaxial detectors; with 61.0 kg.yr exposure combined with GERDA and MAJORANA DEMONSTRATOR data, the 2025 result (arXiv:2505.10440) sets T_half >1.9e26 yr (90% CL), corresponding to effective Majorana mass m_beta_beta < 75-200 meV depending on the nuclear matrix element; the planned LEGEND-1000 is a 1000 kg ton-scale experiment with discovery sensitivity ~1.3e28 yr and m_beta_beta 9-21 meV, targeting the bottom of the inverted-mass-ordering region.

## 2. Open Formal Statement

This dossier condenses the physics into an open placeholder statement for later formal discussion:

> If the neutrino is a Majorana fermion (identical with its own antiparticle), a lepton-number-changing (Delta L = 2) neutrinoless double-beta channel exists, (A,Z) -> (A,Z+2) + 2e-; in ultra-low-background underground detectors, half-life limits on Ge-76, Xe-136, Te-130 and other isotopes improve with exposure and background suppression, and an excess of the two-electron summed-energy peak near Q above background would constitute evidence for Majorana mass and lepton-number violation.

**Honest note**: this is a condensed statement of the published physical picture; this repository provides no proof, and `sorry` marks an unfinished open goal rather than an established result. The 0nu beta beta mechanism is not limited to light-Majorana-neutrino exchange; right-handed neutrinos, Majorons, and doubly charged scalars can also mediate it, each with a distinct electron spectrum and angular correlation, and the nuclear matrix elements (NME) computed by different models vary several-fold, so the m_beta_beta conversion carries substantial uncertainty.

## 3. Expected Contribution

- Provide a traceable, bilingual dossier for Nobel-candidate tracking, laying out the milestone experiments and literature from Majorana 1937 and Furry 1939 through GERDA / MAJORANA / CUORE / KamLAND-Zen / LEGEND.
- Offer a consistent repository scaffold for later Lean 4 / mathematical discussion of lepton-number violation, half-life limits, and effective-Majorana-mass conversion (currently a placeholder stub only).
- Make clear distinctions: from the 2015 Nobel Physics Prize (neutrino oscillation, Kajita/McDonald), from the covered dark-matter WIMP direct detection (liquid-xenon neutrino floor), and from the condensed-matter Majorana zero modes (MZM) of topological superconductors; this dossier focuses on particle-physics lepton-number violation.

## 4. Limitations and Risks

- **Not an award prediction**: "likely laureate" is a selection judgment based on public visibility, long-term investment, and milestone-experiment influence; the Nobel Committee does not discuss deliberations, and no prediction is possible; 0nu beta beta has zero signal so far and may remain unseen at the foreseeable ton-scale experiments.
- **Nuclear-matrix-element uncertainty**: converting a half-life limit to effective Majorana mass m_beta_beta depends on NMEs that vary several-fold across shell-model, density-functional, and configuration-interaction models; the m_beta_beta range (e.g. 75-200 meV) is a band, not a single value.
- **Mechanism diversity**: a signal would not uniquely identify light-Majorana exchange; the spectrum shape, angular correlation, and cross-experiment comparison are needed.
- **Not compiled in the cloud**: this runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass, and Topic.lean is a placeholder stub.
- **Long engineering horizon**: ton-scale experiments (LEGEND-1000, nEXO, CUPID) are built and exposed over a decade; this dossier records an ongoing frontier, not a settled result.

## 5. References

1. Particle Data Group (2025), Double-beta Decay listings (best half-life limits and methods per isotope), PDF: https://pdgaws.lbl.gov/2025/listings/rpp2025-list-double-beta-decay.pdf
2. LEGEND Collaboration (2025), "First Results on the Search for Lepton Number Violating Neutrinoless Double-beta Decay with the LEGEND-200 Experiment," arXiv:2505.10440 (T_half >1.9e26 yr, m_beta_beta <75-200 meV): https://arxiv.org/pdf/2505.10440v4
3. CUORE Collaboration (2025), "Constraints on lepton number violation with the 2 tonne.year CUORE dataset," *Science* adp6474 (T_half >3.5e25 yr): https://www.science.org/doi/10.1126/science.adp6474
4. KamLAND-Zen (2023), Tohoku University press release: world-best sensitivity T_half >2.3e26 yr (Xe-136): https://www.tohoku.ac.jp/japanese/2023/01/press20230131-01-neutrino.html ; APS Physics commentary "Probing Majorana Neutrinos": https://physics.aps.org/articles/v16/13
5. PTEP (2023) review "Search for Majorana neutrinos" (Majorana 1937, Furry 1939, seesaw, leptogenesis background): https://academic.oup.com/ptep/advance-article/doi/10.1093/ptep/ptad038/7078575
6. A. Pocar, "Experimental searches for neutrinoless double beta decay," INT review (1935 Goeppert-Mayer, 1987 first 2nu beta beta, experimental timeline): https://archive.int.washington.edu/talks/WorkShops/int_23_1b/People/Pocar_A.pdf
7. Institute of High Energy Physics (CAS) popular science, "Is the neutrino its own antiparticle?" (Majorana biography and the 1937 paper): https://ihep.cas.cn/kxcb/khsl/201708/t20170821_4850460.html

## 6. Repository Structure

```
doubao-nobel-neutrinoless-double-beta-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md       # English abstract, section-by-section aligned with Chinese
├── Topic.lean         # Lean 4 open-goal placeholder stub (namespace NobelDaily, sorry)
├── lakefile.toml     # Lake build config; lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual)
```

## 7. Honesty Boundary (must read)

- "Likely Nobel laureate" is a **selection judgment** based on public research heat, citation influence, and long-standing nomination discussion; it is **not an award prediction**, does not represent original research, and does not represent any position of the Nobel Committee.
- The cloud runtime has no Lean toolchain or Mathlib cache; **`lake build` is not guaranteed to pass**, and `sorry` in Topic.lean **does not mean the proof is complete**; it is only an open-goal placeholder.
- All facts (names, years, journals, volumes, limits) follow the public sources above; where they differ from the original literature, the original literature prevails.

## 8. License

This repository is licensed under **Apache-2.0**, see https://www.apache.org/licenses/LICENSE-2.0 . For academic tracking and reference only; not investment, policy, or legal advice.

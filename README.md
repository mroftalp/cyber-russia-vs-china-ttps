# Russia vs China — APT TTPs Comparison

![Python](https://img.shields.io/badge/Python-3.13-blue) ![ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red) ![Status](https://img.shields.io/badge/Status-Complete-green)

## Context

Russia and China are the two most documented state-sponsored cyber powers. While both conduct large-scale espionage and offensive operations, their strategic objectives, targeting patterns, and technical signatures differ significantly.

This project cross-references publicly documented TTPs across 39 ATT&CK techniques to identify measurable divergences between Russian and Chinese APT groups.

**Research question:**
> Do strategic differences between Russia and China manifest in measurable TTP divergences across the ATT&CK framework?

---

## Strategic Profiles

| Dimension | Russia | China |
|-----------|--------|-------|
| Primary objective | Disruption, influence, espionage | Economic espionage, IP theft, long-term access |
| Targeting | Government, military, media, critical infra | Technology, manufacturing, defense, telecom |
| Operational style | Aggressive, sometimes destructive | Patient, low-and-slow, persistence-focused |
| Signature | Wipers, LOLBins, credential theft | Custom RATs, supply chain, proxy infrastructure |

---

## Key Findings

- **Russia dominates the Impact tactic** — Data Destruction, DoS, wiper malware — reflecting geopolitical disruption objectives
- **China dominates Collection and Discovery** — consistent with long-term IP theft and economic espionage mandate
- **Defense Evasion**: Russia favors Indicator Removal, China favors Masquerading — different stealth philosophies
- **Initial Access and Credential Access are near-identical** — both nations have converged on phishing and credential theft
- **Proxy usage significantly higher for China** — multi-hop, attribution-resistant infrastructure preference
- **Kerberos techniques are Russia-dominant** — deeper Windows enterprise exploitation integration

### Intelligence value
These divergences inform detection rule prioritisation:
- Impact-focused alerts → Russia-attributed activity
- Collection/Discovery anomaly detection → China-attributed campaigns

---

## Dataset

Built from public sources — no external downloads required.

| Source | Usage |
|--------|-------|
| MITRE ATT&CK group pages | Technique coverage per group |
| Mandiant APT profiles | Campaign-level TTP frequencies |
| CrowdStrike adversary reports | Scoring validation |
| CISA advisories | Cross-reference |

---

## Visualisations

| File | Description |
|------|-------------|
| `viz_russia_china_heatmap.png` | Side-by-side ATT&CK heatmap by tactic |
| `viz_russia_china_divergence.png` | Divergence chart — most differentiated techniques |
| `viz_russia_china_radar.png` | Radar chart — strategic profiles |
| `viz_russia_china_top_techniques.png` | Top 10 techniques per country |

---

## Project structure

```
cyber-russia-vs-china-ttps/
│
├── russia_vs_china_ttps.ipynb         # Main notebook
├── README.md                           # This file
├── viz_russia_china_heatmap.png
├── viz_russia_china_divergence.png
├── viz_russia_china_radar.png
└── viz_russia_china_top_techniques.png
```

---

## Run the analysis

```bash
git clone https://github.com/mroftalp/cyber-russia-vs-china-ttps.git
cd cyber-russia-vs-china-ttps

pip install pandas matplotlib seaborn numpy

jupyter notebook russia_vs_china_ttps.ipynb
```

No data downloads required — dataset is embedded in the notebook.

---

## Limitations

- Scores reflect publicly documented campaigns only — undisclosed capabilities are absent by definition
- Attribution remains probabilistic and subject to revision
- TTP frequencies are estimated aggregates from public reporting — not raw telemetry data

---

## Skills demonstrated

`pandas` · `matplotlib` · `seaborn` · `numpy` · `MITRE ATT&CK` · `comparative analysis` · `radar chart` · `divergence analysis` · `threat intelligence` · `geopolitical analysis`

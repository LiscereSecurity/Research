# Research

This repository holds Liscere's research material, organised per report. Each report
has its own top-level folder named after its identifier. A folder contains the source
document, the raw evidence, and the source code for the corresponding experiment.
Keeping these together means a report can be read alongside the data and code it was
built from.

## The reports

Every report is published as a page and a PDF at [liscere.com/research](https://liscere.com/research.html)
and archived on Zenodo, where it has a DOI and a permanent copy of the PDF. The whole
series is collected in the [Liscere community on Zenodo](https://zenodo.org/communities/liscere/).

### Technical reports

Laboratory and hardware work: what was built, what was measured and what the results were.

| Report | Title | Published | DOI |
| --- | --- | --- | --- |
| [LTR-2026-01](https://liscere.com/research/ltr-2026-01/) | Context-Aware Evaluation of Modbus/TCP Actions | June 2026 | [10.5281/zenodo.24203905](https://doi.org/10.5281/zenodo.24203905) |
| [LTR-2026-02](https://liscere.com/research/ltr-2026-02/) | The Liscere Framework for ICS Control Actions | June 2026 | [10.5281/zenodo.24203907](https://doi.org/10.5281/zenodo.24203907) |
| [LTR-2026-03](https://liscere.com/research/ltr-2026-03/) | Contextual ICS Evaluation on a Siemens S7-1200 | July 2026 | [10.5281/zenodo.24203909](https://doi.org/10.5281/zenodo.24203909) |
| [LTR-2026-04](https://liscere.com/research/ltr-2026-04/) | Passive OT Monitoring under TLS 1.3 | July 2026 | [10.5281/zenodo.24203911](https://doi.org/10.5281/zenodo.24203911) |
| [LTR-2026-05](https://liscere.com/research/ltr-2026-05/) | OPC UA Security Modes and Passive Observation | July 2026 | [10.5281/zenodo.24203913](https://doi.org/10.5281/zenodo.24203913) |

### Landscape briefings

The wider picture: the threat landscape, protocols, vendors and the state of encryption in OT.

| Report | Title | Published | DOI |
| --- | --- | --- | --- |
| [LB-2026-01](https://liscere.com/research/lb-2026-01/) | The OT Threat Landscape 2026: From Access to Action | June 2026 | [10.5281/zenodo.24203895](https://doi.org/10.5281/zenodo.24203895) |
| [LB-2026-02](https://liscere.com/research/lb-2026-02/) | OT Protocol Encryption: A Landscape Survey | July 2026 | [10.5281/zenodo.24203897](https://doi.org/10.5281/zenodo.24203897) |
| [LB-2026-03](https://liscere.com/research/lb-2026-03/) | OT Protocols and Vendors: A Field Guide | July 2026 | [10.5281/zenodo.24203899](https://doi.org/10.5281/zenodo.24203899) |
| [LB-2026-04](https://liscere.com/research/lb-2026-04/) | The S7 Encryption Gap in the Installed Base | July 2026 | [10.5281/zenodo.24203901](https://doi.org/10.5281/zenodo.24203901) |
| [LB-2026-05](https://liscere.com/research/lb-2026-05/) | Passive vs Active Methods in OT Security | July 2026 | [10.5281/zenodo.24203903](https://doi.org/10.5281/zenodo.24203903) |

### Guides and field notes

Guides on the rules and standards (NIS2 and the Polish KSC act, IEC 62443, the Cyber Resilience
Act, the Machinery Regulation) and short field notes on current OT advisories are published at
[liscere.com/research](https://liscere.com/research.html), in English and Polish. They carry no
raw evidence or experiment code, so they are not kept in this repository.

All reports are by Bruno Salmazo ([ORCID 0009-0000-4410-3616](https://orcid.org/0009-0000-4410-3616)),
published by Liscere sp. z o.o. and licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). To cite one, use its DOI; the page
for each report also carries a ready BibTeX entry.

## Layout

```
LTR-XXXX-XX/
  README.md      description of the report and its contents
  <source>       the report's source document (Markdown)
  evidence/      raw evidence produced during the work
  <code>         source code for the experiment
```

## Published documents

The published version of each report is a PDF. Those PDFs live at liscere.com and on
Zenodo. This repository holds the source material behind them, not the published PDFs.

## Licence

The contents of this repository are released under the MIT Licence. See
[LICENSE](LICENSE). The reports themselves are licensed under CC BY 4.0.


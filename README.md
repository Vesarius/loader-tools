# OWASP Risk Rating Calculator

A single-page website that rates the severity of a security finding using the
[OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology),
with an overall risk severity on a **5-level scale: Note, Low, Medium, High, Critical**.

## Usage

Open `index.html` in any browser — no build step, no dependencies, works offline.
To host it, serve the file from any static host (e.g. enable GitHub Pages for this repository).

## How the score is calculated

Sixteen factors are scored 0–9 across four groups:

| Group | Factors | Contributes to |
|---|---|---|
| Threat agent | Skill level (SL), Motive (M), Opportunity (O), Size (S) | Likelihood |
| Vulnerability | Ease of discovery (ED), Ease of exploit (EE), Awareness (A), Intrusion detection (ID) | Likelihood |
| Technical impact | Loss of confidentiality (LC), integrity (LI), availability (LAV), accountability (LAC) | Impact |
| Business impact | Financial damage (FD), Reputation damage (RD), Non-compliance (NC), Privacy violation (PV) | Impact |

- **Likelihood** = average of the 8 threat-agent and vulnerability factors.
- **Impact** = the higher of the technical-impact average and the business-impact average
  (OWASP recommends favouring business impact when it is known).
- Each score maps to a level: `0 ≤ LOW < 3 ≤ MEDIUM < 6 ≤ HIGH ≤ 9`.
- The overall severity combines the two levels:

| | Likelihood LOW | Likelihood MEDIUM | Likelihood HIGH |
|---|---|---|---|
| **Impact HIGH** | Medium | High | **Critical** |
| **Impact MEDIUM** | Low | Medium | High |
| **Impact LOW** | *Note* | Low | Medium |

## Shareable vectors

The current selection is encoded in the URL as a vector string compatible with common
OWASP risk calculators (including the Beagle Security one):

```
?vector=(SL:1/M:4/O:7/S:6/ED:3/EE:3/A:4/ID:2/LC:2/LI:1/LAV:1/LAC:1/FD:1/RD:1/NC:2/PV:3)
```

Opening a link with a `vector` parameter pre-fills the calculator; the **Copy link** and
**Copy vector** buttons share the current assessment.

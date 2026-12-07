# CVS Health engineering track

Sits beside [optum.md](optum.md) and [walmart.md](walmart.md): **pharmacy + Aetna payer + MinuteClinic retail health** (NYSE: **CVS**) — Woonsocket HQ, digital hubs (Richardson, Buffalo Grove, Columbus, …) — **not** a UHG/Optum six-value loop and **not** a grocery marketplace. Official purpose ([Life at CVS Health](https://jobs.cvshealth.com/us/en/life)): **simplify health care one person, one family and one community at a time**. Job posts also use **bringing our heart to every moment of your health** + Heart At Work Behaviors. Recruiter confirms **Digital / pharmacy vs Aetna / PBM vs MinuteClinic vs store ops**, Java vs GCP, hybrid office, VJT vs skip, and live AI.

Typical timeline **~3–5 weeks** (Dataford 2026; Glassdoor 2026: 1 day–3 weeks on some reqs — treat stage *contents* as **reported**). Coding: [../general/coding-patterns.md](../general/coding-patterns.md). SQL: [../general/sql-interviews.md](../general/sql-interviews.md). Comp: [../general/offer-negotiation.md](../general/offer-negotiation.md).

## Official culture (four values)

Do **not** invent Amazon LPs. Official [Life at CVS Health](https://jobs.cvshealth.com/us/en/life). Map **your** stories. Member / patient / pharmacist outcome beats “we shipped the sprint.”

| Official value | What they publish |
| --- | --- |
| **We Care** | Compassion and empathy for customers and colleagues |
| **We innovate with purpose** | Listen, adapt, collaborate to develop leading solutions |
| **We are accountable** | Transparency and integrity to fulfill commitments |
| **We prioritize safety and quality** | High bar; safety and quality at the center |

“Why CVS?” that only says “pharmacy on every corner / Aetna / healthcare is huge” fails. Name a **fill, prior-auth, claims, or clinic-queue** problem you have lived. Do **not** reuse Optum’s six UHG values or Walmart’s four as if they were these four.

## Official process

Official [Hiring Process](https://jobs.cvshealth.com/us/en/hiring-process): search → apply → review (some roles add a **Virtual Job Tryout**) → phone or video interview → offer in **Candidate Home** (Workday), never a Gmail chat. VJT is official for **high-volume** roles (they screen over a million applicants a year) — **ask** whether your SWE req uses it; many Digital loops skip it. Education: official 1:1 year-of-experience swap **except** where a degree/cert is a hard minimum.

**SWE (Dataford / Glassdoor 2026, treat stage *contents* as reported):** recruiter phone → technical (coding / Codility or LeetCode easy–medium, SQL, project) → behavioral / leadership. Some loops: HM then eng then leadership (~3 weeks). Some: database-design + analytics back-to-backs. Dataford SWE: ~3 rounds, ~3–5 weeks.

| Stage | Official / reported |
| --- | --- |
| Apply | [jobs.cvshealth.com](https://jobs.cvshealth.com/us/en/hiring-process) |
| VJT | Official **some** high-volume roles — ask |
| Recruiter | Official next step |
| Technical | Reported: coding ± SQL ± design |
| Behavioral | Reported: values + collaboration |
| Offer | Official: Workday Candidate Home only |

Live AI: **ask**. Official hiring FAQ does not publish a pad rule. PHI / safety-and-quality is a reason many teams keep the pad AI-off. [../general/ai-assisted-rounds.md](../general/ai-assisted-rounds.md).

## How this track differs

| vs Optum / Walmart | vs FAANG |
| --- | --- |
| **Four values + pharmacy/Aetna/clinic**, not UHG’s six or Walmart guest retail | Coding is real but **Care / safety-and-quality** often outrank a silent hard |
| Richardson vs Buffalo Grove vs Columbus vs Aetna sites differ — ask | Design is **fill, claims, PHI**, not a generic feed |
| VJT is a real fork; Digital SWE often skips it | “I only grind hards” without We Care is a miss |

## Sample prompts (shapes, not leaked puzzles)

1. Why **this** CVS surface (pharmacy Digital, Aetna claims, PBM, MinuteClinic, store systems) — portable “I like healthcare” is weak.
2. We Care vs We are accountable when a shortcut would leak PHI or ship a bad fill.
3. Easy–medium arrays/strings **or** Java/Spring + SQL; some loops want working Codility.
4. Design: prescription fill + pickup, or patient-record ACL (see [../answers/system-design-ecommerce.md](../answers/system-design-ecommerce.md) — inventory here is **NDC + store**, not a cart).
5. Questions: VJT vs skip, live AI, hybrid office, Digital vs Aetna vs PBM.

## Prep checklist

- [ ] Read [Life / values](https://jobs.cvshealth.com/us/en/life) + [Hiring Process](https://jobs.cvshealth.com/us/en/hiring-process) + current JD
- [ ] Recruiter: org, site, VJT vs skip, live AI, hybrid days
- [ ] STAR mapped to **named** values (first-person Action)
- [ ] One timed medium **or** one SQL + one PHI/fill design sketch
- [ ] Comp after written offer: [../general/offer-negotiation.md](../general/offer-negotiation.md)

## Sources

- [Life at CVS Health](https://jobs.cvshealth.com/us/en/life) — accessed 2026-12-07
- [Hiring Process — CVS Health](https://jobs.cvshealth.com/us/en/hiring-process) — accessed 2026-12-07
- [CVS Health Software Engineer Interview — Dataford](https://dataford.io/interview-guides/cvs-health/software-engineer) — accessed 2026-12-07
- [CVS Health Software Engineer Interview — Glassdoor](https://www.glassdoor.com/Interview/CVS-Health-Software-Engineer-Interview-Questions-EI_IE437.0,10_KO11,28.htm) — accessed 2026-12-07

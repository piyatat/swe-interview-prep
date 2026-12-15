# Humana engineering track

Sits beside [cvs.md](cvs.md) and [optum.md](optum.md): **Medicare Advantage / CenterWell care-delivery software** (NYSE: **HUM**, Louisville HQ) — **not** CVS pharmacy+Aetna and **not** UHG’s six values. Official [About us](https://careers.humana.com/us/en/about-us): **helping people achieve their best health** by making healthcare simple and affordable. Recruiter confirms **payer Digital vs CenterWell / Epic-adjacent vs clinical ops**, Java vs Azure, Louisville vs remote, visa, and live AI.

Typical timeline **~3–5 weeks** (Dataford 2026 — treat stage *contents* as **reported**). STAR: [../general/behavioral.md](../general/behavioral.md). SQL: [../general/sql-interviews.md](../general/sql-interviews.md). Comp: [../general/offer-negotiation.md](../general/offer-negotiation.md).

## Official culture (three values)

Do **not** invent extra “Humana Promise” lines or reuse CVS’s four / Optum’s six. Official [About us](https://careers.humana.com/us/en/about-us). Map **your** stories.

| Official value | What they publish |
| --- | --- |
| **Caring** | Who they are, how they work, and the business they are in |
| **Curious** | Learn how to better serve members / patients and support associates |
| **Committed** | Conviction to purpose; differentiate and sustain the business |

“Why Humana?” that only says “Louisville / Medicare / healthcare is huge” fails. Name a **member-access, claims, clinical-workflow, or CenterWell** problem you have lived. Inclusion/engagement programs (NRGs, veterans) are **not** extra values — don’t recite them as the three.

## Official + reported process

Official [How we hire](https://careers.humana.com/us/en/how-we-hire):

1. Search and **apply on the career site** — they do **not** accept emailed resumes. Employee referrals send you an apply link.
2. Recruiter initial interview, then HM and teammates. Mix of phone, video, in-person. Online assessments are called out for **some clinical** roles — **ask** whether your SWE req uses HireVue / a skills test.
3. Verbal then written offer. Offer depends on **background check and pre-employment drug screen**. Status lives in Candidate Home.

**SWE (Dataford 2026, treat stage *contents* as reported):** automated pre-screen (HireVue-style or skills) → recruiter logistics → technical (practical APIs, debug, Azure / microservices — not grind-hards) → final panel. Dataford: **~4 rounds / 3–5 weeks**. Glassdoor intern/new-grad 2026: behavioral then **resume-depth technical without live coding** — experienced loops vary; **ask**. 2026 JDs ask for **Claude or comparable AI-assisted development** as *on-the-job* skill (validate generated code) — that is **not** the pad policy.

| Stage | Official / reported |
| --- | --- |
| Apply | [careers.humana.com](https://careers.humana.com/us/en/how-we-hire) only |
| Screen | Recruiter; optional HireVue / assessment |
| Technical | Reported practical API / Azure / resume systems |
| Panel / HM | Official; three values + role |
| Offer | Verbal + written; background + drug screen |

Live AI: **ask**. Official hire page is silent. PHI is a reason many teams keep the pad AI-off. [../general/ai-assisted-rounds.md](../general/ai-assisted-rounds.md).

## How this track differs

| vs CVS / Optum | vs FAANG |
| --- | --- |
| Official **three values**; Medicare + CenterWell, not Aetna fill or UHG six | Practical APIs / Azure / resume, not a five-hour bar |
| Apply-on-site-only + drug screen is official | Design is **eligibility / clinical workflow / PHI**, not a feed |
| 2026 JDs want **AI-assisted coding judgment** at work | “I only grind hards” without Caring stories fails |

## Sample prompts (shapes, not leaked puzzles)

1. Why **Humana** (not CVS/Optum) and **this** surface (Medicare Digital, CenterWell, claims).
2. Caring vs Committed when a shortcut would leak PHI or delay a member.
3. Debug a REST ↔ service mismatch; REST vs events; SQL joins.
4. Design: eligibility or clinical-task queue with **idempotent** retries (see [../answers/system-design-webhook.md](../answers/system-design-webhook.md)).
5. Questions: HireVue vs skip, live AI, visa, Louisville vs remote, Epic vs custom.

## Prep checklist

- [ ] Read [About us](https://careers.humana.com/us/en/about-us) + [How we hire](https://careers.humana.com/us/en/how-we-hire) + current JD
- [ ] Recruiter: org, OA/HireVue, live AI, visa, site
- [ ] STAR mapped to **three** values; one member-outcome story
- [ ] One API/debug + one PHI-safe design sketch; camera tested
- [ ] Comp after written offer: [../general/offer-negotiation.md](../general/offer-negotiation.md)

## Sources

- [About Humana values and culture](https://careers.humana.com/us/en/about-us) — accessed 2026-12-15
- [How we hire — Humana](https://careers.humana.com/us/en/how-we-hire) — accessed 2026-12-15
- [Software Engineer — Humana Workday (R-434202)](https://humana.wd5.myworkdayjobs.com/en-US/Humana_External_Career_Site/job/Software-Engineer_R-434202-1) — accessed 2026-12-15
- [Humana Software Engineer Interview — Dataford](https://dataford.io/interview-guides/humana/software-engineer) — accessed 2026-12-15
- [Humana Interview Questions — Glassdoor](https://www.glassdoor.com/Interview/Humana-Interview-Questions-E340.htm) — accessed 2026-12-15

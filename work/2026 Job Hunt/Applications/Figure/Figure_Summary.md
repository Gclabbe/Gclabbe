# Figure: Principal AI Engineer
Prepared December 22, 2026

## Summary

| Item | Detail |
|---|---|
| Role | Principal AI Engineer (individual contributor) |
| Company | Figure Technology Solutions (Nasdaq: FIGR) |
| Location | Not stated in the JD. An earlier Figure posting with this title was remote US |
| Pay | $176,000 to $264,000 base, 25% bonus target paid quarterly, RSUs |
| Visa | No sponsorship |
| JD copy | `Figure_Principal_AI_Engineer_JD.md` |

**Verdict:** A stretch worth taking if you want a hands-on role. Your GenAI productization, computer vision, patents and M.S. fit well. The gaps are recent deep engineering: Python, PyTorch, fine-tuning, GPUs and production monitoring are thin or absent on your resume.

**Posting status:** I did not find this version of the posting online. A Figure "Principal AI Engineer" posting with the same pay range but different requirements (8+ years) is [closed](https://jobs.jumpcrypto.com/companies/figure/jobs/76006976-principal-ai-engineer). Confirm yours is still open before you apply.

## Fit against the JD

| Requirement | Your evidence | Fit |
|---|---|---|
| Degree in CS, ML or related; master's preferred | M.S. in AI, UT Austin, completed | Strong |
| 5+ years of ML, past experimentation | Seagate, Sundance, Vivun, G10X | Meets |
| Strong Python and software engineering | Python is not named on either resume version | **Gap on paper (ATS risk)** |
| ML, statistics, experimental design | Random Forest work, Six Sigma Black Belt, M.S. | Good |
| PyTorch or TensorFlow | TensorFlow concept at Sundance | Partial |
| Train or fine-tune transformer, vision or multimodal models | Improved RoBERTa models at Vivun | Partial; say how you did it |
| GPUs, training and inference limits | Jetson Nano edge system; memory and training-time cuts | Thin |
| Large, imperfect datasets | Millions of drives per quarter at Seagate | Strong |
| Reusable capabilities, not one-offs | Customer language library; data science division | Good |
| Cross-functional communication | Seagate, G10X | Strong |
| Deployment and monitoring (preferred) | Vivun MLOps roadmap | Partial |
| Distributed training, quantization, PEFT (preferred) | Nothing explicit | Gap |
| Cloud and ML platforms (preferred) | AWS | Good |
| Regulated environments (preferred) | G10X AI Governance Policy | Partial; no financial services |
| Patents or production AI (preferred) | Three U.S. patents, Vivun GenAI | Strong |
| Document intelligence, multimodal (role focus) | Nothing explicit | Gap |

### What they are likely looking for
- A senior builder who writes code and trains models, not a manager of people who do.
- Someone who builds shared evaluation frameworks and components that other teams adopt.
- Care about accuracy, explainability and reproducibility, because the models touch lending decisions and documents.

### Confirm before you send or interview
1. Do you write Python now? PyTorch? If yes, add both to the resume.
2. Did you fine-tune the RoBERTa models yourself? With what method?
3. Any GPU training, LoRA or quantization work, including M.S. projects? One project would help close several gaps.
4. Any document extraction or multimodal work?
5. Are you comfortable with an individual contributor role at this pay range?
6. Do you know anyone at Figure?

## Cover letter changes
File: `Labbe_Cover_Letter_Figure.docx` (one page, changes highlighted).
- Date, addressee, title and salutation.
- Opening line taken from the JD.
- Vivun moved up and expanded, with Sundance added.
- G10X moved below Seagate and shortened; ties governance to regulated financial services.
- Closing ties to reusable capabilities.
- Removed (deletions, so not highlighted): the brewery paragraph, the "AI-first" and adoption sentences, and "(expected December 2026)".

## Base resume changes (for you to make)
Listed against `Chris Labbe Resume Technical Contributor.docx` (your choice for this role, Dec 22). It already has the coursework, the Sundance ML work and the technical skills up front.

### Fix
1. Summary: replace "Completing an M.S. in AI at UT Austin (expected Dec 2026)." with "M.S. in AI, UT Austin."
2. Education: remove "(expected)" from the M.S.
3. Change May 2018 to Sep 2018 in the Seagate Data Science title (the company header is already correct).

### Tailor for this role
4. **Headline:** "Applied AI & Machine Learning Engineer: GenAI, NLP and Computer Vision".
5. **Summary:** add "Built a productized GPT-4 customer language library on AWS." after the first sentence.
6. **Technical Skills:** add a first line for Python, PyTorch and model fine-tuning, listing only what is true.

---

## Company research

### What they do
A blockchain-based marketplace for originating, funding, selling and trading loans and other tokenized assets. Home equity lending is the core. Its loan system and marketplace are used by 480+ partners (per the JD).

### Recent financials (US$)

| Measure | FY2025 | Q3 2026 |
|---|---|---|
| Net revenue | $506.9M (+49%) | $287.1M (+84%) |
| Net income | about $134M (26.5% margin) | $89.3M (flat) |
| Adjusted EBITDA | $251M (48.8% margin) | $163.6M (58% margin) |
| Cash, excluding restricted | $1.2B | $1.59B |
| Marketplace volume | $8.4B (+63%) | $5.8B (+135%) |

- Q3 volume includes $677M from Kiavi. Figure Connect was $4.3B.
- Q4 2026 guidance: marketplace volume of $6.2B to $6.7B.
- Share buyback authorization raised to $400M.
- Sources: [Q3 2026 release](https://www.sec.gov/Archives/edgar/data/0002064124/000162828026073077/ex991-pressrelease3q26.htm), [FY2025 release](https://investors.figure.com/news-releases/news-release-details/figure-technology-solutions-reports-strong-fourth-quarter-2025), [FY2025 figures](https://www.financialcontent.com/article/gnwcq-2026-2-26-figure-technology-solutions-reports-strong-fourth-quarter-2025-results-announces-authorization-for-200-million-share-repurchase-program)

### Companies they own
This is the principal ones found, not the full legal list.

| Company | What it is | Note |
|---|---|---|
| Kiavi | Lender to residential real estate investors | Acquired Sept 1, 2026; deal announced at $717M, with a Sixth Street joint venture buying balance sheet loans |
| Figure Markets | Digital asset exchange | Recombined with Figure in 2025 |
| Figure Lending Corp. / Figure Lending LLC | Lending, servicing, Figure Connect | Core business |
| Figure Payments Corp. | Stored value and payments | Subsidiary |
| Figure Certificate Company | Issuer of $YLDS | Subsidiary |

Sources: [Kiavi close](https://investors.figure.com/news-releases/news-release-details/figure-completes-acquisition-kiavi), [Kiavi price](https://finance.yahoo.com/markets/crypto/articles/figure-acquire-kiavi-717-million-142400091.html), [Figure Markets](https://investors.figure.com/node/6671/pdf), [10-K](https://www.sec.gov/Archives/edgar/data/2064124/000206412426000009/figr-20251231.htm)

### AI activity and leadership
- An AI loan officer assistant built with Sierra has been involved in about $260M of funded loans, with 29% more funded dollars per loan approval.
- The CEO described the new DSCR product as the first built with AI at every level. ([Q3 call](https://www.fool.com/earnings/call-transcripts/2026/11/12/figure-tech-figr-q3-2026-earnings-call-transcript/))
- CEO: Michael Tannenbaum. Executive Chairman: Mike Cagney.

### Risks to know
- **Data breach, January 2026:** an employee was socially engineered; reports put it near 967,000 accounts. Litigation followed. ([notice](https://agportal-s3bucket.s3.amazonaws.com/databreach/BreachA36775.pdf), [report](https://www.crowdfundinsider.com/2026/02/262975-figure-technology-faces-major-data-breach-impacting-nearly-one-million-customers/))
- **Short report, April 2026:** Morpheus Research, which holds a short position, alleged Figure overstates its blockchain use. Figure disputed it. ([coverage](https://www.mexc.com/news/1035280))

### Good interview questions
- Which teams would adopt the first reusable capability, and what are they building one-off today?
- How are models evaluated for accuracy and explainability before they touch a credit decision?
- What is the split between fine-tuning your own models and using vendor models?
- How does this role work with Kiavi's data and engineering teams?

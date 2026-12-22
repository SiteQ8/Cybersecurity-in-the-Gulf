# Cybersecurity in the Gulf

**Foundations, Regulation, and Practice for the GCC States**  
by Ali AlEnezi. 2026 edition, revised December 2026. In [paperback](https://www.amazon.com/dp/B0HM6QFZDB) and on [Kindle](https://www.amazon.com/dp/B0HM2WZM7C).

<p align="center">
  <img src="docs/cover.png" alt="Cover of Cybersecurity in the Gulf" width="320">
</p>

A cybersecurity textbook written in the Gulf, for the Gulf. It treats the six states of the Gulf Cooperation Council as one cyber theatre: shared infrastructure that runs on desalinated water, exported energy and digital government; adversaries who have targeted the region since the Shamoon attacks of 2012; national authorities built within the same decade; and six legal frames that differ in the detail that decides what a security programme must contain. It is written for universities, government and practitioners across Bahrain, Kuwait, Oman, Qatar, Saudi Arabia and the United Arab Emirates.

This repository is the public companion to the book. It carries the table of contents, course materials, templates for the exercises, errata and links to the open source tools used in the text. The book itself is sold on Amazon in [paperback](https://www.amazon.com/dp/B0HM6QFZDB) and [Kindle](https://www.amazon.com/dp/B0HM2WZM7C) editions; it is not available here.

## The research behind it

The book stands on work that keeps running: domains measured every week, vulnerabilities read every hour, and laws and frameworks read in their official texts. Each update of the book draws on it. The latest results are on the [research part of the site](https://cyberingulf.3li.info/#research).

| What is followed | How often | Result | Chapters |
|:--|:--|:--|:--|
| [Domain settings in the Arabian Gulf states](https://gbaseline.3li.info/en/) | Every Sunday | 14,759 domains in issue 11, 20 December 2026 | 4, 7, 8, 13 and 20 |
| [Published vulnerabilities, in Arabic](https://cve.3li.info/) | Every hour | More than 21,000 records in thirty days, December 2026 | 2 and 19 |
| [Look-alike domains of bodies in Kuwait](https://kwtcyberwatch.3li.info/) and [in Qatar](https://qacyberwatch.3li.info/) | Several times a day | 422,144 certificates in one reading on 22 December 2026 | 7 and 19 |
| Controls of the [Central Bank of Kuwait](https://sadu.3li.info/), [Kuwait's national centre](https://knbcc.3li.info/), [Saudi Arabia](https://rawshan.3li.info/) and [Qatar](https://senyar.3li.info/) | Every week | 1,383 controls in four frameworks, last reviewed on 20 December 2026 | 3, 4 and 17 |
| [Official channels of bodies in Kuwait](https://asli.3li.info/) | Every Sunday | 23 bodies in the register | 21 |

The author's published research includes a paper on [raising the cybersecurity readiness of government bodies in Kuwait by applying the CIS Controls](https://www.researchgate.net/publication/384449388) and the Arabic CIS Controls v8.1.2 worksheet, published by the Center for Internet Security on 10 June 2026.

All the tools he has made are listed on one page, [chapter by chapter](https://cyberingulf.3li.info/tools/), each with what it adds.

## The editions

- Paperback, 7 by 10 inch, ISBN 979-8178793312, [on Amazon](https://www.amazon.com/dp/B0HM6QFZDB)
- Kindle, [on Amazon](https://www.amazon.com/dp/B0HM2WZM7C)

The revised printing of December 2026 is current to 13 December 2026.

## Contents of the 2026 edition

**Part I: The Gulf Cyber Landscape**

1. The Gulf as a Cyber Theatre
2. Threat Actors and Landmark Incidents
3. National Cybersecurity Governance
4. Laws, Regulations, and Standards

**Part II: Foundations with a Regional Lens**

5. Principles of Security Engineering and Risk
6. Identity, Access and National Digital Identity
7. Cryptography and Trust Infrastructure
8. Network and Cloud Security, Residency and Sovereignty
9. Application Security and Open Banking
10. Data Protection and Privacy Engineering
11. Security Architecture in Practice
12. Zero Trust Architecture
13. Post Quantum Migration

**Part III: Sectors and Operations**

14. Critical Infrastructure and Operational Technology
15. Telecommunications and Digital Infrastructure
16. Healthcare Security
17. Financial Services Security
18. Government, Smart Cities and Digital Services
19. Security Operations, Threat Intelligence and Incident Response
20. Offensive Security and Assurance
21. People, Culture and Workforce

**Part IV: Horizons**

22. Emerging Technologies
23. Cyber Resilience and National Strategy

**Appendices:** regulatory quick reference for the six states; a fourteen week course map; the open source companions; four instruments in depth, Kuwait's National Basic Cybersecurity Controls (Decision No. 2 of 2026) with all 44 controls and a roadmap, Saudi Arabia's Essential Cybersecurity Controls ECC-2:2024 subdomain by subdomain, the Central Bank of Kuwait's Cyber and Operational Resilience Framework baseline by baseline, and Qatar's National Information Assurance Standard domain by domain, each with a crosswalk; a chronology of Gulf cybersecurity from 1981 to 2026; acronyms; a research agenda for Gulf universities; the Emirati, Bahraini and Omani instruments; the notification clocks the instruments state in numbers; glossary; index.

Every chapter opens with learning objectives and closes with a summary, key terms, review questions, research exercises and sources, and every chapter covers all six states.

## What is here

| Path | What it is |
|:--|:--|
| [`companion/course-map.md`](companion/course-map.md) | A fourteen week syllabus built on the book, with activities and assessments |
| [`companion/templates/`](companion/templates/) | Spreadsheet templates for the regime inventory, the crosswalk and the incident notification register used in the Chapter 4 exercises |
| [`companion/open-source-tools.md`](companion/open-source-tools.md) | The open source tools referred to in the exercises |
| [`docs/tools/`](https://cyberingulf.3li.info/tools/) | All the tools of the author, chapter by chapter |
| [`ERRATA.md`](ERRATA.md) | Corrections since printing |

## For lecturers

A question bank with answers (three multiple choice items and a short answer prompt per chapter) and a set of lecture slides, one deck per chapter, are available to lecturers who have adopted the book. Request it through an issue in this repository stating your institution and course.

## About the author

Ali AlEnezi is a senior security architect in Kuwait. He leads security architecture at the largest financial institution in the country, chairs the Cyber Risk and Security Committee serving Kuwait and the Gulf, served on the board of one of the largest information technology companies in Kuwait, and maintains a portfolio of open source security tools for the region.

## Errata

Laws, regulations and frameworks in the region are reissued every year. If you find an error or an instrument that has changed, open an issue with the chapter and page, the sentence as printed, the correction and the official source. Corrections are listed in `ERRATA.md` and incorporated in the next printing, with credit.

## Citing

```
AlEnezi, A. (2026). Cybersecurity in the Gulf: Foundations, Regulation, and Practice for the GCC States. First edition.
```

A machine readable citation is in [`CITATION.cff`](CITATION.cff).

## Copyright

The book, its text, diagrams and cover are copyright 2026 Ali AlEnezi, all rights reserved. The templates in `companion/templates/` may be used freely by readers in their own work.

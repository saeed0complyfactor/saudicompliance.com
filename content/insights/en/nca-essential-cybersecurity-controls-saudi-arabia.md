---
title: NCA ECC-2:2024: Who It Binds and What Changed for Fintechs
h1: NCA Essential Cybersecurity Controls: <em>who ECC-2:2024 binds</em>
description: ECC-2:2024 binds government bodies, their affiliates and private owners, operators or hosts of CNI. What changed from 2018 and what it means for fintechs.
date: 2026-12-10
updated: 2026-12-11
hero: curved-glass
service: @/cybersecurity-compliance-saudi-arabia/
service_label: Cybersecurity compliance support
tags: NCA, Cybersecurity
---
The National Cybersecurity Authority's Essential Cybersecurity Controls, ECC-2:2024, bind three groups: government agencies in Saudi Arabia, their affiliated companies and entities inside and outside the Kingdom, and private sector entities that own, operate or host Critical National Infrastructure (CNI). A private fintech outside those groups is not bound by the ECC's own scope clause, although the NCA "strongly encourages" every other entity in the Kingdom to use the controls. A fintech with a government body in its group should check whether that makes it an affiliate. Others can still end up working to the ECC because a client contract requires it, or because their regulator's rules ask similar questions (the CMA says its cyber guidelines drew on the NCA's controls).

As of 10 December 2026, ECC-2:2024 is the current edition on the NCA's website, in English and Arabic. It replaced ECC-1:2018. The NCA's documents give 2024 as the year of issue and show no fuller date. This guide reads both language editions of the document and sets out what it requires, what changed in 2024, and how it fits beside SAMA's and the CMA's own cyber rules.

## Who ECC-2:2024 binds, in the NCA's own words

The scope clause is short. The English text applies the controls to "government agencies in the Kingdom of Saudi Arabia (including ministries, authorities, establishments and others) and their affiliated companies and entities (inside and outside the kingdom), as well as all private sector entities owning, operating, or hosting Critical National Infrastructures (CNIs)". The Arabic text says the same. It names government agencies (الجهات الحكومية) and their affiliated entities and companies inside and outside the Kingdom (والجهات والشركات التابعة لها). For the private sector, it covers entities that own CNI or that operate or host it (تمتلك بنى تحتية وطنية حساسة أو تقوم بتشغيلها أو استضافتها).

| Group | Bound by the ECC? | Basis in the document |
|---|---|---|
| Ministries, authorities, establishments and other government agencies | Yes | Scope of work |
| Companies and entities affiliated to a government agency, in or outside Saudi Arabia | Yes | Scope of work, wording clarified in 2024 |
| Private entities that own, operate or host CNI | Yes | Scope of work |
| Any other entity in the Kingdom | No; the NCA "strongly encourages" use | Scope of work |

Three points in that clause deserve attention from fintechs. The ECC does not define "affiliated" (التابعة لها). If a government body owns or controls part of your group, treat scope as an open question until the NCA or your regulator answers. The 2024 edition also added "(inside and outside the kingdom)", which the NCA's list of updates describes as a clarification. "Hosting" means a private firm that hosts CNI systems can be in scope even if it neither owns nor operates the infrastructure.

The ECC defines CNI by impact. CNI is the essential infrastructure (assets, facilities, systems, networks, processes and the key personnel who run them) whose loss or compromise could significantly harm the availability or delivery of basic services, or significantly affect national security, defence, the State economy or national capacities. The ECC does not name the entities that qualify. If your firm processes payments or holds data for a government body or a systemically important institution, ask your regulator or the NCA in writing whether you fall in scope, and keep the answer on file.

## Inside scope: comply with every applicable control

An entity in scope "shall comply with all controls applicable thereto". Applicability depends on the business and its technology. The ECC gives one example: the cloud computing and hosting controls in subdomain 4-2 are "applicable and binding" on any entity using or planning to use cloud or hosting services.

The ECC cites Article 10(3) of the NCA's Statute and High Order No. 57231 of 10/11/1439H as its basis for requiring continuous compliance. On checking compliance, the two language editions differ slightly. The Arabic says the NCA assesses compliance through field audit visits, through the entity's self-assessment, or through any mechanism the NCA considers appropriate. The English adds "periodic reports of the compliance tool". We follow the Arabic and treat the tool reports as one possible mechanism. The document also says the NCA will issue an ECC-2:2024 Assessment and Compliance Tool; the Arabic describes it as helping entities measure their compliance (the English says it organises assessment and measurement).

## The structure: 4 domains, 28 subdomains, 108 controls, 92 subcontrols

Both editions give the same counts: 4 main domains, 28 subdomains, 108 main controls and 92 subcontrols. We checked the Arabic text on this point because control matrices built from different editions should reconcile, and they do.

| Main domain | Subdomains |
|---|---|
| 1. Cybersecurity Governance | 1-1 to 1-10: strategy, management, policies, roles, risk management, IT project management, compliance with standards and laws, periodic review and audit, human resources, awareness and training |
| 2. Cybersecurity Defense | 2-1 to 2-15: asset management, identity and access, systems and processing facilities, email, network security, mobile devices, data and information protection, cryptography, backup and recovery, vulnerability management, penetration testing, event logs and monitoring, incident and threat management, physical security, web application security |
| 3. Cybersecurity Resilience | 3-1: cybersecurity aspects of business continuity management |
| 4. Third-Party and Cloud Computing Cybersecurity | 4-1 third-party cybersecurity; 4-2 cloud computing and hosting cybersecurity |

Each control has a code that reads domain, subdomain, control and subcontrol, so 2-5-3 is the third control in subdomain 2-5 (network security management).

## What changed from ECC-1:2018

Appendix C of ECC-2:2024 lists the changes from 2018 and gives a reason for each one. The table below picks the changes most likely to matter to a fintech; Appendix C itself lists the rest, many of them marked as clarifications.

| Change | Control | 2018 text, in short | 2024 position | NCA's reason (summarised) |
|---|---|---|---|---|
| Wider Saudi staffing rule | 1-2-2 | Head of cybersecurity, supervisory and critical roles filled by full-time Saudis (Arabic: highly competent; English: experienced) | All cybersecurity positions filled by full-time, qualified Saudi professionals | Cybersecurity enhancement |
| New DDoS sub-control | 2-5-3-9 | None | Protect against distributed denial of service attacks | Cybersecurity enhancement |
| Data localisation moved out | Old 4-2-3-3 | Entity's information hosting and storage must be inside the Kingdom | Deleted; data localisation passed to SDAIA, with entities referred to the National Data Management Office (NDMO) there (the Arabic also names data sovereignty) | Data localisation controls transferred to the NDMO at SDAIA |
| Cloud data protection reworded | 4-2-3-1 | Classify data before hosting it in the cloud; return data in usable form | Cloud and hosting providers protect the entity's data according to its classification; return data in usable form | Cybersecurity enhancement |
| Data ownership, classification and privacy moved out | Old 2-7-3 | Data protection requirements to include ownership, classification and labelling, and privacy | Deleted; entities must refer to the NDMO at SDAIA on data classification and privacy before acting (the Arabic names both; the English names privacy only) | Falls within the NDMO's mandate |
| Multi-factor authentication widened | 2-2-3-2 | Multi-factor authentication for remote access | Multi-factor authentication for remote access and for privileged accounts, with factors chosen by impact assessment | Clarification |
| Cryptography tied to national standards | 2-8-3 | Cryptography requirements to cover approved standards, key management and encryption in transit and at rest | Requirements to include at least the NCA's National Cryptographic Standards, at a level set by data sensitivity and risk | Clarification |
| Industrial control systems removed | Old domain 5 | Industrial control system controls inside the ECC | Moved to the Operational Technology Cybersecurity Controls (OTCC) | Controls moved to the OTCC |
| General compliance control removed | Old 1-7-1 | Comply with national cybersecurity laws and regulations | Deleted | Cybersecurity regulatory maturity, and supporting entities' compliance |
| Scope wording | Scope of work | Government entities "and its companies and entities" | "their affiliated companies and entities (inside and outside the kingdom)" | Clarification |

On our reading, the data localisation change matters most for fintechs. ECC-2:2024 no longer carries a storage-in-Kingdom rule of its own. Appendix C tells entities to refer to the NDMO at SDAIA on data localisation before taking any action, and the NCA's Cloud Cybersecurity Controls page says CCC-2:2024 was also updated for data localisation changes. For personal data, also check SDAIA's rules under the PDPL; our [guide to the draft PDPL amendments](@/insights/sdaia-pdpl-implementing-regulation-draft-amendments/) covers the proposed changes. On data classification, which the ECC now refers to the NDMO, our [guide to SDAIA's draft Data Classification Policy](@/insights/sdaia-data-classification-policy-draft-amendment/) explains which private entities the 2026 draft would reach.

## Six controls that need structural decisions

For a fintech that is in scope, or that chooses to build to the ECC, these controls need structural decisions on hiring, reporting lines and suppliers.

1. Control 1-2-1 requires a cybersecurity department independent from the IT and communications department, citing High Order No. 37140 of 14/08/1438H, and recommends that it report to the head of the entity or their delegate. On our reading, a security function that sits inside or reports into the IT department would not be independent of it.
2. Control 1-2-2 requires every cybersecurity position to be filled by full-time, qualified Saudi professionals. The 2018 text applied this only to the head of the function and supervisory and critical roles. Plan hiring and any secondments with this in mind.
3. Sub-control 4-1-3-2 requires managed security operations centres that use remote access to be located entirely in the Kingdom. On our reading, a group security operations centre abroad that monitors the Saudi entity remotely as a managed service would not meet it. The Arabic text is explicit: موجودة بالكامل داخل المملكة.
4. Control 4-1-2 (sub-controls 4-1-2-1 to 4-1-2-3) and sub-control 4-1-3-1 require cyber clauses in contracts with third parties whose impairment could affect your data or services (non-disclosure, secure removal of data at the end of service, incident communication, an obligation to apply your requirements) and a cyber risk assessment before an outsourcing or managed-service contract is signed.
5. Sub-controls 2-13-3-3 and 2-13-3-4 require incidents to be reported to the NCA, and incident notifications, threat intelligence and incident reports to be shared with it.
6. Control 1-8-2 requires the implementation of the controls to be reviewed and audited independently, by a party other than the cybersecurity department, following generally accepted auditing standards.

## How the ECC sits beside SAMA's and the CMA's frameworks

A SAMA-licensed payment company must comply with SAMA's cyber security decisions (Article 34 of the Payments Implementing Regulations, below), and the CMA's Main Controls bind CMIs. The ECC is a separate national baseline with its own scope. For how SAMA and the CMA divide the financial sector, see our [guide to Saudi financial regulators](@/insights/saudi-financial-regulators-guide/).

| Framework | Issuer | Status | Applies to | How it is assessed |
|---|---|---|---|---|
| Essential Cybersecurity Controls (ECC-2:2024) | NCA | Current edition published by the NCA | Government agencies, their affiliates, private owners, operators and hosts of CNI | Field audits, self-assessment or another NCA mechanism |
| Cyber Security Framework | SAMA (circular 381000091275, 24 May 2017) | In force | Rulebook scope: banking, finance, payment systems and payment service providers, credit bureaus, regulatory sandbox | Periodic self-assessment questionnaire, reviewed and audited by SAMA; minimum maturity level 3 |
| Cybersecurity Guidelines for Capital Market Institutions | CMA | Guidelines; "Main Controls" are mandatory | All CMIs; the CMA may impose them on any entity it supervises | The guidelines have their own self-assessment, review and audit section |

### SAMA licensees

For a SAMA-licensed payment company, Article 34 of the Payments Implementing Regulations requires a licensee to comply with SAMA's cyber security decisions and with rules issued by other competent authorities in the Kingdom. The Arabic text is wider than the English: it covers other الأنظمة واللوائح والقرارات والتعليمات (laws, regulations, decisions and instructions), where the English says "applicable regulations". Article 34 does not name the NCA or the ECC. On our reading, any NCA rule that already applies to you becomes a licence obligation through it. For the wider licence process, see our [guide to getting a SAMA payment licence](@/insights/how-to-get-sama-payment-licence/).

SAMA's own Arabic page for the Cyber Security Framework says the Arabic is a translation that may be amended later, and that the original document must be relied on. For this framework, the English text is the reference. The framework expects member organisations to operate at maturity level 3 or higher, which means controls are defined, approved and implemented, and compliance with the cyber documentation is monitored.

### CMA licensees: the Cybersecurity Guidelines for CMIs

The CMA's guidelines say they are guidance to all capital market institutions, and that the controls labelled "Main Controls" must be complied with. On reach, the Arabic is stronger than the English: the CMA has "the right to impose" (الحق في فرض) the guidelines on any entity under its supervision, where the English says the CMA "may apply" them. The English version states that the Arabic is the official reference. The guidelines say they drew on the NCA's controls, SAMA's framework, NIST and ISO, and that they do not replace any law or regulation, which prevails in a conflict. For CMI licence requirements generally, see our [capital market institution licence](@/licensing/capital-market-institution-licence/) page.

## What to do now

1. Record a scope decision. Write down, for the ECC, whether you are a government affiliate (in or outside the Kingdom) or an owner, operator or host of CNI, and the evidence for that view. If the answer is unclear, ask in writing.
2. Build an ECC-coded control matrix. Use one matrix with columns for the ECC control codes and for your regulator's framework (SAMA's Cyber Security Framework domains or the CMA's Main Controls). The matrix shows gaps in both directions. The NCA also publishes a Guide to ECC Implementation, linked from its ECC page.
3. Check four of the six structural controls first: an independent security department, Saudi staffing of security roles, an in-Kingdom security operations centre for any managed service, and independent audit. Plan for these early; they involve hiring, reporting lines or supplier changes.
4. Re-run your data location analysis. ECC-2:2024 no longer holds the localisation rule. Check the NDMO's requirements, CCC-2:2024 if you use cloud, and any personal data rules that apply to you; our [PDPL compliance](@/pdpl-compliance-saudi-arabia/) page covers personal data.
5. Add the 2024 changes to vendor contracts: DDoS protection obligations for your hosting and network providers and data protection by classification for cloud providers. Keep the existing requirement that data is returned in usable form on exit.
6. Set an incident routing rule. Decide who reports to SAMA or the CMA, who reports to the NCA if you are in scope, and who handles any notice that personal data rules may require, and test it.

If you want a second view of where your firm sits, Saudi Compliance can review the scope decision and the control matrix with your security team.

## Status and next milestone

As of 11 December 2026: ECC-2:2024 is the current ECC edition on the NCA's website, and it replaces ECC-1:2018. The document says the NCA will periodically review and update the controls and will issue an ECC-2:2024 Assessment and Compliance Tool; it gives no date for either. SAMA's Cyber Security Framework of 24 May 2017 is shown as in force on the SAMA Rulebook. We will update this guide when the NCA publishes a new edition or the assessment tool, or when SAMA or the CMA revises its framework.

## Sources

- [NCA: Essential Cybersecurity Controls (ECC-2:2024) page](https://nca.gov.sa/en/regulatory-documents/controls-list/ecc/)
- [NCA: الضوابط الأساسية للأمن السيبراني (Arabic page)](https://nca.gov.sa/ar/regulatory-documents/controls-list/ecc/)
- [NCA: Essential Cybersecurity Controls ECC-2:2024 (English PDF)](https://cdn.nca.gov.sa/api/files/public/upload/86e09090-44e4-481f-bc28-355673607654_ECC--2024-EN.pdf)
- [NCA: الضوابط الأساسية للأمن السيبراني ECC-2:2024 (Arabic PDF)](https://cdn.nca.gov.sa/api/files/public/upload/29a9e86a-595f-4af9-8db5-88715a458a14_ECC-2-2024---NCA.pdf)
- [NCA: Cloud Cybersecurity Controls (CCC-2:2024)](https://nca.gov.sa/en/regulatory-documents/controls-list/ccc/)
- [SAMA Rulebook: Cyber Security Framework](https://rulebook.sama.gov.sa/en/node/3837)
- [SAMA Rulebook: الدليل التنظيمي لأمن المعلومات في القطاع المالي (Arabic page)](https://rulebook.sama.gov.sa/ar/node/3837)
- [SAMA Rulebook: Implementing Regulations of the Law of Payments and Payment Services](https://rulebook.sama.gov.sa/en/implementing-regulations-payments-and-payment-services-law)
- [SAMA Rulebook: اللائحة التنفيذية لنظام المدفوعات وخدماتها (Arabic)](https://rulebook.sama.gov.sa/ar/اللائحة-التنفيذية-لنظام-المدفوعات-وخدماتها)
- [CMA: Cybersecurity Guidelines for Capital Market Institutions (English)](https://cma.gov.sa/en/RulesRegulations/Guides/Documents/Cyber_Security_en.pdf)
- [CMA: الدليل الاسترشادي للأمن السيبراني لمؤسسات السوق المالية (Arabic, official)](https://cma.gov.sa/RulesRegulations/Guides/Documents/Cyber_Security_Guidelines_for_Financial_Market_Institutions.pdf)

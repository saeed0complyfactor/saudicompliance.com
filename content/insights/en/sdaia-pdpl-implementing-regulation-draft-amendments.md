---
title: Saudi PDPL Implementing Regulations: SDAIA's 2026 Draft
h1: SDAIA's draft PDPL regulation amendments: <em>what would change</em>
description: SDAIA's draft PDPL Implementing Regulations amendments: in-Kingdom storage, no harm test for breach notices to SDAIA, and rules on who must register.
date: 2026-11-29
updated: 2026-11-29
draft: false
hero: papers-review
service: @/pdpl-compliance-saudi-arabia/
service_label: PDPL compliance support
tags: SDAIA, Data protection
---
The Saudi Data and AI Authority (SDAIA) has proposed changes to 21 articles of the Implementing Regulations of the Personal Data Protection Law (PDPL), two of them new and one deleted. The changes are still a draft. The consultation on Istitlaa, the government's public consultation platform, ran from 6 October to 5 November 2026 and drew [256 comments](https://istitlaa.scbc.gov.sa/en/Transportation/NDMO/IRofPDPLAmendments2/Pages/default.aspx).

For a fintech the draft matters most in four places. It would require controllers to store personal data inside the Kingdom, with transfers abroad still allowed under the PDPL. It would drop the harm test, so every breach would go to SDAIA within 72 hours of the controller becoming aware of it. It would make registration in the National Register of Controllers mandatory in four cases, including controllers whose core activity is processing personal data and those sending data abroad (Art. 34 below). And it would give entities subject to the Law 20 business days to answer SDAIA's requests.

> **Key takeaways** The amendments are a draft: the consultation closed on 5 November 2026 and SDAIA's results report is not yet published (as of 29 November 2026). If adopted as drafted, they would take effect 60 days after publication in the Official Gazette (Umm Al-Qura). The proposals with most impact on fintechs are in-Kingdom storage (Art. 23), 72-hour breach notice without a harm test (Art. 24), mandatory registration (Art. 34), unanswered rights requests treated as refusals (Art. 3) and a 20-business-day deadline for SDAIA's requests (Art. 36 Repeated). Until an amended text is published and takes effect, the current Implementing Regulations apply.

## Where the draft stands

| Item | Detail |
|---|---|
| Instrument | Amendments to the Implementing Regulation of the Personal Data Protection Law (تعديلات اللائحة التنفيذية لنظام حماية البيانات الشخصية) |
| Issuer | Saudi Data and AI Authority (SDAIA) |
| Law it implements | PDPL, Royal Decree M/19 of 9/2/1443H (16 September 2021), amended by Royal Decree M/148 of 5/9/1444H (27 March 2023) |
| Consultation | Istitlaa, 6 October to 5 November 2026; status "Finished"; 256 comments |
| Articles touched | 1, 3, 4, 5, 6, 11, 18 (new "Repeated" article), 19, 23, 24, 25, 28, 29, 32, 33, 34, 35 (deleted), 36, 36 (new "Repeated" article), 37, 38 |
| Rules it would repeal | Rules for the Appointment of a Personal Data Protection Officer; Rules Governing the National Register of Controllers Within the Kingdom |
| Start date if adopted | 60 days after publication in the Official Gazette (Art. 38) |
| Status as of 29 November 2026 | Draft; results and decisions report pending |

SDAIA's stated aim is to give more clarity on the procedures and controls in the Regulations and to support enforcement of the Law. The draft is a four-column table: the article, the amendment, the current text and the proposed text. The comparisons below use SDAIA's own current-text column. SDAIA published the table in Arabic and English; we read both and follow the Arabic where they differ. For the rules that apply today, see our [PDPL compliance guide for fintechs](@/pdpl-compliance-saudi-arabia/).

## In-Kingdom storage would become the default (Art. 23)

Article 23 would gain a new paragraph 2: "The Controller shall store Personal Data within the Kingdom. Personal Data may be transferred or disclosed outside the Kingdom in accordance with the provisions of the Law and its Implementing Regulations" ([SDAIA's English draft table](https://istitlaa.scbc.gov.sa/en/transportation/ndmo/irofpdplamendments2/Documents/Proposed%20Amendments%20to%20the%20Implementing%20Regulation%20of%20the%20Personal%20Data%20Protection%20Law.pdf)). The Arabic reads the same way (على جهة التحكم تخزين البيانات الشخصية داخل المملكة). SDAIA's amendment column marks it as a new paragraph.

The new paragraph keeps transfers subject to the Law and its regulations, so storage inside the Kingdom would become the starting point and any transfer still has to meet those rules. For a fintech running on a foreign cloud region, the practical question is where the primary copy, backups, logs and analytics replicas sit. On our reading, a Saudi copy with a lawful transfer for processing abroad would fit the drafted wording, and keeping the only copy abroad would be harder to square with it.

Article 23 would also tidy up the security duty: controllers would apply the National Cybersecurity Authority's controls where they apply, and recognised cybersecurity standards where they do not. Our [cybersecurity compliance guide](@/cybersecurity-compliance-saudi-arabia/) covers which NCA controls reach fintechs.

## Every breach would go to SDAIA within 72 hours (Art. 24)

Today, Article 24 requires notice to SDAIA within 72 hours only if the incident "potentially causes harm" to the personal data or the data subject, or conflicts with their rights or interests. The proposed text starts "In the event of a Personal Data Breach, damage, or unauthorized access" and has no harm condition. The Arabic confirms it: the current text's "إذا كان من شأن تلك الحادثة الإضرار" (if the incident is liable to cause harm) is gone from the proposal.

The notice contents are the same as today's. The proposed article reads:

- The notice covers what happened and when, the data categories and approximate number of people affected, the risks and the measures taken, whether data subjects have been or will be told, and a contact person.
- Information not available within 72 hours goes in later "as soon as possible", with reasons for the delay.
- The controller keeps copies of its reports and documents its corrective measures.
- Reporting duties under NCA rules or other Saudi laws are unaffected.
- Data subjects are told without undue delay where the breach may cause damage to their data or conflict with their rights or interests. The proposed text keeps a harm test for this notice.

The draft would also delete the definitions of "Personal Data Breach" and "Direct Marketing" from Article 1, with a note that removing the breach definition requires editing every affected text in the Regulations.

## Registration would become mandatory, including for transfers abroad (Art. 34)

The current Article 34 leaves it to SDAIA to issue rules saying which controllers must register. The draft would write the test into the Regulations themselves and repeal the Rules Governing the National Register of Controllers Within the Kingdom. A controller would have to register through SDAIA's platform (the "Competent Authority's Platform" in the draft) if any of these applies:

1. It is a public entity.
2. Its core activity requires processing personal data.
3. It processes sensitive data, or data of people who lack full or partial legal capacity.
4. It transfers personal data outside the Kingdom or discloses it to entities outside the Kingdom.

Each controller would have its own register on the platform holding its processing records and related documents. The duty would also reach a natural person who processes personal data beyond personal or family use. Article 1 would add a definition of the platform, which includes the services for the National Register of Controllers.

On our reading, most fintechs would meet test 2 on their own, since processing customer data is the business. Test 4 would also catch a firm that sends personal data to a KYC vendor, card processor or group company outside Saudi Arabia, and possibly one hosting data in a foreign cloud region.

## DPO rules would move into the Regulations and the processing record would shrink (Arts. 32 and 33)

Article 32 would keep three triggers for appointing a data protection officer (DPO) and move the "large scale" qualifier. Today a public entity needs a DPO when it processes personal data on a large scale, and a controller whose primary activities require regular and systematic monitoring needs one regardless of scale. The draft would drop the qualifier for public entities and add it to monitoring. The third trigger, core activities based on sensitive data, is unchanged.

The controller would document the appointment, register the DPO's contact details on SDAIA's platform immediately on appointment and update them whenever the DPO is replaced. The separate Rules for the Appointment of a Personal Data Protection Officer would be repealed, with SDAIA's note saying the Regulations now cover the requirements.

Article 33 would require the record of processing activities to be kept for the duration of processing and five years after each activity ends, as the current text does. It would delete the paragraphs that required the record to be written, listed its minimum contents and promised SDAIA templates. The duty to keep the record accurate, current and available to SDAIA on request would stay.

## Unanswered rights requests would count as refusals (Art. 3)

| Article | Current text (as SDAIA printed it) | Proposed text |
|---|---|---|
| 3: rights requests | Act within 30 days, extendable by 30 days with advance notice | Same periods; a request not fulfilled in time is treated as rejected by the controller, and the data subject may then complain to SDAIA |
| 11: consent | Given freely and not obtained through misleading methods | Given freely "by an individual with full legal capacity" |
| 18 (Repeated): privacy policy | No such article | Clear, simple language suited to the data subjects, consistent with the language used to provide the service to them; the Arabic adds that the policy may be published in more than one language provided Arabic is one of them |
| 37: complaints | Complaint within 90 days of the incident or of becoming aware of it | 90-day limit deleted; the respondent must answer within the period in Article 36 (Repeated) |

The other rights changes are smaller. The draft Article 4(7) would ask for information in appropriate and simplified language. Article 5 would reword the right of access. Article 6, on the right to a copy of one's data, would apply without prejudice to Articles 9 and 16 of the Law. Article 19 would drop the reference to data maps and the paragraph telling the controller to retain the minimum personal data needed.

## Existing customers would need verified marketing consent (Arts. 28 and 29)

The current Article 28 asks for consent to promotional or awareness messages only where there was no prior interaction with the recipient. The proposed text asks for the recipient's consent and, where a relationship exists, for the controller to verify that consent was obtained under the Law. On our reading, an existing customer relationship would no longer be enough by itself. The opt-out rules carry over from today's text: the sender named, opting out free and at least as easy as opting in, messages stopped as soon as the recipient asks, and evidence of consent kept.

For marketing under Article 29, the current text requires the controller to stop sending material when consent is withdrawn. The proposed text goes further: stop the processing and destroy the resulting data without undue delay.

## Large-scale processing would trigger an impact assessment (Art. 25)

Article 25 sets when a written impact assessment is required. Today's list:

- Processing sensitive data.
- Collecting, comparing or linking two or more datasets from different sources.
- A controller activity that includes processing data of people lacking capacity on a large scale or repeatedly, constant monitoring, emerging technologies or automated decisions.
- A product or service likely to cause serious harm to data subjects' privacy.

The proposed list:

- Sensitive data, or data of people who lack full or partial legal capacity (the English table adds "minors"; the Arabic, which we follow, does not).
- Collecting, comparing or linking two or more datasets from different sources (unchanged).
- Processing on a large scale, or regular or systematic monitoring.
- Emerging technologies.
- Decisions based on automated processing that affect data subjects' rights or interests. The English table says "based solely on automated processing", but the Arabic, which prevails, has no word for "solely" (قرارات مبنية على معالجة آلية تؤثر على حقوق أو مصالح أصحاب البيانات الشخصية).

Emerging technologies and automated decisions are already in today's list. The draft would make them stand-alone triggers and limit the automated-decision trigger to decisions that affect data subjects' rights or interests. It would also list large-scale processing as a trigger on its own, where today's text ties scale to the controller's activity in the third item. Constant monitoring would become regular or systematic monitoring, and the serious-harm trigger would go. On our reading, many fintechs would meet the large-scale test.

## A proposed 20-business-day deadline to answer SDAIA (Art. 36 Repeated)

A new Article 36 (Repeated) would give every entity subject to the Law 20 business days from receipt to answer SDAIA's requests about applying the Law and its Regulations. An entity that cannot meet the deadline would have to ask for more time with justification, and SDAIA would decide at its discretion. The same deadline would apply to a respondent in a complaint under the amended Article 37, which would also let SDAIA disclose complaint information, limited to the minimum needed for the purpose. If SDAIA brings a violation case before a committee, a shorter clock applies: our guide to [how a PDPL violation case runs](@/insights/pdpl-violation-committees-saudi-arabia/) sets out the 5-day reply window and the later stages.

Article 35, which asked SDAIA to license bodies issuing accreditation certificates to controllers and processors, would be deleted. Article 36 would point audits and inspections to SDAIA's rules on licensing accreditation certificates and on auditing and inspecting processing activities.

## What fintech data controllers can do now

Nothing in the draft binds anyone yet. Steps 1, 2, 4 and 8 are useful under the current Regulations; the others prepare for the draft, so there is less to do in the 60 days before an adopted text would take effect.

1. Map where personal data is stored: production databases, backups, logs, data warehouses and vendor copies. Mark anything held only outside Saudi Arabia, and the legal basis for each transfer (Art. 23). The same map is the starting point for data classification; our [guide to SDAIA's draft Data Classification Policy](@/insights/sdaia-data-classification-policy-draft-amendment/) covers who that draft would reach.
2. Check whether you are registered in the National Register of Controllers. If your core activity is processing customer data, you transfer data abroad or you process sensitive data, plan for registration being required (Art. 34).
3. Prepare a version of the incident runbook in which every breach, damage or unauthorised access goes to SDAIA within 72 hours of becoming aware of it, ready to switch on if the text is adopted. Keep the separate harm test for telling customers (Art. 24).
4. Log every rights request with its date and the 30-day deadline. Under the draft, a missed deadline would count as a refusal and open the door to a complaint (Art. 3).
5. Review marketing consent for existing customers. Keep evidence of each consent, and test that opting out is as easy as opting in (Arts. 28 and 29).
6. List models and rules that make automated decisions affecting customers' rights or interests, including, on our reading, ones with some human involvement, since the Arabic text does not limit the trigger to solely automated decisions. Plan impact assessments for them and for any large-scale processing (Art. 25).
7. Name an owner for SDAIA correspondence and set a 20-business-day internal clock (Art. 36 Repeated).
8. Record your DPO appointment and be ready to load the DPO's details on SDAIA's platform (Art. 32). The [compliance function](@/compliance-function/) usually owns this, with the dates kept in your [ongoing compliance](@/ongoing-compliance/) calendar.

## When the amended Regulations could take effect

As of 29 November 2026, the amendments are a draft. The Istitlaa consultation closed on 5 November 2026, and the platform says the results and decisions report will be attached once SDAIA finishes reviewing the feedback. Our check of the Umm Al-Qura decisions listing, up to its 27 November 2026 items, found no approved text. The next step is SDAIA's results report, then approval and publication of the amended Regulations in the Official Gazette, with the draft setting entry into force 60 days after publication. SDAIA may change any of the text above after reviewing the comments.

We will update this guide when SDAIA publishes the results report or the final text. This guide summarises SDAIA's consultation documents and is not legal advice; Saudi Compliance can run the data-mapping and registration review for you.

## Sources

- [Istitlaa: Amendments to the Implementing Regulation of the Personal Data Protection Law (project page, English)](https://istitlaa.scbc.gov.sa/en/Transportation/NDMO/IRofPDPLAmendments2/Pages/default.aspx)
- [Istitlaa: تعديلات اللائحة التنفيذية لنظام حماية البيانات الشخصية (project page, Arabic)](https://istitlaa.scbc.gov.sa/ar/Transportation/NDMO/IRofPDPLAmendments2/Pages/default.aspx)
- [SDAIA: Proposed Amendments to the Implementing Regulation of the Personal Data Protection Law (English draft table, PDF)](https://istitlaa.scbc.gov.sa/en/transportation/ndmo/irofpdplamendments2/Documents/Proposed%20Amendments%20to%20the%20Implementing%20Regulation%20of%20the%20Personal%20Data%20Protection%20Law.pdf)
- [SDAIA: جدول التعديلات المقترحة - اللائحة التنفيذية لنظام حماية البيانات الشخصية (Arabic draft table, PDF)](https://istitlaa.scbc.gov.sa/ar/transportation/ndmo/irofpdplamendments2/Documents/%D8%AC%D8%AF%D9%88%D9%84%20%D8%A7%D9%84%D8%AA%D8%B9%D8%AF%D9%8A%D9%84%D8%A7%D8%AA%20%D8%A7%D9%84%D9%85%D9%82%D8%AA%D8%B1%D8%AD%D8%A9%20-%20%D8%A7%D9%84%D9%84%D8%A7%D8%A6%D8%AD%D8%A9%20%D8%A7%D9%84%D8%AA%D9%86%D9%81%D9%8A%D8%B0%D9%8A%D8%A9%20%D9%84%D9%86%D8%B8%D8%A7%D9%85%20%D8%AD%D9%85%D8%A7%D9%8A%D8%A9%20%D8%A7%D9%84%D8%A8%D9%8A%D8%A7%D9%86%D8%A7%D8%AA%20%D8%A7%D9%84%D8%B4%D8%AE%D8%B5%D9%8A%D8%A9.pdf)
- [Umm Al-Qura Gazette: Decisions listing (Arabic)](https://www.uqn.gov.sa/decisions)

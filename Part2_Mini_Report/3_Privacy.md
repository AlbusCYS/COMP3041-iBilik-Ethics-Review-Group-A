# 4. Privacy, Profiling and Personal-Data Use

**Mini-report for COMP3041 Coursework Part 2, Group A**
**Author:** Mohammad Shafoon Hafiz (20712881)
**Evidence:** E-codes follow the group Evidence Index. S-numbers are screenshots in `Evidence/3_Privacy/` (see the table at the end).

## 4.1 Further Investigation and Evidence

**Part 1 findings (recap).** Advert cookies loaded with no banner, sign-up had no consent box, and page code hid landlords' phone numbers (Group A, 2026; E6, E7).

**New in Part 2:**

- **Outdated.** The policy still says "last updated on 3 May 2021", despite the 2026 site rebuild (iBilik, n.d.; S01).
- **Contradictory.** It claims to honour Do Not Track (a browser "don't track me" setting), then says "we allow third-party behavioural tracking" (S02). It promises anonymous visits, yet the policy also says Google serves adverts "based on previous visits" (S03, S04). That is *profiling*: tracking behaviour to guess interests.
- **Incomplete.** It never mentions the IC or passport copies taken for the "KYC Verified" (ID-checked) badge (E8).
- **Wrong app label.** Google Play says iBilikPlus 2.0 has "No data collected", but Apple lists contact info and identifiers (iBilik Dot Com Sdn Bhd, 2026; GFG Tech, 2026; S05, S06).
- **Behind the law.** Malaysia's amended data law (PDPA) now requires serious breaches to be reported within 72 hours, and some firms need a data protection officer (DPO) (Personal Data Protection Commissioner [PDPC], 2025a; S08). iBilik still says "within 30 business days" and names no DPO (S07). Profiling for advertising is one trigger for needing a DPO (PDPC, 2025b; S09).

## 4.2 Stakeholder Analysis

- **Visitors** are profiled for Google, the advert partner, without a real choice (E6; S04).
- **Landlords** have numbers exposed and ID copies collected without notice (E7, E8), as identity-linked rental fraud rises (*The Straits Times*, 2026).
- **iBilikPlus users** risk identity fraud if their NRIC and bank data (iBilikPlus, n.d.) leak, which PDPC (2025a) calls "significant harm".
- **iBilik and its developers** face fines of up to RM250,000 for unreported breaches (Personal Data Protection (Amendment) Act 2024).

## 4.3 Analysis Using the SE Code of Ethics

**Clause 3.13: authorised use of data** (ACM/IEEE-CS Joint Task Force, 1999).
*Claim:* users are profiled without proper permission. *Evidence:* advert cookies load before any choice, and users are "taken to have agreed" by using the site (E1, E6; S10). *Reasoning:* *consent* means a clear, informed "yes" (Burkhardt et al., 2023); opening a page is not that. *Counterpoint:* browsers can block cookies, but that is no real choice when the policy promises anonymity. *Verdict:* diverges.

**Clauses 3.12 and 3.14: privacy and outdated documents.**
*Claim:* the policy is outdated and untrue. *Evidence:* the 2021 date, the contradiction, missing ID copies, and 30 days versus 72 hours. *Reasoning:* people cannot control data they are not told about. *Counterpoint:* a rental site needs some data; data minimisation limits collection rather than banning it (Biega et al., 2020). The fault is the untrue policy. *Verdict:* diverges.

**Clause 1.06: avoid deception.**
*Claim:* the Play label misleads. *Evidence:* "No data collected" against Apple's label and the app's policy. *Reasoning:* someone checking Play before installing is told the opposite. *Counterpoint:* it may be a careless form, but it still misleads. *Verdict:* diverges.

## 4.4 Ethical Reflection

The main dilemma is privacy against safety. Renters want ID-checked landlords (Section 3), but each stored ID copy is more for scammers to steal. Adverts also keep the site free, while users pay with data.

The SE Code cannot settle this: clause 3.12 protects privacy and 1.03 safety, but neither says how much ID checking is enough.

A fix could also backfire: people click through cookie banners, and a highlighted "Accept" pushes them to agree (Utz et al., 2019).

## 4.5 Recommendations

1. **Rewrite the policy** in Malay and English, covering ID, payment and tracking data, a named DPO and 72-hour breach reports. Fixes the untrue policy (3.12, 3.14) for users and the regulator; costs legal time.
2. **Add a neutral cookie banner**: equal "Accept" and "Reject" buttons, adverts off until agreed (Utz et al., 2019). Gives visitors real consent (3.13); may cut advert income.
3. **Correct the Play label.** Ends deception (1.06) for app users; may put some off.
4. **Hide landlord numbers until login.** Reduces scraping (3.12), protecting landlords; adds a tenant step and more stored accounts.

## 4.6 References and Evidence

### References

ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices. (1999). *Software engineering code of ethics and professional practice* (Version 5.2). Association for Computing Machinery. https://ethics.acm.org/code-of-ethics/software-engineering-code/

Biega, A. J., Potash, P., Daumé III, H., Diaz, F., & Finck, M. (2020). Operationalizing the legal principle of data minimization for personalization. In *Proceedings of the 43rd International ACM SIGIR Conference on Research and Development in Information Retrieval* (pp. 399–408). Association for Computing Machinery. https://doi.org/10.1145/3397271.3401034

Burkhardt, G., Boy, F., Doneddu, D., & Hajli, N. (2023). Privacy behaviour: A model for online informed consent. *Journal of Business Ethics, 186*(1), 237–255. https://doi.org/10.1007/s10551-022-05202-1

GFG Tech. (2026). *iBilikPlus 2.0* [Mobile app]. App Store. Retrieved November 10, 2026, from https://apps.apple.com/my/app/ibilikplus-2-0/id6756088093

Group A. (2026). *Ethical investigation of the iBilik rental ecosystem* (COMP3041 Coursework Part 1). University of Nottingham Malaysia.

iBilik. (n.d.). *Privacy policy*. Retrieved November 26, 2026, from https://www.ibilik.com/privacy

iBilik Dot Com Sdn Bhd. (2026). *iBilikPlus 2.0* [Mobile app]. Google Play. Retrieved November 10, 2026, from https://play.google.com/store/apps/details?id=com.ibilik.ibilikplus2

iBilikPlus. (n.d.). *Terms of use & privacy policy*. Retrieved November 10, 2026, from https://rms.ibilik.com/privacy-policy

Personal Data Protection (Amendment) Act 2024 (Act A1727) (Malaysia). https://www.pdp.gov.my/wp-content/uploads/2024/10/Act-A1727.pdf

Personal Data Protection Commissioner. (2025a). *Guideline: Data breach notification*. Department of Personal Data Protection. https://www.pdp.gov.my/wp-content/uploads/2025/08/GP_DBN_ENG.pdf

Personal Data Protection Commissioner. (2025b). *Guideline: Data protection officer*. Department of Personal Data Protection. https://www.pdp.gov.my/wp-content/uploads/2025/08/GP_DPO_ENG.pdf

*The Straits Times*. (2026, January 12). Rental fraud spikes 400% in Malaysia amid rise in identity theft. https://www.straitstimes.com/asia/se-asia/rental-fraud-spikes-400-in-malaysia-amid-rise-in-identity-theft

Utz, C., Degeling, M., Fahl, S., Schaub, F., & Holz, T. (2019). (Un)informed consent: Studying GDPR consent notices in the field. In *Proceedings of the 2019 ACM SIGSAC Conference on Computer and Communications Security* (pp. 973–990). Association for Computing Machinery. https://doi.org/10.1145/3319535.3354212

### Evidence (in `Evidence/3_Privacy/`)

| S | File | What it shows | Code | Captured |
|---|---|---|---|---|
| S01 | `Evidence/3_Privacy/S01_privacy_policy_last_updated_3May2021.png` | "last updated on 3 May 2021" | E1 | 10 Nov 2026 |
| S02 | `Evidence/3_Privacy/S02_privacy_DNT_vs_behavioural_tracking.png` | Do Not Track promise next to "we allow third-party behavioural tracking" | E1 | 10 Nov 2026 |
| S03 | `Evidence/3_Privacy/S03_privacy_visit_anonymously_claim.png` | "Users can visit our site anonymously" | E1 | 26 Nov 2026 |
| S04 | `Evidence/3_Privacy/S04_privacy_google_ads_previous_visits_profiling.png` | Google adverts "based on previous visits" | E1 | 26 Nov 2026 |
| S05 | `Evidence/3_Privacy/S05_googleplay_ibilikplus2_no_data_collected.png` | Play "No data collected" | E10 | 10 Nov 2026 |
| S06 | `Evidence/3_Privacy/S06_apple_ibilikplus2_privacy_labels.png` | Apple privacy labels | E11 | 10 Nov 2026 |
| S07 | `Evidence/3_Privacy/S07_privacy_breach_30_business_days.png` | "within 30 business days… in-site notification" | E1 | 26 Nov 2026 |
| S08 | `Evidence/3_Privacy/S08_JPDP_breach_guideline_72_hours.png` | 72-hour rule, para. 6.1 | E13 | Official PDF |
| S09 | `Evidence/3_Privacy/S09_JPDP_DPO_guideline_behavioural_advertising.png` | Behavioural-advert profiling as "regular and systematic monitoring", para. 4.3 | E14 | Official PDF |
| S10 | `Evidence/3_Privacy/S10_privacy_taken_to_have_agreed.png` | "taken to have agreed" | E1 | 26 Nov 2026 |
| S11 | `Evidence/3_Privacy/P1_S11_homepage_no_cookie_banner_Part1.png` | No cookie banner on first load (Part 1) | E6 | 25 Oct 2026 |

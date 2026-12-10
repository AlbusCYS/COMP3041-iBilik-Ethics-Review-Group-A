# COMP3041 Coursework Part 2

## Ethical Investigation of the iBilik Rental Ecosystem

**Group A**  
**University of Nottingham Malaysia**  
**Module:** COMP3041 – Professional Ethics  
**Submission date:** 10 December 2026  
**Main report word count (approx.):** 3,917

## Group Members

| Name | Username | Student ID |
|---|---|---|
| Chan Yi Shuen | hfyyc20 | 20611605 |
| Sarah Seifelnasr | hcyss12 | 20697136 |
| Ahmed Amin Mohamed Osman | hfyaa26 | 20577892 |
| Mohammad Shafoon Hafiz | hcymh2 | 20712881 |
| Rico Jia Xuan Tan | hcyrt2 | 20722404 |

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Discrimination and Unequal Access to Housing](#2-discrimination-and-unequal-access-to-housing)
- [3. Safety, Trust and Platform Responsibility](#3-safety-trust-and-platform-responsibility)
- [4. Privacy, Profiling and Personal-Data Use](#4-privacy-profiling-and-personal-data-use)
- [5. Financial Fairness, Transparency and Accountability](#5-financial-fairness-transparency-and-accountability)
- [6. Comparative Application of Ethical Theories](#6-comparative-application-of-ethical-theories)
- [7. Overall Critical Reflection](#7-overall-critical-reflection)
- [8. Integrated Recommendations and Conclusion](#8-integrated-recommendations-and-conclusion)
- [References](#references)
- [Evidence Appendices](#evidence-appendices)

---

## 1. Introduction

Digital rental platforms do more than connect tenants and advertisers: interface design determines which homes users can find, which claims seem credible, what personal information is exposed and whether financial obligations are understandable. This investigation examines Malaysia's iBilik accommodation platform and the related iBilikPlus tenancy-management service. Its target audience includes students, working professionals and other accommodation seekers, alongside landlords, property agents and accommodation operators. As a digital intermediary for housing, iBilik shapes access to an essential resource through search, matching, verification and financial transactions. Our Part 1 report used first-hand walkthroughs, policy analysis, technical inspection and published accounts to identify four concerns: discrimination, safety and trust, privacy, and financial fairness (Group A, 2026). Part 2 extends those findings with new observations and a stakeholder-based assessment using the Software Engineering Code of Ethics and Professional Practice (ACM/IEEE-CS Joint Task Force, 1999). Utilitarianism and deontology supplement the Code where legitimate interests conflict. The aim is evidence-based ethical judgement rather than a determination of legality.

### 1.1 Stakeholder Overview

| Stakeholder | Feature or practice | Ethical impact | Evidence and analysis |
|---|---|---|---|
| Prospective tenants | Demographic filters and verification badges | Restricted housing visibility; possible misplaced trust | Sections 2.1 and 3.1 |
| Landlords and agents | Tenant preferences, KYC and prepayment | Matching convenience, verification burden and financial uncertainty | Sections 2.2, 3.1 and 5.1 |
| iBilik management | Listing policies, tracking and fee terms | Commercial benefits and responsibility for safeguards | Sections 2.3–5.3 |
| Software developers | Search fields, badges, data handling and billing | Responsibility for foreseeable design risks | Sections 2.3–5.3 |
| Advertising partners | Behavioural tracking | Potential commercial benefits and privacy risks | Section 4.1 |
| Payment providers | Processing fees and refunds | Need for clear attribution of charges and timing | Section 5.1 |
| Existing housemates | Shared accommodation preferences | Privacy and compatibility interests | Section 2.4 |
| Parents and financial supporters | Deposit and refund conditions | Potential financial exposure without using the platform | Section 5.1 |
| Wider community | Repeated demographic exclusion | Possible normalisation of segregation | Section 2.1; Yusry (2026) |
| Regulators | Professional credentials and data processing | Consumer protection and oversight responsibilities | Sections 3.1 and 4.1 |

*Note: Indirect effects are plausible consequences inferred from the evidence, not measured outcomes for every stakeholder.*

## 2. Discrimination and Unequal Access to Housing

### 2.1 Further Investigation and Evidence

Part 1 established structured search filters for race, nationality, relationship status and occupation (Part 1, Figure 1). Figure D1 illustrates their listing-level counterpart. In Cheras, 1,834 listings became 590 under the Indian filter and 493 under Other; in Bukit Jalil, 986 became 175 and 243 respectively. These are counts of visible search results, not proof that every omitted property would reject an applicant. A listing required a deposit from non-Malaysians but not Malaysians (Figure D2); another preferred a single Chinese woman (Appendix A2; Group A, 2026). These and the other individual listings shown in this section are documented in Appendix A9.

For Part 2, we recorded the first ten listings displayed on each of five area pages—Kuala Lumpur, Petaling Jaya, Penang, Johor Bahru and Ipoh—on 6 December 2026 (n = 50; Appendix A8). Twenty-eight listings (56%) used race tags that excluded at least one group. The Other category was excluded from 54% of all sampled listings, followed by Malay (16%), Indian (12%) and Chinese (2%); 24% excluded non-Malaysians. Three posters accounted for 19 of the 28 restricted listings, including nine associated with the “Swing & Pillows Co-living by iBilik” brand. In 26 restricted listings (93%), the restriction appeared in tags rather than the narrative description. This convenience sample is sensitive to listing order, geography and repeated advertisers, not a population prevalence estimate. Table 1 summarises the recorded exclusions. A larger reported study of 40,294 listings found race-related preferences in 43.6%, but with a different distribution of excluded groups (Yusry, 2026). The contrast reinforces the need to avoid generalising from our sample.

**Table 1. Racial exclusion in the Part 2 sample (n = 50)**

| Category | Listings excluding category | Exclusion rate |
|---|---:|---:|
| Other | 27 | 54% |
| Malay | 8 | 16% |
| Indian | 6 | 12% |
| Chinese | 1 | 2% |

*Note: Categories overlap; percentages need not sum to 100%. Source: group convenience sample of the first ten listings on five area pages (6 December 2026). See Appendix A8.*

<p align="center">
  <img width="700" alt="Figure D1" src="Evidence/1_discrimination/D1_indian_other_excluded.png" />
  <br>
  <em>Figure D1: Structured tenant preferences listing Malay and Chinese racial categories and Malaysian nationality, captured 5 December 2026 (Appendix A9, P2).</em>
</p>

<p align="center">
  <img width="700" alt="Figure D2" src="Evidence/1_discrimination/D2_deposit_differences.png" />
  <br>
  <em>Figure D2: Advertised zero deposit for Malaysians and one-month deposit for others, captured 28 October 2026 (Appendix A9, L4).</em>
</p>

### 2.2 Stakeholder Analysis

Renters face unequal visibility of accommodation and may waste time searching; those classified as Other had only 46% of sampled listings available under the race-tag criterion. Landlords and agents benefit from quickly specifying preferences, and existing housemates may have genuine privacy and compatibility needs. However, individual homeowners sharing living space have a different justification from commercial operators managing many rooms. iBilik and its developers shape outcomes by making demographic exclusion a standard interface field, while the wider community may experience normalisation of segregation.

### 2.3 Software Engineering Code Analysis

**Clause 1.07—diverges:** engineers should consider factors limiting access to software's benefits. Although advertisers choose preferences, the platform implements a filter that makes exclusion simple and sometimes invisible in listing descriptions. **Clause 3.03—partially meets:** foreseeable cultural and ethical issues require active consideration. iBilik prohibits discriminatory content (Figure D3), yet provides race tags (Figure D1) and hosts explicit nationality or regional exclusions (Figure D4) (iBilik, n.d.-b). **Clause 1.02—partially meets:** the convenience of advertisers is a legitimate interest, but it must be balanced against renters and the public good. iBilik defends the feature as facilitating shared-home compatibility (Figure D5; Free Malaysia Today, 2026). Its advertiser-responsibility disclaimer (Appendix A6) does not remove responsibility for interface design.

Edelman et al. (2017) found that Airbnb applications with distinctively African American names were 16% less likely to be accepted than otherwise identical applications with white names. Unlike our observational study of listing visibility, their experiment measured responses to applications. Meers (2024b), analysing 31,909 SpareRoom listings, found that predefined housemate preferences facilitated exclusion of housing benefit recipients. Meers (2024a) further demonstrates that changes to structuring and sorting interfaces can influence exclusion. Tushev et al. (2022), synthesising 58 studies, similarly identify software features as mechanisms enabling discrimination. Although these studies concern different markets and groups, they support the distinction between individual prejudice and platform-enabled exclusion, strengthening the case for evaluating iBilik's interface under Clauses 1.07 and 3.03.

<p align="center">
  <img width="700" alt="Figure D3" src="Evidence/1_discrimination/D3_tos_discrimination.png" />
  <br>
  <em>Figure D3: iBilik accommodation-listing terms prohibiting discriminatory content, captured 5 December 2026 (iBilik, n.d.-b).</em>
</p>

<p align="center">
  <img width="700" alt="Figure D4" src="Evidence/1_discrimination/D4_explicit_discrimination.png" />
  <br>
  <em>Figure D4: Free-text listing excluding specified nationalities or regional groups, captured 5 December 2026 (Appendix A9, P7).</em>
</p>

<p align="center">
  <img width="700" alt="Figure D5" src="Evidence/1_discrimination/D5_fmt_ibilik_statement.png" />
  <br>
  <em>Figure D5: Free Malaysia Today reporting iBilik&#x27;s compatibility justification, 13 March 2026 (Free Malaysia Today, 2026; Appendix A7).</em>
</p>

### 2.4 Ethical Reflection

The dilemma is not simply autonomy versus fairness. A gender-specific shared room may respond to privacy concerns, whereas excluding a renter by race before individual assessment is substantially harder to defend. Figure D6 shows all four racial categories selected, while Figure D7 describes existing Chinese female housemates without establishing an outright race ban. Removing tags alone may displace exclusion into free text (Figure D4). The Code establishes duties but does not specify exactly where justified household preferences end and discriminatory restrictions begin.

<p align="center">
  <img width="700" alt="Figure D6" src="Evidence/1_discrimination/D6_counterpoint.png" />
  <br>
  <em>Figure D6: Listing selecting all four racial categories and both nationality categories, captured 5 December 2026 (Appendix A9, P6).</em>
</p>

<p align="center">
  <img width="700" alt="Figure D7" src="Evidence/1_discrimination/D7_restriction_counterpoint.png" />
  <br>
  <em>Figure D7: Listing describing female accommodation and existing Chinese female housemates, captured 5 December 2026 (Appendix A9, P9).</em>
</p>

### 2.5 Recommendations

Remove race as a structured search or eligibility field; retain narrowly justified options relating to shared-space privacy and practical living arrangements. Make consequential restrictions visible rather than burying them in tags. Introduce a discrimination-report category, moderation and periodic audits, including audits of listings posted through iBilik-associated brands. Evaluate displacement into free text after any design change.

## 3. Safety, Trust and Platform Responsibility

### 3.1 Further Investigation and Evidence

Part 1 identified a reported RM700 deposit scam involving an unverified listing (Part 1, Figure 4; Appendix B). It also found that iBilik's Terms say the company does not attempt to verify users' statements or visit accommodation, despite some advertisers displaying a “KYC Verified” badge (Figures S1 and S3) (Group A, 2026; iBilik, n.d.-b). Identity-document checks do not automatically establish property ownership, authority to let, or a professional agent's current registration.

The Part 2 investigation reviewed registration requirements and an external rental-scam report. The Terms request a name, email, bank-account information and verified contact details (Figure S2) but do not state that a Real Estate Negotiator (REN) number or title document is compulsory. The published requirements do not establish every internal check; the listing-reliability disclaimer also assigns booking risk to members (Figure S4). A 2026 StarProperty report describes a scammer using a real but expired REN number to obtain a RM3,000 deposit (StarProperty, 2026). That case is from the wider property market, **not a confirmed iBilik incident**. It illustrates why identity and professional-credential checks should be distinguished, and why an expired credential may be misleading. The Malaysia Competition Commission (2025) identifies regulatory gaps in short-term accommodation, not necessarily all iBilik rentals.

<p align="center">
  <img width="700" alt="Figure S1" src="Evidence/2_Safety_Trust/S1_verification_disclaimer.png" />
  <br>
  <em>Figure S1: Terms disclaimer concerning user statements and accommodation inspection (iBilik, n.d.-b).</em>
</p>

<p align="center">
  <img width="700" alt="Figure S2" src="Evidence/2_Safety_Trust/S2_registration_requirements.png" />
  <br>
  <em>Figure S2: Published account registration requirements (iBilik, n.d.-b).</em>
</p>

<p align="center">
  <img width="700" alt="Figure S3" src="Evidence/2_Safety_Trust/S3_Part1_Figure6_KYC.png" />
  <br>
  <em>Figure S3: Masked KYC badge and identity-document requirements identified in advertiser-app code (Group A, 2026, p. 7, Figure 6).</em>
</p>

<p align="center">
  <img width="700" alt="Figure S4" src="Evidence/2_Safety_Trust/S4_listing_reliability_disclaimer.png" />
  <br>
  <em>Figure S4: Terms disclaimer assigning listing and accommodation risk to members (iBilik, n.d.-b).</em>
</p>

### 3.2 Stakeholder Analysis

Prospective renters, especially students and newcomers with limited local knowledge, may interpret a badge as a broad guarantee and risk losing money. Honest landlords and active RENs suffer from reduced trust in listings generally. The platform benefits from low registration friction and listing availability but incurs reputational risks. Engineers determine badge wording, verification workflows and reporting affordances; relevant regulators have an interest in accurate professional-credential claims.

### 3.3 Software Engineering Code Analysis

**Clause 1.03—partially meets on available evidence:** approval of software requires a well-founded belief that it is safe and serves the public good. A badge whose meaning is unclear could encourage excessive confidence. **Clause 3.10—alignment cannot be conclusively determined:** adequate testing and review should consider how real users interpret verification labels, including whether they mistake identity checks for validation of property rights. The discrepancy between badge presentation and broad contractual disclaimers merits testing. However, our evidence does **not** establish what internal usability tests iBilik performed, so a categorical claim that it conducted no testing would be unjustified. iBilik could reasonably argue that identity verification reduces some fraud risk even without authenticating a property.

Soleimani (2022), reviewing 129 studies, distinguishes institutional trust from interpersonal trust and identifies privacy, security and reputation as relevant to online trust. A platform-issued badge may therefore transfer confidence in the platform to an individual advertiser. For iBilik, the ethical question is whether users understand the scope of verification, not merely whether the identity check works technically. Our investigation did not measure this interpretation directly; usability testing should assess whether users distinguish identity verification from property and professional-credential checks.

### 3.4 Ethical Reflection

Requiring every advertiser to provide title documents or professional registration could discourage genuine casual landlords, introduce privacy risks and raise costs. On the other hand, low barriers to advertising must not be disguised as comprehensive verification. A deontological perspective favours honest representation of what is checked; a utilitarian perspective asks which additional controls reduce fraud most without excluding legitimate supply. Both favour clearer labelling even before costly verification systems are introduced.

### 3.5 Recommendations

Rename the badge **“Identity Document Verified”** if that accurately describes the process, with a clear explanation that ownership and REN status are not necessarily checked. Offer a separate, optional active-REN verification pathway linked to the relevant official register, as well as report tracking, scam warnings and enhanced checks for high-risk listings. Consider payment protection for deposits after a feasibility and privacy assessment rather than presuming escrow is costless.

## 4. Privacy, Profiling and Personal-Data Use

### 4.1 Further Investigation and Evidence

Part 1 found analytics and advertising cookies before visible consent (Figure P1), no explicit privacy-agreement checkbox, and telephone numbers in all 20 inspected listing pages’ source; 16 contained a full name different from the display name (Part 1, Figure 11 and Table 2; Group A, 2026). These tests establish observed exposure, not the occurrence of a breach or subsequent misuse. iBilikPlus's documented categories of personal information also include identity and financial details.

Part 2 compares policies and app-store declarations. The privacy policy states it was last updated on 3 May 2021 (Figure P2). It claims to honour Do Not Track while allowing third-party behavioural tracking (Figure P3a). Anonymous browsing without login does not necessarily preclude tracking; advertising based on previous visits makes the scope of anonymity unclear (Figure P3b). These statements alone do not prove tracking while Do Not Track is enabled. The reviewed policy does not clearly explain KYC identity copies. Google Play declares no data collected or shared, whereas Apple lists contact information, identifiers and other data as not linked to identity (Figures P4a–P4b; GFG Tech, 2026; iBilik Dot Com Sdn Bhd, 2026). Different platform definitions or app versions may explain this discrepancy. The privacy policy refers to notifying users within 30 business days, while Malaysian guidance concerns reporting to the Commissioner within 72 hours for reportable breaches (Figures P5a–P5b; Personal Data Protection Commissioner, 2025a). These distinct obligations warrant review, not a conclusion of regulatory non-compliance.

<p align="center">
  <img width="700" alt="Figure P1" src="Evidence/3_Privacy/P1_Part1_Figure9_first_load_cookies.png" />
  <br>
  <em>Figure P1: First-load homepage and recorded analytics and advertising cookies, 25 October 2026 (Group A, 2026, p. 9, Figure 9).</em>
</p>

<p align="center">
  <img width="700" alt="Figure P2" src="Evidence/3_Privacy/P2_privacy_policy_last_updated.png" />
  <br>
  <em>Figure P2: Privacy policy showing the stated last-update date (iBilik, n.d.-a).</em>
</p>

<p align="center">
  <img width="700" alt="Figure P3a" src="Evidence/3_Privacy/P3a_do_not_track_policy.png" />
  <br>
  <em>Figure P3a: Do Not Track and third-party behavioural tracking clauses (iBilik, n.d.-a).</em>
</p>

<p align="center">
  <img width="700" alt="Figure P3b" src="Evidence/3_Privacy/P3b_google_ads_tracking.png" />
  <br>
  <em>Figure P3b: Policy describing advertising based on previous visits (iBilik, n.d.-a).</em>
</p>

<p align="center">
  <img width="700" alt="Figure P4a" src="Evidence/3_Privacy/P4a_google_play_privacy.png" />
  <br>
  <em>Figure P4a: Google Play data safety declaration, 10 November 2026 (iBilik Dot Com Sdn Bhd, 2026).</em>
</p>

<p align="center">
  <img width="700" alt="Figure P4b" src="Evidence/3_Privacy/P4b_apple_app_store_privacy.png" />
  <br>
  <em>Figure P4b: Apple App Store data not linked to identity declaration, 10 November 2026 (GFG Tech, 2026).</em>
</p>

<p align="center">
  <img width="700" alt="Figure P5a" src="Evidence/3_Privacy/P5a_user_breach_notification.png" />
  <br>
  <em>Figure P5a: Policy wording on notifying users within 30 business days (iBilik, n.d.-a).</em>
</p>

<p align="center">
  <img width="700" alt="Figure P5b" src="Evidence/3_Privacy/P5b_JPDP_breach_notification.png" />
  <br>
  <em>Figure P5b: Guideline section 6.1 on notification to the Commissioner within 72 hours (Personal Data Protection Commissioner, 2025a).</em>
</p>

### 4.2 Stakeholder Analysis

Visitors may be profiled without understanding the choices available (Figure P1; Figure P3b). Advertisers face risks from publicly extractable contact details and collection of identity documents (Part 1, Figure 6 and Table 2; Group A, 2026). Tenants using iBilikPlus entrust financial and identity data to the service (Part 1, Figures 7–8). Developers and operators must balance functionality and advertising revenue against transparency and security, while regulators require accurate and proportionate processing.

### 4.3 Software Engineering Code Analysis

**Clause 3.13—diverges in the tested experience:** engineers should use data only in ethical and authorised ways. Observed advertising cookies (Figure P1) and implied agreement through use (Figure P6) weaken meaningful consent, although browser-level blocking remains possible. **Clauses 3.12 and 3.11—apparent divergence in the reviewed practices:** respect for privacy and adequate documentation are difficult to reconcile with a dated policy, ambiguous tracking statements and insufficient disclosure of identification material. **Clause 1.06—apparent divergence in disclosure consistency:** contradictory app-store descriptions can mislead prospective users even if the cause is an administrative error. These conclusions concern observable disclosures and implementation, not a determination of legal non-compliance. Burkhardt et al. (2023) emphasise informed autonomy, while Biega et al. (2020) show that data minimisation may preserve average service quality yet affect individual users differently, supporting proportionate rather than indiscriminate collection.

Javed and Sajid (2024), reviewing 202 studies, identify accessibility, readability, completeness and consistency with actual practices as important dimensions of privacy-policy evaluation. This supports our comparison of iBilik's disclosures with browser observations rather than evaluating policy wording alone. Habib et al. (2019) found usability problems with deletion and opt-out mechanisms across a sample of 150 websites. This suggests that publishing privacy options is insufficient if users cannot readily exercise them. These studies inform our evaluation criteria; they do not independently demonstrate that every iBilik privacy control is deficient.

<p align="center">
  <img width="700" alt="Figure P6" src="Evidence/3_Privacy/P6_implied_consent.png" />
  <br>
  <em>Figure P6: Policy clause 1.2 treating use of services as agreement to personal-data processing (iBilik, n.d.-a).</em>
</p>

### 4.4 Ethical Reflection

Better listing verification may require storing more sensitive documents, directly conflicting with data minimisation. Advertising may fund a low-cost service, yet its benefits do not remove the duty to explain tracking. Consent banners can themselves become manipulative if acceptance is made easier than rejection (Utz et al., 2019). The Code identifies multiple duties but does not prescribe a complete design for resolving them.

### 4.5 Recommendations

Update the privacy disclosures in accessible English and Malay, explicitly covering KYC, tracking, recipients, retention, relevant breach reporting and a contact for privacy enquiries. Present equally prominent choices to accept or reject optional advertising cookies before enabling them. Audit and correct mobile-app privacy labels for the specific app versions. Remove unnecessary personal details from public page source, applying access controls that still allow legitimate renter contact. Provide accessible controls for withdrawing optional tracking consent and requesting deletion of unnecessary information. Assess DPO applicability given behavioural advertising (Appendix C; Personal Data Protection Commissioner, 2025b).

## 5. Financial Fairness, Transparency and Accountability

### 5.1 Further Investigation and Evidence

Part 1 showed that iBilikPlus allows revision of subscription, credit and maintenance charges with seven days for users to decide whether to continue, while describing payments as non-refundable and non-transferable. Website terms separately allow service and currency-processing fees (Part 1, Figures 12–14; Appendix D; Group A, 2026; iBilikPlus, n.d.; iBilik, n.d.-b). These terms reveal potential contractual exposure, not evidence that users have actually been overcharged.

New screenshots provide two concrete examples. In iBilikPlus clause 4.3.1(a), the initial prepayment is described in words as **“Ringgit Malaysia Two Hundred”** but numerically as **RM365.00**; clause 4.3.1(b) lists RM200 as the subsequent minimum top-up (Figure F1). This RM165 discrepancy is an editorial or pricing ambiguity pending confirmation of the authoritative amount. Separately, iBilik's terms provide for a guest refund within seven working days when a host cancels, while allowing a 10% host cancellation service fee plus taxes (Figure F2). The fee applies to hosts, not guests.

<p align="center">
  <img width="700" alt="Figure F1" src="Evidence/4_Financial_Fairness/F1_initial_prepayment.jpg" />
  <br>
  <em>Figure F1: iBilikPlus clause 4.3.1(a) specifies RM200 in words but RM365 in figures; clause 4.3.1(b) lists an RM200 subsequent top-up. Captured 8 December 2026 (iBilikPlus, n.d.).</em>
</p>

<p align="center">
  <img width="700" alt="Figure F2" src="Evidence/4_Financial_Fairness/F2_host_cancellation.jpg" />
  <br>
  <em>Figure F2: Guest refund within seven working days and separate host cancellation fee of 10% plus taxes. Captured 8 December 2026 (iBilik, n.d.-b).</em>
</p>

### 5.2 Stakeholder Analysis

Hosts and agents who prepay need a trustworthy initial charge and an understandable unused balance. Guests need to compare total booking costs; a parent funding accommodation may need clarity about refund timing. Payment providers may charge separate fees. Operators reasonably need to recover service costs, while engineers must implement consistent terms, interfaces and actual billing logic.

### 5.3 Software Engineering Code Analysis

**Clause 1.06—partially meets:** financial terms are disclosed, which supports honesty, but disclosure alone may not make them intelligible. **Clause 6.07—raises concerns:** ambiguous or doubtful representations are particularly problematic where a minimum prepayment is described as both RM200 and RM365. **Clause 3.01—raises concerns:** users should have significant trade-offs available for consideration; a seven-day termination option may be less meaningful if unused payments are forfeited. **Clause 1.01—requires scrutiny:** responsibility for work should not be displaced solely through disclaimers. The counterargument is important: changing service costs and non-refundable commitments can be commercially justified. However, our evidence establishes what terms permit and how they are written, not the frequency of fee revisions or the fairness of every actual transaction.

Blake et al. (2021) demonstrate that obscuring full prices can hinder comparison and increase consumer spending. Luguri and Strahilevitz (2021) similarly show experimentally that hidden information and obstruction can influence consumers' choices. Together, these findings explain why financial transparency requires understandable information before commitment, not simply contractual disclosure. Nevertheless, our evidence of contradictory amounts does not establish deliberate manipulation or a dark pattern: inadequate documentation maintenance is another plausible explanation. The professional obligation to correct the inconsistency remains regardless of intent.

### 5.4 Ethical Reflection

The dilemma is between provider cost recovery and users' effective ability to consent to financial risks. Formal notice may meet a procedural requirement yet leave users with little practical choice when they have prepaid. Conversely, a universal right to cancel without cost may enable abuse and undermine service viability. Ethical design requires a balance that can be explained in ordinary language and tested against realistic user decisions.

### 5.5 Recommendations

Correct the RM200/RM365 contradiction and test published terms against the billing implementation. Provide a full known price breakdown before booking, identifying unavoidable fees and any conditional or variable charges. For fee changes, show old and new rates, effective dates, unused credit and the precise termination or refund consequences. Display cancellation and refund timelines separately for guests and hosts. These changes improve accuracy and comparability without assuming that charging fees is inherently unethical.

## 6. Comparative Application of Ethical Theories

### 6.1 Where the SE Code Is Insufficient

The SE Code offers professional duties but not a mechanical solution when reasonable interests compete. Demographic restrictions provide a particularly clear example: Clause 1.07 supports equitable access, while some shared-household arrangements raise legitimate privacy or safety concerns. The Code does not determine which preferences are proportionate or distinguish private households from commercial letting.

A concrete tension arises between Clause 1.03, which requires safety and also protects privacy, and Clause 3.12, which emphasises privacy in software design. Stronger advertiser verification may reduce fraud but increase the collection of sensitive identity documents. Neither provision specifies an acceptable amount of additional data or residual fraud risk. Clauses 1.02 and 1.07 similarly leave the threshold for disproportionate restrictions unresolved.

### 6.2 Utilitarianism

A utilitarian assessment evaluates actions according to their consequences for overall well-being, considering the severity and distribution of harm. Restricting race filters could increase housing access and reduce normalisation of exclusion; it might also displace discrimination into free text, making it harder to detect. Certain narrowly defined preferences in intimate shared living spaces may produce genuine safety and privacy benefits. The proper question is whether those benefits can be secured through less exclusionary means, not whether every advertised “preference” is automatically legitimate. Outcomes remain uncertain without testing redesigned workflows.

The same reasoning applies across the investigation. Greater listing verification may prevent scams but increase landlord costs and retention of sensitive identity documents. More privacy controls may reduce advertising revenue. Fairer cancellation arrangements may increase consumer confidence while shifting some risk to providers. Utilitarian reasoning helps evaluate these trade-offs but can be dangerous if aggregate convenience is used to dismiss serious harm to a smaller group.

### 6.3 Deontology

Deontology places weight on duties, fair treatment and respect for people irrespective of the total benefit created. A renter should not be excluded solely because of an unrelated racial category, even where this would simplify advertisers' decisions. Likewise, presenting identity verification in terms that imply broader assurance risks failing the duty of honest communication; collecting data through unclear disclosures raises a problem of informed permission; and contradictory pricing undermines users' ability to make voluntary choices. The value of these duties is that they set ethical boundaries even when a problematic feature is profitable. Burkhardt et al. (2023) connect informed consent to moral autonomy in Kantian ethics, supporting the argument that users should be able to make decisions without manipulation.

Yet deontology also requires careful treatment of competing rights. Respect for a renter's equal standing must coexist with existing occupants' privacy in a shared home. Duties of privacy and safety can conflict when identity checks are proposed. This approach therefore does not eliminate contextual judgement.

### 6.4 Comparative Judgement

Both theories support reducing broad race-based exclusion, but for different reasons. Utilitarianism highlights unequal housing outcomes and possible long-term social harms; deontology questions whether classifying applicants by race respects them as individuals at all. **We give deontological fairness greater weight when assessing race-based exclusion**, while using utilitarian analysis to design and evaluate proportionate alternatives. For verification, data protection and fees, the stronger approach is to preserve baseline duties of honesty, privacy and safety, then test safeguards for feasibility and unintended consequences. 

In our sample, 28 of 50 listings excluded at least one racial category. Utilitarianism weighs advertisers’ matching convenience against reduced opportunities for excluded renters, including the severity of difficulty finding housing. Deontology challenges exclusion on racial grounds even if aggregate convenience increases. The theories could therefore diverge if a restriction delivered a net benefit: our judgement is that racial equality should constrain the options considered, while consequential analysis guides the implementation and evaluation of less exclusionary alternatives.

## 7. Overall Critical Reflection

The most important development since Part 1 is a clearer understanding that software architecture, policy and user behaviour interact. Advertisers may choose whom to accept, but developers choose whether a race restriction is a first-class field. A host may commit fraud, but the platform chooses how prominently to display a badge and its limitations. Users may click through policies, but designers determine how understandable and optional those disclosures are. Similarly, publishing financial terms does not guarantee that users can compare or anticipate costs.

Our analysis also became more cautious about evidence. Search-result differences cannot establish why every listing was excluded; an external scam case does not prove an iBilik-specific incident; a missing requirement in Terms does not conclusively establish absent internal checks; and an ambiguous price clause does not prove an overcharge.  Further study would benefit from representative listing sampling, usability testing of verification labels, reproducible browser privacy testing and controlled checks of the price display against the payment flow. The group learned to combine ethical principles with documented observations while acknowledging both the limits of the SE Code and the limits of our investigation.

The verification and privacy issues illustrate how an apparently beneficial intervention can introduce another ethical risk. More extensive identity checks might improve trust while increasing the consequences of a data breach. This suggests that professional ethical assessment should examine proposed solutions as critically as existing features, with safety, privacy and accessibility considered together throughout development.

The comparison also changed how we interpret professional duties. The Code requires consideration of stakeholder interests, but consequential benefits alone may not justify unequal treatment or misleading disclosures. Deontological reasoning establishes limits on acceptable design choices, while utilitarian reasoning helps select among alternatives within those limits. This means engineers should document their ethical reasoning, communicate unresolved risks to decision-makers and evaluate the consequences of interventions rather than relying solely on technical compliance.

## 8. Integrated Recommendations and Conclusion

Four priorities follow from the evidence. **First**, reduce platform-enabled race-based filtering while retaining carefully justified shared-accommodation requirements, monitoring whether exclusion migrates into descriptions. **Second**, clarify exactly what verification badges establish and offer additional checks for credentials or high-risk transactions. **Third**, align privacy documents, app disclosures and implemented tracking with meaningful user choices and data minimisation. **Fourth**, make all financial amounts internally consistent, show comparable total charges and explain refund consequences before commitment.

These measures should be implemented with audits and user testing rather than assuming they will work simply because they express good intentions. They also involve costs and trade-offs: moderation requires resources, stronger verification involves sensitive data, privacy controls affect advertising, and financial flexibility has business implications. Overall, iBilik provides a useful rental-matching service, but our evidence raises legitimate questions about whether its design adequately promotes fair access, informed trust, privacy and financial understanding. Professional responsibility requires anticipating these effects, not merely confirming that software functions or that restrictions appear somewhere in the terms.

### 8.1 Ethical Justification and Evaluation

| Recommendation | SE Code clauses | Ethical justification | Proposed evaluation |
|---|---|---|---|
| Remove race-based filters and moderate discriminatory text | 1.02, 1.07, 3.03 | Deontological equal consideration; utilitarian reduction of exclusion | Audit restricted listings and monitor displacement into free text |
| Clarify verification badges and introduce proportionate checks | 1.03, 3.10, 1.06 | Duty of honest communication; reduce foreseeable fraud without excessive exclusion | Test users’ understanding of badge scope and monitor reported fraud |
| Improve privacy controls and minimise collection | 3.11, 3.12, 3.13 | Respect informed autonomy; reduce data exposure while preserving service utility | Test tracking before and after consent; audit data retention and access |
| Improve price and refund transparency | 1.06, 3.01, 6.07 | Duty of honest disclosure; reduce avoidable financial harm | Test pricing against billing rules and assess user comprehension |

*Note: Evaluation measures are proposed future checks, not results obtained during this investigation.*

## References

ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices. (1999). *Software engineering code of ethics and professional practice* (Version 5.2). Association for Computing Machinery. https://ethics.acm.org/code-of-ethics/software-engineering-code/

Biega, A. J., Potash, P., Daumé III, H., Diaz, F., & Finck, M. (2020). Operationalizing the legal principle of data minimization for personalization. In *Proceedings of the 43rd International ACM SIGIR Conference on Research and Development in Information Retrieval* (pp. 399–408). https://doi.org/10.1145/3397271.3401034

Blake, T., Moshary, S., Sweeney, K., & Tadelis, S. (2021). Price salience and product choice. *Marketing Science, 40*(4), 619–636. https://doi.org/10.1287/mksc.2020.1261

Burkhardt, G., Boy, F., Doneddu, D., & Hajli, N. (2023). Privacy behaviour: A model for online informed consent. *Journal of Business Ethics, 186*(1), 237–255. https://doi.org/10.1007/s10551-022-05202-1

Edelman, B., Luca, M., & Svirsky, D. (2017). Racial discrimination in the sharing economy: Evidence from a field experiment. *American Economic Journal: Applied Economics, 9*(2), 1–22. https://doi.org/10.1257/app.20160213

Free Malaysia Today. (2026, March 13). *No discrimination: iBilik says race preference feature to facilitate compatibility*. https://www.freemalaysiatoday.com/category/nation/2026/03/13/no-discrimination-ibilik-says-race-preference-feature-to-facilitate-compatibility

GFG Tech. (2026). *iBilikPlus 2.0* [Mobile app]. App Store. https://apps.apple.com/my/app/ibilikplus-2-0/id6756088093

Group A. (2026, November 4). *Ethical investigation of the iBilik rental ecosystem* [Unpublished COMP3041 coursework report]. University of Nottingham Malaysia.

Habib, H., Zou, Y., Jannu, A., Sridhar, N., Swoopes, C., Acquisti, A., Cranor, L. F., Sadeh, N., & Schaub, F. (2019). An empirical analysis of data deletion and opt-out choices on 150 websites. In *Proceedings of the Fifteenth Symposium on Usable Privacy and Security* (pp. 387–406). USENIX Association. https://www.usenix.org/conference/soups2019/presentation/habib

iBilik. (n.d.-a). *Privacy policy*. Retrieved November 26, 2026, from https://www.ibilik.com/privacy

iBilik. (n.d.-b). *Terms of service*. Retrieved December 5, 2026, from https://www.ibilik.com/term

iBilik Dot Com Sdn Bhd. (2026). *iBilikPlus 2.0* [Mobile app]. Google Play. https://play.google.com/store/apps/details?id=com.ibilik.ibilikplus2

iBilikPlus. (n.d.). *Terms of use & privacy policy*. Retrieved December 8, 2026, from https://rms.ibilik.com/privacy-policy

Javed, Y., & Sajid, A. (2024). A systematic review of privacy policy literature. *ACM Computing Surveys, 57*(2), Article 45. https://doi.org/10.1145/3698393

Luguri, J., & Strahilevitz, L. J. (2021). Shining a light on dark patterns. *Journal of Legal Analysis, 13*(1), 43–109. https://doi.org/10.1093/jla/laaa006

Malaysia Competition Commission. (2025). *Market review under the Competition Act 2010 for selected sectors: Online travel agencies (Book 4)*. https://www.mycc.gov.my/sites/default/files/%5BBook%204%5D%20Draft%20final%20report%20(OTA).pdf

Meers, J. (2024a). Discrimination at the interface: The Equality Act 2010 and platform interface design. *The Modern Law Review, 87*(3), 640–669. https://doi.org/10.1111/1468-2230.12855

Meers, J. (2024b). “Professionals only please”: Discrimination against housing benefit recipients on online rental platforms. *Housing Studies, 39*(1), 29–51. https://doi.org/10.1080/02673037.2021.2014416

Personal Data Protection Commissioner. (2025a). *Guideline: Data breach notification*. Department of Personal Data Protection. https://www.pdp.gov.my/wp-content/uploads/2025/08/GP_DBN_ENG.pdf

Personal Data Protection Commissioner. (2025b). *Guideline: Data protection officer*. Department of Personal Data Protection. https://www.pdp.gov.my/wp-content/uploads/2025/08/GP_DPO_ENG.pdf

Soleimani, M. (2022). Buyers' trust and mistrust in e-commerce platforms: A synthesizing literature review. *Information Systems and e-Business Management, 20*(1), 57–78. https://doi.org/10.1007/s10257-021-00545-0

StarProperty. (2026). *Rental scam: Don't be the next victim*. https://www.starproperty.my/news/rental-scam-don-t-be-the-next-victim/135382

Tushev, M., Ebrahimi, F., & Mahmoud, A. (2022). A systematic literature review of anti-discrimination design strategies in the digital sharing economy. *IEEE Transactions on Software Engineering, 48*(12), 5148–5157. https://doi.org/10.1109/TSE.2021.3139961

Utz, C., Degeling, M., Fahl, S., Schaub, F., & Holz, T. (2019). (Un)informed consent: Studying GDPR consent notices in the field. In *Proceedings of the 2019 ACM SIGSAC Conference on Computer and Communications Security* (pp. 973–990). https://doi.org/10.1145/3319535.3354212

Yusry, M. (2026, April 10). Four in 10 Malaysian room rentals across peninsula exclude at least one race, Architects of Diversity survey shows. *Malay Mail*. https://www.malaymail.com/news/malaysia/2026/04/10/four-in-10-malaysian-room-rentals-across-peninsula-exclude-at-least-one-race-architects-of-diversity-survey-shows/215815

## Evidence Appendices

### Appendix A — Discrimination

| Evidence | File or source | Purpose |
|---|---|---|
| A1a | [A1_Part1_Figure1_filters.png](Evidence/1_discrimination/A1_Part1_Figure1_filters.png) | Original search filters (Part 1, Figure 1). — Source: Group A (2026); captured: 28 October 2026. |
| A1b | [A1_Part1_Table1_availability.png](Evidence/1_discrimination/A1_Part1_Table1_availability.png) | Baseline availability (Part 1, Table 1). — Source: Group A (2026); captured: 28 October 2026. |
| A2 | [A2_prefer_chinese_female_only.png](Evidence/1_discrimination/A2_prefer_chinese_female_only.png) | Explicit race, gender and relationship preference — Source: [iBilik listing (L2)](https://www.ibilik.com/room-rentals/019aeae2-fff8-7bb1-a8ac-d942dcb7ba56/middle-room-at-elit-heights-bayan-baru-girl-only); captured: 28 October 2026 (rechecked 5 December 2026). |
| A3 | [A3_indian_excluded.png](Evidence/1_discrimination/A3_indian_excluded.png) | Listing with Indian category omitted — Source: [iBilik listing (L3)](https://www.ibilik.com/room-rentals/01a17c1e-6784-7453-b11e-632e94c95815/i-santorini-tg-tokong-middle-room-near-the-one-academy-straits-quay); captured: 28 October 2026 (rechecked 5 December 2026). |
| A4a | [A4a_indian_other_excluded.png](Evidence/1_discrimination/A4a_indian_other_excluded.png) | Additional structured preference examples — Source: iBilik listings [P3](https://www.ibilik.com/room-rentals/019b8e82-63e7-7191-bf69-fc5c51f9c462/bandar-sunway-big-medium-room-with-balcony-5-mins-drive-to-sunway-pyramid-zero-deposit-available) and [P5](https://www.ibilik.com/room-rentals/019aeae3-591e-79a2-8de0-1e1d3396e255/female-unit-room-for-rent-at-setia-alamlocate-nearbysetia-city-mallkossantop-glovesetia-taipaneco-ardencensk-mer-znmz); captured: 5 December 2026. |
| A4b | [A4b_indian_other_excluded.png](Evidence/1_discrimination/A4b_indian_other_excluded.png) | Additional structured preference examples — Source: iBilik listings [P3](https://www.ibilik.com/room-rentals/019b8e82-63e7-7191-bf69-fc5c51f9c462/bandar-sunway-big-medium-room-with-balcony-5-mins-drive-to-sunway-pyramid-zero-deposit-available) and [P5](https://www.ibilik.com/room-rentals/019aeae3-591e-79a2-8de0-1e1d3396e255/female-unit-room-for-rent-at-setia-alamlocate-nearbysetia-city-mallkossantop-glovesetia-taipaneco-ardencensk-mer-znmz); captured: 5 December 2026. |
| A5 | [A5_deposit_differences.png](Evidence/1_discrimination/A5_deposit_differences.png) | Additional nationality-dependent deposit example — Source: [iBilik listing (P8)](https://www.ibilik.com/room-rentals/019ffe88-df56-7c60-8aa6-d94fc4c9d2ef/bilik-sewa-konsep-hotel-zero-deposit-taman-abad-97lr); captured: 5 December 2026. |
| A6 | [A6_listing_footer.png](Evidence/1_discrimination/A6_listing_footer.png) | Advertiser-responsibility disclaimer — Source: iBilik listing page footer; captured: 5 December 2026. |
| A7 | [A7_ibilik_justification.md](Evidence/1_discrimination/A7_ibilik_justification.md) | Platform justification and external responses — Source: [Free Malaysia Today (2026)](https://www.freemalaysiatoday.com/category/nation/2026/03/13/no-discrimination-ibilik-says-race-preference-feature-to-facilitate-compatibility); captured: 13 March 2026 (published). |
| A8 | [A8_discrimination_listings.csv](Evidence/1_discrimination/A8_discrimination_listings.csv) | Convenience sample of the first ten listings on five area pages (n = 50); data underlying Table 1 and the Section 2.1 statistics — Source: iBilik area pages (listing URLs in file); captured: 6 December 2026. |
| A9 | [A9_evidence_log.csv](Evidence/1_discrimination/A9_evidence_log.csv) | Purposively selected listings illustrating discriminatory and counterpoint practices (Figures D1, D2, D4, D6, D7 and A2–A5); collected separately from, and not counted in, the A8 sample — Source: iBilik listings (URLs in file); captured: 28 October – 5 December 2026. |
| A10 | [Person1.md](Evidence/1_discrimination/Person1.md) | Supporting notes — Source: Group A; captured: Part 1. |
| A-D1 | [D1_indian_other_excluded.png](Evidence/1_discrimination/D1_indian_other_excluded.png) | Figure D1: Structured tenant preferences listing Malay and Chinese racial categories and Malaysian nationality, captured 5 December 2026 (Appendix A9, P2). |
| A-D2 | [D2_deposit_differences.png](Evidence/1_discrimination/D2_deposit_differences.png) | Figure D2: Advertised zero deposit for Malaysians and one-month deposit for others, captured 28 October 2026 (Appendix A9, L4). |
| A-D3 | [D3_tos_discrimination.png](Evidence/1_discrimination/D3_tos_discrimination.png) | Figure D3: iBilik accommodation-listing terms prohibiting discriminatory content, captured 5 December 2026 (iBilik, n.d.-b). |
| A-D4 | [D4_explicit_discrimination.png](Evidence/1_discrimination/D4_explicit_discrimination.png) | Figure D4: Free-text listing excluding specified nationalities or regional groups, captured 5 December 2026 (Appendix A9, P7). |
| A-D5 | [D5_fmt_ibilik_statement.png](Evidence/1_discrimination/D5_fmt_ibilik_statement.png) | Figure D5: Free Malaysia Today reporting iBilik's compatibility justification, 13 March 2026 (Free Malaysia Today, 2026; Appendix A7). |
| A-D6 | [D6_counterpoint.png](Evidence/1_discrimination/D6_counterpoint.png) | Figure D6: Listing selecting all four racial categories and both nationality categories, captured 5 December 2026 (Appendix A9, P6). |
| A-D7 | [D7_restriction_counterpoint.png](Evidence/1_discrimination/D7_restriction_counterpoint.png) | Figure D7: Listing describing female accommodation and existing Chinese female housemates, captured 5 December 2026 (Appendix A9, P9). |

*Note: "Huzaifah" and "Muhammad Huzaifah" in A8 are counted as one poster (same linked contact number).*

### Appendix B — Safety and Trust

| Evidence | File or source | Purpose |
|---|---|---|
| B1 | [B1_Part1_Figure4_reported_scam.png](Evidence/2_Safety_Trust/B1_Part1_Figure4_reported_scam.png) | Reported RM700 scam; historical user report, with identifying details redacted (Part 1, Figure 4). |
| B2a | [S1_verification_disclaimer.png](Evidence/2_Safety_Trust/S1_verification_disclaimer.png) | Verification disclaimer. |
| B2b | [S3_Part1_Figure6_KYC.png](Evidence/2_Safety_Trust/S3_Part1_Figure6_KYC.png) | Masked badge and code evidence (Part 1, Figure 6). |
| B3a | [B3a_SE_Code_1.03.png](Evidence/2_Safety_Trust/B3a_SE_Code_1.03.png) | Optional SE Code excerpts; official Code already cited |
| B3b | [B3b_SE_Code_3.10.png](Evidence/2_Safety_Trust/B3b_SE_Code_3.10.png) | Optional SE Code excerpts; official Code already cited |
| B4 | [StarProperty (2026)](https://www.starproperty.my/news/rental-scam-don-t-be-the-next-victim/135382) | External expired-REN example, not an iBilik incident |
| B-S1 | [S1_verification_disclaimer.png](Evidence/2_Safety_Trust/S1_verification_disclaimer.png) | Terms disclaimer concerning user statements and accommodation inspection (iBilik, n.d.-b). |
| B-S2 | [S2_registration_requirements.png](Evidence/2_Safety_Trust/S2_registration_requirements.png) | Published account registration requirements (iBilik, n.d.-b). |
| B-S3 | [S3_Part1_Figure6_KYC.png](Evidence/2_Safety_Trust/S3_Part1_Figure6_KYC.png) | Masked KYC badge and identity-document requirements identified in advertiser-app code (Group A, 2026, p. 7, Figure 6). |
| B-S4 | [S4_listing_reliability_disclaimer.png](Evidence/2_Safety_Trust/S4_listing_reliability_disclaimer.png) | Terms disclaimer assigning listing and accommodation risk to members (iBilik, n.d.-b). |


### Appendix C — Privacy

| Evidence | File or source | Purpose |
|---|---|---|
| C1 | [P1_Part1_Figure9_first_load_cookies.png](Evidence/3_Privacy/P1_Part1_Figure9_first_load_cookies.png) | Homepage without visible consent prompt and recorded cookies (Part 1, Figure 9) |
| C2 | [C2_anonymous_browsing_claim.png.png](Evidence/3_Privacy/C2_anonymous_browsing_claim.png.png) | Policy statement about anonymous visits |
| C3 | [C3_JPDP_DPO_guideline..png](Evidence/3_Privacy/C3_JPDP_DPO_guideline..png) | Regular and systematic monitoring example; DPO applicability requires assessment |
| C4 | [C4_Part1_Figures7_8_data_categories.png](Evidence/3_Privacy/C4_Part1_Figures7_8_data_categories.png) | Categories of data processed by iBilikPlus (Part 1, Figures 7–8). |
| C5a | [P1_Part1_Figure9_first_load_cookies.png](Evidence/3_Privacy/P1_Part1_Figure9_first_load_cookies.png) | First-load cookie observations (Part 1, Figure 9). |
| C5b | [C5_Part1_Figure10_booking_cookies.png](Evidence/3_Privacy/C5_Part1_Figure10_booking_cookies.png) | Booking-page cookie observations (Part 1, Figure 10). |
| C5c | [C5_Part1_Figure11_registration.png](Evidence/3_Privacy/C5_Part1_Figure11_registration.png) | Registration interface and implied consent (Part 1, Figure 11). |
| C5d | [C5_Part1_Table2_listing_data.png](Evidence/3_Privacy/C5_Part1_Table2_listing_data.png) | Masked listing-source data (Part 1, Table 2). |
| C-P1 | [P1_Part1_Figure9_first_load_cookies.png](Evidence/3_Privacy/P1_Part1_Figure9_first_load_cookies.png) | First-load homepage and recorded analytics and advertising cookies, 25 October 2026 (Group A, 2026, p. 9, Figure 9). |
| C-P2 | [P2_privacy_policy_last_updated.png](Evidence/3_Privacy/P2_privacy_policy_last_updated.png) | Privacy policy showing the stated last-update date (iBilik, n.d.-a). |
| C-P3a | [P3a_do_not_track_policy.png](Evidence/3_Privacy/P3a_do_not_track_policy.png) | Do Not Track and third-party behavioural tracking clauses (iBilik, n.d.-a). |
| C-P3b | [P3b_google_ads_tracking.png](Evidence/3_Privacy/P3b_google_ads_tracking.png) | Policy describing advertising based on previous visits (iBilik, n.d.-a). |
| C-P4a | [P4a_google_play_privacy.png](Evidence/3_Privacy/P4a_google_play_privacy.png) | Google Play data safety declaration, 10 November 2026 (iBilik Dot Com Sdn Bhd, 2026). |
| C-P4b | [P4b_apple_app_store_privacy.png](Evidence/3_Privacy/P4b_apple_app_store_privacy.png) | Apple App Store data not linked to identity declaration, 10 November 2026 (GFG Tech, 2026). |
| C-P5a | [P5a_user_breach_notification.png](Evidence/3_Privacy/P5a_user_breach_notification.png) | Policy wording on notifying users within 30 business days (iBilik, n.d.-a). |
| C-P5b | [P5b_JPDP_breach_notification.png](Evidence/3_Privacy/P5b_JPDP_breach_notification.png) | Guideline section 6.1 on notification to the Commissioner within 72 hours (Personal Data Protection Commissioner, 2025a). |
| C-P6 | [P6_implied_consent.png](Evidence/3_Privacy/P6_implied_consent.png) | Policy clause 1.2 treating use of services as agreement to personal-data processing (iBilik, n.d.-a). |


### Appendix D — Financial Fairness

| Evidence | File or source | Purpose |
|---|---|---|
| F1 | [F1_initial_prepayment.jpg](Evidence/4_Financial_Fairness/F1_initial_prepayment.jpg) | iBilikPlus clause 4.3.1 prepayment wording and numerical-amount discrepancy (Figure F1) |
| F2 | [F2_host_cancellation.jpg](Evidence/4_Financial_Fairness/F2_host_cancellation.jpg) | iBilik guest refund timeframe and distinct host cancellation fee (Figure F2) |
| F3 | [F3_fee_revision.png](Evidence/4_Financial_Fairness/F3_fee_revision.png) | Fee revisions and seven-day decision period (Part 1, Figure 12). |
| F4 | [F4_non_refundable_payments.png](Evidence/4_Financial_Fairness/F4_non_refundable_payments.png) | Non-refundable and non-transferable payments (Part 1, Figure 13). |
| F5 | [F5_service_fees.png](Evidence/4_Financial_Fairness/F5_service_fees.png) | Website service fees and foreign-currency processing costs (Part 1, Figure 14). |

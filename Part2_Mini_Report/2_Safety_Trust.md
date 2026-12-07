# 2. Safety, Trust and Platform Responsibilities

**Author:** Rico Tan Jia Xuan (20722404) | 
**Screenshot evidence (Figures) are in `Evidence/2_Safety_Trust/`**
 
## 2.1 Further Investigation
Part 1 established that iBilik's Terms of Service explicitly disclaim any obligation to verify user 
statements or inspect accommodation, placing the burden of due diligence on renters (iBilik, n.d.).
This section builds on that finding with additional evidence concerning the gap between the trust 
signals iBilik projects and the protections it actually provides. This gap exists within a wider 
regulatory vacuum: the Malaysia Competition Commission notes that there is no centralised regulatory 
framework for short-term rental accommodation in Malaysia, unlike hotels, which must comply with 
licensing, safety standards, and tourism tax obligations (Malaysia Competition Commission, 2025).

Figure 1: iBilik Terms of Service disclaimer on verification

A May 2026 investigation by The Star documented a scam in which a fraudster posing as a legitimate 
Real Estate Negotiator (REN) used an expired REN registration number to gain a victim's trust and 
steal a RM3,000 cash deposit (The Star, 2026). The scammer listed an attractive unit on an online 
property portal at a competitive price and provided a REN number issued by the Board of Valuers, 
Appraisers, Estate Agents and Property Managers (BOVAEP). The victim later discovered the number was real but no longer active. The article notes that StarProperty has received multiple similar reports and warns that scammers increasingly use fake or stolen REN details alongside AI-generated images and fake contracts (The Star, 2026). 
This directly parallels iBilik's "KYC Verified" badge. Part 1 found that iBilik's KYC process collects identity documents but does not confirm property ownership or authority to rent. More importantly, iBilik does not appear to integrate BOVAEP REN verification into its KYC or badge system. A prospective renter cannot use iBilik's badge to confirm that an advertiser is a licensed professional with accountability to a regulatory body, nor can they easily check whether a provided REN number is active. The Star article provides a clear, official path for verification by searching the REN number on the official portal of BOVAEP, but iBilik does not surface this step or 
automate it (The Star, 2026).
This is confirmed by iBilik's own registration requirements. According to its Terms of Service, users must only provide full name, email, bank account number, and verified contact details to register (iBilik, n.d.). Crucially, no REN number, BOVAEP registration, or a proof of property ownership is required to sign up or to create a listing. The barrier to becoming an advertiser is therefore deliberately low: basic identity and contact details are sufficient, but nothing in the registration process confirms that the advertiser is a licensed professional or has the authority to rent the property.

Figure 2: iBilik registration requirements

## 2.2 Stakeholders
### 2.2.1 Prospective Renters
Students, young professionals, and foreign nationals are disproportionately affected. They rely on 
platform trust signals because they lack local knowledge and networks to verify listings independently. A fake "KYC Verified" badge can convert a cautious renter into a confident victim. The RM700 loss documented in Part 1 is modest relative to some Malaysian rental scams, where losses of RM3,000 or more have been reported, but the harm is often devastating for students operating on limited budgets (The Star, 2026).

### 2.2.2 Legitimate Hosts and Advertisers
Genuine hosts and active RENs suffer reputational damage when scams occur on the platform. Renters who are scammed become more suspicious of all listings, increasing friction for honest advertisers. The absence of robust verification also disadvantages legitimate RENs who would benefit from a badge that actually meant something.

## 2.3 Software Engineering Code Analysis
### 2.3.1 Claim
iBilik violates Software Engineering Code Clause 1.03 (approve software only if there is a 
well-founded belief that it is safe) and Clause 3.10 (ensure adequate testing and review of software 
and related documents) by deploying trust indicators, specifically the KYC Verified badge, without 
adequate safeguards to ensure that the trust conveyed is proportionate to the verification performed, and without integrating available regulatory verification such as BOVAEP REN status (ACM/IEEE-CS Software Engineering Code. Software engineering code of ethics, 1997). 

Figure 3: Software Engineering Code Clause 1.03

Figure 4: Software Engineering Code Clause 3.10

### 2.3.2 Evidence
The KYC process verifies identity documents but not property ownership, listing legitimacy, or REN 
status. The Star investigation demonstrates that expired REN numbers are actively used by scammers to deceive renters (The Star, 2026). iBilik displays a "KYC Verified" badge without its limits or linking to BOVAEP verification. The Terms of Service simultaneously disclaim responsibility for listing accuracy (iBilik, n.d.).

Figure 5: iBilik Terms of Service disclaimer

### 2.3.3 Reasoning
Clause 1.03 requires that software not diminish privacy or harm users. A trust badge is a software 
feature. If it induces users to lower their guard and transact with a fraudulent advertiser, whether through a fake identity or an expired REN, the feature contributes to harm. Clause 3.10 requires 
adequate testing and review. A reasonable review of the KYC badge design would ask: "What does this 
badge actually verify, and could a user reasonably misunderstand it as verifying more?" The gap 
between identity verification and REN/ ownership verification is foreseeable and material. The 
existence of a public BOVAEP registry makes the omission more significant. The Code does not permit 
engineers to hide behind business disclaimers when a software feature creates a misleading impression.

## 2.4 Ethical Reflection
The central dilemma is between accessibility and safety. Stricter verification requirements - mandatory active REN checks, property title verification, escrow payment systems - would reduce scams but would also exclude casual hosts and increase transaction costs. iBilik's current approach prioritises listing volume and low barriers to entry, which benefits renters seeking affordable options in a tight housing market. The ethical question is whether that benefit justifies the risk imposed on the most vulnerable users.
A deontological perspective would argue that displaying a trust badge while disclaiming responsibility treats users as a means to the platform's growth, rather than as people entitled to honest communication. The badge is not just informative, it is persuasive. A practical view might accept some risk if the platform's overall benefit is positive, but the harms are unevenly distributed they fall most heavily on those least able to bear them, as The Star case shows, where even a realbut expired REN number was weaponised (The Star, 2026).
Professional responsibility also goes beyond simply following the terms of service. Software engineers who design trust indicators must consider how real users will interpret them under uncertainty and time pressure. A disclaimer does not absolve the designer from responsibility for the badge's effects.

## 2.5 Recommendations
1.	Rename the badge to "Identity Document Verified" and add a linked explanation that it does not confirm property ownership, REN status, or listing legitimacy. Show scam warning banners on all listing pages and provide a prominent "Report this listing" option with a tracking number and response timeline.
2.	Introduce optional REN verification linked to BOVAEP's public registry, with a distinct badge for listings whose REN status is ACTIVE, not merely present, since The Star case hinged on an expired number (The Star, 2026). For deposits above a threshold, use a payment escrow provider that releases funds only after move-in confirmation.
3.	Support the national short-term rental accommodation registry proposed by the Malaysia Competition Commission (Malaysia Competition Commission, 2025), and work with BOVAEP and consumer associations to set minimum verification standards across rental platforms.

## 2.6 References
ACM/IEEE-CS Software Engineering Code. Software engineering code of ethics. (1997).
`https://www.acm.org/code-of-ethics/software-engineering-code`

iBilik. Terms of Service (n.d.).
`https://www.ibilik.com/term`

Malaysia Competition Commission. Book 4 (Online travel agencies). (2025).
`https://www.mycc.gov.my/sites/default/files/%5BBook%204%5D%20Draft%20final%20report%20(OTA).pdf#19#24#19`

The Star. Rental scams running rampant. (2026).
`https://www.starproperty.my/news/rental-scam-don-t-be-the-next-victim/135382`

The Star. Rental Scam: Don't Be The Next Victim. (2026)
`https://www.starproperty.my/news/rental-scam-don-t-be-the-next-victim/135382`

## Evidence Screenshots
Figure 1: `Evidence/2_Safety_Trust/verification disclaimer.png`
Figure 2: `Evidence/2_Safety_Trust/registration requirements.png`
Figure 3: `Evidence/2_Safety_Trust/clause 1.03.png`
Figure 4: `Evidence/2_Safety_Trust/clause 3.10.png`
Figure 5: `Evidence/2_Safety_Trust/listing reliability disclaimer.png`

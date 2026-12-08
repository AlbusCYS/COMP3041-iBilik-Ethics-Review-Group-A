
## Further investigation

Part 1 found that iBilikPlus subscribers have seven days to respond to fee changes and that payments are generally non-refundable (Group A, 2026, Figures 12–13). A closer reading reveals a problem before the first payment. Clause 4.3.1(a) spells out two hundred ringgit but gives RM365.00 in brackets (Figure F1). A landlord budgeting from the words and another budgeting from the digits would set aside amounts RM165 apart. Clause 4.3.1(b) separately specifies RM200 for later top-ups. The discrepancy establishes uncertainty about the initial payment. The amount actually charged remains unverified (iBilikPlus, n.d.).

The booking platform offers a useful counterexample. iBilik (2021, §§ 6–8) promises to display the total before a guest confirms and to refund the total fees within seven working days if the host cancels (Figure F2). Section 7 allows processing charges on non-ringgit payments or payouts without giving a rate. Currency therefore matters even for someone paying from Malaysia. The terms alone cannot establish when that charge first appears on screen. In a StubHub experiment, average spending per user was about 21% higher when fees appeared at checkout (Blake et al., 2021). That comparison explains why disclosure timing merits testing on iBilik.

A similar issue has been studied on Airbnb. After Airbnb made cleaning fees more visible to users in the European Union, Tran et al. (2024) found that cleaning fees fell by 2–4%, while hosts who charged no cleaning fee raised their nightly prices by 5–6%. Greater transparency can therefore change how hosts set prices without necessarily making stays cheaper. For iBilik, this raises a question that its terms leave open. The platform promises to show the total before confirmation, but can guests compare the full cost of two stays while they are still browsing (iBilik, 2021, § 6)?

## Stakeholders

Landlords and agents who prepay need an accurate starting figure. Guests comparing stays need a total, while hosts need to know what they will receive after deductions. A parent funding a student’s booking could have money tied up during the refund window. Payment processors may levy their own payout charges, leaving support staff to explain which party made a deduction (iBilik, 2021, §§ 4, 6–8). Developers implement the pricing display and need a single, authoritative amount. The operator sets the commercial terms and undertakes to maintain the service, so it has a legitimate interest in recovering changing costs (iBilikPlus, n.d., cls. 2.2–2.3, 4.4).


## SE Code analysis

#### Claim 
iBilik’s booking terms partly meet SE Code clause 1.06, which calls for fairness and avoidance of deception in public statements about software and its documentation. However, iBilikPlus falls short of clause 6.07 on accuracy, and its fee-revision policy raises concerns under clause 3.01 about whether users can meaningfully consider significant trade-offs (ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices, 1999).

#### Evidence and reasoning 
When a host cancels a confirmed booking, iBilik promises the guest a full refund within seven working days (iBilik, 2021, § 4). This supports clause 1.06 because guests can identify what they are owed and when to follow up. The iBilikPlus prepayment terms are less clear. Clause 4.3.1(a) spells out two hundred ringgit but gives RM365.00 in brackets (iBilikPlus, n.d.). Even a landlord who reads the clause carefully faces a RM165 difference when budgeting for activation. This ambiguity falls short of clause 6.07 because the documentation gives two incompatible descriptions of the same billing requirement.

The more consequential issue arises after a subscriber has prepaid. Clause 4.5.1 allows iBilikPlus to revise subscription fees, credit rates and server maintenance fees, giving subscribers seven days after notification to decide whether to leave. If they leave, the provider may suspend access immediately, and the terms give them no entitlement to recover unused credit on that basis (iBilikPlus, n.d., cls. 4.5.1–4.5.1.2, 4.7.1). Notice therefore partly supports clause 3.01 by giving users an opportunity to consider the change. Yet for a landlord with credit remaining, the choice may be more formal than real. Staying means accepting the new rates, while leaving puts money already paid at risk.

#### Counterpoint 
The inconsistent amount may be a transcription error. The evidence establishes a documentation problem, while the amount actually charged remains unverified. IEEE Code I.5 nevertheless gives professionals a duty to acknowledge and correct such errors (Institute of Electrical and Electronics Engineers, 2020). Likewise, the provider’s maintenance obligations give it a legitimate reason to retain pricing flexibility, and our evidence shows what the terms permit, not how often fees actually rise. The fairness concern is narrower: when the provider changes the price, should the subscriber bear the cost of refusing it?

## Critical reflection

Our initial focus on disclosure missed who pays for the decision to leave. Applying SE Code clause 3.01 led us to ask whether subscribers could understand the trade-off. It left open whether that trade-off was fair. A utilitarian might accept retaining small balances if refund processing would cost subscribers collectively more than they would recover. The published terms provide no figures to support that argument. From a deontological perspective, subscribers agreed to prepay at the original rates. We therefore believe they should be able to reject a provider-initiated increase and recover credit for services they have yet to use. As software engineers, we would ask management to substantiate the processing costs and examine ways to reduce them. Even if those costs were demonstrated, we would still advocate giving subscribers a meaningful way to decline the new terms.

## Recommendations

The operator should confirm the intended minimum, correct the terms and have developers test the displayed amount against the billing rule. Each change notice should show old and new rates, the effective date, the subscriber’s unused balance and a refund option. At search, iBilik should show the total known booking cost and identify any currency charge still to be calculated. Malaysia’s electronic trade regulations provide a local benchmark for full-price disclosure (Consumer Protection (Electronic Trade Transaction) Regulations 2024, reg. 3, sched. item 6). On Airbnb, greater fee visibility was associated with 2–4% lower cleaning fees, while hosts without cleaning fees raised nightly prices by 5–6% (Tran et al., 2024). The appropriate test is whether guests can compare totals accurately, regardless of how hosts subsequently price their rooms.

## References

ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices. (1999). *Software engineering code of ethics and professional practice* (Version 5.2). Association for Computing Machinery. https://www.acm.org/code-of-ethics/software-engineering-code

Blake, T., Moshary, S., Sweeney, K., & Tadelis, S. (2021). Price salience and product choice. *Marketing Science, 40*(4), 619–636. https://doi.org/10.1287/mksc.2020.1261

Consumer Protection (Electronic Trade Transaction) Regulations 2024, P.U. (A) 449 (Malaysia). https://repositori.kpdn.gov.my/bitstream/123456789/5299/1/PERATURAN%20URUSNIAGA%20PERDAGANGAN%20DALAM%20ELEKTRONIK%202024.pdf

Group A. (2026, November 4). *Ethical investigation of the iBilik rental ecosystem* [Unpublished COMP3041 coursework report]. University of Nottingham Malaysia.

iBilik. (2021, March 8). *Terms of service*. https://www.ibilik.com/term

iBilikPlus. (n.d.). *Terms of use & privacy policy*. Retrieved December 8, 2026, from https://rms.ibilik.com/privacy-policy

Institute of Electrical and Electronics Engineers. (2020, June). *IEEE code of ethics*. https://ieee-cas.org/about/ieee-code-ethics

Tran, K. D., Madio, L., Rossi, M., & Tremblay, M. J. (2024). *Transparency of add-on fees on peer-to-peer platforms: Evidence from Airbnb* (CESifo Working Paper No. 11574). CESifo. https://www.ifo.de/DocDL/cesifo1_wp11574.pdf

## Appendix · Financial evidence

**Figure F1 - found in evdience**  
*Two different minimum amounts for the same iBilikPlus prepayment*

![Clause 4.3.1(a) spells out two hundred ringgit and gives RM365.00 in brackets. Clause (b) separately lists a RM200 top-up.](F1-initial-prepayment.jpg)

*Note.* Screenshot excerpt from iBilikPlus (n.d.), clause 4.3.1(a)–(b), captured December 8, 2026. RM365 − RM200 = RM165. This measures the discrepancy in the terms. It does not measure an overcharge. [Source](https://rms.ibilik.com/privacy-policy)

**Figure F2 - found in evidence**  
*Guest refund and host charge when a host cancels a confirmed booking*

![Section 4 promises a guest refund within seven working days and allows a 10% cancellation service fee plus taxes for the host.](F2-host-cancellation.jpg)

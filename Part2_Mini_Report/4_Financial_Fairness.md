
## Further investigation

ParPart 1 found that iBilikPlus subscribers have seven days to respond to fee changes and that payments are generally non-refundable (Group A, 2026, Figures 12–13). A closer reading reveals uncertainty before the first payment. Clause 4.3.1(a) spells out two hundred ringgit but gives RM365.00 in brackets, leaving a landlord budgeting for activation with a RM165 discrepancy (Figure F1). Clause 4.3.1(b) separately specifies RM200 for later top-ups. The amount actually charged at activation remains unverified (iBilikPlus, n.d.).

The booking platform offers a counterexample. iBilik (2021, §§ 6–8) promises to display the total before confirmation and refund the guest within seven working days if the host cancels (Figure F2). However, the terms give no rate for non-ringgit processing charges or indication of when guests first see them. On Airbnb, greater visibility of cleaning fees was associated with 2–4% lower cleaning fees, while hosts without cleaning fees raised nightly prices by 5–6% (Tran et al., 2024). For iBilik, this raises a question about comparison: can guests identify the cheaper of two stays while browsing?

## Stakeholders

Landlords and agents who prepay need an accurate starting figure. Guests comparing stays need a total, while hosts need to know what they will receive after deductions. A parent funding a student’s booking could have money tied up during the refund window. Payment processors may levy their own payout charges, leaving support staff to explain which party made a deduction (iBilik, 2021, §§ 4, 6–8). Developers implement the pricing display and need a single, authoritative amount. The operator sets the commercial terms and undertakes to maintain the service, so it has a legitimate interest in recovering changing costs (iBilikPlus, n.d., cls. 2.2–2.3, 4.4).


## SE Code analysis

#### Claim 
iBilik’s refund promise partly meets clause 1.06 on fair communication. The contradictory prepayment amounts fall short of clause 6.07 on accuracy, while the fee-revision policy raises concerns under clause 3.01 about users’ ability to consider significant trade-offs (ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices, 1999).

#### Evidence and reasoning 
Figure F2 tells guests what they are owed and when to follow up. In Figure F1, even a careful reader cannot determine the minimum payment. After prepayment, subscribers who reject a fee increase may immediately lose access, with no stated entitlement to recover unused credit on that basis (iBilikPlus, n.d., cls. 4.5.1–4.5.1.2, 4.7.1). Notice gives subscribers time to consider the change, but for a landlord with credit remaining, the choice may be more formal than real.

#### Counterpoint 
The inconsistent amount may be a transcription error. The evidence establishes a documentation problem, while the amount actually charged remains unverified. IEEE Code I.5 nevertheless gives professionals a duty to acknowledge and correct such errors (Institute of Electrical and Electronics Engineers, 2020). Likewise, the provider’s maintenance obligations give it a legitimate reason to retain pricing flexibility, and our evidence shows what the terms permit, not how often fees actually rise. The fairness concern is narrower: when the provider changes the price, should the subscriber bear the cost of refusing it?

## Critical reflection

Our initial focus on disclosure missed who pays for the decision to leave. Applying SE Code clause 3.01 led us to ask whether subscribers could understand the trade-off. It left open whether that trade-off was fair. A utilitarian might accept retaining small balances if refund processing would cost subscribers collectively more than they would recover. The published terms provide no figures to support that argument. From a deontological perspective, subscribers agreed to prepay at the original rates. We therefore believe they should be able to reject a provider-initiated increase and recover credit for services they have yet to use. As software engineers, we would ask management to substantiate the processing costs and examine ways to reduce them. Even if those costs were demonstrated, we would still advocate giving subscribers a meaningful way to decline the new terms.

## Recommendations

iBilikPlus should verify the initial prepayment and test the published amount against the billing screen. Fee-change notices should show the revised rate, each subscriber’s unused balance and an option to reclaim it if they leave. This respects the original agreement while allowing the provider to retain payment for services delivered. For bookings, iBilik should show the known total in search results and flag any outstanding currency charge. To assess the benefit to guests, developers could test whether users can correctly identify the cheaper of two stays before checkout.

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

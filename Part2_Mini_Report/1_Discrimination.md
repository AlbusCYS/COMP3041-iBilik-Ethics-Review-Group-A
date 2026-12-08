# 2. Discrimination and Unequal Access to Housing
## 2.1 Further Investigation and Evidence

To extend Part 1, we recorded the first ten listings on iBilik's area pages for Kuala Lumpur, Petaling Jaya, Penang, Johor Bahru and Ipoh on 6 December 2026 (n = 50); as listing order changes, this is a snapshot. Of the 50 listings, 28 (56%) used race tags to exclude at least one group, ranging from none in Petaling Jaya to all ten in Penang and Johor Bahru. The "Other" category was excluded most often (54%), followed by Malay (16%), Indian (12%) and Chinese (2%) renters. Restriction was concentrated: three posters produced 19 of the 28 restricted listings, including nine posted under iBilik's own "Swing & Pillows Co-living by iBilik" brand. In 26 of the 28 cases (93%), the restriction appeared only in the tags. Other listings showed openly discriminatory text (Figure 1) and nationality-based deposits (Figure 2).

A larger study similarly found racial preferences in 43.6% of 40,294 iBilik listings, although it identified Indian tenants as the most excluded group and exclusion as most common in cheaper rooms (Yusry, 2026), a pattern not observed in this smaller sample. Comparable bias has been documented on Airbnb (Edelman et al., 2017). iBilik claims the feature eases "the search process" for housemate compatibility (Free Malaysia Today, 2026a), yet its Terms prohibit "discriminatory" content and assign responsibility to advertisers (iBilik, n.d.).

## 2.2 Stakeholder Analysis
* Excluded renters: a renter classed as "Other" could apply to only 46% of sampled listings, compared with 84% to 98% for other groups, while 24% of listings excluded non-Malaysians.
* Landlords and agents gain control over applicants. Homeowners sharing their residence (Figure 3) have a stronger compatibility claim than the high-volume agents behind most restricted listings.
* iBilik profits from listing volume and is itself an advertiser, its own brand accounting for 9 of the 28 restricted listings.
* Developers designed race as a standard field, shaping how easily exclusion occurs.
* Indirectly, normalised race filtering may increase residential segregation.

## 2.3 Analysis Using the SE Code of Ethics
Clause 1.07 (diverges) of the Software Engineering Code of Ethics (Gotterbarn et al., 1999) requires engineers to "consider issues of physical disabilities, allocation of resources, economic disadvantage and other factors that can diminish access to the benefits of software". Race is not named, but the race field is clearly an "other factor" that removed entire groups from 56% of sampled listings. It may be argued that landlords, not the platform, make the decision. However, the design reduces exclusion to a single selection hidden from renters, and iBilik's own brand applies the same restrictions.

Clause 3.03 (partially meets) asks engineers to "identify, define, and address ethical, economic, cultural, legal and environmental issues related to work projects". iBilik has identified the issue, prohibiting discrimination in its Terms, but not addressed it: the feature remains and discriminatory text is still live (Figure 1). Malaysian law does not prohibit private rental discrimination, and multiracial shared housing raises genuine cultural concerns, yet other Malaysian platforms operate without race filters (Free Malaysia Today, 2026b).

Clause 1.02 (partially meets) requires engineers to "moderate the interests of the software engineer, the employer, the client, and the users with the public good". The feature serves landlords but neglects excluded renters, although across the whole platform most listings state no racial preference (Yusry, 2026).

## 2.4 Ethical Reflection
The central dilemma is landlord autonomy in a shared home versus equal access to housing. An openly stated preference (Figure 3) differs from a concealed blanket filter, yet the Code does not indicate where the line falls. Responsibility is also divided, as developers built the field but retaining it is a commercial decision. Removing the tags may also push preferences into free text, making exclusion harder to detect.

## 2.5 Recommendations
* Remove race from the preference fields while retaining gender and lifestyle options, addressing Clause 1.07, although some landlords may state preferences in text instead.
* Display any remaining restriction prominently on the listing rather than only in the tags (Clause 3.03).
* Enforce the existing Terms through a "discrimination" report category and screening of listing text, at an added moderation cost.

## References
Edelman, B., Luca, M., & Svirsky, D. (2017). Racial discrimination in the sharing economy: Evidence from a field experiment. American Economic Journal: Applied Economics, 9(2), 1–22. https://doi.org/10.1257/app.20160213

Free Malaysia Today. (2026a, March 13). No discrimination: iBilik says race preference feature to facilitate compatibility. https://www.freemalaysiatoday.com/category/nation/2026/03/13/no-discrimination-ibilik-says-race-preference-feature-to-facilitate-compatibility

Free Malaysia Today. (2026b, March 14). NGO rejects iBilik's justification for race preference feature in room rental listings. https://www.freemalaysiatoday.com/category/nation/2026/03/14/ngo-rejects-ibiliks-justification-for-race-preference-feature-in-room-rental-listings

Gotterbarn, D., Miller, K., & Rogerson, S. (1999). Software engineering code of ethics is approved. Communications of the ACM, 42(10), 102–107. https://doi.org/10.1145/317665.317682

iBilik. (n.d.). Terms of use. Retrieved December 5, 2026, from https://www.ibilik.com/term

Yusry, M. (2026, April 10). Four in 10 Malaysian room rentals across peninsula exclude at least one race, Architects of Diversity survey shows. Malay Mail. https://www.malaymail.com/news/malaysia/2026/04/10/four-in-10-malaysian-room-rentals-across-peninsula-exclude-at-least-one-race-architects-of-diversity-survey-shows/215815

# Evidence
* Figure 1 = /1_discrimination/screenshots/P7...
* Figure 2 = /1_discrimination/screenshots/P8...
* Figure 3 = /1_discrimination/screenshots/P9...

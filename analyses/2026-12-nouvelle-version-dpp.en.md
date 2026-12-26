---
title: "When do you need a new version of your DPP? New version, update or another DPP"
author: "Rolland Mélet, RoRworld SARL"
date_published: 2026-12-26
date_modified: 2026-12-26
url: https://rorworld.eu/analyses/2026-12-nouvelle-version-dpp.html?lang=en
language: en
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), credit the author: Rolland Mélet, RoRworld SARL"
sources:
  - title: "Regulation (EU) 2024/3110 (Construction Products Regulation, CPR)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110
  - title: "Implementing Regulation (EU) 2026/1778 (DPP registry)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778
  - title: "Regulation (EU) 2024/1781 (Ecodesign for Sustainable Products Regulation, ESPR)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781
  - title: "Regulation (EU) 2023/1542 (batteries and waste batteries)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542
  - title: "Delegated Regulation (EU) 2026/1310 (assessment and verification systems by product family)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1310
  - title: "Proposal for a regulation COM(2026) 1184 of 10 December 2026 (European Product Act)"
    url: https://single-market-economy.ec.europa.eu/document/download/d2a8f392-f39b-422a-8ff0-fe4a551a0eea_en?filename=COM_2026_1184_1_EN_ACT_part1_v11.pdf
  - title: "Glass for Europe, Rules for the declaration of environmental characteristics of construction products, 10 February 2025"
    url: https://glassforeurope.com/rules-for-the-declaration-of-environmental-characteristics-of-construction-products/
  - title: "EPD programme operators of ECO Platform, Call to Action, 7 April 2025"
    url: https://ibu-epd.com/wp-content/uploads/2025/05/Call-to-Action_on-CPR2024_2025.04.07.pdf
  - title: "EuroWindoor, Worst-case LCA values reported in the future DoPC under the new CPR, 26 April 2025"
    url: https://www.eurowindoor.eu/wp-content/uploads/2025/05/EW2522final-EuroWindoor-Position-on-Worst-case-LCA-DoPC-values-250426.pdf
  - title: "European manufacturers' associations, Making environmental performance declarations work, 18 November 2025"
    url: https://glassforeurope.com/wp-content/uploads/2025/11/Environmental-Declarations_Joint-Paper-by-Construction-Manufacturing-Industries-20251118.pdf
---

*Reading note · CPR DPP watch*

# When do you need a new version of your DPP?

> **In brief.** A construction product changes, or its information changes. What happens to its DPP (Digital Product Passport)? There are four possible cases:
>
> - **Update**: data in the DPP changes, but the DoPC (declaration of performance and conformity) does not.
> - **New version**: the content of the DoPC changes, and the product type stays the same.
> - **New DPP**: the product type stays the same, but it needs a second DPP, for example per batch. This case is rare.
> - **New product type**: under the regulation, the product is no longer the same. It needs its own DoPC and its own DPP.
>
> This is my reading. To date, no regulation sets the limit between an update and a new version.

This article is for those who place construction products on the market: manufacturers, importers and distributors. It is also useful to their regulatory managers and their DPP service providers.

Rolland Mélet, RoRworld · 26 December 2026 · English version

![Four cases. Update, new version and new DPP: the window stays the same, only its DPP changes. New product type: the window itself changes, with its own DPP.](https://rorworld.eu/assets/analyses/2026-12-nouvelle-version-dpp/entete-og-en.png)

How to read this note: the quotations below come from several texts. Their colour identifies the source:

- ■ [Regulation (EU) 2024/3110 (Construction Products Regulation, CPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110)
- ■ [Implementing Regulation (EU) 2026/1778 (DPP registry)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778)
- ■ [Regulation (EU) 2024/1781 (Ecodesign for Sustainable Products Regulation, ESPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781)
- ■ [Regulation (EU) 2023/1542 (batteries and waste batteries)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542), for comparison only

## The answer in one table

In my opinion, seven circumstances call for a new version.

| Circumstance | Examples | Details |
|---|---|---|
| **An error is corrected in the DoPC** | Wrong value | [See section 2.1](#section-2-1) |
| **An identity changes** | Name, address or contact details of the manufacturer, authorised representative | [See section 2.2](#section-2-2) |
| **A piece of evidence changes** | Notified body, certificate, renewed European technical assessment | [See section 2.3](#section-2-3) |
| **A rule changes** | Revised standard, assessment system, new requirements already met | [See section 2.4](#section-2-4) |
| **A characteristic is added or withdrawn** | 2030 and 2032 deadlines, voluntary declaration | [See section 2.5](#section-2-5) |
| **The environmental result is recalculated, with product and process unchanged** | New software, better data (disputed point) | [See section 2.6](#section-2-6) |
| **The description changes** | Declared use, variant, key part | [See section 2.7](#section-2-7) |

Three situations are outside this table:

- **An update is enough** if the changed data is outside the DoPC: instructions for use and their translation, a data carrier, a service provider (section 3).
- **You need a new product type, and therefore another DPP**, if the manufacturer, the intended use or, read literally, the actual performance changes (section 4).
- **A second DPP for the same product type** remains possible, for example per batch. This case is rare (section 4.3).

The regulations leave one case unsettled: the same product made in several plants, with different environmental results (section 5).

## The context

A DPP is made to last. The economic operator will have to make it available “for at least 10 years”. The system will have to remain accessible for a “period of 25 years after the last product corresponding to its product type has been placed on the market” [(Art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75). The DPP itself stays accessible “for an established period after the last product corresponding to its product type has been placed on the market” [(Art. 76(2)(h))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76). That article gives no figure for the period.

A product, however, has a life of its own. A standard is revised, a plant moves, a supplier disappears.

At the time of writing, no construction DPP is due yet. The obligation starts 18 months after a delegated act of the Commission enters into force [(Art. 22(7) and 80(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_80). The Commission announces [an act on construction materials](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport_en) for the second quarter of 2027, as an indication. I believe this is the act in question. If that date holds, the obligation will not arrive before the end of 2028. It will then apply only to the families already under the new regulation [(Art. 95(9))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_95). For those families, the DoPC is already due.

For operations on the DPP, “mandatory” therefore means here: mandatory once the DPP is due. The DoPC, product conformity and corrective measures follow their own dates.

## 1. The rule, and where it comes from

### 1.1 Four possible effects

| Effect | What happens | The product type code |
|---|---|---|
| **Update** | You change data in the passport, outside the DoPC. | It does not change. |
| **New version** | You revise the DoPC, and the passport that contains it. The number and the date change. | It does not change. |
| **New DPP, same product type** | You create a second DPP. This case is rare. | It does not change, in principle. |
| **New product type** | Under the regulation, the product is no longer the same. It needs its own DoPC and DPP. | It changes. |

The last column decides a large part of the cost. A data carrier on the product, such as a QR code, leads to the passport through a “persistent unique identification code” [(Art. 77(1)(a))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_77). If this code changes, you must redo the labels, the moulds or the packaging.

Even with the same code, the marking can change. It also carries the manufacturer's name and address, or identifying mark, those of any authorised representative, and the number of the notified body [(Art. 18(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_18).

The DoPC is also signed, with a date of issue [(Annex V)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). In my opinion, each new version therefore needs a new signature.

### 1.2 What the texts say

**First, the product type.** The CPR defines it as follows [(Art. 3, point 27)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_3):

> “the abstract model of individual products, determined by the intended use and a set of characteristics which exclude any variation with regard to performance or to the fulfilment of product requirements set out in or in accordance with this Regulation, whilst identical products of different manufacturers belong to different product types”

The DPP must “correspond to the product type and its unique identification code” [(Art. 76(2)(d))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76). Another product type therefore calls for another DPP.

**Next, versions.** The CPR mentions them, but for the DoPC. The DoPC carries a version number and a date. “Different versions may be issued, e.g. to correct mistakes or add complementary information” [(Annex V, note 3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110).

**The DPP must therefore show the version of the DoPC.** No article says so in one sentence. This is my deduction, in four steps:

1. **The DPP contains the DoPC.** It must include “the declaration of performance and conformity referred to in Article 15” [(Art. 76(2)(a)(i))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76).
2. **This DoPC follows a mandatory model.** It “shall be drawn up using the model set out in Annex V” [(Art. 15(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_15). Four lines appear at the top of the model: “Name of the Manufacturer”, “Declaration Code”, “Version No” and “Date of that version” [(Annex V)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110).
3. **The code does not separate two versions.** Two footnotes of the model show this. Note 2 provides for “only one unique, unequivocal declaration code per product type”. Note 3, quoted above, allows “different versions” of the same DoPC, for example to correct an error. Two versions therefore carry the same code. Only the version number and date separate them [(Annex V, notes 2 and 3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110).
4. **The DPP must be up to date.** Its information “shall be accurate, complete, and up-to-date” [(Art. 76(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76). Without a number or a date, readers do not know which version they have in front of them.

In my opinion, a DPP that presents the DoPC without these two details is therefore incomplete. The edition number of the passport does not replace them. It dates the passport, not the declaration. One point may still change. The Commission can amend the model in Annex V, in particular to adapt it to the DPP [(Art. 15(5))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_15).

The European registry has its own vocabulary. Each new version of the DPP “should be linked to the original registration identifier, and each update should be time-stamped” [(recital 18)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778). The regulation defines neither word. The registry could therefore count as a “version” a change that I call an “update” here.

**What about the registry?** It keeps the versions of the registered data [(Art. 10(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_10). After a new version or an update, you must, in my opinion, register the modified DPP under the same registration identifier. The regulation gives neither a time limit in figures nor a procedure. It does require data that is “kept accurate, complete and up to date at all times” [(Art. 19(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_19).

You can also generate a proof of registration at any time. It remains available for 90 days after it is produced [(Art. 9(1) and (4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9). It contains a hash of the version concerned, that is “the output generated from the relevant electronic data using a cryptographic algorithm” [(Art. 2, point 16)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_2). After a change, this hash may no longer match the DPP online. Generate and download the proof before you replace a version. I deduce that it remains valid for the old one. Registration does not prove that the product is compliant [(Art. 13(5))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781#art_13).

**Finally, the rest of the passport.** This other information must also stay up to date. The DoPC refers to the instructions for use and the safety information through a permalink or a data carrier. This reference is not needed if “the information is available in the digital product passport” [(Annex V, point 2)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). The official model therefore already separates what is declared from what accompanies it.

### 1.3 My reading, in five questions

The DPP contains the DoPC. If the DoPC changes version, the DPP also changes version. If only other data changes, an update is enough. I find this rule the simplest to apply.

**A preliminary check: is the product compliant?** If a product already sold does not achieve its declared performance, it is not enough to rewrite the passport. The manufacturer “shall immediately take the necessary corrective measures”, up to withdrawal or recall [(Art. 22(11))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_22). If the product presents a risk, the manufacturer also informs the distributors and the authorities “at the latest within three working days” [(Art. 22(12))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_22). The authority must also require measures if it finds that a compliant product presents a risk [(Art. 67(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_67).

Then ask these questions in order:

1. **Does the manufacturer change?** If so, it is another product type, even for an identical product.
2. **Does the intended use change?** If so, it is another product type.
3. **Does the actual performance, or the fulfilment of requirements, change?** If so, read literally, it is another product type.
4. **Does the content of the DoPC change?** If so, create a new version.
5. **Does other data in the DPP change?** If so, make an update.

The *intended use* in question 2 is the one set by the standard or the assessment document [(Art. 3, point 21)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_3). The *declared use* is the one you announce (2.7). The second DPP for the same product type, a rare case, is covered separately (4.3).

![Decision tree: the preliminary check on product compliance, then the five questions listed above, in the same order. If every answer is no, there is nothing to do.](https://rorworld.eu/assets/analyses/2026-12-nouvelle-version-dpp/arbre-en.png)

## 2. The seven circumstances for a new version

A [separate table](https://rorworld.eu/analyses/2026-12-nouvelle-version-dpp-tableau.html?lang=en) lists the 63 events identified, line by line, with their legal basis.

<a id="section-2-1"></a>

### 2.1 An error is corrected in the DoPC

This is the first example in the regulation. A value copied wrongly, a missing unit, an incorrect reference: you correct it, and the version number and date change. If the error is in the instructions for use, an update is enough.

<a id="section-2-2"></a>

### 2.2 An identity changes

The DoPC carries the name, address and contact details of the manufacturer, then those of the authorised representative [(Annex V, points 3 and 4)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). A new telephone number therefore creates a new version. That is a lot of work for a small change, but it follows the official model. If the manufacturer itself changes, it is no longer a version (section 4).

<a id="section-2-3"></a>

### 2.3 A piece of evidence changes

The DoPC cites the notified body, the technical assessment body, the certificates and the validation reports [(Annex V, points 5 to 7)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). If one of them changes, the DoPC changes too. No regulation says how to display a **suspended certificate**. But an accurate passport cannot present it as valid. If the certificate is **withdrawn**, a new version is not enough. The DoPC assumes that conformity has already been demonstrated [(Art. 22(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_22). I deduce that you must demonstrate it again before you place the product back on the market.

The European technical assessment (ETA) follows the same logic, because the DoPC cites its reference and its date [(Annex V, point 8(b))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). For ETAs issued under the old regulation, everything depends on their assessment document:

- **It was on the official list by 8 January 2026 at the latest.** It remains valid until 9 January 2031 at the latest. No product will be placed on the market on the basis of these ETAs after 9 January 2036 [(Art. 95(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_95). The end comes earlier if a mandatory specification covers the same product and the same intended use [(Art. 95(5))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_95).
- **It was not on the list.** The ETA is treated as a new request [(Art. 95(6))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_95).

<a id="section-2-4"></a>

### 2.4 A rule changes

Here, you have changed nothing. The law is what moves.

- **A standard or a specification is revised.** The DoPC cites its reference and its date. If the revision affects “the performance or conformity of the product”, the text requires a reassessment [(Art. 22(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_22). In that case, go back to questions 2 and 3, because the standard also defines the intended use [(Art. 3, point 21)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_3).
- **New requirements or new classes arrive.** You need a new version if the product already meets them. Read literally, it is another product type if you must change its performance or its conformity to meet them.
- **The assessment and verification system of your family changes.** The DoPC mentions it.

> **For the pioneers:** one more rule will change. The delegated act itself will enter into force, and the Commission can still adapt the system afterwards [(Art. 75(1) and 80(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_80). If you already publish a pilot passport, well done, and plan to rework it. Nothing guarantees that the future system will accept it as it is. After all, passports do need renewing.

<a id="section-2-5"></a>

### 2.5 A characteristic is added or withdrawn

As soon as a family moves to the new regulation [(Art. 95(9))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_95), four environmental characteristics must be declared, from 8 January 2026 at the earliest [(Art. 15(3))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_15). Others follow on 9 January 2030, then on 9 January 2032 [(Art. 15(3))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_15). These are two waves of new versions, known in advance.

You can also declare a voluntary characteristic. This becomes mandatory in one case: it is essential under the standard or the mandatory specification, and you announce this performance elsewhere, for example in an advertisement [(Art. 19(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_19). In the other direction, you can withdraw a performance that you are not obliged to declare. The DoPC then carries the word “NULL”, and your other materials must no longer announce it.

<a id="section-2-6"></a>

### 2.6 The environmental result is recalculated

Your product has not changed, but its environmental figure moves. The Commission's calculation software has evolved, or you have better data. The DoPC repeats this figure and cites the version of the software used [(Annex V, point 9(d))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). The DoPC therefore changes, and the DPP changes version with it.

Must you also change the product type code? In my opinion no, but the point is disputed. **As the subject is rather complex, I will cover it in a future analysis note.**

If the manufacturing itself has changed (material, energy, supplier), see section 4.1.

<a id="section-2-7"></a>

### 2.7 The description changes

The DoPC describes the product: declared uses, dimensions, estimated service life, variants, key parts [(Annex V, point 1)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110).

- **The declared use.** This is the use that you announce, in the instructions, on the label or in an advertisement [(Art. 3, point 22)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_3). The DoPC repeats it. If you change it and stay within the use *intended* by the standard, a new version is enough.
- **A variant.** A colour that affects neither performance nor conformity keeps the same declaration code [(Annex V, note 2)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). At most, you need a new version if the description must mention it.
- **A key part.** If the DoPC describes it and that description changes, a new version follows.

**One exception to my rule: the batch or serial number.** The DoPC carries it “where available” [(Annex V, point 1(a))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). Read literally, the DoPC would change with each batch. I do not count this change as a version, because the DPP corresponds to the product type and not to the batch. You must still state the number.

## 3. When an update is enough

The changed data is outside the DoPC. This is the daily life of a DPP. Even in this case, check whether you must go back to the registry (1.2).

- **The instructions for use or safety information**, unless they change the declared use (2.7).
- **A translation.** In my opinion, a translation of the DoPC that leaves its content intact does not create a version. The correction of a badly translated value does.
- **The technical documentation.** It is part of the DPP [(Art. 76(2)(a)(iii))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76). Record there any process change that has no effect on performance.
- **The data carrier or the DPP service provider.** The registry keeps the reference of this provider, so correct it there too [(Art. 8(9)(c))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8).
- **Substances.** The DoPC model refers this information to the DPP when it appears there [(Annex V, point 2(b))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). A new version is also defensible, because Article 76 attaches this information to the DoPC [(Art. 76(2)(a)(i))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76).
- **The importer.** If the importer changes and the manufacturer stays the same, the DoPC does not change. Correct the DPP if it names the importer, and correct the importer's details on the product. If that is not possible, they go on the packaging or in an accompanying document [(Art. 24(6))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_24). Also check the registry. For a product from a third country, the importer places it on the market, and registration falls to whoever places it on the market [(Art. 13(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781#art_13). The delegated act can however decide otherwise [(Art. 79(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_79). If the importer sells under its own name or trademark, or modifies the product in such a way that its conformity may be affected, see section 4.2.

Some events, on their own, require neither a version nor a new passport:

- a new delivery, a new batch, a new year of production;
- a change of distributor, if the distributor resells the product under the manufacturer's name and does not modify it;
- an importer or a distributor who translates, or who changes the outer packaging of a product already on the market, and alters neither the product nor its information. They inform the manufacturer or its authorised representative [(Art. 26(3) and (4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_26);
- the end of production, a new price, a new trade name for the product (correct it if it is displayed).

Be careful with custom-made products. They escape the DPP only if they meet four conditions, which include non-series manufacture and installation by the manufacturer [(Art. 14 and 76(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_14). A window made to the customer's dimensions, in series production, is not exempt on this ground. The other exemption covers products made in a non-series process to renovate officially protected construction works [(Art. 14(b))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_14).

## 4. When you need another DPP

### 4.1 The product is no longer the same

- **The intended use changes.** It is another product type.
- **The actual performance changes.** A concrete gains strength, an insulation product becomes less effective. Read literally, it is another product type: the text excludes “any variation”, with no threshold and no tolerance.
- **The environmental reality changes.** Your kiln moves from gas to electricity, your steel supplier changes its process, or your packaging changes and the calculation includes it [(Art. 15(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_15). The finished product looks identical, but its environmental performance really varies. The letter of the text leads to the same conclusion.

This conclusion has heavy consequences. It depends on how the performance is declared, a point that the CPR does not settle:

- **An exact value.** The smallest deviation makes the DoPC wrong.
- **A guaranteed minimum.** A product that has become better still meets its DoPC. One can argue that nothing changes.
- **A class.** It is a range between two values [(Art. 3, point 14)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_3). In my opinion, a variation that stays inside the range leaves the DoPC accurate.

The [EuroWindoor](https://www.eurowindoor.eu/wp-content/uploads/2025/05/EW2522final-EuroWindoor-Position-on-Worst-case-LCA-DoPC-values-250426.pdf) federation (windows and doors) reports that the first two readings are in circulation. In practice, ask your notified body, if you have one, before you change the code.

### 4.2 Someone else takes over

The manufacturer is part of the product type. As soon as someone else takes on this role, the product type changes.

- **Own brand.** An importer or a distributor who sells “under its own name or trademark” is considered a manufacturer [(Art. 26(1)(a))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_26). It needs its own DoPC, code and DPP.
- **Modified product, different declared use, different claimed characteristics, choice of the manufacturer's role.** The same rule applies [(Art. 26(1)(b) to (e))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_26). A modification counts, even if unintentional, as soon as conformity may be affected.
- **Remanufactured product.** The same rule applies to the operator who places it on the market [(Art. 26(2)(c))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_26).
- **Used product.** The same rule applies in two cases: a mandatory specification covers used products, or the product was never placed on the Union market before [(Art. 26(2)(a) and (b))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_26).
- **Product taken back by its own manufacturer.** The regulations do not say clearly whether the manufacturer must create another product type. When the performance is intact, I find a new version defensible. One difficulty remains. The DoPC must give the date and the place of the latest deinstallation [(Annex V, point 1(h))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). They vary from one recovered product to the next, which can be an argument for a second DPP (4.3).
- **Sale of a plant or a product range.** The registry allows passports to be transferred to a verified successor. The successor “takes over the obligations from the previous actor” from the date indicated [(Art. 6a)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778). My reading: the successor keeps the passports of products already sold, and creates its own for its future production.

### 4.3 A second DPP for the same product type

The CPR mentions only once the possibility, “where necessary”, of “the creation of a new digital product passport” [(Art. 75(2)(d))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75). It does not say in which cases. The most plausible is a passport per batch or per item, if other legislation requires it. None of the regulations studied here requires it today for construction products. If several rules asked for different levels, the DPP would have to be registered at the most granular level [(Art. 8(3))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8). I deduce that the registry would not require a second one at product type level.

## 5. Several plants, several suppliers: an open question

### 5.1 What we can deduce

The definition of the product type mentions neither the plant nor the origin of the components. The DoPC asks for the manufacturer's registered place of business and postal address, not the place of manufacture [(Annex V, point 3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). A change of site or supplier does not therefore, on its own, require another DPP.

In this table, the product remains compliant in every case.

| Situation | Effect on the DPP, in my reading |
|---|---|
| Site added or moved, all performances identical, same certificates | Update: technical documentation, and the plant identifier if it appears in the DPP |
| Same case, but a notified body, certificate or validation report has changed | New version, because the DoPC changes |
| Component from another origin, all performances identical | Update if the documentation or the substances change. New version if the DoPC describes this component and the description changes |
| All production moves to another site or supplier, and the environmental result changes | The reality changes: read literally, another product type (4.1) |
| Several sites in parallel, with different environmental results | **Open question** (5.2) |

“All performances identical” includes environmental performance. Between two plants, with two energy sources and two transport distances, this will be rare.

One more plant can also change the certificate. When the assessment system includes an inspection by a notified body, the inspections “shall cover all locations at which significant manufacturing processes take place” [(Annex IX, point 7(a))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110).

### 5.2 Two plants, two results: three ways to declare

The CPR sets no rule on the value to declare when results differ from one plant to another. Three approaches are under discussion. Each has a different effect on the DPP.

| How to declare | Effect on the DPP | What is debated |
|---|---|---|
| **One result per plant** | Read literally, one product type, one DoPC and one DPP for each different result. | Codes multiply for a technically identical product. |
| **The least favourable value, for all** | A single DPP, if we accept a single product type. A plant that is equal or better on every declared indicator leaves the value unchanged: update, or new version if a certificate changes. A plant that is worse on a single indicator makes its value wrong: read literally, another product type. | The declared value must be read as a guaranteed minimum (4.1). The best plants are penalised. |
| **An average of the plants** | A single DPP, if we accept a single product type. The average moves with the plants and their volumes: new version at each change. | The value is exact for no plant. Is this compatible with the exclusion of “any variation”? |

I recommend none of the three. The regulations do not allow us to decide.

**Manufacturers defend the average. A preparatory document from 2023, as they quote it, rejected it.** A sub-group of experts prepares these rules with the Commission. [Glass for Europe](https://glassforeurope.com/rules-for-the-declaration-of-environmental-characteristics-of-construction-products/) (flat glass industry) quotes one of its documents, from December 2023:

> “Average values do not fit with the concept of product type because manufacturers cannot guarantee that the product sold is at least as good as the declared values.”

This is a second-hand quotation, so it remains to be confirmed.

A [joint paper by manufacturers' associations](https://glassforeurope.com/wp-content/uploads/2025/11/Environmental-Declarations_Joint-Paper-by-Construction-Manufacturing-Industries-20251118.pdf) of 18 November 2025 describes a more recent version, from February 2025. According to the paper, this version accepts the average for seasonal or production variations within a plant. For the rest, it would require cautious values, called “worst-case” or “conservative”. According to these associations, this could also cover the differences between plants. EuroWindoor is more categorical: the value should reflect the worst variant across all plants. I have not read the texts on which they comment.

Four texts ask to keep or to allow the weighted average. Three come from manufacturers: Glass for Europe (10 February 2025), EuroWindoor (26 April 2025) and the joint paper. The fourth comes from [programme operators of ECO Platform](https://ibu-epd.com/wp-content/uploads/2025/05/Call-to-Action_on-CPR2024_2025.04.07.pdf) (7 April 2025), who publish EPDs (Environmental Product Declarations). According to them, the average is current EPD practice. These voices are not independent: Glass for Europe also signs the joint paper.

### 5.3 The battery precedent

Another European regulation has settled the matter, for its own products. For certain batteries, it provides that the carbon footprint declaration “shall be drawn up for each battery model per manufacturing plant” [(Art. 7(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_7). Its annex closes the door to an average between plants [(Annex II, point 5)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542):

> “As the carbon footprint declaration is specific to a battery model produced in a defined production site, sampling of data collected from different plants producing the same battery model shall not be allowed.”

There are two lessons:

- **The same model can come from several plants.** Some data is then declared per plant: the carbon footprint, and the share of recycled content [(Art. 8(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_8). The CPR, read literally, would go further: two results would make two product types.
- **A change of materials or energy requires a new calculation.** The carbon footprint “for that battery model shall be recalculated” [(Annex II, point 5)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542). The text does not mention a new model.

There are also two limits:

- **The definition is more flexible.** The units of a battery model share “the same technical characteristics” [(Art. 3, point 19)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_3). Unlike the CPR definition, it does not exclude “any variation” in performance.
- **This precedent settles the value, not the number of passports.** Each battery concerned will have its own passport [(Art. 77(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_77). The construction DPP follows the product type.

It is therefore possible to write a rule per plant and not multiply the models. This does not prove that the CPR already allows it.

### 5.4 A question to ask for the delegated act

The future CPR delegated act on the DPP may be the right place to ask the question:

> **When a product type is made in several plants, will the DPP have to identify each plant and link each batch to its own plant? And who will be able to read this information?**

Part of the answer seems within its reach. The ESPR defines a “unique facility identifier”, which designates locations or buildings [(Art. 2, point 33)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781#art_2). The CPR applies the ESPR article on these identifiers [(Art. 79(1))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_79). The DPP includes those issued on this basis [(Art. 76(2)(a)(v))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76). No regulation says whether each plant will need its own. The delegated act also decides who reads what, and protects “sensitive commercial information” [(Art. 75(2)(c))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75). However, the CPR gives no explicit basis to link each batch to its plant.

The number of DPPs is another matter. It follows the number of product types, which the regulation itself defines. The CPR does not explicitly give the Commission the power to amend this definition by delegated act. The value to declare is a matter for the DoPC and the technical specifications.

## 6. The other open questions

Two questions already seen remain unanswered in the regulations. Where is the limit between a version and an update? The delegated act, which must “lay down detailed arrangements for updating” [(Art. 75(2)(e))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75), could set it. And does a recalculated figure make a new product type (2.6)? That will be the subject of a future note. With the question of plants, it is in my opinion the most urgent one.

There are three more.

**Which version applies to a product already sold?** The code is the same for all products of the type. None of these regulations links a purchased product to the version of the DPP in force on that day. A buyer from 2029 who scans the product in 2035 may read a declaration that is not the one for that product. The proof of registration, if you have kept it (1.2), helps to date a version, as I explained in [a previous analysis](https://rorworld.eu/analyses/2026-12-dpp-verifiable.html?lang=en). It does not link the version to the product.

**How do we link the old passport to the new one?** The ESPR requires that the new passport “shall be linked to the original digital product passport” [(Art. 11(d))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781#art_11). The CPR applies Articles 12, 13 and 14 of the ESPR [(Art. 79)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_79), not Article 11. However, its system must be “compatible with, interoperable with and based upon” the ESPR passport [(Art. 75(2)(a))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75).

**Who ensures and who pays for access to the DPP after the first ten years?** The economic operator makes the passport available “for at least 10 years”. The system remains accessible for 25 years after the last product of the type is placed on the market [(Art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75). If necessary, once the manufacturer's obligation has expired, the system must provide for a back-up “by digital product passport service providers” [(Art. 75(2)(f))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75). The CPR rules out “a disproportionate cost and burden for the economic operators”, but only if the period is longer than these ten years [(Art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75). It does not say who pays. Ask your provider before you sign.

A second text is worth watching. On 10 December 2026, the Commission proposed a general regulation on products, the [European Product Act](https://single-market-economy.ec.europa.eu/document/download/d2a8f392-f39b-422a-8ff0-fe4a551a0eea_en?filename=COM_2026_1184_1_EN_ACT_part1_v11.pdf). Its recital 55 covers products modified after they are placed on the market. If the product legislation finds it proportionate, a non-substantial modification would lead to an update. A substantial modification would lead to a new passport, linked to the previous one. The proposal would also amend the CPR. When a product received a new passport, that passport would be linked to the original (Articles 63, 65 and 150). This is only a proposal. It settles neither the recalculated figure nor the question of several plants.

## 7. What you can plan now

This advice is my own. Several points rest on an obligation, which I cite.

1. **Choose a product type code that you will never change.** Do not link it to your management software, to a range or to a year. The regulation requires it to be persistent [(Art. 77(1)(a))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_77).
2. **Number and date each version of the DPP, and keep the old ones.** This is your best protection in a dispute. Keep the documents that the regulation requires from you for ten years after you supply the product, for the authorities [(Art. 20(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_20). Those that the DPP makes accessible are an exception. A replaced version is no longer there, so I deduce that you must keep it too.
3. **Record which version goes with which batch, and which plant the batch comes from.** You will be ready for the questions in sections 5 and 6.
4. **For each environmental figure, keep its origin**: software version, data set, site, date. You can then prove that only the measurement has changed.
5. **Before you change energy, supplier or plant, compare the environmental results.** If they differ, ask the product type question before you print the labels.
6. **Put the deadlines in your workload plan**: each new version of the Commission's software, mandatory one year after its publication [(Art. 15(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_15), then 2030 and 2032 if your family has moved to the new regulation. In the registry, your identity verification expires with your electronic identification means, and after three years at the latest. If you do not renew it, you can no longer register DPPs or change your data, and the status of your DPPs will change [(Art. 4(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_4).
7. **Ask your DPP provider for three things**: the version history, bulk updates of a catalogue, and the recovery of your data if you leave. The regulation requires transferable data, without “vendor lock-in” [(Art. 77(1)(d))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_77).

With good preparation, the most common change comes down to one corrected piece of data and a date. That is my wish for every manufacturer, and first of all for the smallest.

This note raises questions. It does not prejudge the Commission's answers.

## Annex: the reference texts

The 63 events identified are on [a separate page](https://rorworld.eu/analyses/2026-12-nouvelle-version-dpp-tableau.html?lang=en). Here are the articles cited in this note.

| Article | What it says |
|---|---|
| [CPR Art. 3](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_3) (Definitions) | Points 14 (class), 21 and 22 (intended use, declared use), 27 (product type). |
| [CPR Art. 14](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_14) (Exemptions from drawing up a declaration of performance and conformity) | (a) Non-series custom-made products, under four conditions. (b) Renovation of officially protected construction works, non-series. |
| [CPR Art. 15](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_15) (Content of the declaration of performance and conformity) | (1) The DoPC follows the model in Annex V. (2) Environmental calculation software, mandatory one year after each update. (3) Characteristics to declare from 2026, 2030 and 2032. (5) The Commission can amend the DoPC model. |
| [CPR Art. 18](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_18) (Rules and conditions for the affixing of CE marking) | (2) What follows the marking: manufacturer, authorised representative, code, notified body, data carrier. |
| [CPR Art. 19](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_19) (Other markings and performance claims) | (4) The performance of an essential characteristic, announced elsewhere, must appear in the DoPC. Exception: a product exempt from the DoPC (Art. 14). |
| [CPR Art. 20](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_20) (Obligations of all economic operators) | (4) Documents available to the authorities for ten years, unless they are in the DPP. |
| [CPR Art. 22](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_22) (Obligations of manufacturers) | (2) DoPC drawn up once conformity is demonstrated. (4) Reassessment when the specification changes. (7) DPP obligation. (11) Corrective measures, withdrawal, recall. (12) Product presenting a risk: information within three working days. |
| [CPR Art. 24](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_24) (Obligations of importers) | (6) Importer's details on the product or, if not possible, on the packaging or in an accompanying document. |
| [CPR Art. 26](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_26) (Cases in which obligations of manufacturers apply to importers and distributors) | (1) Five cases. (2) Used and remanufactured products. (3) Translation and change of outer packaging: no change of role, under conditions. (4) The manufacturer or its authorised representative is informed. |
| [CPR Art. 67](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_67) (Compliant products which nevertheless present a risk) | (1) The authority must require measures, a withdrawal or a recall. |
| [CPR Art. 75](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75) (Construction digital product passport system) | (1) Delegated act on the system. (2)(a) Compatibility with the ESPR system. (2)(c) Who reads what. (2)(d) Who introduces, updates, creates. (2)(e) Arrangements for updating. (2)(f) Back-up. (2)(i) Periods. |
| [CPR Art. 76](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_76) (Digital product passport) | (1) Accurate, complete and up-to-date content. (2)(a) What the DPP contains. (2)(d) Correspondence with the product type. (2)(h) Period of access. (4) No DPP if the product is exempt from the DoPC. |
| [CPR Art. 77](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_77) (General requirements for the digital product passport) | (1)(a) Persistent unique code. (1)(d) Transferable data, without vendor lock-in. |
| [CPR Art. 79](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_79) (Unique identifiers and digital product passport registry) | ESPR articles that apply. (2) For the registry, the delegated act can set other rules. |
| [CPR Art. 80](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_80) (Mandatory use and technical adaptation) | (1) Dates of application of the DPP. (2) The Commission can adapt the functionalities of the system. |
| [CPR Art. 95](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_95) (Derogations and transitional provisions) | (4) to (6) What happens to technical assessments under the old regulation. (9) DPP and move of the families to the CPR. |
| [CPR Annex V](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110) (Declaration of performance and conformity) | DoPC model: version number and date, signature. Point 1: description. Point 2: what leaves the DoPC when the DPP contains it. Points 3 to 7: identities and evidence. Point 8: reference standards and assessments. Point 9: performance. Note 2: a single declaration code per product type, variants included. Note 3: versions. |
| [CPR Annex IX](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110) (Assessment and verification systems) | Point 7(a): the inspection covers all significant places of manufacture. |
| [2026/1778 recital 18](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778) | Each version of the DPP is linked to the original registration, each update is time-stamped. |
| [2026/1778 Art. 2](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_2) (Definitions) | Point 16: hash of the version of the DPP. |
| [2026/1778 Art. 4](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_4) (Verification requirements for economic operators) | (4) Verification of the operator, valid for three years at most. Once expired: no new registration and no changes. |
| [2026/1778 Art. 6a](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778) (Transfer of registered digital product passports) | The successor takes over the obligations of the previous actor from the transfer date. |
| [2026/1778 Art. 8](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8) (Registration of a digital product passport) | (3) Registration at the most granular level required. (9) Data kept by the registry. |
| [2026/1778 Art. 9](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9) (Proof of registration) | (1) Proof generated at any time by the operator. (4) Available for 90 days after it is produced. |
| [2026/1778 Art. 10](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_10) (Registration data management) | (2) Versions of the data kept. |
| [2026/1778 Art. 19](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_19) (Responsibilities of the verified economic operator) | (2) Accurate, complete and up-to-date registry data. |
| [ESPR Art. 2](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781#art_2) (Definitions) | Point 33: unique facility identifier. |
| [ESPR Art. 11](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781#art_11) (Technical design and operation of the digital product passport) | (d) Link between the new passport and the original. |
| [ESPR Art. 13](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781#art_13) (Digital product passport registry) | (4) The economic operator who places the product on the market uploads the data to the registry. (5) The registration identifier does not prove conformity. |
| [2023/1542 Art. 3](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_3) (Definitions) | Point 19: battery model. |
| [2023/1542 Art. 7](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_7) (Carbon footprint of electric vehicle batteries, rechargeable industrial batteries and LMT batteries) | (1) One declaration per model and per manufacturing plant, for certain batteries. |
| [2023/1542 Art. 8](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_8) (Recycled content in industrial batteries, electric vehicle batteries, LMT batteries and SLI batteries) | (1) Share of recycled content, per model, per year and per manufacturing plant. |
| [2023/1542 Art. 77](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542#art_77) (Battery passport) | (1) One passport for each battery concerned, from 18 February 2027. |
| [2023/1542 Annex II](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1542) (Carbon footprint) | Point 5: no sampling between plants. New calculation if the materials or the energy change. |

---

Sources: texts published in the Official Journal of the EU (EUR-Lex links in the annex); proposal COM(2026) 1184, only for its passages on the DPP and the CPR; the Commission's page on the DPP, consulted on 23 December 2026; for section 5, four public position papers, cited with their dates: three from manufacturers, one from EPD programme operators. These papers express interests, not the law. This note covers neither the annexes of Delegated Regulation 2026/1310 nor the technical standards. A product standard could therefore already deal with the case of several plants. This note is a personal reading of public texts. It does not prejudge the Commission's choices and does not replace legal advice.

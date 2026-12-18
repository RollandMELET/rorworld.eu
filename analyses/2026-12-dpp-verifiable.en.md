---
title: "A verifiable DPP without giving up trade secrets"
author: "Rolland Mélet, RoRworld SARL"
date_published: 2026-12-18
date_modified: 2026-12-18
url: https://rorworld.eu/analyses/2026-12-dpp-verifiable.html?lang=en
language: en
image: https://rorworld.eu/assets/analyses/2026-12-dpp/entete-og-en.png
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), credit the author: Rolland Mélet, RoRworld SARL"
sources:
  - title: "Commission Implementing Regulation (EU) 2026/1778 (DPP registry)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778
  - title: "Regulation (EU) 2024/3110 (Construction Products Regulation, CPR)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110
  - title: "Directive (EU) 2016/943 (protection of trade secrets)"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016L0943
  - title: "Regulation (EU) No 910/2014 (eIDAS), consolidated version"
    url: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018
  - title: "Commission Implementing Regulation (EU) 2025/1946 of 29 September 2025"
    url: https://eur-lex.europa.eu/eli/reg_impl/2025/1946/oj/eng
  - title: "W3C Verifiable Credentials Data Model 2.0"
    url: https://www.w3.org/TR/vc-data-model-2.0/
  - title: "IETF RFC 7515, JSON Web Signature (JWS)"
    url: https://www.rfc-editor.org/rfc/rfc7515
  - title: "IETF RFC 9901, Selective Disclosure for JSON Web Tokens (SD-JWT)"
    url: https://www.rfc-editor.org/rfc/rfc9901
  - title: "ETSI TS 119 182-1, JAdES"
    url: https://www.etsi.org/deliver/etsi_ts/119100_119199/11918201/01.02.01_60/ts_11918201v010201p.pdf
  - title: "ETSI TS 119 511 V1.1.1 (2019-06)"
    url: https://www.etsi.org/deliver/etsi_ts/119500_119599/119511/01.01.01_60/ts_119511v010101p.pdf
---

*Reading note · CPR DPP watch*

# A verifiable DPP without giving up trade secrets

Reading note: how the DPP (digital product passport) registry accesses restricted data and trade secrets

This article is for readers who want to go to the heart of the subject: regulatory managers and lawyers in manufacturing companies, IT teams, DPP service providers, and experts in standardisation and in public authorities. It goes into the detail of the texts and the technical mechanisms.

Rolland Mélet, RoRworld · 18 December 2026 · English version

![A DPP card with four lines. Two public data items stay readable: ‘Made in Munich’ and ‘Commodity code’. Two restricted data items are replaced by their salted hash. The four lines join into a single registry seal. Caption: sign everything, reveal nothing.](https://rorworld.eu/assets/analyses/2026-12-dpp/entete-og.png)

*Sign everything, reveal nothing. Restricted data enters the proof only through its salted hash.*

How to read this note: the quotations below come from several texts. Their colour shows the source:
- ■ [Implementing Regulation (EU) 2026/1778 (DPP registry)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778)
- ■ [Regulation (EU) 2024/3110 (Construction Products Regulation, CPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110)
- ■ [Directive (EU) 2016/943 (protection of trade secrets)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016L0943)

**Note to the reader.** To make this note easier to follow, it says ‘manufacturer’. When you read ‘manufacturer’, read ‘economic operator’, as defined in the regulations cited.

> **In one sentence.** For construction, the Commission is considering that registering the DPP would count as signing the declaration of performance. But to verify a signature, you need all the data that it covers, trade secrets included. Salted hashes would make it possible to sign everything and reveal nothing, but the current texts do not expressly provide for this.
>

## The context

On 4 December 2026, the European Commission held the workshop [‘Digital Product Passport under the CPR: from concept to reality’](https://single-market-economy.ec.europa.eu/events/digital-product-passport-under-cpr-concept-reality-2026-12-04_en) in Brussels. Oscar Nieto (DG GROW (Directorate-General for Internal Market, Industry, Entrepreneurship and SMEs), Construction unit) presented the first ideas for the delegated act. He announced that registering the DPP in the registry would count as signing the declaration of performance and conformity (DoPC). The registry verifies the data and applies a ‘proof seal’. The DoPC is then ‘considered signed’. He said that this point still needs to be discussed from a legal point of view.

> “So the manufacturer completes the DPP, the DPP service provider register it, the registry verifies the data, then there is this proof seal [...] and then the DOPC is considered signed. So this is when the product legally is placed on the market from the point of view of the DOPC.”

*Oscar Nieto, European Commission, workshop of 4 December 2026 (public webcast, 11:20, clock time).*

![Slide ‘Registration signs the DoPC’ presented by Oscar Nieto at the workshop of 4 December 2026.](https://rorworld.eu/assets/analyses/2026-12-dpp/diapo-07.png)

*Slide presented at the workshop of 4 December 2026: the approach remains ‘to be discussed from a legal point of view’.*

This announcement made me ask questions. A signature is a promise: anyone must be able to verify it. So what exactly does the registry verify? And what does it see on the way? Above all, what must the manufacturer publish in its DPP so that anyone who needs to can verify this signature? A DPP does not hold public data only. It also holds restricted data, for example in the technical documentation, and some of it is a trade secret of the manufacturer. To publish enough to verify, without giving up these secrets: this is the whole issue. This note follows one passport step by step, from the manufacturer to the registry, to find the answer.

## 1. Register, prove, verify: how it works

The registry already exists. Its rules are set by [Implementing Regulation 2026/1778](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778), which applies to all sectors, construction included. Let us follow one passport: how it is registered, how its proof is verified, what this means, and then how to protect the secrets while signing.

### 1.1 What happens when you register

Diagram: What happens at registration. The four steps of registration. Step 1, request: the manufacturer, or its DPP service provider, contacts the registry. Step 2, full reading: the registry reads the content of the DPP card, without excluding restricted data. The registry confirms 5 points (Art. 8(7)). Step 3, minimal storage: the registry keeps the identifiers, the commodity code, the reference to the DPP service provider and the proof elements (Art. 8(9)). Step 4, proof: a document states which product, who, when, and carries the hash. A qualified electronic seal guarantees it. The manufacturer, or a third party acting on its behalf, generates and downloads it (Art. 9(1), 9(2) and 9(4)).

*The registry reads the content, keeps the minimum and issues a proof.*

**Step 1**

#### Request

The manufacturer, or its DPP service provider, requests registration. For construction, the Commission plans a mandatory service provider (Oscar Nieto, workshop of 4 December, webcast 11:12).

**Step 2**

#### Full reading

The Commission ‘shall read the digital product passport content’ and automatically confirms 5 points: semantic conformity, coherence, granularity, commodity code, link to the back-up. [Art. 8(7)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8)

**Step 3**

#### Minimal storage

The registry keeps the identifiers, the commodity code, the reference to the service provider (‘where relevant’) and the evidence data: who, when, and the integrity of the DPP. [Art. 8(9)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8)

**Step 4**

#### Proof

The manufacturer, or a third party acting on its behalf, can then generate a proof of registration at any time and download it. [Art. 9(1), 9(2) and 9(4)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9)

The proof is a secure electronic document. It contains at least five data items, which this note groups into four items [(Art. 9(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9):

**Item 1**

#### Which product

The unique product identifier and, where relevant, its commodity code.

**Item 2**

#### Who

The name and identity of the verified economic operator.

**Item 3**

#### When

The date and time of registration, validated by an electronic time stamp of the Commission.

**Item 4**

#### What

A hash of the version of the DPP.

A qualified electronic seal guarantees the whole document ([eIDAS (electronic identification and trust services), Art. 3, point 27](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_3)). The seal relies on a qualified certificate that complies with [Art. 38](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_38) [(Art. 9(3))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9). Once generated, this document stays downloadable in the registry for 90 days. After that, the operator can generate a new one at any time. The registration itself does not stop after 90 days [(Art. 9(4)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9) and [10(3))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_10).

### 1.2 How to use the proof to verify the signature

Diagram: Munich, Shenzhen: the signature chain. The signature chain. The supplier signs a verifiable credential: "Made in Munich". The manufacturer reuses it as is in its DPP, with the supplier's signature. The registry seals the hash of the whole DPP. An authority finds that the product really comes from Shenzhen. The registered declaration would be evidence against the manufacturer. A claim against the supplier could exist, depending on the applicable law.

*Two nested signatures. If the data is false, we know who issued it.*

In Regulation 2026/1778, the proof ‘shall serve as evidence, including vis-à-vis third parties, that the registration obligation [...] has been fulfilled’ [(Art. 9(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9). Nothing more.

For construction, the Commission wants to go further. According to Oscar Nieto (workshop of 4 December), registration would take the place of signing the declaration of performance and conformity (DoPC), and would mark the placing on the market. The Commission still presents this approach as open to discussion from a legal point of view.

**An example, in the model the Commission is considering.** A manufacturer declares in its DPP that its product is made in Munich. If signing by registration were adopted, this declaration would be fixed at the date of registration. If the manufacturer changes it, it registers a new version, and the registry keeps the history of the versions [(Art. 10(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_10). If an authority finds that the product in fact comes from Shenzhen, the registered declaration would serve as evidence against the manufacturer. If it took the information in good faith from a supplier, a claim against that supplier could exist, depending on the law that governs their contract.

**Technically, the cascade works through encapsulation.** The supplier signs its own data itself, for example as a verifiable credential ([W3C (World Wide Web Consortium) Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/)). The manufacturer includes it as it is in its DPP, with the supplier's signature, or links to it with its hash. The hash sealed by the registry then covers this credential. The person who verifies can check both levels: the manufacturer did declare this on this date, and the supplier did sign this data. If the data is false, you know who issued it. According to Oscar Nieto's presentation (workshop of 4 December), the construction DPP provides this link only for key parts (slide: ‘No other links to constituents’): the DPP of the final product contains a link to the DPP of the key part. For other supplier data, the mechanism described here would still have to be defined.

> **Stable does not mean accurate.** The signature proves two things: the data has not changed since registration, and it binds the manufacturer. It does not prove that the data is accurate. Other controls deal with accuracy: the notified body, when the assessment system requires it, and otherwise market surveillance, after the event.
>

Such a signature is verified by a known and standardised mechanism, for example in the [W3C Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/) model and in [RFC 7515 (JSON Web Signature)](https://www.rfc-editor.org/rfc/rfc7515) of the IETF (Internet Engineering Task Force). Only the signatory can produce the signature. Others verify it with the signatory's public key; in this model, they also recalculate the hash, in three steps:

Diagram: The three actions of the verifier. The three actions of the verifier. Action 1: the verifier checks the seal of the proof against the EU trusted lists. Action 2: the verifier recalculates the hash from the publicly visible data and compares it with the hash in the proof. If they are identical, the DPP has not changed since registration. This works only if the hash covers only what is visible. Action 3: the verifier reads in the proof who declared, and when.

*To verify a signature, you redo the calculation yourself, in three actions.*

**Action 1**

#### Check the seal

You check the qualified seal against the European trusted lists. It guarantees that the proof does come from the registry and has not been modified.

**Action 2**

#### Recalculate the hash

You obtain the version of the DPP from the service provider and recalculate its hash from all the publicly visible data. You compare it with the hash in the proof. If they are identical, the DPP has not changed since registration. This works only if the hash covers nothing except what is visible (see 1.3).

**Action 3**

#### Read who and when

The proof says which manufacturer made the declaration, and at what time. This is what would replace its signature.

**Who verifies?** Anyone: a customer, an intermediary, a recycler, an authority. You could give the calculation to the DPP service provider and send back only an alert. But the service provider acts on behalf of the manufacturer. A verification that serves as proof must be repeatable without relying on it: this is the very principle of a signature.

> **Warning: in this model, the manufacturer does not sign.** The registry seals the proof, with the seal of the Commission. The identity of the manufacturer appears in the proof, and this is what replaces its signature.
>

One practical question remains. The registry does not publish the proof: the manufacturer, or a third party acting on its behalf, generates it and downloads it [(Art. 9(1), 9(2) and 9(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9). If it must serve as a signature visible when the QR (Quick Response) code is scanned, who displays it, and where? In the DPP at the service provider, or directly from the registry? The delegated act will have to say.

### 1.3 The consequences

Diagram: The registry sees everything. The registry sees everything. At step 2, the DPP card goes under the magnifying glass of the registry. The restricted data, "Rate of 12%" and "Technical documentation", would be readable there, as article 8(7) is worded. Behind it are the cards of other manufacturers. A central registry is a central point of risk. The hash in the proof covers the whole DPP version, trade secrets included. Without the restricted data, the public cannot redo the calculation. Only authorities with access could.

*Read as written, the hash covers everything, trade secrets included.*

So far, everything seems simple. The problem appears when you look at what the hash covers.

Everything depends on action 2. **To recalculate a hash, you need all the data that it covers.** A signature is verified as a whole: you need all the signed items, in clear or as a salted hash. Now the regulation speaks of ‘a hash of the version of the digital product passport for which the proof is generated’ [(Art. 9(2)(e))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9). The regulation defines it as calculated on the ‘relevant electronic data’ of that version (Art. 2, point 16), without separating the public part from the restricted part. Read in the widest sense, the hash therefore covers the whole version of the DPP, trade secrets included.

Three consequences follow:
- **To verify the whole signature, you need access to the secrets.** Without the restricted data, the public cannot repeat the calculation. Only authorised authorities could.
- **As the regulation is worded, the registry sees everything.** Article 8(7) has it ‘read the digital product passport content’, without excluding restricted data. Thierry Berset (Construction Products Europe) noted this at the same workshop: as the process is described today, the registry accesses the full content, restricted data included, and a central registry is a central point of risk (webcast, 11:47). A breach would expose the confidential data of all manufacturers.
- **The proof must last.** If it takes the place of the signature of the DoPC (declaration of performance and conformity), it must stay verifiable as long as the DPP, that is up to 25 years after the last product of the type is placed on the market. But the seal relies on a certificate that will expire one day. In fifteen years, how will we still verify today's proof?

### 1.4 How to sign the restricted data too, without showing it?

Diagram: Salt and hash. Salt and hash. Without salt, anyone can find the 12% rate behind its hash. They try 11%, 12% and 13%. The correct value gives the same hash. Step 1: the manufacturer adds a salt to the 12% rate and gets a salted hash. A salt is a long random value (at least 128 bits). Step 2: the DPP card carries the public data and the hashes of the restricted data. A single sealed hash covers everything. Step 3: the authority receives the data and its salt. It recalculates the hash and compares it with the sealed hash. Nothing has changed.

*With a salt, the signature covers everything and reveals nothing.*

**So, should we sign only the public part? No.**

In that case, nothing would guarantee that the restricted data stays what was declared on the day of registration. Yet this is exactly the data that the market surveillance authority needs intact.

The signature must therefore cover the restricted data too, to fix it in time.

A simple mechanism makes this possible, without showing anything:

**Step 1**

#### Salt and hash

The manufacturer calculates the hash of each restricted data item, after adding a ‘salt’ to it.

A salt is a long random value (at least 128 bits, as RFC 9901 requires), different for each data item. Without a salt, you could guess a simple data item (a 12% rate, for example) by trying all the values.

**Step 2**

#### One sealed hash

The hash sealed by the registry covers everything.

The public data and the hashes of the restricted data. The registry and the public see only hashes, never the secrets.

**Step 3**

#### Check

The manufacturer keeps each restricted data item with its salt, or gives them to its DPP service provider if it trusts it. During a check, the authority receives the data and its salt. It recalculates the hash and compares it with the sealed one. If they are identical, nothing has changed since registration.

The salt is never published. A third party does not need it: it verifies the whole with the public data and the published hashes.

Why a hash rather than encryption? Encrypted data stays stored somewhere. If a key leaks, or if the encryption is broken in fifteen years, everything comes out. A hash with a long salt reveals nothing about the data. This mechanism is standardised by [RFC 9901 (Selective Disclosure for JSON Web Tokens)](https://www.rfc-editor.org/rfc/rfc9901) of the IETF.

**Why not two signatures,** one for the public data and one for the restricted data? It would be heavier to manage for everyone, and the registry issues only one proof per version of the DPP.

**This mechanism is a proposal.** Today, the registry reads the whole DPP to check its coherence [(Art. 8(7))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8). With this mechanism, it would no longer see the restricted data. The delegated act could therefore give this check to a third party, for example the service provider. The CPR gives it the power to do so [(Art. 75(2)(h))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75).

> **Answer to the starting question.** So that its signature can be verified without giving up its secrets, the manufacturer publishes its public data and the salted hash of each of its restricted data items.
>

## 2. What the texts say, and what is missing

Now that the mechanism is clear, let us see how it fits with the texts in force. Four points remain open. They are not errors, but questions that the texts do not yet settle. The delegated act of the CPR, now in preparation, could answer them.

### 2.1 The signature: on what legal basis?

**What the text says**

The CPR provides that the DoPC is signed [(Annex V)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110). Regulation 2026/1778 makes the proof a means to show that the registration obligation is fulfilled [(Art. 9(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9), nothing more.

**What is missing**

None of the texts read says that registration counts as signing the DoPC. Oscar Nieto announced it on 4 December, and said that the point remained open to discussion from a legal point of view. A text will have to provide for it.

### 2.2 The reading: what does the registry see?

**What the text says**

The registry ‘shall read the digital product passport content’ to verify it [(Art. 8(7))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8), without separating public and restricted data. For its part, the CPR requires that trade secrets, within the meaning of Art. 2(1) of Directive 2016/943, are protected [(Art. 78(g))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_78).

**What is missing**

None of the texts read says how to reconcile the two: must the registry also read the trade secrets? The Commission presented the technical documentation as a restricted level reserved for authorities (workshop slide). The texts do not say whether the registry reads its content.

### 2.3 The hash: what does it cover?

**What the text says**

The proof contains ‘a hash of the version of the digital product passport’ [(Art. 9(2)(e))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9). Article 2, point 16, defines it as the output of a cryptographic algorithm applied to the ‘relevant electronic data’ of that version.

**What is missing**

The text does not say which data are ‘relevant’: in clear for both public and restricted data, or in clear for public data and as salted hashes for restricted data (see 1.4). This choice decides whether a third party can verify without seeing the secrets.

### 2.4 The duration: how long does the proof stay verifiable?

Diagram: The proof over time, up to 25 years. The proof over time, up to 25 years. The proof starts at registration. Once generated, the document can be downloaded for 90 days. The certificate of the seal expires one day. Before each expiry, a new qualified time stamp takes over. It proves that everything was valid on that date. Below the timeline is the option the Commission is considering: 10 years with the manufacturer, then 15 years read-only. The eIDAS Regulation does not set the certificate lifetime. The lengths on the drawing are illustrative.

*The certificate expires. The proof must last. The eIDAS Regulation (Regulation (EU) No 910/2014, electronic identification and trust services) does not set the certificate lifetime. The 10 then 15 years are an option from the Commission (workshop of 4 December).*

**What the text says**

The proof document stays downloadable for 90 days [(Art. 9(4))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9). The CPR requires that the system stays accessible for 25 years after the last product of the type is placed on the market, and that the economic operator makes the DPP available for at least 10 years [(Art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75). The Commission is considering 10 years at the manufacturer's expense, then 15 years read-only (Oscar Nieto, workshop of 4 December).

**What is missing**

None of the texts read says how the proof stays verifiable for this whole period, when the certificate of the seal will expire one day (see 1.3).

**To understand: why does the certificate of the seal expire?**

The seal relies on a key linked to an identity, here that of the Commission. The longer a key is used, the greater the risk that it is stolen or broken. Algorithms also age: what is strong today may not be strong in fifteen years. So we set an end date, and we renew. This is intended, it is not a defect.

**Who sets this date?** The qualified trust service provider that issues the certificate. The [eIDAS Regulation](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018) only requires that the certificate states the start and the end of its validity ([Annex III](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#anx_III)). It does not set a length. The length depends on the provider that issues the certificate.

**And after that?** A seal applied while the certificate was valid stays valid, provided that you can prove it later. This is the role of the qualified preservation services provided for by eIDAS (Art. [34](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_34) and [40](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_40)). These services apply the procedures of the ETSI (European Telecommunications Standards Institute) standards cited by [Implementing Regulation 2025/1946](https://eur-lex.europa.eu/eli/reg_impl/2025/1946/oj/eng), which extend the reliability of a signature or seal beyond its technological validity period (eIDAS Art. 34 and 40). Renewing with a new time stamp is one of these techniques. The DPP service provider that keeps the back-up copy of the passport is well placed to take this role (see 1.3).

### 2.5 Who can fill these gaps?

The CPR leaves the matter to the delegated act. For construction, the act can set rules that are ‘more detailed or alternative’ to those of the ESPR (Ecodesign for Sustainable Products Regulation, Regulation (EU) 2024/1781) on the registry [(Art. 75(2)(h)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75) and [79(2))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_79), without modifying Regulation 2026/1778.

It must also organise access rights while protecting sensitive commercial information [(Art. 75(2)(c))](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75).

This note does not prejudge the choices of the Commission. It points out questions, without prejudging the answers.

## Annex: the reference texts

The texts cited in this note, for further reading. The colours follow the legend at the start.

### A.1 The regulations and the directive

| Article | What it says |
|---|---|
| [2026/1778 Art. 2(16)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_2) (Definitions) | Definition of the ‘hash of the version of the DPP’: calculated on the ‘relevant electronic data’. |
| [2026/1778 Art. 8(7)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8) (Registration of a digital product passport) | Reading of the content, without separating public and restricted data. |
| [2026/1778 Art. 8(9)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_8) (Registration of a digital product passport) | What the registry keeps: identifiers, commodity code, reference to the service provider, and the evidence data (who, when, integrity of the DPP). |
| [2026/1778 Art. 9](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_9) (Proof of registration) | (1) The manufacturer generates the proof at any time. (2) It serves as evidence, including vis-à-vis third parties, that the registration obligation is fulfilled; it contains the product identifier, the commodity code, the identity of the verified operator, the time-stamped date and time, and ‘a hash of the version of the digital product passport’. (3) A qualified electronic seal guarantees it. (4) The document stays downloadable for 90 days. |
| [2026/1778 Art. 10(3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_10) (Registration data management) | Registration data deleted after 10 years *if* Union law does not set a duration. Otherwise, the duration is aligned with that of the DPP. |
| 2026/1778 Art. [14](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_14), [16](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_16), [21(3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1778#art_21) | Log files, security of information systems, possible transmission to authorities (market surveillance, consumers, customs). |
| [CPR Art. 75(2)(c)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75) (Construction digital product passport system) | The delegated act decides who has access to what, while protecting intellectual property rights and sensitive commercial information. |
| CPR Art. [75(2)(h)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_75) and [79(2)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_79) | The delegated act can set ‘more detailed or alternative’ rules to those of the ESPR for the registry. |
| [CPR Art. 78(g)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R3110#art_78) (Technical design and operation of the digital product passport) | ‘[P]rotection of information that constitutes trade secrets [...] or intellectual property rights shall be ensured’ |
| [Directive 2016/943 Art. 2(1)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016L0943) | Trade secret = three cumulative conditions: it is secret, it has commercial value because it is secret, and reasonable steps are taken to keep it secret. |
| [eIDAS Regulation (EU) No 910/2014, Art. 38](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_38) | Qualified certificates for electronic seals, to which Art. 9(3) of Regulation 2026/1778 refers. |
| eIDAS Regulation, Art. [34](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_34) and [40](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_40) | Qualified preservation service for qualified electronic signatures (Art. 34), also applied to seals (Art. 40). Basis for long-term renewal of time stamps. |
| [Commission Implementing Regulation (EU) 2025/1946 of 29 September 2025](https://eur-lex.europa.eu/eli/reg_impl/2025/1946/oj/eng) | Rules for the application of eIDAS as regards qualified preservation services for qualified electronic signatures and for qualified electronic seals. |

### A.2 The technical standards

| Reference | What it brings to this note |
|---|---|
| [W3C Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/) | Model of a digital credential that is signed and can be verified by a third party (1.2). |
| [IETF RFC 7515, JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) | Signature of JSON content and its verification (1.2). |
| [IETF RFC 9901, Selective Disclosure for JSON Web Tokens (SD-JWT)](https://www.rfc-editor.org/rfc/rfc9901) | Salted hashes: you sign everything, you reveal only part, and each hidden data item stays verifiable (1.4). |
| [ETSI TS 119 182-1, JAdES](https://www.etsi.org/deliver/etsi_ts/119100_119199/11918201/01.02.01_60/ts_11918201v010201p.pdf) | Advanced signature in JSON format, with a long-term archive level (B-LTA) through successive time stamps (1.3, duration of the proof). |
| [ETSI TS 119 511 V1.1.1 (2019-06), version required by Implementing Regulation 2025/1946](https://www.etsi.org/deliver/etsi_ts/119500_119599/119511/01.01.01_60/ts_119511v010101p.pdf) | Requirements for providers of long-term preservation of signatures (1.3, option of the back-up service provider). |

---

Sources: texts published in the Official Journal of the EU (EUR-Lex links in the annex) and public webcast of the Commission workshop of 4 December 2026 (https://webcast.ec.europa.eu/technical-workshop-digital-product-passport-system-under-the-construction-products-regulation-2026-12-04), agenda and slides published on the workshop page. This note is a personal reading of public texts. It does not prejudge the choices of the Commission.

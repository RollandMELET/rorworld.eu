---
title: "Quand faut-il créer une nouvelle version de son DPP ? Nouvelle version, mise à jour ou autre DPP"
author: "Rolland Mélet, RoRworld SARL"
date_published: 2026-12-26
date_modified: 2026-12-26
url: https://rorworld.eu/analyses/2026-12-nouvelle-version-dpp.html
language: fr
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), mentionner l'auteur : Rolland Mélet, RoRworld SARL"
sources:
  - title: "Règlement (UE) 2024/3110 (Règlement Produits de Construction, CPR)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110
  - title: "Règlement d'exécution (UE) 2026/1778 (registre des DPP)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778
  - title: "Règlement (UE) 2024/1781 (écoconception des produits durables, ESPR)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781
  - title: "Règlement (UE) 2023/1542 (batteries et déchets de batteries)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542
  - title: "Règlement délégué (UE) 2026/1310 (systèmes d'évaluation et de vérification par famille de produits)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1310
  - title: "Proposition de règlement COM(2026) 1184 du 10 décembre 2026 (European Product Act), version anglaise"
    url: https://single-market-economy.ec.europa.eu/document/download/d2a8f392-f39b-422a-8ff0-fe4a551a0eea_en?filename=COM_2026_1184_1_EN_ACT_part1_v11.pdf
  - title: "Glass for Europe, Rules for the declaration of environmental characteristics of construction products, 10 février 2025"
    url: https://glassforeurope.com/rules-for-the-declaration-of-environmental-characteristics-of-construction-products/
  - title: "Opérateurs de programmes EPD d'ECO Platform, Call to Action, 7 avril 2025"
    url: https://ibu-epd.com/wp-content/uploads/2025/05/Call-to-Action_on-CPR2024_2025.04.07.pdf
  - title: "EuroWindoor, Worst-case LCA values reported in the future DoPC under the new CPR, 26 avril 2025"
    url: https://www.eurowindoor.eu/wp-content/uploads/2025/05/EW2522final-EuroWindoor-Position-on-Worst-case-LCA-DoPC-values-250426.pdf
  - title: "Associations européennes de fabricants, Making environmental performance declarations work, 18 novembre 2025"
    url: https://glassforeurope.com/wp-content/uploads/2025/11/Environmental-Declarations_Joint-Paper-by-Construction-Manufacturing-Industries-20251118.pdf
---

*Fiche de lecture · Veille DPP CPR*

# Quand faut-il créer une nouvelle version de son DPP ?

> **En bref.** Un produit de construction change, ou ses informations changent. Que devient son DPP (Digital Product Passport, passeport numérique de produit) ? Quatre cas sont possibles :
>
> - **Mise à jour** : une donnée du DPP change, mais pas la DoPC (déclaration des performances et de conformité).
> - **Nouvelle version** : le contenu de la DoPC change, le produit-type reste le même.
> - **Nouveau DPP** : le produit-type reste le même, mais il lui faut un second DPP, par exemple par lot. Le cas est rare.
> - **Nouveau produit-type** : le produit n'est plus le même au sens du règlement. Il lui faut sa propre DoPC et son propre DPP.
>
> C'est ma lecture : à ce jour, aucun règlement ne fixe la limite entre mise à jour et nouvelle version.

Cet article s'adresse à ceux qui mettent des produits de construction sur le marché : fabricants, importateurs, distributeurs. Il intéresse aussi leurs responsables réglementaires et leurs prestataires de services DPP.

Rolland Mélet, RoRworld · 26 décembre 2026 · Version française

![Quatre cas. Mise à jour, nouvelle version et nouveau DPP : la fenêtre reste la même, seul son DPP change. Nouveau produit-type : la fenêtre elle-même change, avec son propre DPP.](https://rorworld.eu/assets/analyses/2026-12-nouvelle-version-dpp/entete-og.png)

Mode d'emploi : les citations ci-dessous proviennent de plusieurs textes. Elles sont repérées par leur couleur :

- ■ [Règlement (UE) 2024/3110 (Règlement Produits de Construction, CPR)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110)
- ■ [Règlement d'exécution (UE) 2026/1778 (registre des DPP)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778)
- ■ [Règlement (UE) 2024/1781 (écoconception des produits durables, ESPR)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781)
- ■ [Règlement (UE) 2023/1542 (batteries et déchets de batteries)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542), pour comparaison seulement

## La réponse en un tableau

Sept circonstances demandent, à mon avis, une nouvelle version.

| Circonstance | Exemples | Détail |
|---|---|---|
| **Une erreur est corrigée dans la DoPC** | Valeur fausse | [Voir section 2.1](#section-2-1) |
| **Une identité change** | Nom, adresse ou contact du fabricant, mandataire | [Voir section 2.2](#section-2-2) |
| **Une preuve change** | Organisme notifié, certificat, évaluation technique européenne renouvelée | [Voir section 2.3](#section-2-3) |
| **Une règle change** | Norme révisée, système d'évaluation, nouvelles exigences déjà respectées | [Voir section 2.4](#section-2-4) |
| **Une caractéristique est ajoutée ou retirée** | Échéances de 2030 et de 2032, déclaration volontaire | [Voir section 2.5](#section-2-5) |
| **Le résultat environnemental est recalculé, produit et procédé inchangés** | Nouveau logiciel, meilleures données (point contesté) | [Voir section 2.6](#section-2-6) |
| **La description change** | Usage déclaré, variante, pièce essentielle | [Voir section 2.7](#section-2-7) |

Trois situations sortent de ce tableau :

- **Une mise à jour suffit** si la donnée modifiée est hors de la DoPC : une notice et sa traduction, un support de données, un prestataire (section 3).
- **Il faut un nouveau produit-type, donc un autre DPP**, si le fabricant, l'usage prévu ou, à la lettre, la performance réelle change (section 4).
- **Un second DPP pour le même produit-type** reste possible, par exemple par lot. Le cas est rare (section 4.3).

Reste un cas que les règlements ne tranchent pas : le même produit fabriqué dans plusieurs usines, avec des résultats environnementaux différents (section 5).

## Le contexte

Un DPP est fait pour durer. L'opérateur économique devra le mettre à disposition « pendant au moins dix ans ». Le système, lui, devra rester accessible « pendant une période de 25 ans après la mise sur le marché du dernier produit correspondant à son type » [(art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). De son côté, le DPP reste accessible « pendant une période déterminée après la mise sur le marché du dernier produit correspondant à son produit type » [(art. 76(2)(h))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76). Cet article ne chiffre pas la durée.

Un produit, lui, vit. Une norme est révisée, une usine déménage, un fournisseur disparaît.

À la date de rédaction de cet article, aucun DPP de construction n'est encore dû. L'obligation commence 18 mois après l'entrée en vigueur d'un acte délégué de la Commission [(art. 22(7) et 80(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_80). La Commission annonce [un acte sur les matériaux de construction](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport_en) pour le deuxième trimestre 2027, à titre indicatif. À mon sens, c'est celui-là. Si cette date tient, l'obligation n'arrive pas avant la fin de 2028, et seulement pour les familles déjà passées sous le nouveau règlement [(art. 95(9))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_95). Pour ces familles, la DoPC est déjà due.

Pour les opérations sur le DPP, « obligatoire » veut donc dire ici : obligatoire une fois le DPP dû. La DoPC, la conformité du produit et les mesures correctives suivent leurs propres dates.

## 1. La règle, et d'où vient-elle ?

### 1.1 Quatre effets possibles

| Effet | Ce qui se passe | Le code du produit-type |
|---|---|---|
| **Mise à jour** | Vous changez une donnée du passeport, hors de la DoPC. | Il ne change pas. |
| **Nouvelle version** | Vous révisez la DoPC, et le passeport qui la contient. Numéro et date changent. | Il ne change pas. |
| **Nouveau DPP, même produit-type** | Vous créez un second DPP. Le cas est rare. | Il ne change pas, en principe. |
| **Nouveau produit-type** | Le produit n'est plus le même au sens du règlement. Il lui faut sa DoPC et son DPP. | Il change. |

La dernière colonne décide d'une grande partie du coût. Un support de données sur le produit, un QR code par exemple, mène au passeport par un code « unique et permanent » [(art. 77(1)(a))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_77). Si ce code change, il faut refaire les étiquettes, les moules ou les emballages.

À code constant, le marquage peut quand même changer. Il porte aussi le nom et l'adresse du fabricant, ou sa marque distinctive, ceux du mandataire éventuel et le numéro de l'organisme notifié [(art. 18(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_18).

La DoPC est aussi signée, avec une date de délivrance [(annexe V)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). À mon avis, chaque nouvelle version demande donc une nouvelle signature.

### 1.2 Ce que disent les textes

**Le produit-type d'abord.** Le CPR le définit ainsi [(art. 3, point 27)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_3) :

> « le modèle abstrait des produits individuels, déterminé par l'usage prévu et un ensemble de caractéristiques qui excluent toute variation en ce qui concerne les performances ou le respect des exigences relatives aux produits définies dans le présent règlement ou conformément à celui-ci, alors que des produits identiques de fabricants différents appartiennent également à des produits types différents »

Le DPP « correspond au produit type et à son code d'identification unique » [(art. 76(2)(d))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76). Un autre produit-type appelle donc un autre DPP.

**Les versions ensuite.** Le CPR les évoque, mais pour la DoPC. Elle porte un numéro de version et une date. « Des versions différentes peuvent être délivrées, par exemple pour corriger des erreurs ou ajouter des informations complémentaires » [(annexe V, note 3)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110).

**Le DPP doit donc montrer la version de la DoPC.** Aucun article ne l'écrit en une phrase. C'est ma déduction, en quatre étapes :

1. **Le DPP contient la DoPC.** Il « comporte » la déclaration « visée à l'article 15 » [(art. 76(2)(a)(i))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76).
2. **Cette DoPC suit un modèle imposé.** Elle « est établie au moyen du modèle figurant à l'annexe V » [(art. 15(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_15). En tête du modèle figurent quatre lignes : « Nom du fabricant », « Code de déclaration », « Numéro de version » et « Date de cette version » [(annexe V)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110).
3. **Le code ne distingue pas deux versions.** Deux notes de bas de page du modèle le montrent. La note 2 prévoit « un seul code de déclaration unique et sans équivoque par produit type ». La note 3, citée plus haut, admet « des versions différentes » de la même DoPC, par exemple pour corriger une erreur. Deux versions portent donc le même code : seuls le numéro et la date de version les séparent [(annexe V, notes 2 et 3)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110).
4. **Le DPP doit être à jour.** Ses informations « sont exactes, complètes et à jour » [(art. 76(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76). Sans numéro ni date, le lecteur ne sait pas quelle version il a sous les yeux.

Un DPP qui présente la DoPC sans ces deux indications est donc, à mon avis, incomplet. Le numéro d'édition du passeport ne les remplace pas : il date le passeport, pas la déclaration. Un point peut encore bouger. La Commission peut modifier le modèle de l'annexe V, notamment pour l'adapter au DPP [(art. 15(5))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_15).

Le registre européen a son propre vocabulaire. Selon lui, chaque nouvelle version du DPP « devrait être associée à l'identifiant d'enregistrement initial et chaque mise à jour devrait être horodatée » [(considérant 18)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778). Aucun des deux mots n'y est défini. Le registre pourrait donc compter comme « version » un changement que j'appelle ici « mise à jour ».

**Et le registre ?** Il garde les versions des données enregistrées [(art. 10(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_10). Après une nouvelle version ou une mise à jour, il faut, à mon avis, enregistrer le DPP modifié sous le même identifiant d'enregistrement. Le règlement ne donne ni délai chiffré ni procédure. Il veut toutefois des données « à tout moment exactes, complètes et à jour » [(art. 19(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_19).

Vous pouvez aussi générer, à tout moment, une preuve d'enregistrement. Elle reste disponible 90 jours après sa production [(art. 9(1) et (4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9). Elle contient une empreinte de la version concernée, c'est-à-dire « le résultat généré à partir des données électroniques pertinentes à l'aide d'un algorithme cryptographique » [(art. 2(16))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_2). Après une modification, cette empreinte peut ne plus correspondre au DPP en ligne. Générez et téléchargez donc la preuve avant de remplacer une version : j'en déduis qu'elle vaut encore pour l'ancienne. L'enregistrement ne prouve pas la conformité du produit [(art. 13(5))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781#art_13).

**Le reste du passeport enfin.** Ces autres informations doivent, elles aussi, rester à jour. La DoPC renvoie à la notice et aux informations de sécurité par un lien permanent ou un support de données. Ce renvoi est inutile si elles « sont disponibles dans le passeport numérique de produit » [(annexe V, point 2)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Le modèle officiel sépare donc déjà ce qui est déclaré et ce qui l'accompagne.

### 1.3 Ma lecture, en cinq questions

Le DPP contient la DoPC. Si la DoPC change de version, le DPP change aussi de version. Si seule une autre donnée change, une mise à jour suffit. Cette règle me paraît la plus simple à tenir.

**Un préalable : le produit est-il conforme ?** Si un produit vendu n'atteint pas ses performances déclarées, réécrire le passeport ne suffit pas. Le fabricant « prend immédiatement les mesures correctives nécessaires », jusqu'au retrait ou au rappel [(art. 22(11))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_22). Si le produit présente un risque, il informe aussi les distributeurs et les autorités « au plus tard dans un délai de trois jours ouvrables » [(art. 22(12))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_22). L'autorité demande aussi des mesures si elle constate qu'un produit conforme présente un risque [(art. 67(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_67).

Posez ensuite ces questions dans l'ordre :

1. **Le fabricant change-t-il ?** Si oui, c'est un autre produit-type, même pour un produit identique.
2. **L'usage prévu change-t-il ?** Si oui, c'est un autre produit-type.
3. **La performance réelle, ou le respect des exigences, change-t-il ?** Si oui, c'est, à la lettre, un autre produit-type.
4. **Le contenu de la DoPC change-t-il ?** Si oui, créez une nouvelle version.
5. **Une autre donnée du DPP change-t-elle ?** Si oui, faites une mise à jour.

L'*usage prévu* de la question 2 est celui que fixe la norme ou le document d'évaluation [(art. 3, point 21)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_3). L'*usage déclaré* est celui que vous annoncez (2.7). Le second DPP pour un même produit-type, cas rare, est traité à part (4.3).

![Arbre de décision : le préalable sur la conformité du produit, puis les cinq questions listées ci-dessus, dans le même ordre. Si toutes les réponses sont non, il n'y a rien à faire.](https://rorworld.eu/assets/analyses/2026-12-nouvelle-version-dpp/arbre.png)

## 2. Les sept circonstances d'une nouvelle version

Un [tableau à part](https://rorworld.eu/analyses/2026-12-nouvelle-version-dpp-tableau.html) donne les 63 événements relevés, ligne par ligne, avec leur base juridique.

<a id="section-2-1"></a>

### 2.1 Une erreur est corrigée dans la DoPC

C'est le premier exemple donné par le règlement. Une valeur mal recopiée, une unité oubliée, une mauvaise référence : vous corrigez, le numéro et la date de version changent. Si l'erreur se trouve dans la notice, une mise à jour suffit.

<a id="section-2-2"></a>

### 2.2 Une identité change

La DoPC porte le nom, l'adresse et les contacts du fabricant, puis ceux du mandataire [(annexe V, points 3 et 4)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Un nouveau numéro de téléphone donne donc une nouvelle version. C'est lourd pour si peu, mais cela suit le modèle officiel. Si le fabricant lui-même change, ce n'est plus une version (section 4).

<a id="section-2-3"></a>

### 2.3 Une preuve change

La DoPC cite l'organisme notifié, l'organisme d'évaluation technique, les certificats et les rapports de validation [(annexe V, points 5 à 7)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Si l'un d'eux change, elle change aussi. Aucun règlement ne dit comment afficher un **certificat suspendu**. Mais un passeport exact ne peut pas le présenter comme valide. Si le certificat est **retiré**, une nouvelle version ne suffit pas. La DoPC suppose une conformité déjà démontrée [(art. 22(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_22). J'en déduis qu'il faut la démontrer à nouveau avant de remettre le produit sur le marché.

L'évaluation technique européenne (ETE) suit la même logique, car la DoPC cite sa référence et sa date [(annexe V, point 8 b)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Pour les ETE issues de l'ancien règlement, tout dépend de leur document d'évaluation :

- **Il figurait sur la liste officielle au plus tard le 8 janvier 2026.** Il reste valable jusqu'au 9 janvier 2031 au plus. Aucun produit ne sera mis sur le marché sur la base de ces ETE après le 9 janvier 2036 [(art. 95(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_95). Le terme arrive plus tôt si une spécification obligatoire couvre le même produit et le même usage prévu [(art. 95(5))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_95).
- **Il n'y figurait pas.** L'ETE est traitée comme une nouvelle demande [(art. 95(6))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_95).

<a id="section-2-4"></a>

### 2.4 Une règle change

Ici, vous n'avez rien modifié. C'est le droit qui bouge.

- **Une norme ou une spécification est révisée.** La DoPC cite sa référence et sa date. Si la révision touche « la performance ou la conformité du produit », le texte demande une réévaluation [(art. 22(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_22). Revenez alors aux questions 2 et 3, car la norme définit aussi l'usage prévu [(art. 3, point 21)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_3).
- **De nouvelles exigences ou de nouvelles classes arrivent.** Nouvelle version si le produit les respecte déjà. Autre produit-type, à la lettre, si vous devez changer sa performance ou sa conformité pour les respecter.
- **Le système d'évaluation et de vérification de votre famille change.** La DoPC le mentionne.

> **Pour les pionniers :** une autre règle changera. L'acte délégué lui-même entrera en vigueur, et la Commission pourra encore adapter le système ensuite [(art. 75(1) et 80(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_80). Si vous publiez déjà un passeport pilote, bravo, et prévoyez une reprise : rien ne garantit que le futur système l'acceptera tel quel. Après tout, un passeport, cela se renouvelle.

<a id="section-2-5"></a>

### 2.5 Une caractéristique est ajoutée ou retirée

Dès qu'une famille passe sous le nouveau règlement [(art. 95(9))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_95), quatre caractéristiques environnementales sont à déclarer, au plus tôt le 8 janvier 2026 [(art. 15(3))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_15). D'autres s'ajoutent le 9 janvier 2030, puis le 9 janvier 2032 [(art. 15(3))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_15). Ce sont deux vagues de nouvelles versions, connues à l'avance.

Vous pouvez aussi déclarer une caractéristique volontaire. Cela devient obligatoire dans un cas : elle est essentielle selon la norme ou la spécification obligatoire, et vous annoncez cette performance ailleurs, dans une publicité par exemple [(art. 19(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_19). À l'inverse, vous pouvez retirer une performance que rien n'oblige à déclarer. La DoPC porte alors la mention « NULL », et vos autres supports ne doivent plus l'annoncer.

<a id="section-2-6"></a>

### 2.6 Le résultat environnemental est recalculé

Votre produit n'a pas changé, mais son chiffre environnemental bouge. Le logiciel de calcul de la Commission a évolué, ou vous disposez de meilleures données. La DoPC reprend ce chiffre et cite la version du logiciel utilisée [(annexe V, point 9 d)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Elle change donc, et le DPP change de version avec elle.

Faut-il aussi changer le code du produit-type ? À mon avis non, mais le point est contesté. **Le sujet étant plutôt complexe, j'y consacrerai une prochaine fiche d'analyse.**

Si c'est la fabrication elle-même qui a changé (matière, énergie, fournisseur), voyez la section 4.1.

<a id="section-2-7"></a>

### 2.7 La description change

La DoPC décrit le produit : usages déclarés, dimensions, durée de vie estimée, variantes, pièces essentielles [(annexe V, point 1)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110).

- **L'usage déclaré.** C'est l'usage que vous annoncez, dans la notice, sur l'étiquette ou dans une publicité [(art. 3, point 22)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_3). La DoPC le reprend. Si vous le modifiez sans sortir de l'usage *prévu* par la norme, une nouvelle version suffit.
- **Une variante.** Une teinte qui n'influence ni les performances ni la conformité garde le même code de déclaration [(annexe V, note 2)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Une nouvelle version, au plus, si la description doit la citer.
- **Une pièce essentielle.** Si la DoPC la décrit et que cette description change, une nouvelle version suit.

**Une exception à ma règle : le numéro de lot ou de série.** La DoPC le porte « si disponible » [(annexe V, point 1 a)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). À la lettre, elle changerait à chaque lot. Je ne compte pas ce changement comme une version, puisque le DPP correspond au produit-type et non au lot. Cela ne dispense pas de mentionner le numéro.

## 3. Quand une mise à jour suffit

La donnée modifiée est hors de la DoPC. C'est la vie courante d'un DPP. Même dans ce cas, vérifiez s'il faut repasser par le registre (1.2).

- **La notice ou une information de sécurité**, sauf si elle change l'usage déclaré (2.7).
- **Une traduction.** Traduire la DoPC sans toucher à son contenu ne crée pas de version, à mon avis. Corriger une valeur mal traduite, si.
- **La documentation technique.** Elle fait partie du DPP [(art. 76(2)(a)(iii))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76). Un procédé qui évolue sans effet sur les performances se note là.
- **Le support de données ou le prestataire de services DPP.** Le registre conserve la référence de ce prestataire : corrigez-la aussi [(art. 8(9)(c))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8).
- **Les substances.** Le modèle de DoPC renvoie cette information au DPP quand elle y figure [(annexe V, point 2 b)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Une nouvelle version se défend aussi, car l'article 76 la rattache à la DoPC [(art. 76(2)(a)(i))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76).
- **L'importateur.** S'il change et que le fabricant reste le même, la DoPC ne change pas. Corrigez le DPP si l'importateur y figure, et ses coordonnées sur le produit. Si c'est impossible, elles vont sur l'emballage ou un document joint [(art. 24(6))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_24). Vérifiez aussi le registre : pour un produit venu d'un pays tiers, c'est l'importateur qui met sur le marché, et l'enregistrement revient à celui qui met sur le marché [(art. 13(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781#art_13). L'acte délégué peut toutefois en décider autrement [(art. 79(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_79). S'il vend sous sa marque, ou modifie le produit au point que sa conformité puisse être remise en cause, voyez la section 4.2.

Certains événements ne demandent, à eux seuls, ni version ni nouveau passeport :

- une nouvelle livraison, un nouveau lot, une nouvelle année de production ;
- un changement de distributeur, s'il revend le produit sous le nom du fabricant et sans le modifier ;
- un importateur ou un distributeur qui traduit, ou qui change l'emballage extérieur d'un produit déjà sur le marché, sans altérer ni le produit ni ses informations. Il en informe le fabricant ou son mandataire [(art. 26(3) et (4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_26) ;
- l'arrêt de la fabrication, un nouveau prix, un nouveau nom commercial du produit (corrigez-le s'il est affiché).

Attention au sur-mesure. Il n'échappe au DPP que s'il remplit quatre conditions, dont une fabrication hors série et une pose par le fabricant [(art. 14 et 76(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_14). Une fenêtre aux dimensions du client, produite en série, n'est pas exemptée à ce titre. L'autre exemption vise des produits fabriqués hors série pour rénover des ouvrages officiellement protégés [(art. 14 b))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_14).

## 4. Quand il faut un autre DPP

### 4.1 Le produit n'est plus le même

- **L'usage prévu change.** Autre produit-type.
- **La performance réelle change.** Un béton gagne en résistance, un isolant devient moins performant. À la lettre, c'est un autre produit-type : le texte exclut « toute variation », sans seuil ni tolérance.
- **La réalité environnementale change.** Votre four passe du gaz à l'électricité, votre fournisseur d'acier change de procédé, votre emballage change et le calcul le compte [(art. 15(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_15). Le produit fini semble identique, mais sa performance environnementale varie vraiment. La lettre du texte mène à la même conclusion.

Cette conclusion est lourde. Elle dépend de la façon dont la performance est déclarée, un point que le CPR ne règle pas :

- **Une valeur exacte.** Le moindre écart rend la DoPC fausse.
- **Un minimum garanti.** Un produit devenu meilleur respecte toujours sa DoPC. On peut soutenir que rien ne change.
- **Une classe.** C'est un intervalle entre deux valeurs [(art. 3, point 14)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_3). Une variation qui reste dedans laisse, à mon avis, la DoPC exacte.

La fédération [EuroWindoor](https://www.eurowindoor.eu/wp-content/uploads/2025/05/EW2522final-EuroWindoor-Position-on-Worst-case-LCA-DoPC-values-250426.pdf) (fenêtres et portes) signale que les deux premières lectures circulent. En pratique, interrogez votre organisme notifié, si vous en avez un, avant de changer de code.

### 4.2 Un autre prend la suite

Le fabricant fait partie du produit-type. Dès qu'un autre endosse ce rôle, le produit-type change.

- **Marque propre.** Un importateur ou un distributeur qui vend « sous son propre nom ou sa propre marque » est considéré comme un fabricant [(art. 26(1)(a))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_26). Il lui faut sa DoPC, son code et son DPP.
- **Produit modifié, autre usage déclaré, autres caractéristiques annoncées, rôle de fabricant choisi.** Même règle [(art. 26(1)(b) à (e))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_26). Une modification, même involontaire, compte dès que la conformité peut être remise en cause.
- **Produit remanufacturé.** Même règle pour l'opérateur qui le met sur le marché [(art. 26(2)(c))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_26).
- **Produit usagé.** Même règle dans deux cas : une spécification obligatoire couvre les produits usagés, ou le produit n'a jamais été mis sur le marché de l'Union [(art. 26(2)(a) et (b))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_26).
- **Produit repris par son propre fabricant.** Les règlements ne disent pas clairement s'il doit créer un autre produit-type. Quand la performance est intacte, une nouvelle version me paraît défendable. Une difficulté demeure : la DoPC doit indiquer la date et le lieu de la dernière désinstallation [(annexe V, point 1 h)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Ils varient d'un produit repris à l'autre, ce qui peut plaider pour un second DPP (4.3).
- **Cession d'une usine ou d'une gamme.** Le registre permet de transférer les passeports à un repreneur vérifié. Il « assume les obligations de l'acteur précédent » à partir de la date indiquée [(art. 6 bis)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778). Ma lecture : il garde ceux des produits déjà vendus, et crée les siens pour sa production future.

### 4.3 Un second DPP pour le même produit-type

Le CPR évoque une seule fois la possibilité, « le cas échéant », de « créer un nouveau passeport numérique de produit » [(art. 75(2)(d))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). Il ne dit pas dans quels cas. Le plus plausible est un passeport par lot ou par item, si une autre législation l'exige. Aucun des règlements étudiés ici ne l'impose aujourd'hui aux produits de construction. Et si plusieurs règles demandaient des niveaux différents, il faudrait enregistrer le DPP au niveau le plus détaillé [(art. 8(3))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8). J'en déduis que le registre n'en exigerait pas un second au niveau du produit-type.

## 5. Plusieurs usines, plusieurs fournisseurs : une question ouverte

### 5.1 Ce que l'on peut déduire

La définition du produit-type ne cite ni l'usine ni l'origine des composants. La DoPC demande le siège et l'adresse postale du fabricant, pas le lieu de fabrication [(annexe V, point 3)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Un changement de site ou de fournisseur n'impose donc pas, à lui seul, un autre DPP.

Dans ce tableau, le produit reste conforme dans tous les cas.

| Situation | Effet sur le DPP, selon ma lecture |
|---|---|
| Site ajouté ou déplacé, toutes performances identiques, mêmes certificats | Mise à jour : documentation technique, et identifiant de l'usine s'il figure au DPP |
| Même cas, mais organisme notifié, certificat ou rapport de validation changé | Nouvelle version, car la DoPC change |
| Composant d'une autre origine, toutes performances identiques | Mise à jour si la documentation ou les substances changent. Nouvelle version si la DoPC décrit ce composant et que la description change |
| Toute la production change de site ou de fournisseur, et le résultat environnemental change | La réalité change : à la lettre, autre produit-type (4.1) |
| Plusieurs sites en parallèle, avec des résultats environnementaux différents | **Question ouverte** (5.2) |

« Toutes performances identiques » comprend les performances environnementales. Entre deux usines, avec deux sources d'énergie et deux distances de transport, ce sera rare.

Une usine de plus peut aussi changer le certificat. Quand le système d'évaluation prévoit une inspection par un organisme notifié, elle « couvre tous les endroits où des procédés de fabrication importants ont lieu » [(annexe IX, point 7 a)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110).

### 5.2 Deux usines, deux résultats : trois façons de déclarer

Le CPR ne fixe pas de règle sur la valeur à déclarer quand les résultats diffèrent d'une usine à l'autre. Trois façons de faire sont en discussion. Chacune a un effet différent sur le DPP.

| Façon de déclarer | Effet sur le DPP | Ce qui fait débat |
|---|---|---|
| **Un résultat par usine** | À la lettre, un produit-type, une DoPC et un DPP pour chaque résultat différent. | Les codes se multiplient pour un produit techniquement identique. |
| **La valeur la moins favorable, pour toutes** | Un seul DPP, si l'on admet un seul produit-type. Une usine égale ou meilleure sur chaque indicateur déclaré laisse la valeur inchangée : mise à jour, ou nouvelle version si un certificat change. Une usine moins bonne sur un seul indicateur rend sa valeur fausse : à la lettre, autre produit-type. | Il faut lire la valeur déclarée comme un minimum garanti (4.1). Les meilleures usines sont pénalisées. |
| **Une moyenne des usines** | Un seul DPP, si l'on admet un seul produit-type. La moyenne bouge avec les usines et leurs volumes : nouvelle version à chaque changement. | La valeur n'est exacte pour aucune usine. Est-ce compatible avec « toute variation » exclue ? |

Je ne recommande aucune des trois : les règlements ne permettent pas de trancher.

**Les fabricants défendent la moyenne. Un document préparatoire de 2023, tel qu'ils le citent, l'écartait.** Un sous-groupe d'experts prépare ces règles avec la Commission. [Glass for Europe](https://glassforeurope.com/rules-for-the-declaration-of-environmental-characteristics-of-construction-products/) (industrie du verre plat) cite l'un de ses documents, de décembre 2023 :

> « Average values do not fit with the concept of product type because manufacturers cannot guarantee that the product sold is at least as good as the declared values. »

> « Les valeurs moyennes ne s'accordent pas avec la notion de produit-type, car les fabricants ne peuvent pas garantir que le produit vendu est au moins aussi bon que les valeurs déclarées. » *(traduction personnelle)*

La citation est de seconde main, donc à confirmer.

Un [document commun d'associations de fabricants](https://glassforeurope.com/wp-content/uploads/2025/11/Environmental-Declarations_Joint-Paper-by-Construction-Manufacturing-Industries-20251118.pdf) du 18 novembre 2025 décrit une version plus récente, de février 2025. Selon lui, elle admet la moyenne pour les variations saisonnières ou de production à l'intérieur d'une usine. Pour le reste, elle demanderait des valeurs prudentes, dites « worst-case » ou « conservative ». Selon ces associations, cela pourrait viser aussi les écarts entre usines. EuroWindoor est plus catégorique : la valeur devrait refléter la variante la moins bonne, toutes usines confondues. Je n'ai pas lu les textes qu'ils commentent.

Quatre textes demandent de garder ou de permettre la moyenne pondérée. Trois viennent de fabricants : Glass for Europe (10 février 2025), EuroWindoor (26 avril 2025) et le document commun. Le quatrième vient d'[opérateurs de programmes d'ECO Platform](https://ibu-epd.com/wp-content/uploads/2025/05/Call-to-Action_on-CPR2024_2025.04.07.pdf) (7 avril 2025), qui publient des EPD (Environmental Product Declarations, déclarations environnementales de produit). La moyenne est, selon eux, la pratique actuelle des EPD. Ces voix ne sont pas indépendantes : Glass for Europe signe aussi le document commun.

### 5.3 Le précédent des batteries

Un autre règlement européen a tranché, pour ses propres produits. Pour certaines batteries, il prévoit que la déclaration d'empreinte carbone « est rédigée pour chaque modèle de batterie d'une unité de fabrication » [(art. 7(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_7). Son annexe ferme la porte à la moyenne entre usines [(annexe II, point 5)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542) :

> « Étant donné que la déclaration relative à l'empreinte carbone se rapporte à un modèle de batterie spécifique produit sur un site de production donné, l'échantillonnage de données provenant de différentes unités de production d'un même modèle de batterie n'est pas autorisé. »

Deux enseignements :

- **Un même modèle peut sortir de plusieurs usines.** Certaines données sont alors déclarées par usine : l'empreinte carbone, et la part de matières recyclées [(art. 8(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_8). Le CPR, lu à la lettre, irait plus loin : deux résultats feraient deux produits-types.
- **Un changement de matières ou d'énergie demande un nouveau calcul** de l'empreinte carbone « du modèle en question » [(annexe II, point 5)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542). Le texte ne parle pas d'un nouveau modèle.

Et deux limites :

- **La définition est plus souple.** Les unités d'un modèle de batterie partagent « les mêmes caractéristiques techniques » [(art. 3, point 19)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_3). La définition n'exclut pas « toute variation » de performance, comme le fait le CPR.
- **Ce précédent règle la valeur, pas le nombre de passeports.** Chaque batterie concernée aura son propre passeport [(art. 77(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_77). Le DPP construction, lui, suit le produit-type.

Une règle par usine peut donc s'écrire sans multiplier les modèles. Cela ne prouve pas que le CPR le permette déjà.

### 5.4 Une question à poser pour l'acte délégué

Le futur acte délégué du CPR sur le DPP est peut-être le bon endroit pour poser la question :

> **Quand un produit-type est fabriqué dans plusieurs usines, le DPP devra-t-il identifier chaque usine et relier chaque lot à la sienne ? Et qui pourra lire cette information ?**

Une partie de la réponse semble à sa portée. L'ESPR définit un identifiant unique « installation », qui désigne un lieu ou un bâtiment [(art. 2, point 33)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781#art_2). Le CPR reprend l'article de l'ESPR sur ces identifiants [(art. 79(1))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_79). Le DPP comporte ceux qui sont délivrés à ce titre [(art. 76(2)(a)(v))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76). Aucun règlement ne dit si chaque usine devra avoir le sien. L'acte délégué décide aussi qui lit quoi, en protégeant « les informations commerciales sensibles » [(art. 75(2)(c))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). En revanche, le CPR ne donne aucune base explicite pour relier chaque lot à son usine.

Le nombre de DPP est une autre affaire. Il suit le nombre de produits-types, que le règlement définit lui-même. Le CPR ne donne pas explicitement à la Commission le pouvoir de modifier cette définition par acte délégué. La valeur à déclarer, elle, relève de la DoPC et des spécifications techniques.

## 6. Les autres questions ouvertes

Deux questions déjà vues restent sans réponse dans les règlements. Où passe la limite entre version et mise à jour ? L'acte délégué, qui « définit les modalités de mise à jour » [(art. 75(2)(e))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75), pourrait la fixer. Et un chiffre recalculé fait-il un nouveau produit-type (2.6) ? Ce sera le sujet d'une prochaine fiche. Avec celle des usines, c'est à mon avis la question la plus urgente.

Trois autres s'y ajoutent.

**Quelle version vaut pour un produit déjà vendu ?** Le code est le même pour tous les produits du type. Aucun de ces règlements ne relie un produit acheté à la version du DPP en vigueur ce jour-là. Un acheteur de 2029 qui scanne son produit en 2035 lira peut-être une déclaration qui n'est pas la sienne. La preuve d'enregistrement, si vous l'avez conservée (1.2), aide à dater une version, comme je l'expliquais dans [une analyse précédente](https://rorworld.eu/analyses/2026-12-dpp-verifiable.html), pas à la relier au produit.

**Comment relier l'ancien passeport au nouveau ?** L'ESPR exige que le nouveau passeport soit « lié au passeport numérique de produit original » [(art. 11(d))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781#art_11). Le CPR rend applicables les articles 12, 13 et 14 de l'ESPR [(art. 79)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_79), pas l'article 11. Son système doit toutefois être « compatible et interopérable » avec celui de l'ESPR [(art. 75(2)(a))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). La version anglaise ajoute « based upon », fondé sur lui.

**Qui assure et qui paie l'accès au DPP après les dix premières années ?** L'opérateur économique met le passeport à disposition « pendant au moins dix ans ». Le système, lui, reste accessible 25 ans après la mise sur le marché du dernier produit du type [(art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). Si nécessaire, une fois expirée l'obligation du fabricant, le système doit prévoir une sauvegarde « par les prestataires de services de passeport numérique de produit » [(art. 75(2)(f))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). Le CPR écarte « un coût et une charge disproportionnés pour les opérateurs économiques », mais seulement si la période dépasse ces dix ans [(art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). Il ne dit pas qui paie. Posez la question à votre prestataire avant de signer.

Un second texte est à suivre. Le 10 décembre 2026, la Commission a proposé un règlement général sur les produits, le [European Product Act](https://single-market-economy.ec.europa.eu/document/download/d2a8f392-f39b-422a-8ff0-fe4a551a0eea_en?filename=COM_2026_1184_1_EN_ACT_part1_v11.pdf). Son considérant 55 vise les produits modifiés après leur mise sur le marché. Si la législation du produit le juge proportionné, une modification non substantielle donnerait une mise à jour. Une modification substantielle donnerait un nouveau passeport, lié au précédent. La proposition modifierait aussi le CPR. Quand un produit recevrait un nouveau passeport, celui-ci serait lié à l'original (articles 63, 65 et 150). Ce n'est qu'une proposition. Elle ne règle ni le chiffre recalculé ni les usines multiples.

## 7. Ce que vous pouvez prévoir dès maintenant

Ces conseils sont les miens. Plusieurs s'appuient sur une obligation, que je cite.

1. **Choisissez un code de produit-type que vous ne changerez jamais.** Ne le liez ni à votre logiciel de gestion, ni à une gamme, ni à une année. Le règlement le veut permanent [(art. 77(1)(a))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_77).
2. **Numérotez et datez chaque version du DPP, et gardez les anciennes.** C'est votre meilleure protection en cas de litige. Gardez dix ans après la fourniture du produit, pour les autorités, les documents que le règlement vous impose [(art. 20(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_20). Ceux que le DPP rend accessibles font exception. Une version remplacée n'y figure plus : j'en déduis qu'il faut la garder aussi.
3. **Notez quelle version accompagne quel lot, et de quelle usine il sort.** Vous serez prêt pour les questions des sections 5 et 6.
4. **Pour chaque chiffre environnemental, conservez l'origine** : version du logiciel, jeu de données, site, date. Vous pourrez alors prouver que seule la mesure a changé.
5. **Avant de changer d'énergie, de fournisseur ou d'usine, comparez les résultats environnementaux.** S'ils diffèrent, posez la question du produit-type avant d'imprimer les étiquettes.
6. **Inscrivez les échéances dans votre plan de charge** : chaque nouvelle version du logiciel de la Commission, obligatoire un an après sa publication [(art. 15(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_15), puis 2030 et 2032 si votre famille est passée au nouveau règlement. Au registre, votre vérification d'identité expire avec votre moyen d'identification électronique, et au bout de trois ans au plus. Sans renouvellement, vous ne pourrez plus ni enregistrer de DPP ni modifier vos données, et le statut de vos DPP changera [(art. 4(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_4).
7. **Demandez trois choses à votre prestataire DPP** : l'historique des versions, la mise à jour en masse d'un catalogue, et la reprise de vos données si vous partez. Le règlement les veut transférables, « sans verrouillage du fournisseur » [(art. 77(1)(d))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_77).

Bien préparé, le changement le plus courant se réduit à une donnée corrigée et une date. C'est ce que je souhaite à chaque fabricant, et d'abord aux plus petits.

Cette fiche signale des questions, sans préjuger des réponses de la Commission.

## Annexe : les textes de référence

Les 63 événements relevés sont sur [une page à part](https://rorworld.eu/analyses/2026-12-nouvelle-version-dpp-tableau.html). Voici les articles cités dans cette fiche.

| Article | Ce qu'il dit |
|---|---|
| [CPR art. 3](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_3) (Définitions) | Points 14 (classe), 21 et 22 (usage prévu, usage déclaré), 27 (produit-type). |
| [CPR art. 14](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_14) (Exemptions à l'établissement d'une déclaration des performances et de conformité) | (a) Sur-mesure hors série, sous quatre conditions. (b) Rénovation d'ouvrages officiellement protégés, hors série. |
| [CPR art. 15](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_15) (Contenu de la déclaration des performances et de conformité) | (1) La DoPC suit le modèle de l'annexe V. (2) Logiciel de calcul environnemental, obligatoire un an après chaque mise à jour. (3) Caractéristiques à déclarer à partir de 2026, de 2030 et de 2032. (5) La Commission peut modifier le modèle de DoPC. |
| [CPR art. 18](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_18) (Règles et conditions d'apposition du marquage CE) | (2) Ce qui suit le marquage : fabricant, mandataire, code, organisme notifié, support de données. |
| [CPR art. 19](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_19) (Autres marquages et allégations de performance) | (4) La performance d'une caractéristique essentielle, annoncée ailleurs, doit figurer dans la DoPC. Exception : le produit exempté de DoPC (art. 14). |
| [CPR art. 20](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_20) (Obligations de l'ensemble des opérateurs économiques) | (4) Documents à la disposition des autorités pendant dix ans, sauf s'ils sont au DPP. |
| [CPR art. 22](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_22) (Obligations des fabricants) | (2) DoPC établie une fois la conformité démontrée. (4) Réévaluation quand la spécification change. (7) Obligation de DPP. (11) Mesures correctives, retrait, rappel. (12) Produit à risque : information sous trois jours ouvrables. |
| [CPR art. 24](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_24) (Obligations des importateurs) | (6) Coordonnées de l'importateur sur le produit ou, si c'est impossible, sur l'emballage ou un document joint. |
| [CPR art. 26](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_26) (Cas dans lesquels les obligations des fabricants s'appliquent aux importateurs et aux distributeurs) | (1) Cinq cas. (2) Produits usagés et remanufacturés. (3) Traduction et changement d'emballage extérieur : pas de changement de rôle, sous conditions. (4) Le fabricant ou son mandataire en est informé. |
| [CPR art. 67](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_67) (Produits conformes qui présentent néanmoins un risque) | (1) L'autorité demande des mesures, un retrait ou un rappel. |
| [CPR art. 75](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75) (Système de passeport numérique des produits de construction) | (1) Acte délégué sur le système. (2)(a) Compatibilité avec le système de l'ESPR. (2)(c) Qui lit quoi. (2)(d) Qui introduit, met à jour, crée. (2)(e) Modalités de mise à jour. (2)(f) Sauvegarde. (2)(i) Durées. |
| [CPR art. 76](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_76) (Passeport numérique de produit) | (1) Contenu exact, complet et à jour. (2)(a) Ce que le DPP contient. (2)(d) Correspondance avec le produit-type. (2)(h) Durée d'accès. (4) Pas de DPP si le produit est exempté de DoPC. |
| [CPR art. 77](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_77) (Exigences générales applicables au passeport numérique de produit) | (1)(a) Code unique et permanent. (1)(d) Données transférables, sans verrouillage du fournisseur. |
| [CPR art. 79](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_79) (Identifiants uniques et registre des passeports numériques de produit) | Articles de l'ESPR rendus applicables. (2) Pour le registre, l'acte délégué peut prévoir d'autres règles. |
| [CPR art. 80](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_80) (Obligation d'utilisation et adaptation technique) | (1) Dates d'application du DPP. (2) La Commission peut adapter les fonctionnalités du système. |
| [CPR art. 95](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_95) (Dispositions dérogatoires et transitoires) | (4) à (6) Sort des évaluations techniques de l'ancien règlement. (9) DPP et passage des familles au CPR. |
| [CPR annexe V](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110) (Déclaration des performances et de conformité) | Modèle de DoPC : numéro et date de version, signature. Point 1 : description. Point 2 : ce qui sort de la DoPC quand le DPP le contient. Points 3 à 7 : identités et preuves. Point 8 : normes et évaluations de référence. Point 9 : performances. Note 2 : un seul code de déclaration par produit-type, variantes comprises. Note 3 : versions. |
| [CPR annexe IX](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110) (Systèmes d'évaluation et de vérification) | Point 7 a) : l'inspection couvre tous les lieux de fabrication importants. |
| [2026/1778 considérant 18](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778) | Chaque version du DPP est liée à l'enregistrement initial, chaque mise à jour est horodatée. |
| [2026/1778 art. 2](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_2) (Définitions) | Point 16 : empreinte de la version du DPP. |
| [2026/1778 art. 4](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_4) (Exigences de vérification applicables aux opérateurs économiques) | (4) Vérification de l'opérateur, valable trois ans au plus. Une fois expirée : ni nouvel enregistrement ni modification. |
| [2026/1778 art. 6 bis](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778) (Transfert de passeports numériques de produit enregistrés) | Le repreneur assume les obligations de l'acteur précédent à partir de la date du transfert. |
| [2026/1778 art. 8](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8) (Enregistrement d'un passeport numérique de produit) | (3) Enregistrement au niveau le plus détaillé exigé. (9) Données que le registre conserve. |
| [2026/1778 art. 9](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9) (Preuve d'enregistrement) | (1) Preuve générée à tout moment par l'opérateur. (4) Disponible 90 jours après sa production. |
| [2026/1778 art. 10](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_10) (Gestion des données d'enregistrement) | (2) Versions des données conservées. |
| [2026/1778 art. 19](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_19) (Responsabilités de l'opérateur économique vérifié) | (2) Données du registre exactes, complètes et à jour. |
| [ESPR art. 2](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781#art_2) (Définitions) | Point 33 : identifiant unique « installation ». |
| [ESPR art. 11](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781#art_11) (Conception technique et fonctionnement du passeport numérique de produit) | (d) Lien entre le nouveau passeport et l'original. |
| [ESPR art. 13](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R1781#art_13) (Registre des passeports numériques de produit) | (4) L'opérateur économique qui met le produit sur le marché charge les données dans le registre. (5) L'identifiant d'enregistrement ne prouve pas la conformité. |
| [2023/1542 art. 3](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_3) (Définitions) | Point 19 : modèle de batterie. |
| [2023/1542 art. 7](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_7) (Empreinte carbone des batteries de véhicules électriques, des batteries industrielles rechargeables et des batteries MTL) | (1) Une déclaration par modèle et par unité de fabrication, pour certaines batteries. |
| [2023/1542 art. 8](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_8) (Contenu recyclé des batteries industrielles, des batteries de véhicules électriques, des batteries MTL et des batteries SLI) | (1) Part de matières recyclées, par modèle, par an et par unité de fabrication. |
| [2023/1542 art. 77](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542#art_77) (Passeport de batterie) | (1) Un passeport pour chaque batterie concernée, à partir du 18 février 2027. |
| [2023/1542 annexe II](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R1542) (Empreinte carbone) | Point 5 : pas d'échantillonnage entre usines. Nouveau calcul si les matières ou l'énergie changent. |

---

Sources : textes publiés au Journal officiel de l'UE (liens EUR-Lex dans l'annexe) ; proposition COM(2026) 1184, lue en anglais, pour ses seuls passages sur le DPP et sur le CPR ; page de la Commission sur le DPP, consultée le 23 décembre 2026 ; pour la section 5, quatre prises de position publiques, citées avec leur date et lues en anglais : trois de fabricants, une d'opérateurs de programmes EPD. Ces dernières expriment des intérêts, pas le droit. Cette fiche ne couvre ni les annexes du règlement délégué 2026/1310 ni les normes techniques. Une norme de produit pourrait donc déjà traiter le cas des usines multiples. Cette fiche est une lecture personnelle des textes publics. Elle ne préjuge pas des choix de la Commission et ne remplace pas un conseil juridique.

---
title: "Publier un DPP vérifiable sans livrer ses secrets"
author: "Rolland Mélet, RoRworld SARL"
date_published: 2026-12-18
date_modified: 2026-12-18
url: https://rorworld.eu/analyses/2026-12-dpp-verifiable.html
language: fr
license: "CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), mentionner l'auteur : Rolland Mélet, RoRworld SARL"
sources:
  - title: "Règlement d'exécution (UE) 2026/1778 (registre des DPP)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778
  - title: "Règlement (UE) 2024/3110 (Règlement Produits de Construction, CPR)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110
  - title: "Directive (UE) 2016/943 (protection des secrets d'affaires)"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32016L0943
  - title: "Règlement (UE) n° 910/2014 (eIDAS), version consolidée"
    url: https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018
  - title: "Règlement d'exécution (UE) 2025/1946 de la Commission du 29 septembre 2025"
    url: https://eur-lex.europa.eu/eli/reg_impl/2025/1946/oj/fra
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

*Fiche de lecture · Veille DPP CPR*

# Publier un DPP vérifiable sans livrer ses secrets

Fiche de lecture : l'accès du registre du DPP (passeport numérique de produit) aux données restreintes et aux secrets d'affaires

Cet article s'adresse à ceux qui veulent aller au fond du sujet : responsables réglementaires et juristes des industriels, équipes informatiques, prestataires de services DPP, experts de la normalisation et des autorités. Il entre dans le détail des textes et des mécanismes techniques.

Rolland Mélet, RoRworld · 18 décembre 2026 · Version française

![Une carte DPP à quatre lignes. Deux données publiques restent en clair : « Fabriqué à Munich » et « Code de marchandise ». Deux données restreintes sont remplacées par leur empreinte salée. Les quatre lignes convergent vers un seul sceau du registre. Légende : tout signer sans rien dévoiler.](https://rorworld.eu/assets/analyses/2026-12-dpp/entete-og.png)

*Tout signer sans rien dévoiler. Les données restreintes n'entrent dans la preuve que par leur empreinte salée.*

Mode d'emploi : les citations ci-dessous proviennent de plusieurs textes. Elles sont repérées par leur couleur :

- ■ [Règlement d'exécution (UE) 2026/1778 (registre des DPP)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778)
- ■ [Règlement (UE) 2024/3110 (Règlement Produits de Construction, CPR)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110)
- ■ [Directive (UE) 2016/943 (protection des secrets d'affaires)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32016L0943)

**Note de lecture.** Pour faciliter la compréhension, cette fiche dit « fabricant ». Quand vous lisez « fabricant », lisez « opérateur économique », au sens des règlements cités.

> **En une phrase.** Pour la construction, la Commission envisage que l'enregistrement du DPP vaille signature de la déclaration des performances. Or, pour vérifier une signature, il faut toutes les données qu'elle couvre, secrets d'affaires compris. Des empreintes salées permettraient de tout signer sans rien dévoiler, mais les textes actuels ne le prévoient pas expressément.
>
## Le contexte

Le 4 décembre 2026, la Commission européenne a tenu à Bruxelles l'atelier [« Digital Product Passport under the CPR: from concept to reality »](https://single-market-economy.ec.europa.eu/events/digital-product-passport-under-cpr-concept-reality-2026-12-04_en). Oscar Nieto (DG GROW (direction générale du marché intérieur, de l'industrie, de l'entrepreneuriat et des PME), unité Construction) y a présenté les premières idées de l'acte délégué. Il a annoncé que l'enregistrement du DPP dans le registre vaudrait signature de la déclaration des performances et de conformité (DoPC). Le registre vérifie les données et pose un « proof seal ». La DoPC est alors « considered signed ». Il a précisé que ce point reste à discuter sur le plan juridique.

> « So the manufacturer completes the DPP, the DPP service provider register it, the registry verifies the data, then there is this proof seal [...] and then the DOPC is considered signed. So this is when the product legally is placed on the market from the point of view of the DOPC. »

> « Le fabricant complète donc le DPP, le prestataire de services DPP l'enregistre, le registre vérifie les données, puis il y a ce sceau de preuve [...] et la DoPC est alors considérée comme signée. C'est donc à ce moment que le produit est légalement mis sur le marché, du point de vue de la DoPC. »

*Oscar Nieto, Commission européenne, atelier du 4 décembre 2026 (webcast public, 11:20, heure d'horloge).*

![Diapositive « Registration signs the DoPC » présentée par Oscar Nieto à l'atelier du 4 décembre 2026.](https://rorworld.eu/assets/analyses/2026-12-dpp/diapo-07.png)

*Diapositive présentée à l'atelier du 4 décembre 2026 : l'approche reste « à discuter du point de vue juridique ».*

Cette annonce m'a fait m'interroger. Une signature, c'est une promesse : n'importe qui doit pouvoir la vérifier. Alors, que vérifie exactement le registre ? Et que voit-il au passage ? Et surtout, que doit publier l'industriel dans son DPP pour que toute personne qui en a besoin puisse vérifier cette signature ? Car un DPP ne contient pas que des données publiques. Il porte aussi des données restreintes, par exemple dans la documentation technique, et certaines sont des secrets d'affaires du fabricant. Publier de quoi vérifier, sans livrer ces secrets : c'est tout l'enjeu. Cette fiche suit un passeport pas à pas, du fabricant jusqu'au registre, pour le découvrir.

## 1. Enregistrer, prouver, vérifier : comment ça marche

Le registre existe déjà. Ses règles sont fixées par le [règlement d'exécution 2026/1778](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778), valable pour tous les secteurs, construction comprise. Suivons un passeport : comment on l'enregistre, comment on vérifie sa preuve, ce que cela implique, puis comment protéger les secrets tout en signant.

### 1.1 Ce qui se passe quand on enregistre

Schéma : Ce qui se passe quand on enregistre. Les quatre temps de l'enregistrement. Temps 1, demande : le fabricant, ou son prestataire DPP, s'adresse au registre. Temps 2, lecture complète : le registre consulte le contenu de la carte DPP, sans exclure les données restreintes. Le registre confirme 5 points (art. 8(7)). Temps 3, stockage minimal : le registre garde les identifiants, le code de marchandise, la référence au prestataire et les éléments de preuve (art. 8(9)). Temps 4, preuve : un document dit quel produit, qui, quand, et porte l'empreinte. Un cachet qualifié le garantit. Le fabricant, ou un tiers agissant pour son compte, le génère et le télécharge (art. 9(1), 9(2) et 9(4)).

*Le registre consulte le contenu, garde le minimum et délivre une preuve.*

**Temps 1**

#### Demande

Le fabricant, ou son prestataire DPP, demande l'enregistrement. Pour la construction, la Commission prévoit un prestataire obligatoire (Oscar Nieto, atelier du 04/12, webcast 11:12).

**Temps 2**

#### Lecture complète

La Commission « consulte le contenu » du DPP et confirme automatiquement 5 points : sémantique, cohérence, granularité, code de marchandise, lien vers la sauvegarde. [Art. 8(7)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8)

**Temps 3**

#### Stockage minimal

Le registre garde les identifiants, le code de marchandise, la référence au prestataire (« le cas échéant ») et les éléments de preuve : qui, quand, et l'intégrité du DPP. [Art. 8(9)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8)

**Temps 4**

#### Preuve

Le fabricant, ou un tiers agissant pour son compte, peut ensuite générer, à tout moment, une preuve d'enregistrement et la télécharger. [Art. 9(1), 9(2) et 9(4)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9)

La preuve est un document électronique sécurisé. Elle contient au moins cinq données, que cette fiche regroupe en quatre éléments [(art. 9(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9) :

**Élément 1**

#### Quel produit

L'identifiant unique du produit et, le cas échéant, son code de marchandise.

**Élément 2**

#### Qui

Le nom et l'identité de l'opérateur économique vérifié.

**Élément 3**

#### Quand

La date et l'heure de l'enregistrement, validées par un horodatage électronique de la Commission.

**Élément 4**

#### Quoi

Une empreinte de la version du DPP.

Le tout est garanti par un cachet électronique qualifié ([eIDAS (identification électronique et services de confiance), art. 3, point 27](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_3)), qui repose sur un certificat qualifié conforme à l'[art. 38](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_38) [(art. 9(3))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9). Une fois généré, ce document reste téléchargeable dans le registre pendant 90 jours. Passé ce délai, l'opérateur peut en générer un nouveau à tout moment. L'enregistrement, lui, ne s'arrête pas au bout de 90 jours [(art. 9(4)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9) et [10(3))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_10).

### 1.2 Comment on utilise la preuve pour vérifier la signature

Schéma : Munich, Shenzhen : la cascade des signatures. La cascade des signatures. Le fournisseur signe une attestation vérifiable : « Fabriqué à Munich ». Le fabricant la reprend telle quelle dans son DPP, avec la signature du fournisseur. Le registre scelle l'empreinte de l'ensemble. Une autorité découvre que le produit vient en fait de Shenzhen. La déclaration enregistrée servirait d'élément de preuve contre le fabricant. Un recours contre le fournisseur pourrait exister, selon le droit applicable.

*Deux signatures emboîtées. Si la donnée est fausse, on sait qui l'a émise.*

Dans le règlement 2026/1778, la preuve « sert à démontrer, y compris auprès de tiers, que l'obligation d'enregistrement [...] a été remplie » [(art. 9(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9). Rien de plus.

Pour la construction, la Commission veut aller plus loin. Selon Oscar Nieto (atelier du 04/12), l'enregistrement tiendrait lieu de signature de la déclaration des performances et de conformité (DoPC), et marquerait la mise sur le marché. La Commission présente encore cette approche comme à discuter du point de vue juridique.

**Un exemple, dans le modèle envisagé par la Commission.** Un fabricant déclare dans son DPP que son produit est fabriqué à Munich. Si la signature par enregistrement était retenue, cette déclaration serait figée à la date d'enregistrement. S'il la change, il enregistre une nouvelle version, et le registre garde la trace des versions [(art. 10(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_10). Si une autorité découvre que le produit vient en fait de Shenzhen, la déclaration enregistrée servirait d'élément de preuve contre lui. S'il a repris de bonne foi l'information d'un fournisseur, un recours contre ce fournisseur pourrait exister, selon le droit applicable à leur contrat.

**Techniquement, la cascade passe par l'encapsulation.** Le fournisseur signe lui-même sa donnée, par exemple sous forme d'attestation vérifiable ([W3C (World Wide Web Consortium) Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/)). Le fabricant la reprend telle quelle dans son DPP, avec la signature du fournisseur, ou y renvoie par un lien et son empreinte. L'empreinte scellée par le registre couvre alors cette attestation. Celui qui vérifie peut contrôler les deux niveaux : le fabricant a bien déclaré cela à cette date, et le fournisseur a bien signé cette donnée. Si elle est fausse, on sait qui l'a émise. Selon la présentation d'Oscar Nieto (atelier du 04/12), le DPP construction ne prévoit ce renvoi que pour les pièces clés (diapositive : « No other links to constituents ») : le DPP du produit final contient un lien vers le DPP de la pièce clé. Pour les autres données des fournisseurs, le mécanisme décrit ici resterait à définir.

> **Stable ne veut pas dire exact.** La signature prouve deux choses : la donnée n'a pas changé depuis l'enregistrement, et elle engage le fabricant. Elle ne prouve pas que la donnée est exacte. L'exactitude relève d'autres contrôles : l'organisme notifié, quand le système d'évaluation l'exige, et sinon la surveillance du marché, a posteriori.
>
Une telle signature se vérifie par un mécanisme connu et normalisé, par exemple dans le modèle [W3C Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/) et dans la [RFC 7515 (JSON Web Signature)](https://www.rfc-editor.org/rfc/rfc7515) de l'IETF (Internet Engineering Task Force). Seul le signataire peut produire la signature. Les autres la vérifient avec sa clé publique ; dans ce modèle, ils recalculent aussi l'empreinte, en trois gestes :

Schéma : Les trois gestes du vérificateur. Les trois gestes de celui qui vérifie. Geste 1 : il contrôle le cachet de la preuve avec les listes de confiance européennes. Geste 2 : il recalcule l'empreinte à partir des données visibles publiquement. Il la compare à celle de la preuve. Si elles sont identiques, le DPP n'a pas changé depuis l'enregistrement. Cela ne marche que si l'empreinte ne couvre rien d'autre que ce qui est visible. Geste 3 : il lit dans la preuve qui a déclaré, et quand.

*Vérifier une signature, c'est refaire le calcul soi-même, en trois gestes.*

**Geste 1**

#### Contrôler le cachet

Le cachet qualifié se contrôle avec les listes de confiance européennes. Il garantit que la preuve vient bien du registre et n'a pas été modifiée.

**Geste 2**

#### Recalculer l'empreinte

On récupère la version du DPP chez le prestataire et on recalcule son empreinte à partir de toutes les données visibles publiquement. On la compare à celle de la preuve. Si elles sont identiques, le DPP n'a pas changé depuis l'enregistrement. Cela ne marche que si l'empreinte ne couvre rien d'autre que ce qui est visible (voir 1.3).

**Geste 3**

#### Lire qui et quand

La preuve dit quel fabricant a déclaré, et à quelle heure. C'est ce qui remplacerait sa signature.

**Qui vérifie ?** N'importe qui : un client, un intermédiaire, un recycleur, une autorité. On pourrait confier le calcul au prestataire DPP et ne renvoyer qu'une alerte. Mais le prestataire agit pour le compte du fabricant. Une vérification qui sert de preuve doit pouvoir se refaire sans dépendre de lui : c'est le principe même d'une signature.

> **Attention : dans ce modèle, ce n'est pas le fabricant qui signe.** C'est le registre qui scelle la preuve, avec le cachet de la Commission. L'identité du fabricant figure dans la preuve, et c'est elle qui remplace sa signature.
>
Reste une question pratique. Le registre ne publie pas la preuve : c'est le fabricant, ou un tiers agissant pour son compte, qui la génère et la télécharge [(art. 9(1), 9(2) et 9(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9). Si elle doit servir de signature visible au scan du QR code (code à réponse rapide), qui l'affiche, et où ? Dans le DPP chez le prestataire, ou directement depuis le registre ? L'acte délégué devra le dire.

### 1.3 Les conséquences

Schéma : Le registre voit tout. Le registre voit tout. Au temps 2, la carte DPP passe sous la loupe du registre. Les données restreintes, « Taux de 12 % » et « Documentation technique », y seraient lisibles en clair, selon la lettre de l'article 8(7). Derrière elle se trouvent les cartes des autres fabricants. Un registre central est un point de risque central. L'empreinte de la preuve couvre toute la version du DPP, secrets compris. Sans les données restreintes, le public ne peut pas refaire le calcul. Seules les autorités habilitées le pourraient.

*Lue telle quelle, l'empreinte couvre tout, secrets d'affaires compris.*

Jusqu'ici, tout semble simple. Le problème apparaît quand on regarde ce que couvre l'empreinte.

Tout se joue au geste 2. **Pour recalculer une empreinte, il faut disposer de la totalité des données qu'elle couvre.** La signature se vérifie en bloc : il faut tous les éléments signés, en clair ou sous forme d'empreinte salée. Or le règlement parle d'« une empreinte de la version du passeport numérique de produit pour laquelle la preuve est générée » [(art. 9(2)(e))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9). Le règlement la définit comme calculée sur les « données électroniques pertinentes » de cette version (art. 2, point 16), sans distinguer la partie publique de la partie restreinte. Lue au plus large, l'empreinte couvre donc toute la version du DPP, secrets d'affaires compris.

Trois conséquences en découlent :

- **Vérifier la signature en entier suppose d'accéder aux secrets.** Sans les données restreintes, le public ne peut pas refaire le calcul. Seules les autorités habilitées le pourraient.
- **Selon la lettre du règlement, le registre voit tout.** L'article 8(7) lui fait « consulter le contenu » du DPP, sans exclure les données restreintes. Thierry Berset (Construction Products Europe) l'a relevé lors du même atelier : tel que le processus est décrit aujourd'hui, le registre accède au contenu complet, restreint compris, et un registre central est un point de risque central (webcast, 11:47). Une faille exposerait les données confidentielles de tous les fabricants.
- **La preuve doit tenir dans la durée.** Si elle tient lieu de signature de la DoPC (déclaration des performances et de conformité), elle doit rester vérifiable aussi longtemps que le DPP, soit jusqu'à 25 ans après la mise sur le marché du dernier produit du type. Or le cachet repose sur un certificat qui expirera un jour. Dans quinze ans, comment vérifiera-t-on encore la preuve d'aujourd'hui ?

### 1.4 Comment signer aussi le restreint, sans le montrer ?

Schéma : Saler et empreinter. Saler et empreinter. Sans sel, l'empreinte d'un taux de 12 % se devine. On essaie 11 %, 12 %, 13 %, et la bonne valeur donne la même empreinte. Temps 1 : le fabricant colle un sel au taux de 12 % et obtient une empreinte salée. Un sel est une valeur aléatoire longue (128 bits au moins). Temps 2 : la carte DPP porte les données publiques et les empreintes des données restreintes. Une seule empreinte scellée couvre le tout. Temps 3 : l'autorité reçoit la donnée et son sel. Elle recalcule l'empreinte et la compare à celle qui est scellée. Rien n'a bougé.

*Avec un sel, la signature couvre tout et ne dévoile rien.*

**Faut-il alors ne signer que la partie publique ? Non.**

Dans ce cas, rien ne garantirait que les données restreintes restent celles déclarées le jour de l'enregistrement. Or ce sont justement celles dont l'autorité de surveillance du marché a besoin intactes.

La signature doit donc couvrir aussi le restreint, pour le figer dans le temps.

Un mécanisme simple le permet, sans rien montrer :

**Temps 1**

#### Saler et empreinter

Le fabricant calcule l'empreinte de chaque donnée restreinte, après y avoir collé un « sel ».

Un sel est une valeur tirée au hasard, longue (128 bits au moins, comme le demande la RFC 9901) et différente pour chaque donnée. Sans sel, on pourrait deviner une donnée simple (un taux de 12 %, par exemple) en essayant toutes les valeurs.

**Temps 2**

#### Une seule empreinte scellée

L'empreinte scellée par le registre couvre tout.

Les données publiques et les empreintes des données restreintes. Le registre et le public ne voient que des empreintes, jamais les secrets.

**Temps 3**

#### Contrôler

Le fabricant garde chaque donnée restreinte avec son sel, ou les confie à son prestataire DPP s'il lui fait confiance. Lors d'un contrôle, l'autorité reçoit la donnée et son sel. Elle recalcule l'empreinte et la compare à celle qui est scellée. Si elles sont identiques, rien n'a bougé depuis l'enregistrement.

Le sel n'est jamais publié. Un tiers n'en a pas besoin : il vérifie l'ensemble avec les données publiques et les empreintes publiées.

Pourquoi une empreinte plutôt que du chiffrement ? Des données chiffrées restent stockées quelque part. Si une clé fuit, ou si le chiffrement est cassé dans quinze ans, tout sort. Une empreinte salée avec un sel long ne révèle rien de la donnée. Ce mécanisme est normalisé par la [RFC 9901 (Selective Disclosure for JSON Web Tokens)](https://www.rfc-editor.org/rfc/rfc9901) de l'IETF.

**Pourquoi pas deux signatures,** une pour le public et une pour le restreint ? Ce serait plus lourd à gérer pour tout le monde, et le registre ne délivre qu'une seule preuve par version de DPP.

**Ce mécanisme est une proposition.** Aujourd'hui, le registre lit tout le DPP pour en contrôler la cohérence [(art. 8(7))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8). Avec ce mécanisme, il ne verrait plus le restreint. L'acte délégué pourrait donc confier ce contrôle à un tiers, par exemple au prestataire. Le CPR lui en donne le pouvoir [(art. 75(2)(h))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75).

> **Réponse à la question du départ.** Pour qu'on puisse vérifier sa signature sans livrer ses secrets, le fabricant publie ses données publiques et l'empreinte salée de chacune de ses données restreintes.
>
## 2. Ce que disent les textes, et ce qui manque

Une fois le mécanisme compris, regardons comment il s'articule avec les textes en vigueur. Quatre points restent ouverts. Ce ne sont pas des erreurs, mais des questions que les textes ne tranchent pas encore. L'acte délégué du CPR, en préparation, pourrait y répondre.

### 2.1 La signature : sur quelle base juridique ?

**Ce que dit le texte**

Le CPR prévoit que la DoPC soit signée [(annexe V)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110). Le règlement 2026/1778 fait de la preuve un moyen de démontrer que l'obligation d'enregistrement est remplie [(art. 9(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9), rien de plus.

**Ce qui manque**

Aucun des textes lus ne dit que l'enregistrement vaut signature de la DoPC. Oscar Nieto l'a annoncé le 04/12, en précisant que le point restait à discuter sur le plan juridique. Un texte devra le prévoir.

### 2.2 La lecture : que voit le registre ?

**Ce que dit le texte**

Le registre « consulte le contenu » du DPP pour le vérifier [(art. 8(7))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8), sans distinguer données publiques et restreintes. De son côté, le CPR exige que les secrets commerciaux, au sens de l'art. 2(1) de la directive 2016/943 (« secrets d'affaires »), soient protégés [(art. 78(g))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_78).

**Ce qui manque**

Aucun des textes lus ne dit comment concilier les deux : le registre doit-il lire aussi les secrets d'affaires ? La Commission a présenté la documentation technique comme un niveau restreint réservé aux autorités (diapositive de l'atelier). Les textes ne disent pas si le registre en lit le contenu.

### 2.3 L'empreinte : que couvre-t-elle ?

**Ce que dit le texte**

La preuve contient « une empreinte de la version du passeport numérique de produit » [(art. 9(2)(e))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9). L'article 2, point 16, la définit comme le résultat d'un algorithme cryptographique appliqué aux « données électroniques pertinentes » de cette version.

**Ce qui manque**

Le texte ne dit pas quelles données sont « pertinentes » : en clair pour le public et le restreint, ou en clair pour le public et en empreintes salées pour le restreint (voir 1.4). C'est ce choix qui décide si un tiers peut vérifier sans voir les secrets.

### 2.4 La durée : combien de temps la preuve reste-t-elle vérifiable ?

Schéma : La preuve dans le temps, jusqu'à 25 ans. La preuve dans le temps, jusqu'à 25 ans. La preuve naît à l'enregistrement. Une fois généré, le document reste téléchargeable 90 jours. Le certificat du cachet expire un jour. Avant chaque expiration, un nouvel horodatage qualifié prend le relais. Il atteste que tout était valide à cette date. Sous la frise figure la piste de la Commission : 10 ans à la charge du fabricant, puis 15 ans en lecture seule. Le règlement eIDAS ne fixe pas la durée du certificat. Les longueurs dessinées sont illustratives.

*Le certificat expire. La preuve doit tenir. Le règlement eIDAS (Règlement (UE) 910/2014, identification électronique et services de confiance) ne fixe pas la durée du certificat. Les 10 puis 15 ans sont une piste de la Commission (atelier du 04/12).*

**Ce que dit le texte**

Le document de preuve reste téléchargeable 90 jours [(art. 9(4))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9). Le CPR exige que le système reste accessible 25 ans après la mise sur le marché du dernier produit du type, et que l'opérateur économique mette le DPP à disposition au moins 10 ans [(art. 75(2)(i))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75). La Commission envisage 10 ans à la charge du fabricant, puis 15 ans en lecture seule (Oscar Nieto, atelier du 04/12).

**Ce qui manque**

Aucun des textes lus ne dit comment la preuve reste vérifiable pendant toute cette durée, alors que le certificat du cachet expirera un jour (voir 1.3).

**Pour comprendre : pourquoi le certificat du cachet expire-t-il ?**

Le cachet repose sur une clé liée à une identité, ici celle de la Commission. Plus une clé sert longtemps, plus le risque grandit qu'elle soit volée ou cassée. Les algorithmes vieillissent aussi : ce qui est solide aujourd'hui ne le sera peut-être plus dans quinze ans. On fixe donc une date de fin, et on renouvelle. C'est voulu, ce n'est pas un défaut.

**Qui fixe cette date ?** Le prestataire de confiance qualifié qui émet le certificat. Le [règlement eIDAS](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018) impose seulement que le certificat indique le début et la fin de sa validité ([annexe III](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#anx_III)). Il ne fixe pas de durée. Celle-ci dépend du prestataire qui émet le certificat.

**Et après ?** Un cachet posé quand le certificat était valide le reste, à condition de pouvoir le prouver plus tard. C'est le rôle des services qualifiés de conservation prévus par eIDAS (art. [34](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_34) et [40](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_40)). Ces services appliquent les procédures des normes ETSI (European Telecommunications Standards Institute) citées par le [règlement d'exécution 2025/1946](https://eur-lex.europa.eu/eli/reg_impl/2025/1946/oj/fra), qui prolongent la fiabilité d'une signature ou d'un cachet au-delà de la période de validité technologique (art. 34 et 40 d'eIDAS). Le renouvellement par nouvel horodatage est l'une de ces techniques. Le prestataire de services DPP qui garde la copie de sauvegarde du passeport est bien placé pour tenir ce rôle (voir 1.3).

### 2.5 Qui peut combler ces trous ?

Le CPR laisse la main à l'acte délégué. Pour la construction, il peut fixer des règles « plus détaillées ou différentes » de celles de l'ESPR (règlement sur l'écoconception des produits durables, règlement (UE) 2024/1781) sur le registre [(art. 75(2)(h)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75) et [79(2))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_79), sans modifier le règlement 2026/1778.

Il doit aussi organiser les droits d'accès en protégeant les informations commerciales sensibles [(art. 75(2)(c))](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75).

Cette fiche ne préjuge pas des choix de la Commission. Elle signale des questions, sans préjuger des réponses.

## Annexe : les textes de référence

Les textes cités dans la fiche, pour aller plus loin. Les couleurs suivent la légende du début.

### A.1 Les règlements et la directive

| Article | Ce qu'il dit |
|---|---|
| [2026/1778 art. 2(16)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_2) (Définitions) | Définition du « hash of the version of the DPP » : calcul sur les « données électroniques pertinentes ». |
| [2026/1778 art. 8(7)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8) (Enregistrement d'un passeport numérique de produit) | Consultation du contenu, sans distinguer données publiques et restreintes. |
| [2026/1778 art. 8(9)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_8) (Enregistrement d'un passeport numérique de produit) | Ce que le registre garde : identifiants, code de marchandise, référence au prestataire, et les éléments de preuve (qui, quand, intégrité du DPP). |
| [2026/1778 art. 9](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_9) (Preuve d'enregistrement) | (1) Le fabricant génère la preuve à tout moment. (2) Elle démontre, y compris auprès de tiers, que l'obligation d'enregistrement est remplie ; elle contient l'identifiant du produit, le code de marchandise, l'identité de l'opérateur vérifié, la date et l'heure horodatées, et « une empreinte de la version du passeport numérique de produit ». (3) Elle est garantie par un cachet électronique qualifié. (4) Le document reste téléchargeable 90 jours. |
| [2026/1778 art. 10(3)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_10) (Gestion des données d'enregistrement) | Données d'enregistrement supprimées après 10 ans *si* le droit de l'Union ne fixe pas de durée. Sinon, durée alignée sur celle du DPP. |
| 2026/1778 art. [14](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_14), [16](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_16), [21(3)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32026R1778#art_21) | Fichiers journaux, sécurité des systèmes d'information, transmission possible aux autorités (surveillance du marché, consommateurs, douane). |
| [CPR art. 75(2)(c)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75) (Système de passeport numérique des produits de construction) | L'acte délégué décide qui accède à quoi, en protégeant la propriété intellectuelle et les informations commerciales sensibles. |
| CPR art. [75(2)(h)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_75) et [79(2)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_79) | L'acte délégué peut fixer des règles « plus détaillées ou différentes » de l'ESPR pour le registre. |
| [CPR art. 78(g)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32024R3110#art_78) (Conception technique et fonctionnement du passeport numérique de produit) | « La protection des informations qui constituent des secrets commerciaux [...] ou des droits de propriété intellectuelle est assurée. » |
| [Directive 2016/943 art. 2(1)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32016L0943) | Secret d'affaires = trois conditions cumulées : secret, valeur commerciale du fait du secret, mesures de protection raisonnables. |
| [Règlement eIDAS (UE) 910/2014, art. 38](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_38) | Certificats qualifiés de cachet électronique, auxquels renvoie l'art. 9(3) du règlement 2026/1778. |
| Règlement eIDAS, art. [34](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_34) et [40](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:02014R0910-20241018#art_40) | Service qualifié de conservation des signatures (art. 34), appliqué aussi aux cachets (art. 40). Base du ré-horodatage à long terme. |
| [Règlement d'exécution (UE) 2025/1946 de la Commission du 29 septembre 2025](https://eur-lex.europa.eu/eli/reg_impl/2025/1946/oj/fra) | Modalités d'application d'eIDAS pour les services de préservation qualifiés des signatures électroniques qualifiées et des cachets électroniques qualifiés. |

### A.2 Les normes techniques

| Référence | Ce qu'elle apporte à la fiche |
|---|---|
| [W3C Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/) | Modèle d'attestation numérique signée et vérifiable par un tiers (1.2). |
| [IETF RFC 7515, JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) | Signature d'un contenu JSON et sa vérification (1.2). |
| [IETF RFC 9901, Selective Disclosure for JSON Web Tokens (SD-JWT)](https://www.rfc-editor.org/rfc/rfc9901) | Empreintes salées : on signe tout, on ne dévoile qu'une partie, et chaque donnée cachée reste vérifiable (1.4). |
| [ETSI TS 119 182-1, JAdES](https://www.etsi.org/deliver/etsi_ts/119100_119199/11918201/01.02.01_60/ts_11918201v010201p.pdf) | Signature avancée au format JSON, avec un niveau d'archivage à long terme (B-LTA) par horodatages successifs (1.3, durée de la preuve). |
| [ETSI TS 119 511 V1.1.1 (2019-06), version imposée par le règlement d'exécution 2025/1946](https://www.etsi.org/deliver/etsi_ts/119500_119599/119511/01.01.01_60/ts_119511v010101p.pdf) | Exigences pour les prestataires de conservation à long terme des signatures (1.3, piste du prestataire de sauvegarde). |

---

Sources : textes publiés au Journal officiel de l'UE (liens EUR-Lex dans l'annexe) et webcast public de l'atelier de la Commission du 4 décembre 2026 (https://webcast.ec.europa.eu/technical-workshop-digital-product-passport-system-under-the-construction-products-regulation-2026-12-04), ordre du jour et diapositives publiés sur la page de l'atelier. Cette fiche est une lecture personnelle des textes publics. Elle ne préjuge pas des choix de la Commission.

<div align="center">

<sub><a href="DATA_PROCESSING.md">English</a> · <b>Français</b></sub>

# Traitement des données — catégories, finalités, flux

</div>

> Lisez d’abord [`README_FR.md`](README_FR.md), en particulier la distinction
> entre **fusionné** et **déployé**. Chaque contrôle daté porte sur la
> configuration examinée à cette date.

---

## Clés API selon votre usage

**Pour essayer NeoMundi avec une réponse existante, vous n’avez besoin d’aucune clé de fournisseur d’IA.** La console utilise votre clé d’essai NeoMundi. Pour générer une nouvelle réponse en direct, il faut aussi la clé du fournisseur choisi.

| Votre action | Ce que reçoit NeoMundi | Où va la clé ? |
| --- | --- | --- |
| Mesurer dans la console d’essai | La question et la réponse que vous collez, ainsi que leurs longueurs | La console transmet la clé NeoMundi à l’API dans l’en-tête `X-API-Key`. |
| Exporter une preuve disponible | L’identifiant de la mesure et la demande d’export | La console réutilise la clé NeoMundi. Le navigateur télécharge le fichier. |
| Vérifier publiquement la preuve | L’identifiant de vérification | Aucune clé. La console ne renvoie pas votre fichier. |
| Générer une réponse en direct | Votre demande, son contexte éventuel et la clé du fournisseur dans le champ `provider_api_key` | La clé NeoMundi authentifie la requête. NeoMundi utilise l’autre clé pour appeler le fournisseur choisi (§3.2). |

**Dans l’onglet.** Après activation automatique, la console peut garder la clé d’essai en mémoire pendant cinq minutes pour la première mesure. Si celle-ci est enregistrée et permet un export, un nouveau délai de cinq minutes commence pour l’export. La console efface cette copie après l’export réussi, à la sortie ou à l’expiration du délai. **Cela ne révoque pas la clé.** Une copie que vous avez faite dans le presse-papiers ou reçue par courriel après validation manuelle peut subsister.

**Dans le portail.** La fiche de la clé NeoMundi contient son empreinte, son préfixe, ses huit derniers caractères et des données d’usage. Vous pouvez la révoquer ou la renouveler. La révocation déclenche une demande d’invalidation du cache d’accès, dont la durée par défaut est de 30 secondes. Une fiche révoquée peut rester dans le portail jusqu’à l’[effacement du compte](DATA_RETENTION_FR.md#2-ce-qui-est-effacé).

**Dans les journaux.** Le relevé de mesure ne prévoit aucun champ pour la clé du fournisseur. Les refus d’accès peuvent laisser une trace du motif, du type de clé, de la route et de l’adresse IP. Certains résultats conservent des extraits de texte (§1). Ne collez jamais de clé dans le texte à mesurer. Les contrôles ne permettent pas de fixer un délai précis d’effacement en mémoire de la clé fournisseur, ni une durée de conservation des journaux techniques ou des copies chez le fournisseur. Les clés enregistrées dans n8n ou votre application MCP dépendent aussi de ses propres réglages.

*Contrôle du 24 décembre 2026 effectué sur le code et avec des données fictives. Il couvre le parcours d’essai, le masquage de formats de clés reconnus et les sorties testées. La conservation dans les systèmes externes reste à vérifier séparément.*

## 1. Catégories

| Catégorie | Ce dont il s'agit | Où elle réside |
|---|---|---|
| **Données de compte** | courriel, nom, adresse postale, numéro de TVA, téléphone, langue | base du portail |
| **Identifiants d'accès** | empreinte du mot de passe, empreintes, préfixes et huit derniers caractères des clés API, jetons de réinitialisation | base du portail |
| **Contenu soumis** | l'invite, la réponse, et les documents joints pour l'ancrage | voir §3 — le traitement diffère selon le chemin |
| **Résultats de mesure** | scores, décisions, explications et, selon l’analyse, citations et extraits de réponses ou de documents | base de mesure |
| **Pièces comptables** | factures, portefeuilles, transactions, virements | base du portail |
| **Journaux techniques** | identifiants de requête, durées, états d'erreur | journaux serveur |

Un extrait peut reproduire un texte court en entier. Évitez de transmettre
des secrets ou des données personnelles inutiles à la mesure.

⚠ Une mesure sur 927 réponses réelles a établi que **720 d'entre elles
portaient de tels extraits**, et que **69,6 %** de ces extraits provenaient
d'un repli mécanique recopiant les trois premières phrases de la réponse dès
que l'évaluateur n'avait rien désigné. **Ce repli a été retiré** — voir
[`DATA_RETENTION_FR.md`](DATA_RETENTION_FR.md) §4. **Déployé le
13 novembre 2026**. Ce constat concerne uniquement ce mécanisme de repli.

## 2. Finalités

| Finalité | Catégorie |
|---|---|
| Faire fonctionner le service de mesure | contenu soumis, données de compte |
| Authentification et application des quotas | identifiants, données de compte |
| Conservation des pièces comptables antérieures | données de compte, pièces comptables |
| Traçabilité et vérification des preuves | résultats de mesure et métadonnées |
| Campagnes scientifiques de NeoMundi | échanges produits pour ces expériences |
| Sécurité et enquête sur les abus | journaux techniques |

⚠ **Aucune facturation n'est actuellement effectuée.** La finalité
ci-dessus est la *conservation* de pièces comptables émises antérieurement,
non une activité de facturation active : depuis le 13 novembre 2026, le
service en fonctionnement **refuse** d'émettre une facture tant qu'aucun
émetteur n'est arrêté, plutôt que de produire une pièce comptable
incomplète.

Lorsque son protocole le nécessite, NeoMundi peut conserver les questions et
réponses intégrales de ses propres expériences pour reproduire et vérifier
les résultats. Cette finalité n’autorise pas à verser les échanges de tiers
dans ce corpus ni à les publier. L’utilisation du service ou d’un assistant
public ne vaut pas participation à ces campagnes. Voir
[`DATA_RETENTION_FR.md`](DATA_RETENTION_FR.md) §3.

## 3. Flux — la distinction qui compte le plus

🔴 **Deux choses très différentes sont parfois appelées « envoyer des
données à un fournisseur ». Elles ne doivent pas être lues comme une seule.**

### 3.1 Les appels que **NeoMundi** initie, avec **ses** identifiants

Pour mesurer, le service peut appeler un évaluateur. Certains s'exécutent
sur une infrastructure que nous contrôlons ; d'autres non.

| Canal | Où il s'exécute | Le contenu sort-il ? |
|---|---|---|
| Stabilité | nos serveurs | non |
| Cohérence | 🔴 **le service d'inférence de notre hébergeur** — la version 0.4 de cette page disait « modèle sur nos propres serveurs » et « non » ; la configuration déployée dit le contraire | **oui — vers notre hébergeur** |
| Risque sémantique | service d'inférence de notre hébergeur | oui — vers notre hébergeur |
| Factualité / instabilité | service d'inférence de notre hébergeur | oui — vers notre hébergeur |
| **Ancrage documentaire** *(optionnel)* | **prestataires hors de Suisse et hors de l'Union européenne** | **oui** |

⚠ **Où chaque évaluateur s'exécute réellement, revérifié le 14 novembre
2026.** Trois des quatre canaux ci-dessus sont servis par le service
d'inférence de notre hébergeur, et le conteneur d'inférence locale déclaré
dans notre fichier de déploiement est **arrêté depuis le 9 novembre 2026**.
Nous le publions parce qu'un lecteur ne peut pas le vérifier, et parce que la
version 0.4 de cette page se trompait sur la ligne de cohérence.

**Un garde encadre désormais ces appels.** Il combine une liste blanche
explicite et un contrôle de plausibilité de l'identifiant, et il s'applique
à **quatre** chemins de sortie. `openai` **n'est pas sur la liste blanche
par défaut**.

⚠ Le quatrième chemin — celui de la démonstration — n'a pas été trouvé en
lisant le code. Il l'a été par un **test structurel** qui analyse la source
et signale tout endroit où la simple présence d'un identifiant est traitée
comme une permission d'envoyer. **Déployé le 13 novembre 2026**, et
vérifié sur le service en fonctionnement : présenté avec un identifiant
`openai` bien formé, il refuse, motif `provider_not_allowed`. La liste
blanche réellement servie est `['cohere']`.

### 3.2 Les appels que **vous** initiez, avec **vos** identifiants

Sur `POST /v1/govern/stream`, vous fournissez **votre propre clé d'API de
fournisseur**. NeoMundi appelle alors **le fournisseur que vous avez
désigné**, avec **votre** clé, et mesure la réponse au fil de l'eau.

| | |
|---|---|
| **Ce qui est transmis** | votre invite, et le contexte que vous joignez |
| **À qui** | **le fournisseur que vous désignez** — une dizaine sont reconnus, situés notamment aux 🇺🇸 États-Unis et en 🇨🇳 Chine |
| **Avec quelle clé** | **la vôtre** |
| **Qui décide** | **vous**, à chaque requête |

🔴 **La liste blanche du §3.1 ne s'applique pas ici, délibérément.** Elle
encadre les appels que *nous* initions avec *nos* identifiants. Elle n'a pas
à arbitrer un appel que vous demandez, vers un fournisseur avec lequel
**vous** êtes en relation contractuelle.

**Conséquence :** pour ce chemin, le transfert hors de Suisse et hors de
l'Union européenne **dépend de votre choix de fournisseur**, et la relation
avec lui est **la vôtre**. Nous n'avons ni contrat avec lui, ni visibilité
sur ce qu'il fait de votre contenu.

### 3.3 Ce que la configuration déployée fait réellement

La version 0.1 disait que trois chemins d'évaluateur visaient un modèle
interne « par défaut », et que leur adresse était une variable de
configuration. C'était exact et **insuffisant** : nous avons depuis lu la
configuration déployée, et le défaut n'est pas ce qui tourne.

| Canal | Où il pointe réellement, en production |
|---|---|
| **Cohérence / plongements** | 🔴 **le service d'inférence de notre hébergeur** — `api.infomaniak.com` |
| **Risque sémantique** | 🔴 **le service d'inférence de notre hébergeur** — `api.infomaniak.com` |
| Factualité | 🔴 **le service d'inférence de notre hébergeur** — `api.infomaniak.com`. La version 0.2 de cette page disait ce canal indisponible, sur la foi d'une sonde de supervision qui était fausse |

🔴 **Les trois sortent donc de la machine**, vers le seul fournisseur
avec lequel nous avons un accord. Les versions 0.2 à 0.4 de cette page
disaient « deux des trois », parce qu'elles comptaient le canal de factualité
comme indisponible. Il ne l'est pas. La destination est une **variable de
configuration**, pas une constante de code : le garde du §3.1 protège contre
les envois vers des **fournisseurs nommés**, pas contre des **destinations
arbitraires**.

**Qui examine un déploiement précis devrait lire ces adresses plutôt que les
déduire de cette page** — y compris celui-ci, qui décrit le déploiement
mesuré le 13 novembre 2026.

## 4. Destinataires

Voir [`SUBPROCESSORS_FR.md`](SUBPROCESSORS_FR.md).

## 5. Qui répond de ces traitements

**NeoMundi Recherche**, association régie par la loi du 1er juillet 1901,
RNA `W563015824`, 29 rue Tronchet, 75008 Paris — voir
[`README_FR.md`](README_FR.md).

Cela couvre les traitements décrits sur cette page, **dans la limite de ceux
qui sont effectivement opérés**. Cela ne s'étend pas aux appels du §3.2, que
vous initiez avec vos propres identifiants vers un fournisseur avec lequel
vous êtes en relation contractuelle.

🔴 **Désigner un responsable n'est pas une appréciation de licéité.** Ces
pages décrivent une réalité technique ; elles ne sont **pas** l'information
due par un responsable au titre des articles 13 et 14 du RGPD, et elles ne
prétendent pas l'être. Cette information est un document distinct, et
l'écrire n'est pas un travail d'ingénierie. Ce qui reste ouvert figure dans
[`KNOWN_LIMITATIONS_FR.md`](KNOWN_LIMITATIONS_FR.md).

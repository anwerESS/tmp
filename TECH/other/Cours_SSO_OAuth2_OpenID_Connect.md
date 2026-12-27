# Comprendre le SSO, OAuth 2.0 et OpenID Connect

**Cours illustré · Identité et sécurité des applications web**  
Français • Vocabulaire technique en anglais • Sans langage ni framework

> **Le scénario** — Tu ouvres un portail de rapports. Ton prénom s’affiche sans saisie de mot de passe. Tu lis le rapport 42, mais son export renvoie `403 Forbidden`. Après un F5, tu restes connecté. Comment expliquer ces quatre observations ?

Tu vas suivre une même connexion depuis la première requête du navigateur jusqu’au contrôle des droits dans l’API. À la fin, tu pourras dessiner le parcours de mémoire et distinguer ce que prouvent les traces de ce qui reste à vérifier côté serveur.

**Mode de lecture** — Utilise un aperçu Markdown compatible Mermaid pour afficher les schémas. Chaque diagramme est accompagné d’une explication. Les domaines `.example`, identifiants et jetons sont fictifs. Les valeurs courtes servent à suivre les échanges sur papier. Elles ne conviennent pas en production.

## Sommaire

| Parcours | Chapitres | Objectif |
|---|---|---|
| 01 · Les bases | [Identité](#identite) · [Sessions](#sessions) · [SSO](#sso) | Expliquer une connexion silencieuse |
| 02 · Les échanges | [OAuth et OIDC](#oauth) · [Tokens](#tokens) · [Connexion HTTP](#flux) | Suivre une redirection puis un appel API |
| 03 · Les contrôles | [State, nonce et PKCE](#controles) · [JWT](#jwt) · [Permissions](#droits) | Comprendre ce que chaque acteur vérifie |
| 04 · Le cycle de vie | [Stockage](#stockage) · [Renouvellement](#refresh) · [Entreprise](#entreprise) | Comparer les architectures et les protocoles |
| 05 · La pratique | [Ateliers](#ateliers) · [Diagnostic](#diagnostic) · [Quiz](#quiz) · [Mémo et références](#memo) | Lire des traces et expliquer une anomalie |

---

<a id="identite"></a>
## 01 · Qui es-tu et que peux-tu faire ?

**IAM** signifie *Identity and Access Management*. C’est l’ensemble des moyens utilisés pour créer des identités, vérifier qui se connecte, attribuer des droits puis les retirer.

Imagine qu’Anouar rejoigne une équipe d’audit. Un administrateur crée son compte et l’ajoute au groupe des lecteurs. Le lendemain, Anouar ouvre le portail.

| Étape | Question | Dans le portail |
|---|---|---|
| *Provisioning* | Comment le compte et ses droits sont-ils créés ? | Le compte rejoint le groupe `audit-readers` |
| *Identification* | Quelle identité est annoncée ? | Le compte indique `user-42` |
| *Authentication* ou AuthN | Quelle preuve confirme cette identité ? | Le fournisseur d’identité valide une preuve de connexion |
| *Authorization* ou AuthZ | Quelle action est permise sur cette ressource ? | Lire le rapport 42 est permis, l’export est refusé |
| *Auditing* | Quelle décision a été prise et quand ? | Le journal mentionne le refus, la ressource et un identifiant de requête |
| *Deprovisioning* | Que se passe-t-il au départ de l’équipe ? | Le groupe est retiré et les accès actifs sont réévalués |

```mermaid
flowchart TD
    A["Demande de lecture du rapport 42"] --> B{"Preuve valide pour cette API ?"}
    B -->|Non| C["401 · Authentification requise"]
    B -->|Oui| D{"Lecture du rapport 42 permise ?"}
    D -->|Non| E["403 · Accès refusé"]
    D -->|Oui| F["200 · Rapport retourné"]
```

Le schéma représente une API protégée par *Bearer Token*. Une application web peut aussi rediriger le navigateur vers une page de connexion. Une API peut masquer l’existence d’une ressource par un `404`.

**MFA — Multi-Factor Authentication.** Un mot de passe mobilise quelque chose que tu connais. Une clé de sécurité mobilise quelque chose que tu possèdes. Une empreinte relève de ce que tu es. Deux mots de passe utilisent le même type de facteur. Une application sensible peut demander une preuve supplémentaire au moment de valider une opération. On parle de *step-up authentication*.

> **À retenir** — Le prénom dans le header montre ce que l’interface sait afficher. Seule la décision du serveur établit si l’action demandée est autorisée.

<a id="sessions"></a>
## 02 · Comment le site te reconnaît à la deuxième requête

HTTP est *stateless*. Une requête ne transporte pas automatiquement le souvenir de la précédente. Le navigateur et le serveur utilisent donc un mécanisme pour rattacher plusieurs requêtes à une même session.

### Une session côté serveur

Après une connexion réussie, le serveur ouvre une entrée de session associée à `user-42`. Il transmet au navigateur un identifiant opaque et imprévisible. Voici une version abrégée de la réponse.

```http
HTTP/1.1 302 Found
Location: /reports
Set-Cookie: __Host-portal=SID_A; Path=/; Secure; HttpOnly; SameSite=Lax
```

Le navigateur suit la redirection. Si les règles du cookie le permettent, il ajoute lui-même le header `Cookie`.

```http
GET /reports HTTP/1.1
Host: portal.example
Cookie: __Host-portal=SID_A
```

Le serveur cherche `SID_A` dans son stockage, vérifie que la session est active et retrouve l’utilisateur. Le navigateur peut ainsi présenter une preuve de session sans connaître le contenu de la fiche serveur.

| Attribut | Effet concret |
|---|---|
| `Secure` | Réserve la transmission du cookie aux connexions sécurisées, généralement HTTPS |
| `HttpOnly` | Empêche la lecture du cookie par les API JavaScript comme `document.cookie` |
| `SameSite` | Limite l’envoi dans certains contextes entre sites. `Lax` permet notamment un retour par navigation de haut niveau en GET |
| `Path=/` | Couvre les chemins du site. Le chemin ne constitue pas une frontière de sécurité |
| Absence de `Domain` | Restreint le cookie à l’hôte qui l’a créé |
| `Max-Age` ou `Expires` | Fixe une durée côté navigateur. Le serveur peut invalider la session avant cette échéance |

**Pourquoi F5 ne déconnecte-t-il pas ?** F5 recharge la page et recrée la mémoire JavaScript. Le cookie peut rester disponible et la session serveur peut rester active. Une autre explication possible est une nouvelle connexion automatique grâce au SSO. Pour les distinguer, il faudra observer les redirections.

<a id="sso"></a>
## 03 · SSO et fédération

Le *Single Sign-On* est l’expérience qui permet d’accéder à plusieurs applications après une authentification initiale. Un *Identity Provider* ou **IdP** authentifie l’utilisateur. Chaque application lui fait confiance selon des règles configurées à l’avance.

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant A as Portail A
    participant I as Identity Provider
    participant B as Portail B
    U->>A: Ouvre le portail A
    A-->>U: Redirection vers IdP
    U->>I: Première authentification
    I-->>U: Session SSO et retour vers A
    U->>A: Termine la connexion à A
    U->>B: Ouvre le portail B
    B-->>U: Redirection vers IdP
    U->>I: Présente le cookie du site IdP
    I-->>U: Session reconnue et retour vers B
    U->>B: Termine la connexion à B
```

Dans ce schéma, l’utilisateur représente aussi son navigateur. Trois sessions peuvent coexister, une chez l’IdP et une dans chaque portail. Le navigateur envoie le cookie de l’IdP à l’IdP. Le portail B peut ouvrir sa propre session sans lire le cookie de A.

**Federation** désigne la relation de confiance entre systèmes d’identité. Par exemple, un logiciel SaaS accepte les identités de ton entreprise. Il connaît l’émetteur autorisé, les clés de vérification et les paramètres de l’application. Le SSO est une expérience que cette relation peut faciliter.

**Pourquoi une nouvelle demande de MFA ?** Le portail B peut exiger une authentification plus récente ou un niveau de preuve supérieur. Une session SSO active ne garantit donc pas un accès silencieux à tous les services.

---

<a id="oauth"></a>
## 04 · OAuth 2.0 et OpenID Connect

### Le problème que résout OAuth

Tu autorises un outil de planification à consulter ton calendrier. Tu souhaites lui permettre de lire les créneaux libres sans lui donner ton mot de passe ni le droit d’effacer les rendez-vous. OAuth 2.0 organise cette délégation d’accès.

Dans notre portail, le même modèle permet au client de lire des rapports via une API.

| Acteur | Nom anglais | Exemple |
|---|---|---|
| Personne concernée par l’accès | *Resource Owner* | Anouar dans notre exemple de délégation |
| Application qui demande l’accès | *Client* | Le portail |
| Service qui délivre les tokens | *Authorization Server* ou AS | `login.example` |
| Service qui protège les données | *Resource Server* ou RS | `api.example` |
| Logiciel qui suit les redirections | *User Agent* | Le navigateur |

**OpenID Connect**, abrégé **OIDC**, ajoute à OAuth une manière standard pour le client de vérifier l’identité de l’utilisateur. Avec OIDC, le fournisseur s’appelle aussi *OpenID Provider* ou **OP**, et le client *Relying Party* ou **RP**.

```mermaid
flowchart TD
    C["Client · Portail"] -->|"Demande avec scope openid"| O["OpenID Provider"]
    O -->|"ID Token pour le portail"| C
    O -->|"Access Token destiné à API"| C
    C -->|"Access Token"| R["Resource Server · API"]
    R -->|"Rapports autorisés"| C
```

Le dessin résume les rôles. Le chapitre 6 détaille le passage intermédiaire par un code.

### Lire une demande de scopes

```text
scope=openid profile email reports.read
```

- `openid` indique une demande OpenID Connect.
- `profile` demande l’accès à des informations de profil, dont le prénom.
- `email` demande les informations liées à l’adresse électronique.
- `reports.read` est une permission définie pour notre API fictive.

Les informations effectivement retournées dépendent des règles du fournisseur et de l’autorisation accordée. Une entreprise peut préautoriser son portail, sans écran de consentement à chaque connexion.

### Quel flow pour quel besoin ?

| Situation | Flow | Raisonnement |
|---|---|---|
| Utilisateur dans une application web ou mobile | *Authorization Code Flow* avec PKCE | Une personne se connecte et le client échange un code |
| Batch nocturne qui agit en son propre nom | *Client Credentials* | Un service confidentiel s’authentifie pour obtenir son propre accès |
| Téléviseur avec saisie difficile | *Device Authorization Grant* | L’utilisateur confirme la demande sur un autre appareil |
| Accès utilisateur à prolonger | *Refresh Token Grant* | Le client renouvelle son accès si les règles l’autorisent |

Un *public client*, comme une SPA livrée au navigateur, ne peut pas protéger durablement un secret embarqué. Un *confidential client* exécuté sur un serveur peut protéger des identifiants. Le `client_id` identifie l’application et peut être public.

**À reconnaître dans les anciens cours** — L’*Implicit Flow* expose les tokens dans la réponse de redirection et est déconseillé pour les nouveaux projets. Le *Resource Owner Password Credentials Grant*, qui confie le mot de passe au client, est proscrit par les recommandations de sécurité OAuth actuelles.

<a id="tokens"></a>
## 05 · Les trois tokens et le code

| Élément | Qui l’utilise ? | À quel moment ? | Ce qu’il permet |
|---|---|---|---|
| `code` | Client auprès du *Token Endpoint* | Une seule fois au retour du SSO | Obtenir les tokens selon les conditions de la demande |
| `id_token` | Client OIDC | À la connexion et parfois au renouvellement | Vérifier l’authentification de l’utilisateur |
| `access_token` | Client auprès de l’API cible | Lors des appels protégés | Présenter une autorisation d’accès |
| `refresh_token` | Client auprès du *Token Endpoint* | Lorsque l’accès doit être renouvelé | Obtenir un nouvel Access Token si le grant reste valable |

**Le mot Bearer** signifie que la possession du token suffit généralement à le présenter. Le client et le serveur doivent donc le protéger pendant son transport et son stockage. Certains systèmes lient les tokens à une clé du client pour exiger une preuve supplémentaire.

**Format et rôle** — Un ID Token OIDC est un JWT. Un Access Token peut être un JWT ou une référence opaque. Un Refresh Token peut aussi être opaque. Même si deux valeurs ont l’apparence d’un JWT, leurs destinataires et leurs règles de validation peuvent différer.

> **Question de contrôle** — L’ID Token contient `role=ADMIN`. Puis-je le présenter à l’API pour exporter un rapport ?  
> **Réponse** — L’API attend un Access Token destiné à cette API. Elle applique ensuite ses propres règles d’export. La présence d’un rôle dans une autre preuve ne suffit pas.

---

<a id="flux"></a>
## 06 · Une connexion complète, requête par requête

Tu cliques sur **Voir le rapport 42**. Tu as déjà une session chez le fournisseur SSO, mais le portail ne te connaît pas encore. Quelques instants plus tard, le rapport apparaît. Que s’est-il passé pendant le chargement ?

### Les lettres désignent des phases, les chiffres désignent des flèches

| Phase | Flèches | Ce qui se passe | Ce que tu vois |
|---|---|---|---|
| **A · Départ** | **1 → 2 → 3** | Le portail envoie ton navigateur vers le SSO | Chargement, puis passage possible par le domaine du SSO |
| **B · Retour** | **4 → 5** | Le SSO renvoie ton navigateur au portail avec un code | Retour très rapide sur le portail |
| **C · Échange** | **6 → 7** | Le portail échange le code contre des tokens | Le navigateur attend la réponse à la requête 5 |
| **D · Rapport** | **8 → 9 → 10 → 11 → 12** | Le portail ouvre ta session, récupère les données et affiche la page | Le rapport apparaît à la dernière étape |

Les numéros **1 à 10** correspondent au schéma initial. Les deux dernières réponses portent maintenant les numéros **11** et **12**.

### Qui parle à qui ?

| Acteur | Adresse dans cet exemple | Ce qu’il fait |
|---|---|---|
| **Navigateur** | Chrome, Firefox ou Edge sur ton poste | Envoie les requêtes de navigation, suit les redirections, garde les cookies et affiche la page |
| **Portail** | `portal.example` | Backend du site. Il joue le rôle de client OIDC, garde les tokens et prépare la page |
| **SSO** | `login.example` | Fournisseur d’identité, aussi appelé IdP ou OpenID Provider. Il reconnaît l’utilisateur et délivre le code puis les tokens |
| **API** | `api.example` | Serveur qui contrôle les droits et fournit les données du rapport |

> **Dans cet exemple, le client OIDC est le backend du portail.** Ton navigateur ne reçoit jamais les trois tokens. Dans l’application du chapitre 10, une partie du travail revient au frontend. On verra plus bas ce que ça change dans F12.

### Comment lire les flèches HTTP

- **Flèche pleine** — Une requête. `GET` demande ici une page ou une ressource. `POST` transmet ici les données nécessaires à un échange.
- **Flèche pointillée** — Une réponse. `200 OK` indique un succès. `302 Found` indique ici une redirection. Le header `Location` contient la prochaine adresse.
- **Flèche qui revient sur le même acteur** — Un calcul ou une vérification interne. Aucun appel HTTP supplémentaire.
- **Écran** — Ce que tu remarques en utilisant le site. **F12** — Ce que ton navigateur échange réellement, même si cela dure trop peu de temps pour être visible à l’écran.

**Le déclic** — Quand le SSO répond « va à cette adresse », le navigateur lit `Location` puis envoie lui-même une nouvelle requête. C’est pourquoi une redirection occupe deux flèches, par exemple **4 et 5**.

### Vue d’ensemble · Suis les lettres de haut en bas

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant P as Portail
    participant S as SSO
    participant R as API
    Note over N,R: A · Départ vers le SSO
    N->>P: 1. GET /reports/42
    P-->>N: 2. 302 vers le SSO
    N->>S: 3. GET /authorize
    Note over N,R: B · Retour avec le code
    S-->>N: 4. 302 vers le callback
    N->>P: 5. GET /callback avec code et state
    P->>P: Vérifier state
    Note over N,R: C · Le navigateur attend
    P->>S: 6. POST /token
    S-->>P: 7. 200 avec les tokens
    P->>P: Valider ID Token et nonce
    Note over N,R: D · Session puis rapport
    P-->>N: 8. 302 avec cookie de session
    N->>P: 9. GET /reports/42 avec cookie
    P->>R: 10. GET /reports/42 avec Bearer
    R-->>P: 11. 200 avec données JSON
    P-->>N: 12. 200 avec page HTML
```

**12 flèches réseau = 6 requêtes et 6 réponses.** Une requête peut rester en attente pendant que le serveur effectue une autre requête.

| Requête | Sa réponse | Ce que le navigateur voit dans F12 → Network |
|---|---|---|
| **1** · GET du rapport sans session | **2** · 302 | Une ligne `/reports/42` avec le statut 302 |
| **3** · GET de la demande SSO | **4** · 302 | Une ligne `/authorize` avec le statut 302 |
| **5** · GET du callback | **8** · 302 | Une ligne `/callback` en attente pendant 6 et 7, puis 302 |
| **6** · POST pour obtenir les tokens | **7** · 200 | Invisible, échange entre le portail et le SSO |
| **9** · GET du rapport avec session | **12** · 200 | Une ligne `/reports/42` en attente pendant 10 et 11, puis 200 |
| **10** · GET des données métier | **11** · 200 | Invisible, échange entre le portail et l’API |

Les extraits suivants utilisent HTTPS et une notation HTTP/1.1 simplifiée. Les valeurs sont fictives et certains headers sont omis. Les deux longues URL de la phase A sont abrégées dans les blocs HTTP et détaillées juste en dessous.

---

### A · Flèches 1 à 3 — Comment arrives-tu chez le SSO ?

#### 1 · Navigateur → Portail · Requête GET

Tu ouvres `https://portal.example/reports/42`. Ton navigateur demande la page. Il ne dispose pas encore d’un cookie de session valide pour ce portail.

```http
GET /reports/42 HTTP/1.1
Host: portal.example
```

**À l’écran** — Tu vois le chargement du site. **Dans F12** — La première ligne `/reports/42` apparaît.

**Dans le portail** — Le backend prépare une transaction temporaire. Il mémorise la destination `/reports/42`, crée `state=S1`, `nonce=N1` et un `code_verifier` privé. Il calcule le `code_challenge` à partir du verifier. Pour retrouver cette transaction au retour, il utilise ici un cookie temporaire `TX1`.

#### 2 · Portail → Navigateur · Réponse 302 à la requête 1

Le portail dit au navigateur « avant de te donner le rapport, rends-toi chez le fournisseur d’identité ».

```http
HTTP/1.1 302 Found
Set-Cookie: tx=TX1; Path=/; Secure; HttpOnly; SameSite=Lax
Location: https://login.example/authorize?...
```

**À l’écran** — Aucun bouton à cliquer. **Dans F12** — Ouvre la ligne 1, puis *Headers → Response Headers*. Le header `Location` contient la destination complète. Le navigateur conserve `TX1` pour le portail.

#### 3 · Navigateur → SSO · Requête GET

Le navigateur suit `Location`. Il transmet les paramètres préparés par le portail. Pour `login.example`, il possède déjà le cookie SSO d’une connexion précédente.

```http
GET /authorize?... HTTP/1.1
Host: login.example
Cookie: sso=SSO_A
```

**Le contenu de `?...`** — Ces mêmes paramètres se trouvent dans le `Location` de 2 et dans la *Query String* de 3. Les valeurs sont affichées décodées pour faciliter la lecture.

| Paramètre | Valeur | Ce que le portail demande |
|---|---|---|
| `response_type` | `code` | « Renvoie-moi un code » |
| `client_id` | `portal-web` | « Voici mon identifiant d’application » |
| `redirect_uri` | `https://portal.example/callback` | « Fais revenir le navigateur ici » |
| `scope` | `openid profile reports.read` | « Je demande l’identité, le profil et l’accès en lecture » |
| `state` | `S1` | « Rends-moi cette valeur dans le callback » |
| `nonce` | `N1` | « Place cette valeur dans l’ID Token » |
| `code_challenge` | `CHALLENGE_ABREGE` | « Garde cette empreinte pour l’échange de l’étape 6 » |
| `code_challenge_method` | `S256` | « Voici la méthode de calcul utilisée » |

**À l’écran** — L’adresse du SSO peut passer si vite que tu ne la remarques pas. **Dans F12** — Sélectionne `/authorize` puis *Query String Parameters*. Le cookie du portail `TX1` reste chez le portail. Seul le cookie applicable au SSO est envoyé ici.

> **Et si tu n’es pas encore connecté au SSO ?** Entre 3 et 4, le SSO peut renvoyer une page de connexion (`200 HTML`). Tu saisis tes identifiants sur le site du SSO. Le navigateur soumet généralement un formulaire par `POST` au SSO. Une étape MFA peut suivre. Les URL et le nombre de requêtes varient selon le fournisseur. Après succès, le parcours reprend à 4.

### B · Flèches 4 et 5 — Comment le code arrive-t-il au portail ?

#### 4 · SSO → Navigateur · Réponse 302 à la requête 3

Le SSO reconnaît ta session et autorise la demande. Il **crée** un code temporaire `C1` et **recopie** le `state=S1` reçu à l’étape 3.

```http
HTTP/1.1 302 Found
Location: https://portal.example/callback?code=C1&state=S1
```

**À l’écran** — Le navigateur repart automatiquement vers le portail. **Dans F12** — Le `Location` se trouve dans la réponse de `/authorize`. Le code arrive d’abord au navigateur.

#### 5 · Navigateur → Portail · Requête GET

Le navigateur reprend l’adresse exacte reçue à l’étape 4. Comme il revient chez `portal.example`, il joint le cookie temporaire reçu à l’étape 2.

```http
GET /callback?code=C1&state=S1 HTTP/1.1
Host: portal.example
Cookie: tx=TX1
```

**À l’écran** — L’URL du callback peut apparaître brièvement. Tu n’as rien à saisir. **Dans F12** — La ligne `/callback` attend sa réponse.

**Dans le portail** — Grâce à `TX1`, le backend retrouve la transaction. Il compare le `state` reçu au `S1` qu’il avait conservé. Si la comparaison échoue, il s’arrête. Si elle réussit, il peut utiliser `C1`. Cette comparaison est locale.

> La requête **5 reste ouverte**. Le navigateur ne connaît pas encore le résultat. Le portail lui répondra à l’étape **8**.

### C · Flèches 6 et 7 — Comment le portail obtient-il les tokens ?

#### 6 · Portail → SSO · Requête POST

Cette fois, c’est **le serveur du portail** qui envoie une requête HTTPS au serveur SSO. Il transmet le code reçu en 5 et le verifier gardé depuis la phase A. Dans cet exemple, il s’authentifie aussi comme application confidentielle avec le header `Basic`.

```http
POST /token HTTP/1.1
Host: login.example
Authorization: Basic VALEUR_MASQUEE
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=C1&redirect_uri=https%3A%2F%2Fportal.example%2Fcallback&code_verifier=VERIFIER_ABREGE
```

| Élément envoyé | Signification |
|---|---|
| `Authorization: Basic …` | Identifiants de l’application cliente dans cet exemple. Le mot de passe de l’utilisateur ne circule pas ici |
| `grant_type=authorization_code` | Le portail demande l’échange d’un code |
| `code=C1` | Code à usage unique reçu au callback |
| `redirect_uri` | Même adresse de retour qu’en 3, encodée pour le formulaire |
| `code_verifier` | Valeur qui permet au SSO de retrouver le challenge de 3 |

Le SSO vérifie le client, le code, sa durée de validité, son usage unique, l’adresse de retour et PKCE.

**À l’écran** — Toujours en chargement. **Dans F12** — Aucune nouvelle ligne `POST /token`. Le navigateur attend encore la réponse à 5.

#### 7 · SSO → Portail · Réponse 200 à la requête 6

Le SSO renvoie du JSON au backend. Dans notre scénario, il accorde aussi un Refresh Token, ce qui dépend de sa configuration.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "openid profile reports.read",
  "access_token": "AT1",
  "id_token": "ID1",
  "refresh_token": "RT1"
}
```

- **`ID1`** permet au portail de vérifier ton identité. Dans son contenu signé, le portail doit retrouver le `nonce=N1` envoyé en 3.
- **`AT1`** servira à appeler l’API en 10. Dans cet exemple, il est valable 300 secondes.
- **`RT1`** pourra servir plus tard à renouveler l’accès.

**À l’écran et dans F12** — Le JSON reste entre serveurs. Le portail valide l’ID Token, notamment sa signature, l’émetteur, l’audience, l’expiration et le nonce. Il crée ensuite une session authentifiée `SID_A` et garde les tokens côté serveur.

### D · Flèches 8 à 12 — Comment le rapport s’affiche-t-il ?

#### 8 · Portail → Navigateur · Réponse 302 à la requête 5

Le portail peut enfin répondre au callback. Il ferme la transaction temporaire, donne au navigateur un cookie de session et le renvoie à la page demandée au départ.

```http
HTTP/1.1 302 Found
Set-Cookie: tx=; Max-Age=0; Path=/; Secure; HttpOnly; SameSite=Lax
Set-Cookie: __Host-portal=SID_A; Path=/; Secure; HttpOnly; SameSite=Lax
Location: /reports/42
```

**À l’écran** — Retour à l’adresse du rapport, sans `code` ni `state`. **Dans F12** — La ligne `/callback` se termine avec `302`. Les headers `Set-Cookie` et `Location` sont dans sa réponse.

#### 9 · Navigateur → Portail · Requête GET

```http
GET /reports/42 HTTP/1.1
Host: portal.example
Cookie: __Host-portal=SID_A
```

**Pourquoi redemander la même page qu’en 1 ?** À l’étape 1, le portail ignorait qui tu étais. Maintenant, `SID_A` lui permet de retrouver ta session et les tokens correspondants.

**À l’écran** — Le rapport charge. **Dans F12** — Une deuxième ligne `/reports/42` apparaît. Elle se terminera à l’étape 12.

#### 10 · Portail → API · Requête GET

```http
GET /reports/42 HTTP/1.1
Host: api.example
Authorization: Bearer AT1
```

**À l’écran** — Le chargement continue. **Dans F12** — Aucun appel direct à `api.example`. Compare les étapes 9 et 10. Le chemin est identique, mais le destinataire et la preuve changent. Le navigateur envoie un **cookie au portail**. Le portail présente un **Access Token à l’API**.

#### 11 · API → Portail · Réponse 200 à la requête 10

L’API valide `AT1` et contrôle le droit de lire le rapport 42. Elle renvoie les données au portail.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"title":"Rapport de décembre","status":"Validé"}
```

**À l’écran et dans F12** — Ces données brutes restent entre serveurs. Le portail utilise le JSON pour préparer la page. Si l’API refuse l’accès, le portail devra traiter ce refus.

#### 12 · Portail → Navigateur · Réponse 200 à la requête 9

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<h1>Rapport de décembre</h1>
<p>Statut : Validé</p>
```

**À l’écran** — Tu lis enfin **Rapport de décembre** et **Statut : Validé**. **Dans F12** — La seconde ligne `/reports/42` affiche `200`. Dans cet exemple, le serveur a préparé du HTML. Une application qui construit l’écran en JavaScript peut recevoir du JSON à la place.

---

### Exercice express · Reconstitue le diagramme avec F12

Dans un environnement de test autorisé, ouvre **Network → All** et active **Preserve log** avant de naviguer. Pour ce scénario précis, en ignorant les images, scripts et autres ressources, tu retrouverais quatre lignes principales.

```text
GET  portal.example/reports/42    302   (1 → 2)
GET  login.example/authorize      302   (3 → 4)
GET  portal.example/callback       302   (5 → 8)
GET  portal.example/reports/42    200   (9 → 12)
```

**Pourquoi quatre lignes alors que le diagramme a douze flèches ?** Chaque ligne réunit une requête et sa réponse. Quatre paires passent par le navigateur. Les deux autres paires, **6–7** et **10–11**, se déroulent entre serveurs.

**Et si je vois `POST /sso/token` dans mon navigateur ?** Dans le cas du chapitre 10, le frontend reçoit le code et l’envoie à une Gateway avec le nonce. Ce POST du navigateur vers la Gateway peut apparaître dans F12. Si la Gateway effectue ensuite son propre `POST /token` vers l’IdP, ce deuxième échange reste invisible dans le navigateur. Regarde le **Host** pour savoir à quel serveur tu parles.

> **Pour retenir les quatre phases** — A, je pars chez le SSO. B, je reviens avec un code. C, le portail échange le code contre des tokens. D, le portail utilise l’Access Token et me renvoie le rapport.

### Pour aller plus loin · Comment le portail connaît-il les adresses du SSO ?

Cette configuration précède le parcours. La découverte peut se faire au démarrage ou être mise en cache. Elle ne s’ajoute donc pas systématiquement aux douze flèches.

Le portail est enregistré sous `portal-web` avec une adresse de retour autorisée, `https://portal.example/callback`. Le client connaît l’*issuer* attendu. À partir de cet émetteur de confiance, il peut récupérer le document de *Discovery*.

```http
GET /.well-known/openid-configuration HTTP/1.1
Host: login.example
```

Voici un extrait pédagogique de ce document. Les chemins varient d’un fournisseur à l’autre.

```json
{
  "issuer": "https://login.example",
  "authorization_endpoint": "https://login.example/authorize",
  "token_endpoint": "https://login.example/token",
  "userinfo_endpoint": "https://login.example/userinfo",
  "jwks_uri": "https://login.example/keys"
}
```

| Endpoint | Usage |
|---|---|
| `authorization_endpoint` | Démarrer l’autorisation en passant par le navigateur |
| `token_endpoint` | Échanger un code ou renouveler un accès |
| `userinfo_endpoint` | Obtenir des informations utilisateur autorisées avec un Access Token adapté |
| `jwks_uri` | Récupérer les clés publiques utilisées pour la vérification des signatures |

Avec *UserInfo*, le client vérifie que le `sub` reçu correspond à celui de l’ID Token avant d’utiliser les informations ensemble.

<a id="controles"></a>
## 07 · State, nonce et PKCE, trois contrôles à trois moments

| Valeur | Créée par | Où revient-elle ? | Qui compare quoi ? |
|---|---|---|---|
| `state` | Le client | Dans le callback | Le client retrouve la transaction liée au navigateur et vérifie la valeur retournée |
| `nonce` | Le client | Dans l’ID Token lorsque demandé | Le client OIDC vérifie la valeur signée avec celle attendue |
| `code` | L’Authorization Server | Dans le callback puis la requête de token | Le serveur vérifie que le code peut encore être échangé par ce client |
| `code_verifier` | Le client | Envoyé au Token Endpoint | Le serveur recalcule le challenge et le compare à celui associé au code |

### State · Reconnaître la bonne redirection

Imagine deux connexions en cours. L’onglet A attend `S1`. L’onglet B attend `S2`. Si le callback de A contient `S2`, A doit interrompre le traitement. Ce lien avec la transaction aide à prévenir le *login CSRF*, où une réponse non sollicitée serait associée au mauvais navigateur.

Utiliser une valeur imprévisible propre à chaque transaction. La route de retour peut être conservée côté client ou serveur sous cette référence. Une URL reçue du navigateur ne doit jamais devenir automatiquement une destination de redirection libre.

### Nonce · Reconnaître le bon ID Token

Un ID Token antérieur peut encore avoir une signature et une expiration valides. Si le client attend `N2` pour une nouvelle connexion et reçoit un ID Token contenant `N1`, il rejette cette réponse. C’est une protection contre le *replay* d’une preuve d’authentification.

Le nonce concerne la transaction d’authentification. Un appel de renouvellement ne déclenche pas automatiquement un nouveau login avec un nouveau nonce.

### PKCE · Lier le code à celui qui a démarré la demande

*Proof Key for Code Exchange* se prononce souvent « pixie ». Le client crée un `code_verifier` aléatoire, de forte entropie, propre à chaque transaction. Il envoie d’abord une valeur dérivée, le `code_challenge`.

```text
code_challenge = BASE64URL(SHA256(ASCII(code_verifier)))
```

La forme `S256` utilise Base64URL sans remplissage. Le verifier réel fait de 43 à 128 caractères autorisés. On confie cette génération à une bibliothèque adaptée.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Authorization Server
    C->>C: Créer verifier et calculer challenge
    C->>S: /authorize avec challenge et S256
    S->>S: Associer le challenge au code
    S-->>C: Retour avec code via navigateur
    C->>S: /token avec code et verifier
    S->>S: Recalculer le challenge
    alt Correspondance et autres contrôles valides
        S-->>C: Tokens
    else Échec
        S-->>C: Refus
    end
```

Un code isolé ne suffit donc pas à effectuer un échange protégé par PKCE. Le `client_secret`, lorsqu’il existe, sert à authentifier le client confidentiel. Le verifier est éphémère et propre à une demande. Les deux peuvent être utilisés ensemble.

**À mémoriser** — `state` accompagne le retour du navigateur. `nonce` accompagne la preuve d’identité. PKCE lie les deux étapes de l’échange de code. Ces mécanismes ont des protections qui se recoupent, sans rendre leurs valeurs interchangeables.

<a id="jwt"></a>
## 08 · Lire un JWT et savoir ce qu’il prouve

Un *JSON Web Token* est un format de transport de *claims*, des affirmations sur un sujet ou un événement. Un JWT signé au format compact JWS comporte trois segments séparés par des points.

```text
BASE64URL(header).BASE64URL(payload).BASE64URL(signature)
```

| Terme | Question traitée | Exemple |
|---|---|---|
| *Encoding* | Comment représenter des octets sous forme de texte ? | Base64URL |
| *Hashing* | Comment calculer une empreinte ? | SHA-256 |
| *Signing* | Comment détecter une modification et vérifier l’origine avec une clé de confiance ? | Signature RS256 |
| *Encryption* | Comment réserver la lecture au destinataire autorisé ? | JWE |
| *Transport security* | Comment protéger l’échange sur le réseau ? | HTTPS avec TLS |

Dans un JWT signé classique, le contenu du payload reste lisible par son détenteur. Un JWT chiffré au format compact JWE possède cinq segments. Le décodage seul ne valide aucune information.

### Exemple d’ID Token décodé

**Header**

```json
{
  "alg": "RS256",
  "kid": "signing-key-7",
  "typ": "JWT"
}
```

**Payload**

```json
{
  "iss": "https://login.example",
  "sub": "user-42",
  "aud": "portal-web",
  "given_name": "Anouar",
  "sid": "session-87",
  "amr": ["kerberos"],
  "auth_time": 1799999400,
  "iat": 1800000000,
  "exp": 1800007200,
  "nonce": "N1"
}
```

| Champ | Nom anglais | Lecture pratique |
|---|---|---|
| `iss` | Issuer | Qui a émis cette preuve ? |
| `sub` | Subject | Quel utilisateur chez cet émetteur ? Utiliser le couple `iss` et `sub` pour l’identifier dans le contexte du client |
| `aud` | Audience | À quel destinataire cette preuve s’adresse-t-elle ? Ici le client OIDC |
| `azp` | Authorized Party | Quel client est la partie autorisée, notamment dans certains cas à audiences multiples ? |
| `sid` | Session ID | À quelle session chez le fournisseur ce token est-il associé ? |
| `amr` | Authentication Methods References | Quelles méthodes ont été déclarées ? Leur vocabulaire peut dépendre de l’IdP |
| `acr` | Authentication Context Class Reference | Quel contexte d’authentification a été satisfait ? Une valeur interne exige la documentation du fournisseur |
| `auth_time` | Authentication Time | Quand l’utilisateur s’est-il authentifié ? |
| `iat` | Issued At | Quand ce token a-t-il été émis ? |
| `nbf` | Not Before | À partir de quand peut-on accepter ce token ? |
| `exp` | Expiration Time | À partir de quand faut-il le refuser ? |
| `jti` | JWT ID | Quel est l’identifiant du token, s’il est fourni ? |
| `at_hash` | Access Token Hash | Empreinte dérivée de l’Access Token associé, vérifiée selon le flow |
| `nonce` | Nonce | Cette preuve correspond-elle à la demande en cours ? |

Les dates JWT sont habituellement exprimées en secondes depuis le 1er janvier 1970 UTC. Dans cet exemple, `exp − iat = 7 200 s`, soit deux heures. `iat − auth_time = 600 s`, soit dix minutes. L’IdP a pu émettre un nouveau token en réutilisant une session antérieure.

**Attention au diagnostic** — Ces deux heures ne renseignent ni sur la durée de l’Access Token ni sur celle de la session SSO.

### Vérifier la signature avec JWKS

Une *JSON Web Key* ou JWK décrit une clé. Un *JSON Web Key Set* ou JWKS rassemble plusieurs clés. Dans notre exemple, l’IdP signe avec une clé privée et publie les clés publiques nécessaires à la vérification.

```mermaid
flowchart TD
    A["Issuer configuré et approuvé"] --> B["Discovery puis jwks_uri"]
    B --> C["Clés publiques en cache"]
    D["JWT reçu avec kid"] --> E["Sélection de la clé compatible"]
    C --> E
    E --> F{"Signature et algorithme valides ?"}
    F -->|Non| G["Rejeter"]
    F -->|Oui| H["Vérifier type, issuer, audience et dates"]
    H --> I["Appliquer les contrôles du contexte"]
```

Le `kid` aide à sélectionner une clé pendant une *key rotation*. Le validateur part d’un émetteur configuré et d’algorithmes autorisés. Il ne fait pas confiance à une URL ou à un algorithme uniquement parce que le token les propose. Les champs `x5t` et `x5t#S256`, parfois visibles dans un header, sont des empreintes de certificats.

**Deux politiques de validation** — Le client vérifie un ID Token selon OIDC, notamment l’audience du client et le nonce attendu. L’API vérifie un Access Token selon son profil, notamment l’audience de l’API et les droits. Une signature correcte avec la mauvaise audience doit conduire à un refus.

**Et si l’Access Token est opaque ?** L’API peut appeler un endpoint d’*introspection* protégé. Le serveur indique si le token est actif et retourne les attributs autorisés. L’API contrôle encore leur adéquation avec la requête. Un cache réduit les appels réseau mais peut retarder la prise en compte d’une révocation.

---

<a id="droits"></a>
## 09 · Scopes, roles et permissions

Un utilisateur peut être authentifié, avoir un token valide et rester incapable d’exporter un rapport. Pour comprendre pourquoi, il faut distinguer plusieurs niveaux.

| Notion | Exemple | Question |
|---|---|---|
| *Scope* | `reports.read` | Quelle capacité a été accordée à ce client pour cet accès ? |
| *Role* | `AUDITOR` | Quelle fonction l’utilisateur ou le service possède-t-il ? |
| *Group* | `audit-paris` | À quel collectif appartient le compte ? |
| *Permission* | `export report 42` | L’action précise est-elle autorisée ? |
| *Policy* | Export réservé aux responsables du dossier | Quelle règle relie les attributs à la décision ? |

Le *Role-Based Access Control* ou **RBAC** associe des permissions aux rôles. L’*Attribute-Based Access Control* ou **ABAC** tient compte d’attributs de l’utilisateur, de la ressource et du contexte. Une organisation peut combiner les deux.

### Le cas du rapport 42

Supposons que le lecteur possède `reports.read`, le rôle `AUDITOR` et le département `A`. Il peut lire les rapports de son département. L’export exige aussi `reports.export` et le rôle `MANAGER`.

| Requête | Résultat dans cette politique | Explication |
|---|---|---|
| `GET /reports/42` | `200 OK` | Rapport du département A |
| `GET /reports/73` | `403 Forbidden` | Rapport du département B |
| `POST /reports/42/export` | `403 Forbidden` | Scope et rôle d’export absents |
| `GET /reports/42` après expiration de l’accès | `401 Unauthorized` | L’API ne peut plus accepter la preuve présentée |

**Frontend et backend** — Un *route guard* peut éviter une navigation inutile. Un bouton masqué rend l’interface plus claire. L’API reste responsable du contrôle de chaque action et de chaque objet. Un *API Gateway* peut vérifier le token en amont, tandis que le service métier vérifie le département du rapport.

<a id="stockage"></a>
## 10 · Où vivent les tokens ?

### Architecture A · SPA avec client OIDC dans le navigateur

Une *Single-Page Application* peut gérer la connexion avec PKCE et appeler l’API directement. La bibliothèque OIDC gère alors les données temporaires nécessaires au retour de la redirection.

```mermaid
sequenceDiagram
    participant S as SPA navigateur
    participant I as Fournisseur OIDC
    participant A as API
    S->>I: Demande avec challenge
    I-->>S: Callback avec code et state
    S->>I: Échange avec verifier
    I-->>S: Tokens
    S->>A: Access Token
    A-->>S: Données
```

Il faut distinguer les données transitoires de la connexion et les tokens obtenus ensuite. Une redirection complète peut effacer la mémoire JavaScript. Le client a donc besoin d’un mécanisme qui retrouve sa transaction au retour, par exemple un stockage temporaire dans l’onglet.

### Architecture B · Backend for Frontend ou BFF

Le **BFF** est le client OIDC et le point d’entrée des appels du frontend. Dans la variante décrite ici, il garde les tokens dans une session serveur. Le navigateur possède seulement un identifiant de session pour le portail.

```mermaid
flowchart LR
    N["Navigateur"] -->|"Cookie de session"| B["BFF"]
    B -->|"Session"| S["Stockage serveur"]
    B -->|"Échange et renouvellement"| I["IdP"]
    B -->|"Access Token"| A["API"]
```

Le BFF réduit l’exposition directe des tokens aux scripts du navigateur. Il impose de sécuriser la session, de traiter le CSRF et de contrôler les requêtes qu’il relaie. Un script malveillant déjà exécuté dans la page pourrait encore déclencher des actions avec la session active.

### Comparer les emplacements

| Emplacement | Après F5 | Lecture par le JavaScript de la page | Point de vigilance |
|---|---|---|---|
| Mémoire de la page | Perdue lors d’un rechargement complet | Possible selon le contexte | Une XSS active peut agir pendant l’exécution |
| `sessionStorage` | Conservé dans le même onglet et la même origine | Oui | Durée liée à la session de l’onglet, restauration possible |
| `localStorage` | Conservé | Oui | Peut persister après fermeture et être partagé entre onglets de même origine |
| Cookie `HttpOnly` | Conservé si valide | Lecture directe bloquée | Envoi automatique selon ses attributs, protection CSRF à prévoir |
| Stockage serveur | Indépendant de F5 | Pas de lecture directe | Sécuriser le cookie associé, les accès au stockage et l’expiration |

Une *origin* combine schéma, hôte et port. `http://localhost:4200` et `http://localhost:4300` ont des espaces de Web Storage distincts. Les cookies suivent d’autres règles et ne sont pas isolés par port.

### Étude de cas · Le parcours observé dans les captures

La situation étudiée comporte une étape intermédiaire. Le frontend crée `state` et `nonce`, puis envoie le code reçu à une Gateway. Voici une reconstitution fonctionnelle avec des données fictives.

```mermaid
sequenceDiagram
    participant F as Frontend
    participant I as SSO
    participant G as Gateway
    F->>F: Stocker S1 et N1 dans sessionStorage
    F->>I: Redirection avec state et nonce
    I-->>F: Retour avec code C1 et state S1
    F->>F: Comparer S1 à la valeur attendue
    F->>G: POST /sso/token avec C1 et N1
    Note over G: Traitement interne à confirmer
    G-->>F: Réponse applicative
    F->>F: Stockage décrit par la documentation
```

| Ce que l’on sait | Ce que l’on doit encore vérifier |
|---|---|
| Le frontend génère deux UUID et garde les valeurs dans `sessionStorage` | Comment la Gateway relie-t-elle son traitement à la transaction initiale ? |
| Le callback compare le `state` avant l’échange | Comment sont gérés les refus, les transactions expirées et les retours simultanés ? |
| La documentation indique un POST interne contenant `code` et `nonce` | Où sont vérifiés la signature, `iss`, `aud` et le nonce de l’ID Token ? |
| La documentation mentionne `id_token`, `refresh_token`, une expiration et le profil dans `localStorage` | Quel élément est effectivement envoyé à l’API métier et où est géré l’Access Token ? |

**Deux détails importants.** Le `POST /sso/token` interne peut avoir un contrat propre à l’application. Le `nonce` qu’il reçoit ne constitue pas un paramètre obligatoire de l’échange standard du code. Par ailleurs, la seule présence d’une Gateway ne prouve pas qu’il s’agit d’un BFF gardant tous les tokens côté serveur.

L’URL de départ visible ne montre pas de `code_challenge`. Il faut examiner la demande effective et la configuration pour conclure sur PKCE. De même, voir un `nonce` transmis à la Gateway ne prouve pas qu’elle le compare.

### XSS, CSRF et CORS en trois questions

| Terme | Question | Moyens de protection courants |
|---|---|---|
| *Cross-Site Scripting* ou XSS | Du script non prévu peut-il s’exécuter dans la page ? | Encodage selon le contexte, assainissement du HTML, Content Security Policy |
| *Cross-Site Request Forgery* ou CSRF | Une requête indésirable peut-elle profiter de l’envoi automatique des cookies ? | Jetons anti-CSRF, contrôle de l’origine, SameSite adapté |
| *Cross-Origin Resource Sharing* ou CORS | Le navigateur autorise-t-il le script d’une autre origine à lire la réponse ? | Liste précise d’origines autorisées, méthodes et headers adaptés |

Le `state` protège le retour de connexion dans le modèle étudié. Les autres requêtes métier avec cookies demandent leur propre protection. CORS ne constitue pas un système de permissions métier.

<a id="refresh"></a>
## 11 · Expiration, renouvellement et déconnexion

### Les quatre horloges

Les durées suivantes sont fictives. Elles ne constituent ni des valeurs par défaut ni une recommandation.

| Élément | Départ | Échéance | Effet attendu |
|---|---|---|---|
| Access Token | 09 h 00 | 09 h 05 | Obtenir un nouvel accès pour continuer les appels |
| ID Token | 09 h 00 | 11 h 00 | Ne plus accepter ce token expiré comme nouvelle preuve |
| Refresh Token | 09 h 00 | 17 h 00 | Le renouvellement par ce moyen devient impossible |
| Session SSO | 08 h 30 | 18 h 00 | Une authentification interactive peut redevenir nécessaire |

La session locale du portail peut avoir ses propres limites. Une *idle timeout* mesure l’inactivité. Une *absolute timeout* fixe une limite à partir du début de session, même si l’utilisateur reste actif.

### Que se passe-t-il à 09 h 05 ?

```mermaid
flowchart TD
    A["Besoin de lire un rapport"] --> B{"Access Token encore valide ?"}
    B -->|Oui| C["Appeler API"]
    B -->|Non| D{"Refresh Token disponible ?"}
    D -->|Oui| E["Demander un nouvel accès"]
    E -->|Succès| C
    E -->|Grant invalide| F["Relancer une autorisation"]
    D -->|Non| F
    F --> G{"Session SSO suffisante ?"}
    G -->|Oui| H["Retour sans saisie"]
    G -->|Non| I["Login ou MFA"]
```

Exemple simplifié du corps de la requête de renouvellement. Le client s’authentifie aussi selon sa configuration.

```text
grant_type=refresh_token&refresh_token=RT1
```

```json
{
  "access_token": "AT2",
  "token_type": "Bearer",
  "expires_in": 300,
  "refresh_token": "RT2"
}
```

**Refresh Token Rotation** — Ici, le fournisseur remplace `RT1` par `RT2`. Le client conserve la nouvelle valeur de manière cohérente et cesse d’utiliser l’ancienne. Pour les clients publics, les recommandations de sécurité imposent de protéger les Refresh Tokens délivrés par rotation ou par liaison cryptographique à l’émetteur de la requête.

**Cas fréquent** — Trois appels partent au même instant après expiration. Si les trois lancent un renouvellement avec `RT1`, ils peuvent se gêner. Une conception robuste coordonne un seul renouvellement et fait attendre les autres requêtes. Il faut éviter de rejouer aveuglément une opération qui pourrait avoir déjà produit un effet, comme un paiement.

### Logout · Quelle session veux-tu terminer ?

| Action | Effet | Limite |
|---|---|---|
| *Local logout* | Invalide la session applicative et nettoie l’état local | Une session IdP active peut permettre une reconnexion silencieuse |
| *Token revocation* | Demande l’invalidation d’un token au fournisseur | Un JWT déjà accepté localement peut rester utilisable jusqu’à son expiration selon l’architecture |
| *RP-Initiated Logout* | Le client demande au fournisseur de terminer la session SSO | La propagation aux autres applications dépend des mécanismes intégrés |
| *Back-Channel Logout* | L’IdP notifie directement les applications participantes | Chaque application doit associer la notification à ses sessions et les fermer |

**Réponse au scénario de départ** — Le SSO explique la connexion silencieuse, le profil permet d’afficher le prénom, la politique métier distingue lecture et export, et une session valide peut survivre au rechargement de la page. Pour déterminer la raison exacte du maintien après F5, regarde s’il y a eu un nouvel aller-retour vers l’IdP.

<a id="entreprise"></a>
## 12 · Keycloak, SAML, Kerberos, LDAP et Active Directory

Un même portail peut utiliser OpenID Connect tout en bénéficiant d’une connexion Windows, d’un annuaire LDAP et d’un fournisseur d’identité central.

```mermaid
flowchart TD
    W["Poste avec session Windows"] -->|"Accès web"| P["Portail moderne"]
    P -->|"OIDC"| I["Fournisseur d’identité"]
    L["Application historique"] -->|"SAML"| I
    I -->|"Consultation LDAP protégée"| D["Annuaire Active Directory"]
    W -->|"Obtention de tickets"| K["Kerberos KDC"]
    W -->|"Ticket de service via navigateur"| I
```

Ce schéma montre une architecture possible. Les rôles d’annuaire et de distribution de tickets peuvent être fournis par la même infrastructure.

### Kerberos · Pourquoi aucun mot de passe à l’écran ?

1. L’ouverture de session du poste permet d’obtenir un *Ticket Granting Ticket* ou **TGT** auprès du *Key Distribution Center* ou **KDC**.
2. Lors de l’accès à un service compatible, le poste utilise le TGT pour demander un *service ticket* destiné à ce service.
3. Dans une intégration web compatible, le navigateur peut transmettre cette preuve via *HTTP Negotiate*.
4. Si l’IdP accepte la preuve, il peut terminer la demande OIDC du portail sans afficher de formulaire.

La présence de `amr=["kerberos"]` dans un ID Token indique la méthode déclarée par cet émetteur. Elle ne permet pas de déduire tous les échanges réseau ni la politique MFA de l’organisation.

### LDAP et Active Directory

**LDAP** est un protocole d’accès à un annuaire. Une application peut rechercher un compte, son adresse de messagerie ou ses groupes. **Active Directory Domain Services** est un service d’annuaire Microsoft qui peut notamment fournir LDAP et Kerberos. Les groupes de l’annuaire peuvent être traduits en rôles applicatifs par un mécanisme de *mapping*.

### SAML et OIDC, deux manières de fédérer une identité

| Notion | SAML 2.0 Web Browser SSO | OpenID Connect, flow étudié |
|---|---|---|
| Application | Service Provider ou SP | Relying Party ou RP |
| Fournisseur | Identity Provider | OpenID Provider |
| Demande | AuthnRequest | Authorization Request avec `openid` |
| Retour typique | SAML Response avec assertion XML, souvent via formulaire POST | Code dans le callback puis échange au Token Endpoint |
| Preuve d’identité | Assertion SAML validée | ID Token JWT validé |
| Destination | Assertion Consumer Service ou ACS | Redirect URI |
| Corrélation | `InResponseTo` pour le flux initié par le SP, contexte possible via `RelayState` | `state` et `nonce` selon leur rôle |
| Accès API | À organiser séparément | Access Token fourni par OAuth selon les autorisations |

Les correspondances du tableau sont fonctionnelles. Les mécanismes de sécurité ne se remplacent pas champ pour champ.

### Où se situe Keycloak ?

**Keycloak** est un produit IAM capable de jouer plusieurs rôles, notamment fournisseur OIDC, IdP SAML et intermédiaire d’identité (*identity broker*). Il peut fédérer des utilisateurs depuis un annuaire et transformer des attributs en claims.

| Vocabulaire Keycloak | Concept général | Exemple |
|---|---|---|
| *Realm* | Espace d’administration d’identités | Environnement de démonstration isolé |
| *Client* | Application enregistrée | `portal-web` |
| *Client scope* | Configuration réutilisable de scopes et de mappings | Informations de profil |
| *Protocol mapper* | Règle de transformation d’un attribut vers un claim | Groupe d’annuaire vers rôle |
| *User federation* | Connexion à une source d’utilisateurs | Annuaire LDAP |
| *Identity brokering* | Délégation de l’authentification à un IdP externe | SSO d’une organisation partenaire |

Si tu changes de produit, commence par localiser l’émetteur, le client, le callback, les clés de confiance et les règles de mapping. Ces repères restent utiles même si le nom des menus change.

---

<a id="ateliers"></a>
## 13 · Quatre ateliers corrigés sans programmation

**Matériel** — Une feuille et les traces fictives ci-dessous suffisent. Pour observer une vraie application, utilise uniquement un environnement de démonstration autorisé. Ne copie aucun token, code, cookie ou fichier HAR dans un outil public. Une capture de payload décodé peut déjà contenir des données personnelles.

### Atelier 1 · Retrouver la transaction correcte

Deux onglets ont lancé une connexion. Pour chaque ligne, suppose que la tentative est indépendante des autres.

| Onglet | State attendu | Nonce attendu |
|---|---|---|
| A | `S1` | `N1` |
| B | `S2` | `N2` |

| Cas | Onglet | Retour | Nonce de l’ID Token si échange | Décision ? |
|---|---|---|---|---|
| 1 | A | `?code=C1&state=S1` | `N1` | … |
| 2 | A | `?code=C2&state=S2` | Inconnu | … |
| 3 | B | `?code=C3&state=S2` | `N1` | … |
| 4 | B | `?error=access_denied&state=S2` | Aucun | … |

**Consigne** — Repère le moment où le client doit continuer ou arrêter. Suppose que tous les autres contrôles sont valides.

<details>
<summary><strong>Afficher le corrigé de l’atelier 1</strong></summary>

1. A reconnaît son state, puis retrouve son nonce. Le client peut terminer la connexion.
2. A reçoit une réponse associée à une autre transaction. Arrêt avant l’échange.
3. B reconnaît son state, mais l’ID Token ne correspond pas au nonce attendu. Arrêt avant l’ouverture de session.
4. B reconnaît la transaction et traite le refus. Il ne dispose d’aucun code à échanger.

</details>

### Atelier 2 · Lire une trace réseau

```text
09:00:00  GET   portal.example/reports/42                  302
09:00:01  GET   login.example/authorize?...                302
09:00:02  GET   portal.example/callback?code=C1&state=S1   302
09:00:02  GET   portal.example/reports/42                  200
09:00:03  POST  portal.example/reports/42/export           403
```

1. L’utilisateur a-t-il nécessairement tapé un mot de passe ?
2. L’absence de `POST /token` dans la trace prouve-t-elle que le code n’a pas été échangé ?
3. Faut-il relancer le login après le `403` ?
4. Quelle donnée supplémentaire aiderait à identifier la raison du refus ?

<details>
<summary><strong>Afficher le corrigé de l’atelier 2</strong></summary>

1. Une session SSO ou une authentification intégrée peut expliquer la redirection immédiate.
2. L’échange peut avoir eu lieu entre serveurs. Le panneau Network du navigateur ne voit pas ces requêtes.
3. Commencer par vérifier la décision d’autorisation ou une protection CSRF. Une reconnexion n’accorde pas automatiquement un rôle manquant.
4. Chercher un identifiant de corrélation, la décision d’accès journalisée, les scopes utiles et la règle appliquée à l’export. Aucune valeur brute de token n’est nécessaire.

</details>

### Atelier 3 · Calculer les échéances

À 10 h 00, le serveur émet un Access Token avec `expires_in=600`. L’ID Token est valable une heure. Le Refresh Token reste valable jusqu’à 16 h 00 avec une limite absolue. La session SSO reste valable jusqu’à 18 h 00. Aucun renouvellement anticipé n’est prévu et les autres politiques sont satisfaites.

- À 10 h 08, faut-il renouveler l’Access Token ?
- À 10 h 11, l’utilisateur peut-il continuer sans saisie ?
- À 11 h 01, la session locale doit-elle forcément être fermée ?
- À 16 h 10, si l’Access Token est expiré, faut-il nécessairement retaper le mot de passe ?

<details>
<summary><strong>Afficher le corrigé de l’atelier 3</strong></summary>

- 10 h 08. Il reste deux minutes de validité.
- 10 h 11. Un renouvellement avec le Refresh Token peut fournir un nouvel accès.
- 11 h 01. L’ID Token initial a expiré. La session locale suit sa propre politique.
- 16 h 10. Il faut relancer l’autorisation. La session SSO peut encore permettre un retour sans saisie.

</details>

### Atelier 4 · Observer une connexion avec DevTools

Sur une application de test autorisée, ouvre les outils du navigateur avec **F12**.

1. Dans **Network / Réseau**, active **Preserve log** pour conserver les lignes pendant les redirections. Sélectionne **All**. Le filtre Fetch/XHR seul peut masquer les navigations.
2. Ouvre la page de connexion. Repère d’abord les domaines et les réponses `302`. Note uniquement les noms des paramètres.
3. Dans la demande d’autorisation, cherche `response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `nonce` et `code_challenge_method`.
4. Au callback, repère la présence de `code` et `state` ou d’un paramètre `error`. Ne réutilise pas cette URL.
5. Pour le premier appel métier, relève uniquement le mode d’envoi, par exemple `Authorization: Bearer …` ou un cookie de session.
6. Dans **Application / Storage**, distingue les noms des clés de `sessionStorage`, de `localStorage` et les attributs des cookies.
7. Recharge une fois la page. Cherche un nouveau callback, une reprise de session ou un appel de renouvellement. Désactive ensuite la conservation du journal et efface les traces de test.

| Observation | Conclusion raisonnable | Ce qui reste inconnu |
|---|---|---|
| `state` et `nonce` dans le stockage de l’onglet | Le frontend conserve des données de transaction | La qualité de leur validation |
| Un cookie `HttpOnly` et aucun Bearer visible | Une session côté serveur est plausible | Le rôle exact du backend et les tokens qu’il conserve |
| Un Bearer dans l’appel API du navigateur | Le navigateur présente un token | Son emplacement de stockage et sa validité réelle |
| Un nouveau `/authorize` après F5, sans formulaire | Une nouvelle autorisation silencieuse est plausible | Le mécanisme précis qui a reconnu l’utilisateur |

**Livrable personnel** — Dessine quatre colonnes sur une feuille pour le navigateur, le portail, l’IdP et l’API. Trace les requêtes observées en trait continu. Réserve les pointillés aux échanges supposés. Cette distinction permet d’expliquer un diagnostic sans transformer une hypothèse en fait.

<a id="diagnostic"></a>
## 14 · Diagnostic rapide

| Symptôme | Première question à poser | Vérification suivante |
|---|---|---|
| `redirect_uri_mismatch` | L’adresse envoyée correspond-elle à celle enregistrée ? | Schéma, domaine, port, chemin, slash final et configuration du reverse proxy |
| `invalid_state` | La transaction de départ est-elle retrouvée ? | Origine, onglet, stockage effacé, connexions concurrentes |
| `nonce mismatch` | Le client compare-t-il le bon ID Token à la bonne transaction ? | Corrélation des demandes, anciens retours, cycle de vie du nonce |
| `invalid_grant` | Quel grant était utilisé ? | Pour un code, examiner expiration, usage unique, callback et PKCE. Pour un refresh, examiner rotation, révocation et expiration |
| `invalid_client` | Le client est-il reconnu et correctement authentifié ? | Environnement, enregistrement et méthode d’authentification |
| `401 invalid_token` | Quel token est présenté à quelle API ? | Type, expiration, issuer, audience, signature, horloge |
| `403 insufficient_scope` | L’action figure-t-elle dans les droits accordés ? | Scopes, rôles, mapping et politique métier |
| `kid` inconnu | Les bonnes clés sont-elles chargées ? | Issuer attendu, rotation, cache JWKS et accès au fournisseur |
| Boucle de login | Quelle est la première erreur avant la répétition ? | Cookies, traitements d’erreur, callback, expiration et redirections |
| Erreur CORS | Le navigateur peut-il exposer la réponse au script ? | Origine autorisée, requête OPTIONS, headers et traitement des cookies |

> **Réflexe de diagnostic** — Note l’heure avec son fuseau, l’environnement, la méthode HTTP, le chemin sans paramètres sensibles, le statut et le *correlation ID*. Un message utile pourrait être « À 10 h 12 UTC en test, le callback aboutit, la lecture renvoie 200 et l’export renvoie 403. Quelle règle d’accès a été appliquée à la requête de référence R-42 ? »

<a id="quiz"></a>
## 15 · Quiz de révision

Accorde-toi un point par réponse correcte. Essaie d’expliquer la raison à voix haute avant d’ouvrir le corrigé.

| Nº | Question | A | B | C |
|---|---|---|---|---|
| 1 | Quel scope indique une demande OIDC ? | `profile` | `openid` | `email` |
| 2 | Qui génère le code d’autorisation ? | L’API métier | Le navigateur | L’Authorization Server |
| 3 | Quel paramètre est comparé au retour du navigateur dans notre flow ? | `state` | `sid` | `kid` |
| 4 | Où retrouve-t-on le nonce demandé ? | Dans chaque appel API | Dans l’ID Token | Dans le mot de passe |
| 5 | Quel élément PKCE est envoyé au départ ? | Le verifier | Le Refresh Token | Le challenge |
| 6 | Que présente le client à l’API dans notre exemple ? | Un Access Token | Un ID Token | Un Refresh Token |
| 7 | À quoi sert `aud` ? | Dater le token | Identifier son destinataire | Identifier sa clé |
| 8 | Un JWT signé est-il automatiquement confidentiel ? | Toujours | Si sa signature est valide | Non |
| 9 | Où envoie-t-on le Refresh Token pour renouveler l’accès ? | Token Endpoint | UserInfo | API métier |
| 10 | Quel flow convient à un batch confidentiel agissant en son nom ? | Implicit | Client Credentials | Login interactif |
| 11 | Quel système fournit des tickets de service ? | LDAP | CORS | Kerberos |
| 12 | Deux applications en SSO doivent-elles partager leur cookie applicatif ? | Non | Oui | Uniquement avec OIDC |

<details>
<summary><strong>Afficher les réponses commentées</strong></summary>

| Nº | Réponse | Explication |
|---|---|---|
| 1 | B | `openid` active la demande d’identité OIDC |
| 2 | C | Le serveur délivre le code au client après autorisation |
| 3 | A | `state` relie le callback à la transaction |
| 4 | B | Le client vérifie le nonce porté par l’ID Token |
| 5 | C | Le verifier reste chez le client jusqu’à l’échange |
| 6 | A | L’Access Token est destiné à la ressource protégée |
| 7 | B | L’audience permet de refuser un token destiné à un autre service |
| 8 | C | La signature protège l’intégrité. Le chiffrement apporte la confidentialité |
| 9 | A | Le Token Endpoint traite le grant de renouvellement |
| 10 | B | Le service confidentiel agit avec son identité propre |
| 11 | C | Kerberos utilise un KDC et des tickets |
| 12 | A | Chaque application peut conserver sa propre session et s’appuyer sur l’IdP commun |

**Révision ciblée** — Pour les questions 1 à 6, reprends les chapitres 4 à 7. Pour 7 à 9, reprends les chapitres 8 et 11. Pour 10 à 12, reprends les chapitres 3, 4 et 12.

</details>

---

<a id="memo"></a>
## 16 · Fiche mémo et références

### Le parcours à expliquer en une minute

> J’ouvre le portail. Si ma session locale ne suffit pas, le client prépare une transaction et redirige mon navigateur vers le fournisseur d’identité. Le fournisseur m’authentifie ou reconnaît ma session SSO. Il me renvoie vers le callback avec un code et le state. Le client vérifie le state puis échange le code avec le verifier PKCE. Il valide l’ID Token, notamment son nonce, et utilise l’Access Token pour appeler l’API. L’API contrôle les droits sur la ressource. Quand l’accès expire, un Refresh Token peut permettre de le renouveler.

### Retrouver le bon mot en anglais

| Si tu veux dire… | Terme ou expression à retenir |
|---|---|
| Qui a délivré ce token ? | *Who issued this token?* — Issuer |
| À quelle API est-il destiné ? | *Which API is this token intended for?* — Audience |
| Où est effectué l’échange du code ? | *Where does the code exchange take place?* |
| Le token a expiré | *The token has expired.* |
| La session est toujours active | *The session is still active.* |
| Les droits nécessaires sont-ils accordés ? | *Has the required scope been granted?* |
| Le serveur vérifie-t-il le nonce ? | *Does the backend validate the nonce?* |
| La redirection tourne en boucle | *The application is stuck in a redirect loop.* |

### Pour approfondir avec les textes de référence

| Sujet | Source et point de départ |
|---|---|
| Acteurs et code | [OAuth 2.0 — RFC 6749](https://www.rfc-editor.org/rfc/rfc6749.html), sections 1, 4.1 et 6. Lire avec les recommandations de sécurité actualisées |
| Sécurité des flows | [OAuth 2.0 Security Best Current Practice — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html), sections 2, 4.7 et 4.14 |
| Identité et nonce | [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html), sections 2, 3.1.3.7, 5.3 et 12 |
| Discovery | [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html), sections 3 et 4 |
| PKCE | [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636.html), section 4 et exemple de l’annexe B |
| Bearer et erreurs HTTP | [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750.html), sections 2 et 3 |
| JWT et clés | [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html) · [JWK et JWKS](https://www.rfc-editor.org/rfc/rfc7517.html) · [Bonnes pratiques JWT](https://www.rfc-editor.org/rfc/rfc8725.html) |
| Introspection et révocation | [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662.html) · [RFC 7009](https://www.rfc-editor.org/rfc/rfc7009.html) |
| Navigateur et BFF | [OAuth pour les applications web](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/) · [Cookies HTTP sur MDN](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/Cookies) |
| Logout | [RP-Initiated Logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) · [Back-Channel Logout](https://openid.net/specs/openid-connect-backchannel-1_0.html) |
| Entreprise | [Kerberos chez Microsoft](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) · [SAML SSO](https://learn.microsoft.com/en-us/entra/identity-platform/single-sign-on-saml-protocol) · [LDAP — RFC 4511](https://www.rfc-editor.org/rfc/rfc4511.html) |
| Produit IAM | [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/), rubriques sur les clients, les rôles, la fédération et les identity providers |

**Dernier réflexe** — Pour tout nouvel élément observé pendant une connexion, pose quatre questions. Qui l’a créé ? À qui est-il destiné ? Où circule-t-il ? Qui vérifie sa validité ?


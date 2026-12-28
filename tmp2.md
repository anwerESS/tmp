Dans le contexte de ton cours **SSO, OAuth 2.0, OpenID Connect et JWT**, il existe plusieurs types d'attaques qu'il est important de comprendre.

D'ailleurs, tu comprendras beaucoup mieux pourquoi on utilise `state`, `nonce`, `PKCE`, `redirect_uri`, `HttpOnly`, etc., lorsque tu comprendras les attaques contre lesquelles ils protègent.

Je vais prendre l'exemple d'une application bancaire fictive avec un frontend, une API Gateway et un serveur SSO, comme dans ton architecture.

# 1. Vue d'ensemble des attaques

| Attaque | Objectif | Protection principale |
|---|---|---|
| CSRF | Faire effectuer une action à ton insu | CSRF Token, SameSite |
| Login CSRF | Associer ton navigateur à une mauvaise session de connexion | State, PKCE |
| XSS | Exécuter du JavaScript malveillant dans ton navigateur | Sanitization, CSP |
| Replay Attack | Réutiliser une preuve déjà obtenue | Nonce, expiration, usage unique |
| Authorization Code Interception | Intercepter un code d'autorisation | PKCE |
| Authorization Code Injection | Substituer un code d'autorisation | PKCE, nonce |
| Token Theft | Voler un token | Stockage sécurisé, HTTPS |
| Token Substitution | Utiliser un token destiné à un autre service | Audience, issuer |
| Open Redirect | Rediriger l'utilisateur vers un site malveillant | Validation stricte des URL |
| Man-in-the-Middle | Intercepter les communications réseau | HTTPS, TLS |
| Session Fixation | Faire utiliser une session connue à la victime | Renouvellement du Session ID |
| IDOR / BOLA | Accéder aux données d'un autre utilisateur | Contrôle d'autorisation backend |

---

# 2. CSRF — Cross-Site Request Forgery

## Principe

L'attaquant profite du fait que tu es déjà connecté à une application pour provoquer une action à ton insu.

### Exemple

Tu es connecté à ton application bancaire.

Ton navigateur possède un cookie :

```http
Cookie: SESSION_ID=ABC123
```

Tu ouvres ensuite un autre site malveillant.

Ce site tente de provoquer une demande de modification de tes informations bancaires.

Si le navigateur joint automatiquement ton cookie et que le serveur ne vérifie pas suffisamment l'origine de l'action, celle-ci pourrait être acceptée.

```mermaid
sequenceDiagram
    actor U as Anouar
    participant N as Navigateur
    participant B as Banque
    participant M as Site malveillant

    U->>B: Connexion
    B-->>N: Cookie de session
    U->>M: Visite du site
    M-->>N: Déclenchement d'une action
    N->>B: Requête avec cookie si autorisé
    B->>B: Session reconnue
    B-->>N: Action potentiellement acceptée
```

Le problème est que le serveur reconnaît ta session, mais ne sait pas forcément si tu as réellement souhaité effectuer cette action.

### Protection

- CSRF Token.
- Cookies `SameSite`.
- Vérification du header `Origin`.
- Confirmation supplémentaire pour les actions sensibles. [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html?utm_source=chatgpt.com)

---

# 3. Login CSRF — Pourquoi utiliser `state` ?

C'est directement lié à ton code Angular.

```typescript
const usignState = uuidv4();

sessionStorage.setItem('state', usignState);
```

## Scénario normal

Angular génère :

```text
state = AAA111
```

Il envoie une demande d'authentification.

```http
GET /authorize?state=AAA111
```

Le SSO retourne :

```http
GET /login?code=XYZ999&state=AAA111
```

Angular compare les valeurs.

```text
State envoyé = AAA111
State reçu   = AAA111

Résultat     = ✅
```

## Scénario d'attaque

Imaginons qu'une réponse d'authentification provenant d'une autre transaction soit présentée à ton navigateur.

```mermaid
sequenceDiagram
    participant A as Angular
    participant S as SSO
    participant M as Attaquant

    A->>A: Stockage state AAA111
    A->>S: Demande avec state AAA111
    M-->>A: Réponse étrangère avec state BBB222
    A->>A: Comparaison des valeurs
    Note over A: AAA111 différent de BBB222
    A->>A: Rejet de la connexion
```

Sans protection adaptée, tu pourrais te retrouver connecté au compte d'une autre personne sans t'en rendre compte et y enregistrer des données personnelles.

C'est précisément le rôle de cette partie de ton code :

```typescript
if (storedState !== state) {
    throw new Error('Invalid session state');
}
```

**Le `state` permet de vérifier que le retour d'authentification correspond à une demande initiée par ton navigateur.**

---

# 4. Replay Attack — Pourquoi utiliser `nonce` ?

## Principe

Une *Replay Attack* consiste à réutiliser un message ou une preuve d'authentification précédemment valide.

### Exemple

Tu effectues deux authentifications.

| | Connexion 1 | Connexion 2 |
|---|---|---|
| Heure | 09h00 | 09h10 |
| Utilisateur | Anouar | Anouar |
| Nonce | AAA111 | BBB222 |
| ID Token | TOKEN_1 | TOKEN_2 |
| Expiration | 11h00 | 11h10 |

À 09h10, le premier ID Token est encore valide temporellement.

Imaginons qu'il soit présenté à la place du deuxième.

Le client vérifie :

| Vérification | Résultat |
|---|---|
| Signature | ✅ |
| Expiration | ✅ |
| Issuer | ✅ |
| Audience | ✅ |
| Nonce | ❌ |

```mermaid
sequenceDiagram
    participant A as Application
    participant S as SSO
    participant M as Attaquant

    A->>S: Authentification avec nonce BBB222
    M-->>A: Ancien ID Token avec nonce AAA111
    A->>A: Vérification signature OK
    A->>A: Vérification expiration OK
    A->>A: Vérification nonce KO
    A->>A: Rejet du token
```

Le token est rejeté, malgré une signature et une date d'expiration valides.

**Attention :** le nonce protège la transaction d'authentification OIDC. Il ne suffit pas à empêcher la réutilisation d'un Bearer Token volé lors des appels API.

---

# 5. Authorization Code Interception — Pourquoi utiliser PKCE ?

C'est l'une des attaques les plus importantes à comprendre dans OAuth2.

## Sans PKCE

Le SSO retourne un code d'autorisation au client.

```http
GET /callback?code=ABC123
```

Si ce code est intercepté, un tiers pourrait tenter de l'échanger contre des tokens, notamment dans le cas d'un client public dépourvu de protection supplémentaire.

## Avec PKCE

PKCE signifie **Proof Key for Code Exchange**.

L'application génère deux éléments :

| Élément | Rôle |
|---|---|
| `code_verifier` | Valeur aléatoire temporaire conservée par le client |
| `code_challenge` | Empreinte dérivée du verifier |

La relation est la suivante :

```text
code_challenge = BASE64URL(SHA256(code_verifier))
```

### Fonctionnement

```mermaid
sequenceDiagram
    participant A as Application
    participant S as SSO
    participant M as Attaquant

    A->>A: Génération du code_verifier
    A->>A: Calcul du code_challenge

    A->>S: GET /authorize avec challenge
    S->>S: Association challenge et code
    S-->>A: Authorization Code

    Note over M: Code intercepté seul

    M->>S: Tentative sans verifier valide
    S-->>M: Refus

    A->>S: POST /token avec code et verifier
    S->>S: Vérification du challenge
    S-->>A: Tokens
```

Même si quelqu'un obtient le code d'autorisation, celui-ci ne suffit plus pour obtenir les tokens. [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9700.html?utm_source=chatgpt.com)

### Différence entre State, Nonce et PKCE

| | State | Nonce | PKCE |
|---|---|---|---|
| Généré par le client | ✅ | ✅ | ✅ |
| Présent dans `/authorize` | ✅ | ✅ | Challenge |
| Présent dans le callback | ✅ | ❌ | ❌ |
| Présent dans l'ID Token | ❌ | ✅ | ❌ |
| Vérifié par | Client | Client OIDC | Serveur d'autorisation |
| Protection principale | Retour d'authentification frauduleux | Rejeu d'une preuve d'identité | Interception ou injection du code |

---

# 6. XSS — Cross-Site Scripting

C'est une attaque particulièrement importante pour les applications Angular, React ou JavaScript qui utilisent le `localStorage`.

## Principe

Un attaquant arrive à faire exécuter du JavaScript non prévu dans une application légitime.

### Exemple

Imaginons une application qui permet aux utilisateurs de publier des commentaires.

Un utilisateur malveillant enregistre un commentaire contenant du contenu exécutable.

Lorsque tu consultes ce commentaire, si l'application ne traite pas correctement ce contenu, le navigateur peut exécuter le script dans le contexte du site légitime.

```mermaid
sequenceDiagram
    participant M as Attaquant
    participant B as Application
    participant N as Navigateur Anouar
    participant L as LocalStorage

    M->>B: Publication de contenu malveillant
    N->>B: Consultation des commentaires
    B-->>N: Contenu insuffisamment filtré
    N->>N: Exécution du script indésirable
    N->>L: Accès potentiel aux données locales
    L-->>N: Informations sensibles exposées
```

## Les trois principaux types de XSS

| Type | Principe | Exemple |
|---|---|---|
| Stored XSS | Contenu malveillant enregistré durablement | Commentaire stocké en base |
| Reflected XSS | Entrée utilisateur réaffichée directement | Résultat d'une recherche |
| DOM-based XSS | Manipulation dangereuse du DOM côté navigateur | Contenu dynamique traité par JavaScript |

## Pourquoi le localStorage pose problème ?

Imaginons que ton application conserve :

```text
localStorage
 ├── id_token
 ├── refresh_token
 ├── user
 └── id_token_expiration
```

Le JavaScript exécuté dans la même origine peut accéder à ces informations.

| Stockage | Lecture directe par JavaScript |
|---|---|
| localStorage | ✅ |
| sessionStorage | ✅ |
| Cookie classique | ✅ |
| Cookie HttpOnly | ❌ |

Les cookies HttpOnly réduisent le risque de lecture directe des credentials. Une XSS peut néanmoins effectuer des actions au sein d'une session active. [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html?utm_source=chatgpt.com)

### Protection

- HTML Sanitization.
- Content Security Policy (CSP).
- Encodage adapté au contexte.
- Cookies HttpOnly pour les sessions.
- Architecture BFF lorsque pertinente.

---

# 7. Token Theft — Vol de token

## Principe

Un attaquant obtient un token valide appartenant à un utilisateur.

Les causes possibles sont notamment :

- Une XSS.
- Des logs applicatifs contenant des tokens.
- Une fuite de fichiers de diagnostic.
- Une extension malveillante.
- Une capture d'écran non masquée.

### Exemple de Bearer Token

```http
Authorization: Bearer <ACCESS_TOKEN>
```

Le principe du Bearer Token classique est que sa possession permet généralement de l'utiliser.

C'est pourquoi sa confidentialité est essentielle.

### Pourquoi les tokens ont-ils une durée de vie courte ?

Imaginons un token dérobé à 09h02.

| Durée initiale du token | Expiration | Durée d'exposition restante |
|---|---|---|
| 5 minutes | 09h05 | 3 minutes |
| 1 heure | 10h00 | 58 minutes |
| 2 heures | 11h00 | 1h58 |
| 24 heures | Lendemain à 09h00 | 23h58 |

Ces durées supposent que le token reste accepté jusqu'à son expiration.

### Protection

- HTTPS.
- Expiration courte.
- Absence de tokens dans les logs.
- Refresh Token Rotation.
- Révocation des tokens.
- DPoP ou mTLS pour lier certains tokens à une clé.

---

# 8. Token Substitution — Pourquoi vérifier `aud` et `iss` ?

Imaginons deux applications utilisant le même fournisseur SSO.

- Application A : gestion des congés.
- Application B : gestion des paiements.

Un utilisateur obtient un token destiné à l'application A.

```json
{
  "sub": "USER123",
  "iss": "https://sso.example.com",
  "aud": "conges-api"
}
```

Si ce token est présenté à l'application B, celle-ci doit vérifier son audience.

```mermaid
flowchart TD
    T["Token destiné à conges-api"] --> A["API Congés"]
    T --> B["API Paiements"]

    A --> C{"Audience correcte ?"}
    B --> D{"Audience correcte ?"}

    C -->|Oui| E["Poursuivre les contrôles"]
    D -->|Non| F["Rejeter le token"]
```

Même si les deux applications utilisent le même serveur SSO et les mêmes clés de signature, leurs audiences peuvent être différentes.

### Les contrôles indispensables

| Claim | Vérification |
|---|---|
| `iss` | Est-ce un émetteur de confiance ? |
| `aud` | Ce token est-il destiné à mon service ? |
| `exp` | Est-il encore valide ? |
| `nbf` | Peut-il déjà être utilisé ? |
| Signature | Est-il authentique et intact ? |
| Type de token | Est-ce le type de preuve attendu ? |
| `scope` | Dispose-t-il des permissions nécessaires ? |

**Une signature JWT valide ne suffit donc pas pour autoriser une requête.**

---

# 9. Open Redirect et Redirect URI Manipulation

C'est particulièrement intéressant par rapport à ton problème récent entre LOCAL et DEV.

## Principe

Une application accepte une adresse de redirection insuffisamment contrôlée.

Imaginons que le fournisseur d'identité ait enregistré l'adresse suivante :

```text
https://app.example.com/callback
```

Il doit contrôler que la destination demandée correspond bien à une adresse autorisée.

```mermaid
flowchart TD
    A["Demande de connexion"] --> B["SSO"]
    B --> C{"Redirect URI autorisée ?"}
    C -->|Oui| D["Retour vers application légitime"]
    C -->|Non| E["Rejet de la demande"]
```

Il existe également un deuxième contrôle au moment de l'échange du code.

| Étape | Redirect URI |
|---|---|
| GET `/authorize` | `http://localhost:4200/login` |
| POST `/token` | `https://dev.example.com/login` |

Résultat possible :

```json
{
  "error": "invalid_grant",
  "error_description": "redirect_uri mismatch"
}
```

**C'est exactement le type d'erreur que tu as rencontré.**

Dans ton cas, cela indique une incohérence de configuration à investiguer. Rien n'indique qu'une attaque ait eu lieu.

Cette vérification fait partie des mécanismes de sécurité OAuth2. [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9700.html?utm_source=chatgpt.com)

---

# 10. MITM — Man-in-the-Middle

## Principe

Un intermédiaire malveillant tente d'intercepter ou de modifier les communications entre deux acteurs.

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant M as Intermédiaire
    participant S as Serveur

    N->>M: Communication non protégée
    M->>M: Lecture ou modification possible
    M->>S: Transmission
    S-->>M: Réponse
    M-->>N: Réponse potentiellement modifiée
```

### Protection avec HTTPS et TLS

TLS assure principalement :

- **Confidentiality** — confidentialité des échanges.
- **Integrity** — détection des modifications.
- **Authentication** — authentification du serveur par son certificat.

C'est ici que tu retrouves les concepts que tu as déjà étudiés dans ta formation SSL/TLS :

- Root CA.
- Intermediate CA.
- Server Certificate.
- Truststore.
- Certificate Chain.
- Hostname Verification.

---

# 11. Session Fixation

## Principe

La victime s'authentifie avec un identifiant de session déjà connu d'un tiers, et le serveur conserve cet identifiant après authentification.

### Mauvaise gestion

| Moment | Session ID |
|---|---|
| Avant authentification | ABC123 |
| Après authentification | ABC123 |

### Bonne gestion

| Moment | Session ID |
|---|---|
| Avant authentification | ABC123 |
| Après authentification | XYZ789 |

Le serveur remplace l'identifiant de session au moment de la connexion et invalide l'ancien.

Cela explique pourquoi, dans le chapitre 06, nous avons distingué le cookie temporaire de transaction et le cookie de session authentifiée.

---

# 12. IDOR / BOLA — Broken Object Level Authorization

Cette attaque concerne directement les développeurs backend Java et les API REST.

Imaginons les données suivantes :

| Utilisateur | Rapport | Propriétaire |
|---|---|---|
| Anouar | 42 | Anouar |
| Sarah | 43 | Sarah |

Anouar possède un Access Token valide avec le scope :

```json
{
  "sub": "anouar",
  "scope": "reports.read"
}
```

Il demande son propre rapport.

```http
GET /api/reports/42
```

Résultat attendu :

```http
200 OK
```

Une demande concernant un rapport appartenant à un autre utilisateur doit également faire l'objet d'un contrôle des droits sur cette ressource.

```mermaid
flowchart TD
    A["GET /reports/43"] --> B{"Token valide ?"}
    B -->|Non| C["401 Unauthorized"]
    B -->|Oui| D{"Permission reports.read ?"}
    D -->|Non| E["403 Forbidden"]
    D -->|Oui| F{"Accès au rapport 43 autorisé ?"}
    F -->|Non| G["403 ou 404"]
    F -->|Oui| H["200 OK"]
```

Si le backend vérifie uniquement le token et le scope, sans contrôler les droits sur le rapport demandé, il existe un risque de BOLA. [api-security.owasp.org](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/?utm_source=chatgpt.com)

**Être authentifié ne signifie pas avoir accès à toutes les données d'une application.**

---

# 13. À quelle étape de ton chapitre 06 chaque attaque intervient-elle ?

Voici le rapprochement avec ton cours.

```mermaid
flowchart TD
    A["A · Étapes 1 à 3<br/>Demande de connexion"] --> B["B · Étapes 4 et 5<br/>Retour du SSO"]
    B --> C["C · Étapes 6 et 7<br/>Échange du code"]
    C --> D["D · Étapes 8 à 12<br/>Session et appels API"]

    A -.-> A1["Redirect URI Manipulation<br/>Open Redirect"]
    B -.-> B1["Login CSRF<br/>Code Injection<br/>Code Interception"]
    C -.-> C1["Replay Attack<br/>Token Substitution"]
    D -.-> D1["XSS · CSRF<br/>Token Theft · BOLA<br/>Session Fixation"]

    style A1 fill:#fee2e2,color:#991b1b
    style B1 fill:#fee2e2,color:#991b1b
    style C1 fill:#fee2e2,color:#991b1b
    style D1 fill:#fee2e2,color:#991b1b
```

Certaines attaques, comme le MITM ou le vol de tokens, peuvent concerner plusieurs phases.

# 14. Fiche mémo à retenir

| Mécanisme de sécurité | Pourquoi existe-t-il ? |
|---|---|
| `state` | Reconnaître la bonne transaction de connexion |
| `nonce` | Empêcher le rejeu d'une ancienne preuve d'identité |
| `PKCE` | Protéger l'échange du code |
| `redirect_uri` | Contrôler la destination du retour d'authentification |
| `exp` | Limiter la durée d'utilisation d'un token |
| `iss` | Contrôler l'origine du token |
| `aud` | Contrôler le destinataire du token |
| Signature JWT | Garantir l'intégrité et l'authenticité |
| HTTPS / TLS | Protéger les communications |
| HttpOnly | Empêcher la lecture directe d'un cookie par JavaScript |
| Secure | Protéger la transmission du cookie |
| SameSite | Réduire les risques de CSRF |
| CSP | Limiter les possibilités d'exécution de scripts malveillants |
| Refresh Token Rotation | Limiter et détecter certaines réutilisations de Refresh Tokens |
| RBAC / ABAC | Contrôler les permissions |
| Session ID Rotation | Prévenir la Session Fixation |

**Pour ton profil de responsable technique chez CA-CIB, je te conseille de maîtriser en priorité ces six sujets :**

1. XSS.
2. CSRF et Login CSRF.
3. Replay Attack.
4. Authorization Code Interception et PKCE.
5. Validation des JWT et Token Substitution.
6. Broken Object Level Authorization.

Ce sont les notions qui te permettront de comprendre beaucoup plus facilement les choix d'architecture de tes applications, les recommandations des équipes de sécurité et les rapports d'audit applicatif.

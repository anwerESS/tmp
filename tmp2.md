Worked for 6s

Dans une application web utilisant OAuth 2.0 et OpenID Connect (OIDC), par exemple avec Angular, Spring Boot et Keycloak, tu peux recevoir trois types de tokens après l'authentification.

1. Différence entre les trois tokens

	ID Token	Access Token	Refresh Token

Rôle	Authentification	Autorisation	Renouvellement
Question	Qui suis-je ?	Que puis-je faire ?	Comment rester connecté ?
Destinataire	Application cliente	API Backend	Serveur d'autorisation
Format	JWT	JWT ou opaque	JWT ou opaque
Durée de vie (exemple)	15 min	5 min	8 heures
Envoyé à l'API métier	❌	✅	❌
Protocole	OpenID Connect	OAuth 2.0	OAuth 2.0


Les durées sont configurables. 

2. ID Token — Qui suis-je ?

Il permet à l'application cliente de vérifier l'identité de l'utilisateur connecté.

Exemple de contenu décodé d'un JWT :

{
  "sub": "123456",
  "name": "Anouar Chelayfa",
  "email": "anouar@example.com",
  "preferred_username": "anouar",
  "iss": "https://keycloak.example.com",
  "aud": "angular-app",
  "iat": 1800000000,
  "exp": 1800000900
}

Angular peut l'utiliser après validation pour :

- Afficher « Bonjour Anouar ».
- Récupérer l'adresse email.
- Identifier l'utilisateur connecté.
- Connaître certaines informations de son profil.

Il ne doit pas servir à appeler tes API métier.

3. Access Token — Que puis-je faire ?

Il permet d'accéder aux ressources protégées du backend.

Exemple de contenu si l'Access Token est un JWT :

{
  "sub": "123456",
  "aud": "springboot-api",
  "scope": "orders:read orders:write",
  "roles": [
    "USER",
    "ADMIN"
  ],
  "iat": 1800000000,
  "exp": 1800000300
}

À chaque appel d'une API protégée, Angular envoie l'Access Token dans le header HTTP.

GET /api/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...

Côté Spring Boot, Spring Security vérifie notamment, pour un JWT signé :

- La signature.
- La date d'expiration.
- L'émetteur (iss).
- Le destinataire (aud), si cette validation est configurée.
- Les permissions nécessaires.

Par exemple :

@PreAuthorize("hasAuthority('SCOPE_orders:read')")
@GetMapping("/orders")
public List<Order> getOrders() {
    return orderService.findAll();
}

Si l'utilisateur possède la permission orders:read, il peut accéder à cette ressource.

4. Refresh Token — Comment rester connecté ?

Imagine que ton Access Token expire toutes les 5 minutes.

Sans mécanisme de renouvellement, l'application devrait relancer régulièrement le processus d'autorisation.

Le Refresh Token permet d'obtenir un nouvel Access Token sans ressaisir son login et son mot de passe, tant qu'il reste valide.

Exemple de requête envoyée à Keycloak :

POST /realms/demo/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
client_id=angular-app&
refresh_token=eyJhbGciOi...

Keycloak peut répondre avec :

{
  "access_token": "nouveau_access_token",
  "expires_in": 300,
  "refresh_token": "nouveau_refresh_token",
  "token_type": "Bearer"
}

Le renouvellement du Refresh Token lui-même dépend de la configuration.

Le Refresh Token est particulièrement sensible, car il permet d'obtenir de nouveaux Access Tokens.

5. Scénario complet avec Angular, Spring Boot et Keycloak

Prenons une architecture où Angular gère directement les tokens avec Authorization Code Flow + PKCE.

sequenceDiagram
    actor U as Utilisateur
    participant A as Angular
    participant K as Keycloak
    participant S as Spring Boot

    U->>A: Connexion
    A->>K: Redirection vers le login
    U->>K: Login et mot de passe
    K-->>A: Authorization Code
    A->>K: Code + PKCE verifier
    K-->>A: ID Token + Access Token + Refresh Token

    Note over A: Identification via ID Token

    A->>S: GET /orders + Access Token
    S-->>A: 200 OK + données

    Note over A: 5 minutes plus tard

    A->>K: Refresh Token
    K-->>A: Nouvel Access Token

    A->>S: GET /orders + nouvel Access Token
    S-->>A: 200 OK + données

6. Exemple chronologique

Supposons que ton Access Token dure 5 minutes et ton Refresh Token 8 heures, avec une expiration absolue.

Heure	Événement

09h00	Connexion et réception des trois tokens
09h02	Appel API avec Access Token
09h05	Expiration de l'Access Token
09h05	Renouvellement automatique avec Refresh Token
09h10	Nouveau renouvellement
12h00	Tu continues à travailler normalement
17h00	Expiration du Refresh Token
17h05	Nouvelle autorisation nécessaire, éventuellement transparente grâce au SSO


7. Pourquoi ne pas utiliser directement un Access Token de 8 heures ?

Pour limiter les risques en cas de vol.

- Access Token de 5 minutes volé → utilisation possible pendant 5 minutes maximum, dans cet exemple.
- Access Token de 8 heures volé → utilisation potentielle pendant 8 heures.
- Refresh Token → utilisé uniquement auprès du serveur d'autorisation, avec des mécanismes possibles de rotation et de révocation.

8. Analogie avec ton entreprise CA-CIB

Imagine que tu arrives dans les locaux de la banque.

Token	Équivalent dans la vie réelle

🪪 ID Token	Ta carte d'identité qui indique qui tu es.
🔑 Access Token	Ton badge qui permet d'ouvrir certaines portes.
🔄 Refresh Token	Un justificatif permettant de renouveler ton badge auprès du service de sécurité.


À retenir en tant que développeur Java/Angular :

- id_token → principalement utilisé par le client pour connaître ton identité.
- access_token → envoyé à Spring Boot pour accéder aux API.
- refresh_token → envoyé à Keycloak pour obtenir un nouvel Access Token.

Et surtout, JWT est un format de token, tandis qu'ID Token, Access Token et Refresh Token désignent des rôles différents. Les trois peuvent être des JWT, même si seul l'ID Token doit obligatoirement respecter ce format dans OpenID Connect.
# JSON Web Tokens (JWT) dans l'Architecture SGDI

## Introduction aux JWT

Les JSON Web Tokens (JWT) constituent le fondement du système d'authentification et d'autorisation dans l'architecture microservices SGDI. Ces tokens signés permettent une communication sécurisée entre les différents services tout en maintenant un état d'authentification sans session.

## Structure d'un JWT dans SGDI

Un JWT dans notre application se compose de trois parties distinctes:

```
header.payload.signature
```

- **Header**: Contient l'algorithme de signature (HMAC SHA-256 dans notre implémentation)
- **Payload**: Contient les données utilisateur et métadonnées comme:
  - `sub`: Nom d'utilisateur (email dans notre cas)
  - `authorities`: Rôles et permissions de l'utilisateur
  - `iat`: Date d'émission
  - `exp`: Date d'expiration
- **Signature**: Garantit l'intégrité du token

## Flux d'Authentification

1. **Authentification initiale**:
   - L'utilisateur envoie ses identifiants au service d'authentification
   - Le service authentifie l'utilisateur via le service utilisateur
   - Deux tokens sont générés: un token d'accès (24h) et un token de rafraîchissement (7 jours)

2. **Autorisation des requêtes**:
   - Chaque requête inclut le token d'accès dans l'en-tête `Authorization`
   - L'API Gateway valide le token et extrait les informations utilisateur
   - Les informations sont ajoutées aux en-têtes de la requête avant d'être transmises aux services

3. **Propagation du contexte de sécurité**:
   - Les services internes reçoivent les headers `X-User-Id`, `X-User-Name` et `X-User-Roles`
   - Ces headers établissent le contexte de sécurité sans validation supplémentaire du token

## Implémentation dans l'Architecture SGDI

### Service d'Authentification (auth-service)

Le service d'authentification gère le cycle de vie complet des tokens:

```java
// Génération des tokens
String accessToken = jwtService.generateAccessToken(user.getEmail(), roles);
String refreshToken = jwtService.generateRefreshToken(user.getEmail());

// Stockage des tokens
saveToken(user.getId(), accessToken, "ACCESS");
saveToken(user.getId(), refreshToken, "REFRESH");
```

Les tokens sont persistés en base de données, permettant leur révocation explicite:

```java
public void revokeToken(String token) {
    Optional<AuthToken> storedToken = tokenRepository.findByTokenValue(token);
    storedToken.ifPresent(authToken -> {
        authToken.setRevoked(true);
        tokenRepository.save(authToken);
    });
}
```

### API Gateway

L'API Gateway valide les tokens et propage le contexte d'authentification:

```java
// Extraction du token
String token = request.getHeaders().getOrEmpty("Authorization").get(0);
if (token != null && token.startsWith("Bearer ")) {
    token = token.substring(7);
}

// Validation et extraction des informations
Claims claims = jwtParser.parseClaimsJws(token).getBody();
String username = claims.getSubject();
List<String> roles = (List<String>) claims.get("authorities");

// Ajout des informations aux headers
exchange.getRequest().mutate()
        .header("X-User-Username", username)
        .header("X-User-Roles", String.join(",", roles))
        .build();
```

### Services Internes

Les services comme le service utilisateur récupèrent le contexte de sécurité directement des headers:

```java
String userId = request.getHeader("X-User-Id");
String username = request.getHeader("X-User-Name");
String roles = request.getHeader("X-User-Roles");

// Création du contexte d'authentification
UsernamePasswordAuthenticationToken auth = new UsernamePasswordAuthenticationToken(
        username, null, authorities);
SecurityContextHolder.getContext().setAuthentication(auth);
```

## Avantages de JWT dans SGDI

1. **Stateless**: Aucune session à gérer côté serveur
2. **Passage d'informations sécurisé**: Les claims du token sont cryptographiquement signés
3. **Découplage**: Chaque service peut valider l'authenticité indépendamment
4. **Performance**: Évite les requêtes à une base de données de sessions
5. **Scalabilité**: Facilite le scaling horizontal des services

## Considérations de Sécurité

- **Clé secrète**: Stockée dans des variables d'environnement et non en dur dans le code
- **Expiration**: Durée de vie limitée des tokens (24h pour l'accès)
- **Tokens de rafraîchissement**: Permet de renouveler l'authentification sans redemander les identifiants
- **Stockage sécurisé**: Les tokens sont enregistrés pour permettre leur révocation explicite

## Schéma du Flux de Communication JWT

```
┌─────────────────┐         ┌───────────────┐         ┌───────────────────┐
│                 │ 1. Login │               │ 2. Vérifie │                   │
│     Client      │────────▶│ Auth Service  │────────▶│   User Service    │
│                 │         │               │         │                   │
└────────┬────────┘         └───────┬───────┘         └───────────────────┘
         │                          │
         │ 3. Reçoit               │ 
         │    JWT                  │
         ▼                         │                  ┌───────────────────┐
┌─────────────────┐                │                  │                   │
│  Authorization  │                │                  │  Autres Services  │
│     Bearer      │                │                  │                   │
│     <token>     │                │                  └─────────┬─────────┘
└────────┬────────┘                │                            ▲
         │                         │                            │
         │                         ▼                            │
         │                ┌───────────────┐     Propage Headers │
         └───────────────▶│  API Gateway  │─────────────────────┘
                          │               │     X-User-Id
                          └───────────────┘     X-User-Name
                                                X-User-Roles
```

Cette implémentation JWT fournit une base solide pour l'authentification et l'autorisation dans l'architecture microservices SGDI, facilitant la communication sécurisée entre services tout en maintenant une expérience utilisateur fluide.

## Workflow de Connexion avec React (Frontend)

### Architecture Globale Frontend/Backend

```
┌─────────────────────────┐           ┌─────────────────────────┐
│                         │           │                         │
│    Frontend React       │           │    Backend Services     │
│                         │           │                         │
│  ┌─────────────────┐    │           │   ┌───────────────┐     │
│  │  Auth Context   │    │           │   │               │     │
│  │    Provider     │◄───┼───────────┼──►│  API Gateway  │     │
│  └─────────────────┘    │           │   │               │     │
│           │             │  HTTP +   │   └───────┬───────┘     │
│           ▼             │   JWT     │           │             │
│  ┌─────────────────┐    │           │           ▼             │
│  │  Protected      │    │           │   ┌───────────────┐     │
│  │  Components     │    │           │   │ Microservices │     │
│  └─────────────────┘    │           │   └───────────────┘     │
│                         │           │                         │
└─────────────────────────┘           └─────────────────────────┘
```

### Composants Clés dans React

1. **AuthContext**: Fournisseur de contexte React pour gérer l'état d'authentification
2. **Intercepteur HTTP**: Ajoute les JWT aux requêtes sortantes
3. **Gestionnaire de Tokens**: Stocke, rafraîchit et nettoie les tokens JWT
4. **Routes protégées**: Restreint l'accès aux composants selon l'authentification

### Étapes de Développement Frontend

#### Étape 1: Création du Contexte d'Authentification

Cette étape consiste à créer un contexte React global qui gère l'état d'authentification:

1. **Initialisation du state**:
   - État de l'utilisateur actuel
   - Tokens d'accès et de rafraîchissement 
   - État de chargement

2. **Fonctions d'authentification**:
   - `login()`: Authentifie l'utilisateur et stocke les tokens
   - `logout()`: Révoque les tokens et nettoie le state
   - `hasRole()`: Vérifie les autorisations de l'utilisateur

3. **Persistance des tokens**:
   - Stockage des tokens dans localStorage ou sessionStorage
   - Récupération des tokens au chargement de l'application

#### Étape 2: Configuration des Intercepteurs HTTP

Cette étape permet d'automatiser la gestion des tokens dans les requêtes API:

1. **Intercepteur de requêtes**:
   - Ajout automatique du token d'accès aux en-têtes de toutes les requêtes
   - Configuration du format `Authorization: Bearer <token>`

2. **Intercepteur de réponses**:
   - Capture des erreurs 401 (Non autorisé)
   - Tentative de rafraîchissement du token expiré
   - Nouvelle tentative de la requête originale avec le nouveau token
   - Déconnexion en cas d'échec du rafraîchissement

#### Étape 3: Chargement Initial de l'Utilisateur

Cette étape récupère les informations de l'utilisateur au démarrage de l'application:

1. **Vérification des tokens existants**:
   - Contrôle de la présence et validité des tokens stockés

2. **Récupération du profil utilisateur**:
   - Appel à l'endpoint `/api/users/me` avec le token d'accès
   - Stockage des données utilisateur dans le contexte
   - Gestion des erreurs (déconnexion si le token est invalide)

#### Étape 4: Création des Composants de Protection

Cette étape sécurise les routes et composants de l'application:

1. **Composant ProtectedRoute**:
   - Vérification de l'état d'authentification
   - Redirection vers la page de connexion si non authentifié
   - Vérification des rôles requis pour accéder à la route
   - Redirection vers une page "non autorisé" si les rôles sont insuffisants

2. **HOC withAuth**:
   - Création d'un composant d'ordre supérieur pour injecter le contexte d'authentification
   - Simplification de l'accès aux fonctions d'authentification dans les composants

#### Étape 5: Implémentation des Fonctionnalités d'Interface Utilisateur

Cette étape intègre l'authentification dans l'interface utilisateur:

1. **Formulaire de connexion**:
   - Champs email/mot de passe
   - Gestion des erreurs d'authentification
   - Redirection après connexion réussie

2. **Menu utilisateur**:
   - Affichage des informations utilisateur
   - Bouton de déconnexion
   - Options conditionnelles selon les rôles

3. **Gestion de session**:
   - Affichage du temps restant de la session
   - Rafraîchissement silencieux des tokens
   - Dialogue d'extension de session

#### Étape 6: Configuration des Routes de l'Application

Cette étape organise la structure de navigation de l'application:

1. **Définition de la hiérarchie de routes**:
   - Routes publiques (connexion, inscription, pages d'accueil)
   - Routes protégées (tableau de bord, profil utilisateur)
   - Routes avec restrictions de rôle (administration, gestion des workspaces)

2. **Application du Provider d'authentification**:
   - Envelopper l'application avec l'AuthProvider
   - Configuration du routeur avec les routes protégées

### Bonnes Pratiques de Sécurité Frontend

1. **Stockage des tokens**:
   - Privilégier le stockage de l'access token en mémoire (state React) pour les sessions courtes
   - Pour les sessions persistantes, utiliser localStorage avec précaution ou secure cookies
   - Éviter sessionStorage qui présente des vulnérabilités similaires à localStorage

2. **Gestion des expirations**:
   - Mettre en place un système de rafraîchissement automatique et silencieux
   - Implémenter un rafraîchissement proactif avant l'expiration du token
   - Prévoir une stratégie de repli en cas d'échec de rafraîchissement

3. **Protection contre les attaques**:
   - Configurer l'application exclusivement en HTTPS
   - Mettre en œuvre des protections contre les attaques XSS
   - Établir une politique stricte pour les tokens (nettoyage à la déconnexion)
   - Appliquer un principe de vérification double (permissions côté client ET serveur)

### Plan d'Intégration avec le Backend

1. **Phase initiale**:
   - Développer les composants d'authentification côté frontend
   - Tester avec des mocks avant l'intégration complète
   - Établir une documentation des endpoints d'API requis

2. **Intégration progressive**:
   - Commencer par les fonctionnalités de base (login/logout)
   - Ajouter le rafraîchissement des tokens
   - Déployer la gestion des rôles et permissions

3. **Tests d'intégration**:
   - Vérifier la propagation correcte des JWT à l'API Gateway
   - Tester les scénarios d'expiration et de révocation de tokens
   - Valider les flux complets d'authentification et d'autorisation

4. **Optimisation et monitoring**:
   - Mettre en place des logs côté client pour les événements d'authentification
   - Implémenter des métriques pour la santé de l'authentification
   - Établir des alertes pour les comportements anormaux

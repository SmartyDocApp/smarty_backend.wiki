## Vision Statement

Le Système de Gestion Documentaire Intelligent (SGDI) Phase 1 établit les fondations d'un écosystème documentaire complet alliant gestion personnelle et collaboration, tout en préparant l'évolution vers une plateforme cognitive sociale dans les phases ultérieures.

## Phase 1 - Fonctionnalités Élargies

### 1. Gestion Documentaire Fondamentale
- **Interface intuitive** avec mode clair/sombre
- **Upload/téléchargement** de documents avec prévisualisation
- **Catégorisation manuelle** et système de tags
- **Recherche en texte intégral** basique

### 2. Espaces Collaboratifs (Workspaces)
- **Création et gestion** d'espaces de travail
- **Structure hiérarchique** simple (dossiers/sections)
- **Contrôle d'accès** basé sur les rôles
- **Chat textuel** intégré par workspace

### 3. Circulation Documentaire Complète
- **Documents personnels** gérés individuellement
- **Documents de workspace** partagés collectivement
- **Partage bidirectionnel**:
  - Personnel → Workspace
  - Workspace → Personnel
- **Métadonnées d'origine** pour tracer la provenance des documents

### 4. Système d'Utilisateurs & Permissions
- **Trois niveaux de rôles**:
  - Administrateurs (gestion globale)
  - Créateurs de contenu (ex: enseignants)
  - Participants (ex: étudiants)
- **Permissions granulaires** sur les documents et workspaces

## Architecture Technique

### Frontend (React)
- **Interface à double contexte**:
  - Espace personnel (Mes Documents)
  - Espaces collaboratifs (Workspaces)
- **Composants d'interface** pour:
  - Gestion documentaire
  - Navigation entre espaces
  - Communication en temps réel
  - Prévisualisation de contenus

### Backend (Spring Boot)
- **API RESTful** pour opérations CRUD
- **WebSockets** pour fonctionnalités en temps réel (chat)
- **Services de document** avec modèle de référence complexe
- **Système d'autorisation** multi-niveaux

### Stockage Hybride
- **MySQL**: 
  - Métadonnées structurées
  - Relations utilisateurs/documents/workspaces
  - Permissions et contrôles d'accès
- **MongoDB**: 
  - Contenu des documents
  - Messages de chat
  - Données flexibles et extensibles

## Flux de Travail Utilisateur

### 1. Pour un Utilisateur Standard (Étudiant)
```
┌─────────────────────────┐                  ┌─────────────────────────┐
│                         │  ┌───────────┐   │                         │
│                         │  │           │   │                         │
│    ESPACE PERSONNEL     │◄─┤  PARTAGE  ├──►│    ESPACES WORKSPACE    │
│                         │  │           │   │                         │
│                         │  └───────────┘   │                         │
└─────────────────────────┘                  └─────────────────────────┘
  ▲ Upload documents         Bidirectionnel     Collaboration en temps réel
  ▲ Organisation             des documents      Communication par chat
  ▲ Catégorisation                              Partage contextuel
```

### 2. Pour un Créateur de Contenu (Enseignant)
- Création et gestion de workspaces
- Ajout/suppression de participants
- Distribution de documents
- Animation des discussions
- Organisation structurée du contenu

### 3. Pour un Administrateur
- Gestion des utilisateurs
- Supervision des workspaces
- Configuration système
- Monitoring de performance

## Différentiateurs Clés par Rapport à la Vision Initiale

1. **Accélération des fonctionnalités collaboratives**:
   - Introduction précoce des espaces de travail partagés
   - Ajout du chat dès la Phase 1

2. **Modèle de document plus flexible**:
   - Circulation bidirectionnelle
   - Contextes multiples pour un même document

3. **Expérience utilisateur enrichie**:
   - Interface à double contexte
   - Flux de travail intuitif entre personnel et collectif
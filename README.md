# Projet Académique NestJS - Système de Gestion de Véhicule Modulaire 🚗

## 📚 Contexte Académique

Ce projet backend a été développé dans le cadre d'un **atelier pratique** pour comprendre l'**architecture modulaire de NestJS** et la **Dependency Injection (DI)**.

**Encadrement :** Ameni Hajri  
**Matière :** Javascript côté serveur  
**Développeur :** Smail Chemlali  
**Année académique :** 2025-2026

---

## 🎯 Objectifs Pédagogiques

L'objectif principal de cet atelier est de maîtriser les concepts suivants :

✅ **Architecture modulaire** : Créer des modules indépendants et réutilisables  
✅ **Dependency Injection (DI)** : Comprendre comment les modules communiquent entre eux  
✅ **Séparation des responsabilités** : Repository, Service, Controller  
✅ **Relations entre modules** : Imports et Exports  
✅ **API REST** : Créer des endpoints HTTP avec NestJS  

---

## 🚗 Concept du Projet : Analogie du Véhicule

Le projet utilise l'**analogie d'un véhicule** pour illustrer les dépendances entre modules :

```
VehiculeModule (Orchestrateur)
    ↓
    ├── MoteurModule (Base - Pas de dépendance)
    ├── GenerateurModule (Dépend du Moteur)
    ├── PhareModule (Dépend du Générateur)
    └── AudioModule (Dépend du Générateur)
```

### 📦 Les 5 Modules

| Module | Rôle | Dépendances |
|--------|------|-------------|
| **MoteurModule** | Moteur du véhicule - Fournit la puissance mécanique | Aucune |
| **GenerateurModule** | Alternateur - Génère l'électricité grâce au moteur | MoteurService |
| **PhareModule** | Système d'éclairage - Utilise l'électricité du générateur | GenerateurService |
| **AudioModule** | Système audio - Utilise l'électricité du générateur | GenerateurService |
| **VehiculeModule** | Orchestrateur - Coordonne tous les systèmes | Tous les modules |

---

## 🏗️ Architecture du Projet

Chaque module suit une **architecture en couches** :

```
Module
├── Controller (Couche HTTP)
│   └── Gère les requêtes HTTP et les routes
├── Service (Couche Métier)
│   └── Contient la logique métier et orchestre les repositories
└── Repository (Couche Données)
    └── Gère les opérations sur les données
```

### Exemple : MoteurModule

```typescript
MoteurController (@Get('/moteur/demarrer'))
    ↓ injecte
MoteurService
    ↓ injecte
MoteurRepository
```

---

## 🔑 Concepts Clés de Dependency Injection

### 1️⃣ **Provider** : Classe injectable

```typescript
@Injectable()
export class MoteurService { }
```

### 2️⃣ **Injection dans le constructor**

```typescript
constructor(private readonly moteurService: MoteurService) {}
```

### 3️⃣ **Export pour partager**

```typescript
@Module({
  providers: [MoteurService],
  exports: [MoteurService],  // ← Permet aux autres modules de l'utiliser
})
```

### 4️⃣ **Import pour utiliser**

```typescript
@Module({
  imports: [MoteurModule],  // ← Accède à MoteurService
})
```

---

## 💻 Technologies Utilisées

- **NestJS** (v11) - Framework backend modulaire
- **TypeScript** - Langage fortement typé
- **Node.js** - Environnement d'exécution
- **ESLint & Prettier** - Qualité et formatage du code

---

## 🛠️ Installation et Démarrage

### Prérequis
- Node.js (version 18+)
- npm ou yarn

### Installation
```bash
npm install
```

### Lancer le serveur en développement
```bash
npm run start:dev
```

Le serveur démarre sur **http://localhost:3000**

---

## 📡 API Endpoints

### 🚗 Véhicule (Orchestrateur)
- `GET /vehicule/demarrer` - Démarre le véhicule (séquence complète)
- `GET /vehicule/arreter` - Arrête le véhicule

### 🔧 Moteur
- `GET /moteur/demarrer` - Démarre le moteur
- `GET /moteur/statut` - Obtient le statut du moteur

### ⚡ Générateur
- `GET /generateur/generer` - Génère de l'électricité

### 💡 Phare
- `GET /phare/allumer` - Allume les phares
- `GET /phare/eteindre` - Éteint les phares

### 🎵 Audio
- `GET /audio/demarrer?song=nom-chanson` - Démarre le système audio
- `GET /audio/arreter` - Arrête le système audio

---

## 🧪 Tester l'Application

### Option 1 : Navigateur Web
Ouvrez votre navigateur et testez :
```
http://localhost:3000/vehicule/demarrer
```

### Option 2 : PowerShell
```powershell
Invoke-WebRequest -Uri "http://localhost:3000/vehicule/demarrer"
```

### Option 3 : cURL
```bash
curl http://localhost:3000/vehicule/demarrer
```

---

## 📁 Structure du Projet

```
src/
├── main.ts                    # Point d'entrée
├── app.module.ts              # Module racine
├── moteur/
│   ├── moteur.controller.ts   # Routes HTTP
│   ├── moteur.service.ts      # Logique métier
│   ├── moteur.repository.ts   # Accès données
│   └── moteur.module.ts       # Configuration module
├── generateur/
│   ├── generateur.controller.ts
│   ├── generateur.service.ts
│   ├── generateur.repository.ts
│   └── generateur.module.ts
├── phare/
│   ├── phare.controller.ts
│   ├── phare.service.ts
│   ├── phare.repository.ts
│   └── phare.module.ts
├── audio/
│   ├── audio.controller.ts
│   ├── audio.service.ts
│   ├── audio.repository.ts
│   └── audio.module.ts
└── vehicule/
    ├── vehicule.controller.ts
    ├── vehicule.service.ts
    ├── vehicule.repository.ts
    └── vehicule.module.ts
```

---

## 🎓 Ce que tu apprends avec ce projet

### 1. **Architecture Modulaire**
- Créer des modules indépendants
- Organiser le code de manière scalable

### 2. **Dependency Injection**
- Injecter des services dans d'autres services
- Comprendre le cycle de vie des providers

### 3. **Séparation des Couches**
- **Repository** : Gestion des données
- **Service** : Logique métier
- **Controller** : Gestion HTTP

### 4. **Communication entre Modules**
- Utiliser `imports` pour accéder aux autres modules
- Utiliser `exports` pour partager ses services
- Chaîne de dépendances complexe

---

## 📊 Exemple de Flux Complet

Quand tu appelles `GET /vehicule/demarrer` :

```
1. VehiculeController reçoit la requête HTTP
   ↓
2. VehiculeController appelle VehiculeService.demarrerVehicule()
   ↓
3. VehiculeService orchestre tous les services :
   ├── MoteurService.demarrerMoteur()
   │   └── MoteurRepository.start()
   ├── GenerateurService.genererElectricite()
   │   ├── MoteurService.obtenirStatut()
   │   └── GenerateurRepository.generatePower()
   ├── PhareService.allumerPhares()
   │   ├── GenerateurService.genererElectricite()
   │   └── PhareRepository.turnOn()
   └── AudioService.demarrerAudio()
       ├── GenerateurService.genererElectricite()
       └── AudioRepository.playMusic()
   ↓
4. Retour de la réponse complète au client
```

---

## 🔧 Scripts Disponibles

```bash
# Développement
npm run start:dev        # Mode watch (redémarre automatiquement)

# Production
npm run build            # Compile TypeScript
npm run start:prod       # Lance en production

# Tests
npm run test             # Tests unitaires
npm run test:e2e         # Tests end-to-end
npm run test:cov         # Couverture de tests

# Qualité du code
npm run lint             # Vérifie le code
npm run format           # Formate le code
```

---

## 📖 Ressources NestJS

- [Documentation Officielle](https://docs.nestjs.com)
- [NestJS CLI](https://docs.nestjs.com/cli/overview)
- [Dependency Injection](https://docs.nestjs.com/fundamentals/custom-providers)
- [Modules](https://docs.nestjs.com/modules)

---

## 👥 Crédits

**Professeur :** Ameni Hajri  
**Étudiant :** Smail Chemlali  
**Framework :** NestJS  

---

## 📝 Licence

Projet académique - 2025-2026

---

## 🎯 Résultat Attendu

Lorsque tu accèdes à `/vehicule/demarrer`, tu obtiens :

```
╔════════════════════════════════╗
║    🚗 VÉHICULE NestJS v1.0     ║
║  Système de gestion modulaire  ║
╚════════════════════════════════╝

=== 🚀 SÉQUENCE DE DÉMARRAGE ===

1️⃣ MOTEUR:
Moteur démarré 🚗

2️⃣ GÉNÉRATEUR:
✅ Moteur en marche
⚡ Générateur produit 12V d'électricité

3️⃣ PHARES:
✅ Moteur en marche
⚡ Générateur produit 12V d'électricité
💡 Phares allumés

4️⃣ AUDIO:
✅ Moteur en marche
⚡ Générateur produit 12V d'électricité
🎵 Lecture en cours : Highway to Hell 🎸

5️⃣ 🚗 Véhicule en opération - Tous les systèmes coordonnés

✅ VÉHICULE PRÊT À ROULER!
```

**Bravo ! Tu as maîtrisé l'architecture NestJS et la Dependency Injection !** 🎉

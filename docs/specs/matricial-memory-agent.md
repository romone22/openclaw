# Spécifications Fonctionnelles : Agent à Mémoire Matricielle

> **Version**: 1.0.0-draft
> **Date**: 2026-02-07
> **Statut**: Proposition

---

## 1. Vue d'Ensemble

### 1.1 Objectif

Concevoir un système de mémoire **matricielle et contextuelle** permettant à un agent IA d'apprendre et de s'adapter à travers ses interactions avec **multiples utilisateurs**, au sein de **multiples projets**, dans le contexte d'une **organisation**.

### 1.2 Principes Fondamentaux

| Principe | Description |
|----------|-------------|
| **Contextualité** | La mémoire s'adapte au contexte (qui, quoi, où) |
| **Apprentissage Continu** | L'agent améliore ses réponses au fil du temps |
| **Isolation** | Séparation stricte entre contextes sensibles |
| **Propagation Contrôlée** | Certains apprentissages remontent/descendent la hiérarchie |
| **Transparence** | L'utilisateur peut voir et gérer ce que l'agent retient |

### 1.3 Dimensions de la Matrice

```
                    ┌─────────────────────────────────────────┐
                    │           ORGANISATION                  │
                    │  (culture, processus, vocabulaire)      │
                    └─────────────────┬───────────────────────┘
                                      │
           ┌──────────────────────────┼──────────────────────────┐
           │                          │                          │
           ▼                          ▼                          ▼
    ┌─────────────┐           ┌─────────────┐           ┌─────────────┐
    │  PROJET A   │           │  PROJET B   │           │  PROJET C   │
    │ (contexte,  │           │ (contexte,  │           │ (contexte,  │
    │  décisions) │           │  décisions) │           │  décisions) │
    └──────┬──────┘           └──────┬──────┘           └──────┬──────┘
           │                          │                          │
     ┌─────┴─────┐              ┌─────┴─────┐              ┌─────┴─────┐
     │           │              │           │              │           │
     ▼           ▼              ▼           ▼              ▼           ▼
┌────────┐ ┌────────┐      ┌────────┐ ┌────────┐      ┌────────┐ ┌────────┐
│ User 1 │ │ User 2 │      │ User 1 │ │ User 3 │      │ User 2 │ │ User 4 │
│(prefs) │ │(prefs) │      │(prefs) │ │(prefs) │      │(prefs) │ │(prefs) │
└────────┘ └────────┘      └────────┘ └────────┘      └────────┘ └────────┘
```

---

## 2. Architecture de la Mémoire

### 2.1 Structure Hiérarchique

```
MemoryMatrix
├── OrganizationMemory (1 par org)
│   ├── metadata: { orgId, name, domain, createdAt }
│   ├── knowledge: { glossary, processes, policies }
│   ├── preferences: { tone, language, formatting }
│   └── projects: Map<projectId, ProjectMemory>
│
├── ProjectMemory (N par org)
│   ├── metadata: { projectId, orgId, name, type, status }
│   ├── context: { stack, architecture, conventions }
│   ├── decisions: { ADRs, choix techniques, trade-offs }
│   ├── history: { milestones, incidents, learnings }
│   └── members: Map<userId, UserProjectMemory>
│
└── UserMemory (N par projet × N par user)
    ├── identity: { userId, name, role, timezone }
    ├── preferences: { style, verbosity, language }
    ├── expertise: { skills, domains, experience }
    ├── patterns: { work_hours, response_preferences }
    └── interactions: { recent, frequent_topics, feedback }
```

### 2.2 Types de Mémoire

| Type | Durée | Scope | Exemple |
|------|-------|-------|---------|
| **Épisodique** | Session | User×Project | "A demandé comment fonctionne l'auth" |
| **Sémantique** | Long-terme | Multi-scope | "Préfère TypeScript à JavaScript" |
| **Procédurale** | Permanent | Org/Project | "Pour déployer: `make deploy-prod`" |
| **Méta** | Permanent | System | "User X est expert en sécurité" |

### 2.3 Schéma de Données

```typescript
interface MemoryEntry {
  // Identité
  id: string;                          // UUID unique
  type: "episodic" | "semantic" | "procedural" | "meta";

  // Contexte matriciel
  scope: {
    organizationId: string;
    projectId?: string;                // null = org-level
    userId?: string;                   // null = project/org-level
  };

  // Contenu
  content: {
    summary: string;                   // Résumé court
    details: string;                   // Détails complets
    structured?: Record<string, any>;  // Données structurées
  };

  // Métadonnées d'apprentissage
  learning: {
    source: "explicit" | "inferred" | "feedback" | "observation";
    confidence: number;                // 0.0 - 1.0
    validatedBy?: string[];            // UserIds qui ont confirmé
    contradictedBy?: string[];         // UserIds qui ont contredit
  };

  // Propagation
  propagation: {
    visibility: "private" | "project" | "org" | "global";
    inheritedFrom?: string;            // ID mémoire parente
    propagatedTo?: string[];           // IDs mémoires enfants
  };

  // Lifecycle
  lifecycle: {
    createdAt: number;
    updatedAt: number;
    accessedAt: number;
    accessCount: number;
    expiresAt?: number;                // TTL optionnel
    archived: boolean;
  };

  // Recherche
  embedding?: number[];                // Vecteur pour recherche sémantique
  tags: string[];                      // Tags manuels/auto
  relations: Array<{                   // Liens vers autres mémoires
    targetId: string;
    type: "supports" | "contradicts" | "extends" | "supersedes";
  }>;
}
```

---

## 3. Mécanismes d'Apprentissage

### 3.1 Sources d'Apprentissage

```
┌─────────────────────────────────────────────────────────────────┐
│                    SOURCES D'APPRENTISSAGE                      │
└─────────────────────────────────────────────────────────────────┘

1. EXPLICITE (Haute confiance: 0.9-1.0)
   ├─ Commande directe: "Retiens que je préfère X"
   ├─ Fichier MEMORY.md édité manuellement
   └─ Configuration explicite (settings)

2. FEEDBACK (Haute confiance: 0.8-0.95)
   ├─ Correction: "Non, c'est plutôt comme ça..."
   ├─ Confirmation: "Oui, exactement !"
   ├─ Réaction: 👍/👎, "Parfait", "Pas tout à fait"
   └─ Ré-demande: Reformulation = insatisfaction

3. OBSERVATION (Moyenne confiance: 0.5-0.8)
   ├─ Patterns récurrents: Questions fréquentes
   ├─ Style détecté: Longueur réponses, formalité
   ├─ Horaires: Quand l'utilisateur interagit
   └─ Contexte: Sur quels sujets, dans quels projets

4. INFÉRENCE (Basse confiance: 0.3-0.6)
   ├─ Déduction: "Travaille sur projet X → connaît Y"
   ├─ Généralisation: "A aimé A et B → aime catégorie C"
   └─ Extrapolation: Comportement passé → futur
```

### 3.2 Pipeline d'Apprentissage

```
Interaction
    │
    ▼
┌─────────────────────────────────────────┐
│ 1. EXTRACTION                           │
│    - Analyser le contenu                │
│    - Détecter les signaux (feedback)    │
│    - Identifier le contexte             │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 2. CLASSIFICATION                       │
│    - Type de mémoire (semantic, etc.)   │
│    - Scope (user, project, org)         │
│    - Confiance initiale                 │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 3. DÉDUPLICATION                        │
│    - Rechercher mémoires similaires     │
│    - Fusionner si redondant             │
│    - Créer relation si lié              │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 4. VALIDATION                           │
│    - Vérifier cohérence                 │
│    - Détecter contradictions            │
│    - Résoudre conflits (voir §3.4)      │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 5. STOCKAGE                             │
│    - Persister dans la matrice          │
│    - Générer embedding                  │
│    - Indexer pour recherche             │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 6. PROPAGATION (optionnel)              │
│    - Évaluer candidat à propagation     │
│    - Appliquer règles (voir §4)         │
│    - Créer copies dans autres scopes    │
└─────────────────────────────────────────┘
```

### 3.3 Signaux de Feedback

| Signal | Interprétation | Ajustement Confiance |
|--------|----------------|---------------------|
| "Parfait", "Exactement" | Confirmation forte | +0.2 |
| "Oui", "Ok", 👍 | Confirmation | +0.1 |
| "Pas vraiment", "Hmm" | Doute | -0.1 |
| "Non", "Incorrect", 👎 | Correction | -0.3 |
| Reformulation question | Insatisfaction | -0.15 |
| Ré-utilisation réponse | Validation implicite | +0.05 |
| Longue pause puis autre sujet | Abandon | -0.1 |

### 3.4 Résolution de Conflits

```typescript
interface ConflictResolution {
  strategies: [
    {
      name: "recency",
      description: "La mémoire la plus récente gagne",
      weight: 0.3
    },
    {
      name: "confidence",
      description: "La mémoire avec plus haute confiance gagne",
      weight: 0.3
    },
    {
      name: "specificity",
      description: "La mémoire plus spécifique (user > project > org) gagne",
      weight: 0.25
    },
    {
      name: "validation_count",
      description: "La mémoire validée par plus de users gagne",
      weight: 0.15
    }
  ];

  // Score final = Σ(strategy.weight × strategy.score)
  // Si score < seuil → demander clarification à l'utilisateur
}
```

**Exemple de conflit :**
```
Mémoire A (org-level): "On utilise des tabs pour l'indentation"
Mémoire B (project-level): "Ce projet utilise 2 espaces"

Résolution:
- Spécificité: B gagne (project > org)
- Résultat: Dans ce projet → 2 espaces, sinon → tabs
```

---

## 4. Règles de Propagation

### 4.1 Propagation Ascendante (User → Project → Org)

```
┌─────────────────────────────────────────────────────────────────┐
│              PROPAGATION ASCENDANTE                             │
└─────────────────────────────────────────────────────────────────┘

Conditions pour propager vers le niveau supérieur:

1. CONSENSUS
   - 3+ users ont la même préférence/connaissance
   - Confiance moyenne > 0.7
   - Pas de contradiction active

2. EXPERTISE
   - User est marqué "expert" du domaine
   - Confiance > 0.85
   - Validation par 1+ autre expert

3. DÉCISION EXPLICITE
   - User avec rôle "admin" ou "lead"
   - Commande explicite: "Applique ça au projet/org"

4. PATTERN DÉTECTÉ
   - Comportement observé chez 60%+ des users
   - Sur période > 2 semaines
   - Confiance calculée > 0.6
```

**Exemple :**
```
User Alice (Projet Alpha): "Utilise toujours des feature branches"
User Bob (Projet Alpha): "Utilise toujours des feature branches"
User Carol (Projet Alpha): "Utilise toujours des feature branches"

→ PROPAGATION vers Projet Alpha:
  "Convention: utiliser des feature branches"
  (confiance: 0.85, source: consensus)
```

### 4.2 Propagation Descendante (Org → Project → User)

```
┌─────────────────────────────────────────────────────────────────┐
│              PROPAGATION DESCENDANTE                            │
└─────────────────────────────────────────────────────────────────┘

Types de mémoires qui descendent automatiquement:

1. POLITIQUES (obligatoire)
   - Règles de sécurité
   - Conventions de code
   - Processus obligatoires
   → Visibility: "enforced"

2. CONNAISSANCES (optionnel)
   - Glossaire organisation
   - Architecture globale
   - Contacts et rôles
   → Visibility: "inherited"

3. PRÉFÉRENCES (suggestif)
   - Style de communication
   - Outils recommandés
   → Visibility: "suggested"
   → Override par niveau inférieur autorisé
```

**Exemple :**
```
Organisation: "Politique: tous les commits doivent être signés"
  │
  ├─→ Projet Alpha: (hérité, enforced)
  │     ├─→ User Alice: (hérité, enforced)
  │     └─→ User Bob: (hérité, enforced)
  │
  └─→ Projet Beta: (hérité, enforced)
        └─→ User Carol: (hérité, enforced)
```

### 4.3 Isolation et Barrières

```typescript
interface PropagationBarriers {
  // Mémoires qui ne propagent JAMAIS
  neverPropagate: [
    "personal_preferences",      // Préférences personnelles
    "private_notes",             // Notes privées
    "credentials",               // Secrets
    "health_status",             // Infos personnelles
    "salary_info",               // Infos financières
  ];

  // Mémoires qui nécessitent approbation
  requiresApproval: [
    "architectural_decisions",   // Décisions d'architecture
    "process_changes",           // Changements de processus
    "tool_recommendations",      // Recommandations d'outils
  ];

  // Barrières entre projets
  projectIsolation: {
    default: "strict",           // Pas de partage par défaut
    exceptions: [
      "shared_libraries",        // Libs partagées
      "common_tooling",          // Outils communs
    ]
  };
}
```

---

## 5. Outils Agent (Tools)

### 5.1 memory_learn

```typescript
{
  name: "memory_learn",
  description: "Apprendre explicitement une information",
  parameters: {
    content: string;              // Ce qu'il faut retenir
    type: "fact" | "preference" | "process" | "decision";
    scope: {
      level: "user" | "project" | "org";
      projectId?: string;
      userId?: string;
    };
    confidence?: number;          // 0.0-1.0, défaut: 0.9 (explicite)
    tags?: string[];
    expiresIn?: string;           // "30d", "1y", null=permanent
  }
}

// Exemple d'utilisation par l'agent:
memory_learn({
  content: "L'utilisateur préfère les réponses concises avec des bullet points",
  type: "preference",
  scope: { level: "user", userId: "alice" },
  confidence: 0.85,
  tags: ["communication", "style"]
})
```

### 5.2 memory_query

```typescript
{
  name: "memory_query",
  description: "Rechercher dans la mémoire matricielle",
  parameters: {
    query: string;                // Recherche sémantique
    filters?: {
      scope?: {
        organizationId?: string;
        projectId?: string;
        userId?: string;
        includeInherited?: boolean;  // Inclure mémoires héritées
      };
      type?: ("semantic" | "episodic" | "procedural" | "meta")[];
      minConfidence?: number;
      tags?: string[];
      dateRange?: { from: number; to: number };
    };
    options?: {
      maxResults?: number;         // Défaut: 10
      includeRelated?: boolean;    // Inclure mémoires liées
      explainRelevance?: boolean;  // Expliquer le score
    };
  }
}

// Exemple:
memory_query({
  query: "conventions de nommage",
  filters: {
    scope: { projectId: "project-alpha", includeInherited: true },
    type: ["procedural", "semantic"],
    minConfidence: 0.6
  },
  options: { maxResults: 5, includeRelated: true }
})
```

### 5.3 memory_update

```typescript
{
  name: "memory_update",
  description: "Mettre à jour une mémoire existante",
  parameters: {
    memoryId: string;
    updates: {
      content?: {
        summary?: string;
        details?: string;
      };
      confidence?: number;
      tags?: { add?: string[]; remove?: string[] };
      relations?: {
        add?: Array<{ targetId: string; type: string }>;
        remove?: string[];
      };
    };
    reason?: string;              // Raison de la modification
  }
}
```

### 5.4 memory_forget

```typescript
{
  name: "memory_forget",
  description: "Supprimer ou archiver une mémoire",
  parameters: {
    memoryId: string;
    mode: "archive" | "delete";   // Archive conserve l'historique
    reason?: string;
    propagate?: boolean;          // Supprimer aussi les copies propagées
  }
}
```

### 5.5 memory_reflect

```typescript
{
  name: "memory_reflect",
  description: "Analyser et consolider les mémoires",
  parameters: {
    scope: {
      organizationId?: string;
      projectId?: string;
      userId?: string;
    };
    actions: (
      | "find_duplicates"          // Trouver les doublons
      | "detect_contradictions"    // Détecter les contradictions
      | "identify_gaps"            // Identifier les manques
      | "suggest_promotions"       // Suggérer des propagations
      | "prune_stale"              // Nettoyer les mémoires obsolètes
      | "consolidate"              // Fusionner les mémoires liées
    )[];
    dryRun?: boolean;              // Simuler sans appliquer
  }
}
```

### 5.6 memory_context

```typescript
{
  name: "memory_context",
  description: "Obtenir le contexte mémoire actuel",
  parameters: {
    include: (
      | "user_profile"             // Profil utilisateur
      | "project_context"          // Contexte projet
      | "org_policies"             // Politiques organisation
      | "recent_learnings"         // Apprentissages récents
      | "active_preferences"       // Préférences actives
      | "expertise_areas"          // Domaines d'expertise
    )[];
    format?: "summary" | "detailed" | "structured";
  }
}

// Résultat exemple:
{
  user: {
    name: "Alice",
    role: "Senior Developer",
    expertise: ["TypeScript", "React", "Security"],
    preferences: {
      communication: "concise, bullet points",
      codeStyle: "functional, immutable"
    }
  },
  project: {
    name: "Project Alpha",
    stack: ["TypeScript", "Node.js", "PostgreSQL"],
    conventions: ["feature branches", "squash merge"],
    currentFocus: "API v2 migration"
  },
  org: {
    policies: ["signed commits", "code review required"],
    glossary: { "PII": "Personally Identifiable Information", ... }
  }
}
```

---

## 6. Cycle de Vie des Mémoires

### 6.1 États du Cycle de Vie

```
┌─────────────────────────────────────────────────────────────────┐
│                    CYCLE DE VIE MÉMOIRE                         │
└─────────────────────────────────────────────────────────────────┘

        ┌──────────┐
        │ CREATED  │ ← Nouvelle mémoire créée
        └────┬─────┘
             │
             ▼
        ┌──────────┐
        │ ACTIVE   │ ← Utilisée régulièrement
        └────┬─────┘
             │
     ┌───────┴───────┐
     │               │
     ▼               ▼
┌──────────┐    ┌──────────┐
│REINFORCED│    │ DECAYING │ ← Pas accédée depuis longtemps
└────┬─────┘    └────┬─────┘
     │               │
     │               ▼
     │          ┌──────────┐
     │          │  STALE   │ ← Confiance trop basse
     │          └────┬─────┘
     │               │
     │       ┌───────┴───────┐
     │       │               │
     │       ▼               ▼
     │  ┌──────────┐    ┌──────────┐
     │  │ ARCHIVED │    │ DELETED  │
     │  └──────────┘    └──────────┘
     │
     └──────────────────────────────┐
                                    │
                               ┌────┴─────┐
                               │ PROMOTED │ ← Propagée au niveau supérieur
                               └──────────┘
```

### 6.2 Règles de Décroissance

```typescript
interface DecayRules {
  // Décroissance de confiance si non accédée
  confidenceDecay: {
    episodic: {
      halfLife: "7d",           // Perd 50% confiance en 7 jours
      minConfidence: 0.1,       // Plancher
      archiveThreshold: 0.2     // Archive si < 0.2
    },
    semantic: {
      halfLife: "90d",          // Mémoires long-terme plus stables
      minConfidence: 0.3,
      archiveThreshold: 0.35
    },
    procedural: {
      halfLife: "180d",         // Procédures très stables
      minConfidence: 0.4,
      archiveThreshold: 0.45
    }
  };

  // Boost si accédée
  accessBoost: {
    read: 0.02,                 // Lecture = petit boost
    used: 0.05,                 // Utilisée dans réponse
    validated: 0.1,             // Confirmée par user
    updated: 0.15               // Mise à jour
  };

  // Gel si validée récemment
  freezeOnValidation: {
    duration: "30d",            // Pas de decay pendant 30j après validation
    minValidations: 2           // Après 2+ validations
  };
}
```

### 6.3 Maintenance Automatique

```typescript
interface MaintenanceJobs {
  daily: [
    "decay_confidences",        // Appliquer décroissance
    "archive_stale",            // Archiver mémoires obsolètes
    "detect_duplicates",        // Détecter nouveaux doublons
  ];

  weekly: [
    "consolidate_similar",      // Fusionner mémoires similaires
    "resolve_contradictions",   // Résoudre conflits
    "suggest_promotions",       // Suggérer propagations
    "prune_orphans",            // Supprimer mémoires orphelines
  ];

  monthly: [
    "full_reindex",             // Ré-indexer pour recherche
    "generate_insights",        // Générer rapport d'apprentissage
    "backup_archive",           // Sauvegarder archives
  ];
}
```

---

## 7. Interface Utilisateur

### 7.1 Commandes CLI

```bash
# Voir la mémoire d'un contexte
openclaw memory show --user alice --project alpha

# Rechercher dans la mémoire
openclaw memory search "conventions de code" --scope project

# Ajouter une mémoire explicite
openclaw memory add "Toujours utiliser pnpm" --type procedural --scope org

# Supprimer une mémoire
openclaw memory forget mem_abc123 --reason "Obsolète"

# Exporter la mémoire
openclaw memory export --format json --scope project:alpha

# Importer des mémoires
openclaw memory import ./team-knowledge.json --scope org

# Analyser la mémoire
openclaw memory analyze --find-contradictions --find-gaps

# Voir l'historique d'apprentissage
openclaw memory history --last 7d --scope user
```

### 7.2 Interactions Naturelles

```
User: "Retiens que je préfère les tabs aux espaces"
Agent: ✓ Noté pour toi (préférence personnelle).

User: "Applique ça à tout le projet"
Agent: ✓ Propagé au projet Alpha. Les autres membres verront
       cette préférence comme suggestion.

User: "Qu'est-ce que tu sais sur mes préférences de code ?"
Agent: Voici ce que j'ai retenu sur tes préférences :
       • Indentation : tabs (confiance: 95%)
       • Style : fonctionnel, immutable (confiance: 80%)
       • Longueur fonctions : < 20 lignes (confiance: 70%)

User: "Non, je n'ai jamais dit 20 lignes max"
Agent: ✓ Corrigé. J'ai retiré cette préférence.
       (C'était une inférence basée sur tes refactorings)

User: "Oublie tout ce que tu sais sur moi dans ce projet"
Agent: ⚠️ Cela supprimera 23 mémoires personnelles pour le projet Alpha.
       Confirmer ? (les mémoires org/projet ne seront pas affectées)
```

### 7.3 Tableau de Bord Web

```
┌─────────────────────────────────────────────────────────────────┐
│  MÉMOIRE MATRICIELLE - Tableau de Bord                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📊 Vue d'ensemble                                              │
│  ┌─────────────┬─────────────┬─────────────┐                   │
│  │ Organisation│   Projets   │ Utilisateurs│                   │
│  │   42 mem    │   156 mem   │   89 mem    │                   │
│  └─────────────┴─────────────┴─────────────┘                   │
│                                                                 │
│  🔍 Recherche: [________________________] [Chercher]            │
│                                                                 │
│  📈 Apprentissage récent (7 derniers jours)                    │
│  ├─ +12 nouvelles mémoires                                     │
│  ├─ +34 renforcements                                          │
│  ├─ -3 contradictions résolues                                 │
│  └─ 2 propagations suggérées                                   │
│                                                                 │
│  ⚠️ Actions requises                                           │
│  ├─ [Résoudre] Contradiction: convention import (2 versions)   │
│  └─ [Approuver] Propagation: "feature branches" → Org          │
│                                                                 │
│  📋 Mémoires par catégorie                                      │
│  ├─ Préférences (45) ▓▓▓▓▓▓▓░░░                               │
│  ├─ Procédures (32)  ▓▓▓▓▓░░░░░                               │
│  ├─ Décisions (28)   ▓▓▓▓░░░░░░                               │
│  └─ Connaissances (182) ▓▓▓▓▓▓▓▓▓▓                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. Sécurité et Confidentialité

### 8.1 Contrôle d'Accès

```typescript
interface AccessControl {
  // Qui peut voir quoi
  visibility: {
    "private": ["owner"],                    // Seulement le propriétaire
    "project": ["project_members"],          // Membres du projet
    "org": ["org_members"],                  // Membres de l'org
    "public": ["*"],                         // Tout le monde
  };

  // Qui peut modifier quoi
  permissions: {
    "user_memory": {
      create: ["owner", "admin"],
      read: ["owner", "admin"],
      update: ["owner", "admin"],
      delete: ["owner", "admin"],
      propagate: ["owner", "admin"]
    },
    "project_memory": {
      create: ["project_lead", "admin"],
      read: ["project_members"],
      update: ["project_lead", "admin"],
      delete: ["admin"],
      propagate: ["admin"]
    },
    "org_memory": {
      create: ["admin"],
      read: ["org_members"],
      update: ["admin"],
      delete: ["admin"],
      propagate: ["admin"]
    }
  };
}
```

### 8.2 Audit Trail

```typescript
interface AuditLog {
  id: string;
  timestamp: number;
  actor: {
    type: "user" | "agent" | "system";
    id: string;
  };
  action: "create" | "read" | "update" | "delete" | "propagate" | "archive";
  target: {
    memoryId: string;
    scope: MemoryScope;
  };
  details: {
    before?: Partial<MemoryEntry>;
    after?: Partial<MemoryEntry>;
    reason?: string;
  };
}
```

### 8.3 Conformité RGPD

```typescript
interface GDPRCompliance {
  // Droit à l'oubli
  rightToErasure: {
    scope: "user_memories_only" | "all_user_contributions";
    cascadeToInferred: boolean;  // Supprimer aussi les inférences
    retainAuditLog: boolean;     // Garder log anonymisé
  };

  // Portabilité
  dataPortability: {
    formats: ["json", "markdown", "csv"];
    includeInferred: boolean;
    includeRelations: boolean;
  };

  // Consentement
  consent: {
    requiredFor: ["inferred_learning", "cross_project_propagation"];
    granularity: "all_or_nothing" | "per_feature" | "per_memory_type";
  };

  // Rétention
  retention: {
    userMemories: "until_deletion_request";
    inferredMemories: "2_years_after_last_access";
    auditLogs: "5_years";
  };
}
```

---

## 9. Métriques et Observabilité

### 9.1 Métriques Clés

```typescript
interface MemoryMetrics {
  // Volume
  totalMemories: number;
  memoriesByScope: Record<string, number>;
  memoriesByType: Record<string, number>;

  // Qualité
  averageConfidence: number;
  validationRate: number;           // % mémoires validées par users
  contradictionRate: number;        // % mémoires en conflit
  staleRate: number;                // % mémoires obsolètes

  // Utilisation
  queriesPerDay: number;
  hitRate: number;                  // % queries avec résultats utiles
  learningsPerDay: number;
  propagationsPerWeek: number;

  // Performance
  avgQueryLatency: number;
  avgLearningLatency: number;
  indexSize: number;
  embeddingCacheHitRate: number;
}
```

### 9.2 Alertes

```typescript
interface MemoryAlerts {
  rules: [
    {
      name: "high_contradiction_rate",
      condition: "contradictionRate > 0.1",
      severity: "warning",
      action: "notify_admin"
    },
    {
      name: "confidence_degradation",
      condition: "averageConfidence < 0.5",
      severity: "warning",
      action: "trigger_maintenance"
    },
    {
      name: "storage_limit",
      condition: "indexSize > 0.9 * maxSize",
      severity: "critical",
      action: "prune_and_notify"
    },
    {
      name: "learning_anomaly",
      condition: "learningsPerDay > 10 * avgLearningsPerDay",
      severity: "info",
      action: "review_queue"
    }
  ];
}
```

---

## 10. Implémentation Technique

### 10.1 Stack Recommandé

| Composant | Technologie | Justification |
|-----------|-------------|---------------|
| **Stockage principal** | SQLite + sqlite-vec | Léger, embarqué, vectoriel |
| **Stockage distribué** | PostgreSQL + pgvector | Multi-instance, scale |
| **Embeddings** | OpenAI text-embedding-3-small | Qualité/coût optimal |
| **Embeddings local** | GTE-Qwen2 ou BGE-M3 | Offline, GGUF |
| **Cache** | Redis (optionnel) | Accélération queries fréquentes |
| **Queue** | BullMQ | Jobs maintenance async |
| **Search** | Hybrid (vector + BM25) | Meilleur des deux mondes |

### 10.2 Structure des Fichiers

```
~/.openclaw/
├── memory/
│   ├── matrix.sqlite              # Index principal
│   ├── embeddings.cache           # Cache embeddings
│   ├── audit.log                  # Logs d'audit
│   └── backups/
│       └── 2026-02-07.sqlite.gz
│
├── agents/
│   └── <agentId>/
│       ├── workspace/
│       │   ├── MEMORY.md          # Mémoire curatée
│       │   └── memory/
│       │       └── 2026-02-07.md  # Logs quotidiens
│       └── sessions/
│           └── *.jsonl            # Transcripts
│
└── config/
    └── memory.json                # Configuration mémoire
```

### 10.3 Configuration

```json5
{
  "memory": {
    "matrix": {
      "enabled": true,
      "store": {
        "driver": "sqlite",           // "sqlite" | "postgres"
        "path": "~/.openclaw/memory/matrix.sqlite"
      }
    },

    "learning": {
      "autoLearn": true,              // Apprentissage automatique
      "minConfidenceToStore": 0.3,    // Seuil minimum
      "requireValidation": false,     // Demander confirmation
      "inferenceEnabled": true        // Autoriser inférences
    },

    "propagation": {
      "autoPropagate": false,         // Propagation manuelle par défaut
      "consensusThreshold": 3,        // N users pour consensus
      "expertBoost": 1.5              // Boost confiance experts
    },

    "decay": {
      "enabled": true,
      "episodicHalfLife": "7d",
      "semanticHalfLife": "90d",
      "proceduralHalfLife": "180d"
    },

    "maintenance": {
      "schedule": {
        "daily": "03:00",
        "weekly": "sunday 04:00"
      },
      "autoArchive": true,
      "archiveThreshold": 0.2
    },

    "embedding": {
      "provider": "auto",
      "model": "text-embedding-3-small",
      "dimensions": 1536,
      "cache": true
    },

    "privacy": {
      "gdprCompliant": true,
      "retentionDays": 730,           // 2 ans
      "auditLogDays": 1825            // 5 ans
    }
  }
}
```

---

## 11. Cas d'Usage

### 11.1 Onboarding Nouveau Membre

```
1. Carol rejoint Projet Alpha
   │
   ├─→ Agent charge: org_memories (policies, glossary)
   ├─→ Agent charge: project_memories (context, conventions)
   └─→ Agent initialise: user_memory (Carol) = vide

2. Premières interactions
   │
   ├─→ Carol: "C'est quoi le PII ?"
   │   Agent: "PII = Personally Identifiable Information (voir glossaire org)"
   │   [Mémoire: Carol a eu besoin d'explication glossaire]
   │
   ├─→ Carol: "Comment je déploie ?"
   │   Agent: "Dans ce projet: `make deploy-staging`. Voir DEPLOY.md"
   │   [Mémoire: Carol apprend le déploiement]
   │
   └─→ Carol: "Je préfère qu'on me tutoie"
       Agent: "✓ Noté !"
       [Mémoire user: préfère tutoiement]

3. Après 2 semaines
   │
   └─→ Agent connaît:
       - Style de communication de Carol
       - Ses domaines d'expertise émergents
       - Ses questions fréquentes
       - Ses préférences de travail
```

### 11.2 Transfert de Connaissance

```
1. Alice (experte) quitte le projet
   │
   ├─→ Ses mémoires "expert-validated" restent au niveau projet
   ├─→ Ses préférences personnelles sont archivées
   └─→ Ses décisions documentées deviennent "org knowledge"

2. Bob reprend le rôle d'Alice
   │
   ├─→ Agent lui présente: "Voici ce qu'Alice a documenté..."
   ├─→ Agent suggère: "Alice utilisait cette approche pour X"
   └─→ Continuité assurée malgré le départ
```

### 11.3 Cohérence Multi-Projet

```
1. User travaille sur Projet A et Projet B
   │
   ├─→ Projet A: "On utilise Jest pour les tests"
   ├─→ Projet B: "On utilise Vitest pour les tests"
   │
   └─→ Agent sait: contexte différent = réponse différente
       "Dans Projet A, tu utilises Jest. Dans Projet B, c'est Vitest."

2. User demande "Comment je teste ?" (sans contexte)
   │
   └─→ Agent: "Tu es sur quel projet ?
              - Projet A → Jest
              - Projet B → Vitest"
```

---

## 12. Roadmap

### Phase 1 : Fondations (MVP)
- [ ] Schéma SQLite matriciel
- [ ] Outils memory_learn, memory_query, memory_forget
- [ ] Apprentissage explicite
- [ ] Isolation user/project/org

### Phase 2 : Apprentissage
- [ ] Détection de feedback
- [ ] Inférence de préférences
- [ ] Décroissance de confiance
- [ ] Résolution de conflits

### Phase 3 : Propagation
- [ ] Propagation ascendante (consensus)
- [ ] Propagation descendante (policies)
- [ ] Barrières d'isolation
- [ ] Approbation workflows

### Phase 4 : Intelligence
- [ ] memory_reflect (consolidation)
- [ ] Détection de patterns
- [ ] Suggestions proactives
- [ ] Insights automatiques

### Phase 5 : Gouvernance
- [ ] Tableau de bord web
- [ ] Audit trail complet
- [ ] Conformité RGPD
- [ ] Export/Import

---

## Annexes

### A. Glossaire

| Terme | Définition |
|-------|------------|
| **Mémoire matricielle** | Système où les mémoires sont organisées en matrice multi-dimensionnelle (user × project × org) |
| **Propagation** | Processus de copie d'une mémoire vers un autre niveau de la hiérarchie |
| **Confiance** | Score 0-1 indiquant la fiabilité d'une mémoire |
| **Décroissance** | Réduction automatique de la confiance si mémoire non utilisée |
| **Consensus** | Accord entre plusieurs utilisateurs sur une même information |

### B. Références

- [OpenClaw Memory System (actuel)](./memory.md)
- [Pi Coding Agent](https://github.com/badlogic/pi-mono)
- [LangMem (Langchain)](https://github.com/langchain-ai/langmem)
- [Mem0 (anciennement EmbedChain)](https://github.com/mem0ai/mem0)

---

*Document généré le 2026-02-07*

# Vincent Granouillit · Agents IA et automatisation, encadrés

> Delivery manager, pas développeur. Je conçois des systèmes où **des agents IA font le travail et des humains décident aux moments clés**, avec des garde-fous vérifiés et des mesures réelles.

Ce dépôt est ma vitrine : chaque cas montre le problème, le parcours, qui fait quoi, le harnais qui encadre les agents, et ce que j'ai appris. Le code et les consignes complètes de chaque système restent privés ; ce qui est ici, c'est la réflexion et les preuves.

---

## Les cas

### 🛠️ [Tandem : de l'incident métier à la mise en production](cas/tandem/)
Un utilisateur signale un problème dans le chat. Un assistant le qualifie, un agent le corrige et le prouve par un test, un comité de quatre agents relit, et le responsable produit décide de la mise en production.
**Mesuré : 4 min 37 s du ticket à la production, 0,12 $ d'IA.** · [Démo en ligne](https://tandem.vincentgranouillit.com)

### 🗳️ [Echo : du prototype au service multi-organisations, en sept mois](cas/echo/)
Les retours produit rassemblés, votés et suivis jusqu'à Jira. De mai à décembre : une couche IA encadrée, un premier incident en exploitation, puis un vrai service à plusieurs organisations. Et les moments où l'humain a contredit les agents.
[En ligne](https://echo.vincentgranouillit.com)

### 🌙 [La nuit de l'autopilote : un agent qui travaille seul, encadré](cas/autopilote/)
Un agent travaille la nuit et dépose ses demandes de fusion ; rien n'arrive en production sans mon approbation, et c'est la plateforme qui le garantit.
**Premier run : 13 demandes de fusion, deux assouplissements de sécurité arrêtés par le relecteur.**

### À venir
- **Le parcours « évolution »** : une idée votée par les utilisateurs devient une fonctionnalité en production, avec les mêmes garde-fous que Tandem.
- **Une entreprise fictive à plusieurs services** : d'autres circuits sur le même moteur (notes de frais, demandes d'achat).
- **Les chaînes de Solo Builder** : des briques d'agents réutilisables, assemblées en chaînes (contenu, prospection, production).

---

## La méthode

```mermaid
flowchart LR
    S[💬 Une demande] --> A[🤖 Les agents font le travail]
    A --> R[🔍 D'autres agents relisent]
    R --> H{👤 Un humain décide}
    H -->|oui| P[✅ En service]
    H -->|non, avec une raison| A
    P --> M[📊 Tout est tracé et mesuré]

    style H fill:#fff4e1,color:#1f2328
    style P fill:#d4edda,color:#1f2328
```


Ce qui revient dans chaque cas, rangé dans [`methode/`](methode/) :

- **Le système propose, l'humain décide.** Des points d'arrêt explicites, aux moments où une erreur coûte cher.
- **Le harnais avant l'autonomie.** Droits minimaux, identités séparées pour chaque robot, protections garanties par la plateforme plutôt que par la consigne.
- **Le bon modèle au bon poste.** Un modèle léger là où il suffit, un modèle puissant seulement quand il le faut.
- **Tout est tracé et mesuré.** Journal horodaté, coût par étape, durées réelles.
- **La sécurité par construction**, pour un non-développeur : [politique de sécurité](SECURITY.md), [classification des données](policies/data-classification.md), [défense contre l'injection de consignes](policies/prompt-injection-defense.md), [gestion des secrets](policies/secrets-management.md).

Pour aller plus loin : [le système Solo Builder](methode/README.md) · [son architecture](docs/ARCHITECTURE.md) · [le modèle de fiche d'agent](agents/_TEMPLATE.md) et [les 14 fiches](agents/).

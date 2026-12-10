# Echo : du prototype au service multi-organisations, en sept mois

> **En ligne : https://echo.vincentgranouillit.com** · Fiche complète du projet : [echo-projet](https://github.com/VincentG32/echo-projet)

## Le problème

Les retours des utilisateurs d'un logiciel (bugs, idées, améliorations) arrivent dispersés : mails, réunions, tableurs. Echo les rassemble au même endroit. Chacun vote pour ce qui compte vraiment pour lui, et l'équipe produit priorise sur des données plutôt qu'à l'instinct.

## Une construction itérative, de mai à décembre 2026

Chaque version part de la précédente, en ajoutant ce que l'usage ou les retours ont fait apparaître.

```mermaid
timeline
    title Echo, de mai à décembre 2026
    section Mai
        V1 à V6 : Retours, votes, kanban : Tableau de bord, criticité des bugs : Tests et accessibilité
    section Août
        V7, la couche IA : Classification automatique : Compagnon de test avec garde-fou : Qualité mesurée
        Echo : Simplification et nouveau nom
    section Septembre
        Exploitation : Incident de quota analysé : Alertes protégées
    section Octobre et novembre
        Migration : D'Airtable vers PostgreSQL : Sauvegardes chiffrées
        Organisations : Invitations, rôles, projets et versions : Cahier et suivi des tests
        Console du propriétaire : Organisations clientes, coûts et revenus
    section Décembre
        Jira : Un retour devient un ticket : L'avancement revient seul
        Cahier assisté par l'IA : Groupes de testeurs : Métriques par version
```

| Période | Ce qui a été ajouté |
|---|---|
| **Mai** | Le socle (retours, votes, administration), puis le travail d'équipe (kanban, notifications, commentaires, tableau de bord), puis le pilotage des bugs (criticité, alertes, export). Tests automatisés et accessibilité WCAG 2.1 AA. |
| **Août** | La couche IA, précédée d'un audit de l'existant qui a révélé et fait corriger trois failles de sécurité. Le produit devient Echo. |
| **Septembre** | Premier incident en exploitation, analysé et corrigé (voir plus bas). |
| **Octobre et novembre** | Passage à une base PostgreSQL auto-hébergée. Echo devient un service : plusieurs organisations sans jamais mélanger leurs données, invitations, rôles, projets et versions, cahier de test par version, console du propriétaire (clients, santé technique, coûts). |
| **Décembre** | Synchronisation avec Jira dans les deux sens. Cahier de test rédigé avec l'aide de l'IA, tout ce qu'elle déduit restant marqué « à vérifier ». Groupes de testeurs et métriques par version. |

## Quand l'humain contredit le système

En mai, après la V1, l'agent de synthèse recommandait de persévérer. Les mesures disaient autre chose : 4 utilisateurs actifs pour un objectif de 10, parce que rien ne permettait de suivre un retour accepté, donc les contributeurs ne revenaient pas.

```mermaid
flowchart LR
    M[📊 Mesure après V1<br/>4 utilisateurs actifs sur 10 visés] --> A[🤖 Agent de synthèse<br/>« persévérer »]
    M --> H[👤 Décision humaine<br/>boucler avec les contributeurs,<br/>qui ne voient pas ce que devient leur retour]
    H --> P[🔀 Pivot vers la V2<br/>kanban + notifications]
    A -.->|non suivi| P

    style H fill:#fff4e1,color:#1f2328
    style P fill:#d4edda,color:#1f2328
```

Ce n'est pas la seule fois. Les agents proposaient un MVP limité aux retours et aux votes : j'ai ajouté l'administration, car sans modération l'outil devient incontrôlable dès les premiers utilisateurs malveillants. Ces décisions sont tracées avec leur justification dans le [Canvas du projet](../../canvas/example-pulse.yml), un exercice rétroactif qui a servi à éprouver le format du Canvas sur un cas réel.

## Une IA au service du produit, jamais une dépendance

Si l'IA tombe, l'application continue de fonctionner.

```mermaid
flowchart TD
    M["💬 Message du testeur"] --> G{"🛡️ Garde-fou"}
    G -- "hors sujet, manipulation,<br/>hors périmètre du rôle" --> R["❌ Refus poli,<br/>l'assistant n'est jamais appelé"]
    G -- "demande légitime" --> A["🤖 Compagnon de test"]
    A --> Rep["✅ Réponse sourcée :<br/>scénario du cahier cité, ou<br/>« votez plutôt que de dupliquer »"]
```

- **Classification automatique** : type et criticité proposés pour chaque retour. Un arbitrage humain n'est jamais écrasé par l'IA.
- **Plafond de consommation** par organisation : une fois atteint, l'IA se met en pause et les admins sont prévenus.
- **Qualité mesurée** : un jeu de cas (nominal, doublon, injection, hors périmètre…) est rejoué contre l'assistant réel, et un second modèle note chaque réponse. Résultat de référence : **4,96 sur 5**.

## L'incident de septembre

Le workflow de classification interrogeait la base toutes les minutes, même sans nouveau retour. Le 14 septembre, il a épuisé le quota mensuel de la base. Le workflow d'alerte a échoué à son tour, son accès à la messagerie ayant expiré : environ 2 140 erreurs en 35 heures, sans aucune alerte reçue.

```mermaid
flowchart LR
    subgraph AVANT["Avant : interroger en permanence"]
        direction TB
        W1["⚙️ Classification"] -- "toutes les minutes,<br/>1 440 appels par jour" --> B1[("🗂️ Base")]
    end
    subgraph APRES["Après : prévenir à l'événement"]
        direction TB
        App2["🌐 Application"] -- "à chaque nouveau retour" --> W2["⚙️ Classification"]
        W2 -- "2 appels" --> B2[("🗂️ Base")]
    end
    AVANT ==> APRES
```

Trois leçons : prévenir à l'événement plutôt qu'interroger en boucle ; au plus une alerte par heure et par workflow ; surveiller les accès qui expirent, car un accès qui tombe en silence est un point de défaillance à part entière.

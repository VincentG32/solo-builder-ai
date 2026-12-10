# La nuit de l'autopilote : un agent qui travaille seul, encadré

## Le problème

Un builder solo est le goulot de son propre système : rien n'avance quand il n'est pas devant l'écran. L'idée : laisser un agent travailler seul la nuit, sans lui donner les clés de la production.

## Le dispositif

Une session Claude Code dans le cloud travaille sous un compte GitHub dédié et dépose son travail sous forme de demandes de fusion. Les garde-fous :

- **Rien n'arrive sur la branche principale sans mon approbation.** C'est GitHub qui bloque, pas la discipline de l'agent : j'ai vérifié que l'agent ne peut ni approuver ni fusionner son propre travail.
- **Rien n'est mis en ligne**, aucun message n'est envoyé, rien n'est supprimé. Données de test seulement.
- **Un comité qui construit et un comité qui conteste**, séparés, et un feu 🟢 🟠 🔴 par fonctionnalité. La sécurité, l'argent, les suppressions et les messages sont toujours 🔴 : ils attendent ma décision.
- **Un bilan écrit au réveil.** Je relis et je décide de ce qui est fusionné.

## Le premier run (nuit du 23 au 24/11/2026)

```mermaid
sequenceDiagram
    participant A as 🤖 Agent (nuit)
    participant B as Comité qui construit
    participant C as Comité qui conteste
    participant G as GitHub
    participant V as 👤 Vincent (matin)
    A->>B: produit une fonctionnalité
    B->>C: soumet le travail
    C-->>A: 🟢 🟠 🔴 + remarques
    A->>G: dépose une demande de fusion
    G--xA: fusion refusée sans approbation
    A->>V: bilan écrit au réveil
    V->>G: approuve ce qu'il retient
```


- **13 demandes de fusion**, aucune alerte rouge.
- **12 fiches d'agents** rédigées, puis relues et validées par moi.
- **Deux brouillons qui assouplissaient une règle de sécurité** ont été corrigés par le relecteur avant de m'arriver.

## Ce que j'en retiens

- **Un garde-fou qui dépend de la bonne volonté de l'agent n'en est pas un.** La protection décisive est celle de la plateforme (GitHub refuse la fusion), pas la consigne.
- **Le relecteur sert.** Deux brouillons relâchaient une règle de sécurité. Un second regard indépendant les a arrêtés avant qu'ils n'arrivent jusqu'à moi.
- **Tester ses propres barrières.** Avant de laisser tourner l'agent, j'ai essayé de contourner moi-même les protections. Un des essais a révélé une faille, refermée avant le premier run.

Les consignes complètes de l'agent : [`AUTOPILOTE.md`](../../AUTOPILOTE.md).

# Tandem : de l'incident métier à la mise en production

> Des agents IA font le travail, un humain décide aux moments clés.
> **Démo en ligne : https://tandem.vincentgranouillit.com**

## Le problème

Dans une application métier, un incident suit un long chemin : l'utilisateur le signale mal, le ticket est incomplet, le développeur le reproduit difficilement, la correction attend une relecture, puis une validation. Les outils d'IA qui corrigent du code existent déjà. Ce qui manque, c'est la **chaîne complète côté métier**, avec ses décisions humaines et ses mesures.

Tandem automatise cette chaîne de bout en bout, sans retirer à l'humain les décisions qui lui reviennent.

## Le terrain de démonstration

L'espace documentaire de la **Banque Orvelin**, une banque fictive : des conseillers déposent et valident des documents clients. Le visiteur peut :

- **rejouer un incident réel**, pas à pas, à partir de son journal enregistré ;
- **essayer en vrai**, sur invitation : il choisit une panne, la constate, la signale à l'assistant avec ses mots, et de vrais agents la traitent. Les agents ne savent pas quelle panne a été choisie.

## Le parcours

```mermaid
flowchart TD
    A[Signalement<br/>dans le chat] --> B[Qualification<br/>assistant IA]
    B --> C{✋ Le déclarant<br/>confirme}
    C --> D[Ticket Jira<br/>complet]
    D --> E[Correction<br/>agent IA]
    E --> F[Relecture<br/>comité de 4 agents]
    F -->|🔴 bloquant| E
    F --> G[Dev puis<br/>préproduction]
    G --> H{✋ Le responsable<br/>produit décide}
    H -->|refus commenté| E
    H -->|validation| I[Production<br/>déclarant prévenu]

    style C fill:#fff4e1,color:#1f2328
    style H fill:#fff4e1,color:#1f2328
    style I fill:#d4edda,color:#1f2328
```

| Étape | Qui | Ce qui se passe |
|---|---|---|
| Qualification | Assistant (Claude Haiku 5.5) | Transforme le message en ticket complet : étapes, attendu, constaté, impact, criticité justifiée, critères d'acceptation en Gherkin. Il ne pose que les questions qui manquent. |
| Confirmation | **Le déclarant** | Relit un résumé en langage métier et confirme. |
| Correction | Agent (Claude Sonnet 5.5, puis Opus 5.5 au second essai) | Reproduit le défaut par un test, corrige au plus juste, relance tous les tests, pousse sa branche. |
| Relecture | Comité : QA et PO (Haiku 5.5), audit technique et conformité (Sonnet 5.5) | Quatre avis indépendants 🟢 🟠 🔴, chacun avec ses preuves. Un 🔴 renvoie en correction ; les 🟠 passent avec leurs réserves affichées. |
| Livraison | Robot de livraison | Dev, puis préproduction, une fois les tests automatiques au vert. |
| Décision | **Le responsable produit** | Essaie la correction en préproduction, lit une fiche de décision (criticité, avis du comité, liste de contrôle), valide ou refuse avec un commentaire. |
| Production | Robot de livraison | Fusion, déploiement, message au déclarant. |

## Le harnais : ce qu'un agent n'a pas le droit de faire

```mermaid
flowchart LR
    A[🤖 Agent de correction] -->|peut| A1[✅ Écrire sur sa branche]
    A --x|ne peut pas| A2[⛔ Fusionner, toucher dev,<br/>préproduction, production,<br/>ou les tests existants]
    L[🤖 Robot de livraison] -->|peut| L1[✅ Déplacer dev<br/>puis préproduction]
    PO[👤 Responsable produit] -->|seul son clic| M[✅ Mise en production]

    style PO fill:#fff4e1,color:#1f2328
    style M fill:#d4edda,color:#1f2328
    style A2 fill:#f8d7da,color:#1f2328
```


- **Un agent ne met jamais en production.** La fusion vers la production ne part que du clic du responsable produit.
- **Chaque robot a sa propre identité**, avec des droits limités au strict nécessaire et des accès valables une heure. Aucun agent n'agit au nom d'un humain.
- **L'agent de correction travaille sur sa branche.** Il ne peut ni fusionner, ni toucher aux branches des environnements, ni modifier les tests existants.
- **Les environnements sont étanches** : le code de dev, écrit en partie par l'agent, ne peut pas lire les données de production.
- **Un plafond de coût par essai**, et un seul incident traité à la fois.
- **Un journal en ajout seul** : chaque étape est horodatée, avec l'acteur, le modèle utilisé et le coût. Le journal ne se réécrit pas, il se corrige par une nouvelle ligne.

## Les règles d'escalade

```mermaid
flowchart TD
    T[Ticket qualifié] --> S1[Essai 1 · Sonnet 5.5]
    S1 --> C1{Comité}
    C1 -->|🟢 ou 🟠| V{Responsable produit}
    C1 -->|🔴| S2[Essai 2 · Opus 5.5<br/>avec les remarques]
    V -->|refus commenté| S2
    S2 --> C2{Comité}
    C2 -->|🟢 ou 🟠| V2{Responsable produit}
    C2 -->|🔴| H[👤 Rendu à un humain]
    V2 -->|second refus| H
    V -->|validation| P[✅ Production]
    V2 -->|validation| P

    style H fill:#f8d7da,color:#1f2328
    style P fill:#d4edda,color:#1f2328
    style V fill:#fff4e1,color:#1f2328
    style V2 fill:#fff4e1,color:#1f2328
```


- **« Deux échecs, un humain »** : après deux corrections rejetées par le comité, ou deux refus du responsable produit, le ticket est rendu à un humain.
- **Fonctionnel au responsable produit, technique au développeur.**
- **Incident de sécurité** : un robot coupe d'abord l'accès au document en cause, puis la correction passe en priorité, avec une relecture de conformité plus stricte.

## Le bon modèle au bon poste

| Poste | Modèle | Pourquoi |
|---|---|---|
| Qualification | Haiku 5.5 | Conversation rapide et peu coûteuse, encadrée par une confirmation humaine. |
| Correction | Sonnet 5.5, puis Opus 5.5 | Le modèle intermédiaire suffit le plus souvent ; le plus puissant reprend seulement après un échec. |
| QA et PO | Haiku 5.5 | Vérifier une correction contre un ticket et des tests. |
| Audit technique et conformité | Sonnet 5.5 | Lire du code et juger un risque demande plus de profondeur. |

## Mesures réelles

Mesurées dans le journal, du ticket à la mise en production, décision humaine comprise.

| Incident | Sujet | Durée | Coût IA |
|---|---|---|---|
| GED-17 (10/12/2026) | Un document de crédit déposé n'apparaît pas | 4 min 37 s, dont 1 min 3 s de décision humaine | 0,12 $ |
| GED-15 (10/12/2026) | Un document confidentiel visible par une personne non habilitée | 5 min 04 s | 0,13 $ |

### GED-17 minute par minute

```mermaid
gantt
    title GED-17 : du ticket à la production (10/12/2026)
    dateFormat HH:mm:ss
    axisFormat %H:%M:%S
    section Agents
    Qualification avec le déclarant :a1, 20:34:57, 20:36:02
    Correction (Sonnet 5.5)         :a2, 20:36:06, 20:36:45
    Relecture du comité              :a3, 20:36:45, 20:37:41
    Livraison dev puis préproduction :a4, 20:37:41, 20:38:31
    section Humain
    Décision du responsable produit  :crit, h1, 20:38:31, 20:39:34
```

Sur GED-17, l'agent a corrigé au premier essai en 39 secondes, y compris une fausse manœuvre qu'il a repérée et rattrapée seul.

## Quatre règles d'agents, et leur histoire

**1. « Ne jamais affirmer un état qu'un outil n'a pas confirmé. »** (assistant)
Lors d'un test, l'assistant a clôturé par erreur un ticket déjà qualifié, puis a assuré à l'utilisatrice que son signalement restait suivi. Deux corrections : cette règle dans ses consignes, et un **verrou dans le workflow qui ne dépend pas de l'IA** (un ticket qualifié ne peut plus être clôturé par l'assistant). La consigne réduit le risque ; le verrou le supprime.

**2. « Reproduire le scénario du ticket avec les données réelles, sinon s'arrêter. »** (agent de correction)
Pour tester le chemin d'échec, l'agent a reçu un ticket sur un code sain. Au lieu de s'arrêter, il a trouvé un autre défaut réel, sans lien prouvé avec le ticket, et l'a corrigé proprement. Tous les contrôles automatiques sont passés : propre sur la forme, faux sur le fond. C'est la raison d'être du comité et de la décision humaine. Depuis, un défaut repéré en chemin est signalé, pas corrigé.

**3. « Une affirmation sans preuve est une réserve. »** (comité)
Sur GED-17, l'agent a écrit que son test échouait avant la correction. Le relecteur QA a rendu un 🟠 : la sortie du test avant correction n'était pas jointe. Le comité ne juge pas un compte rendu, il juge des preuves.

**4. « Un sujet, un ticket. »** (assistant)
Une question d'utilisation posée dans la même conversation qu'un incident a fait clôturer l'incident. Depuis, chaque sujet a son ticket, et l'assistant n'a plus le droit de requalifier un ticket déjà qualifié.

## Ce qui reste privé

Le code, les consignes complètes des agents, les workflows d'orchestration et les accès restent dans un dépôt privé. L'assistant parle à des inconnus sur une démo publique : publier ses consignes exactes donnerait le mode d'emploi pour le contourner.

## Stack

Next.js sur Vercel (trois environnements : dev, préproduction, production) · Jira · n8n auto-hébergé (orchestration) · Supabase auto-hébergé (journal) · Claude Haiku 5.5, Sonnet 5.5 et Opus 5.5 · Claude Managed Agents pour l'agent de correction · GitHub (identités des robots, règles de dépôt).

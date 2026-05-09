# ☁️ cloud-architecture — Plugin Claude Cowork

Plugin Claude Cowork pour maîtriser les architectures cloud IT : conception d'infrastructures, comparaison AWS/Azure/GCP, analyse de risques et préparation aux examens.

Conçu pour le cours **IT Cloud Architecture**, utilisable par tout étudiant ou professionnel IT.

---

## Ce que fait ce plugin

- Conçoit une architecture cloud adaptée à un besoin avec diagramme et justification de chaque composant
- Compare les services AWS, Azure et GCP sur n'importe quel critère
- Explique les concepts cloud (IaaS/PaaS/SaaS, haute disponibilité, sécurité, réseau)
- Identifie les risques, coûts cachés et pièges d'une architecture
- Génère des sessions de préparation à l'examen avec correction

---

## Structure

```
cloud-architecture/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── concevoir-architecture/
│       └── SKILL.md
├── commands/
│   ├── concevoir.md       ← /cloud:concevoir
│   ├── comparer.md        ← /cloud:comparer
│   └── exam.md            ← /cloud:exam
├── references/
│   └── equivalences.md
├── global-instructions.md
└── folder-instructions.md
```

---

## Installation

1. Télécharge ou clone ce dossier
2. Dans Claude Cowork, ouvre le dossier `cloud-architecture`
3. Cowork détecte automatiquement le plugin via `plugin.json`

---

## Commandes disponibles

| Commande | Description |
|---|---|
| `/cloud:concevoir` | Conçoit une architecture cloud à partir d'un besoin |
| `/cloud:comparer` | Compare AWS, Azure et GCP sur un service ou critère |
| `/cloud:exam` | Lance une session de préparation à l'examen |

---

## Exemples d'utilisation

**Conception d'architecture :**
```
/cloud:concevoir
Je dois déployer une application web e-commerce avec environ 10 000 visiteurs/jour,
des pics x5 pendant les soldes, des données clients soumises au RGPD,
et un budget serveur de 300€/mois maximum.
```

**Comparaison de services :**
```
/cloud:comparer
Comparaison des bases de données relationnelles managées entre AWS RDS, Azure SQL et Cloud SQL GCP.
```

**Préparation examen :**
```
/cloud:exam
Thème : haute disponibilité et disaster recovery
```

**Sans commande (déclenchement automatique) :**
```
Quelle est la différence entre un IaaS et un PaaS ? Donne-moi un exemple concret de chaque.
```

---

## Prérequis

- Claude Cowork installé (application desktop Claude)
- Aucune configuration supplémentaire requise

---

## Concepts couverts

IaaS, PaaS, SaaS, FaaS, serverless, conteneurs, VPC, sous-réseaux, load balancer, auto-scaling, haute disponibilité, multi-AZ, disaster recovery, IAM, groupes de sécurité, WAF, chiffrement, CDN, stockage objet/bloc, bases de données managées, cache, monitoring, équivalences AWS/Azure/GCP, coûts cloud, vendor lock-in.

---

## Contribution

Les améliorations sont les bienvenues : ouvrir une issue ou une pull request avec la modification du `SKILL.md` concerné.

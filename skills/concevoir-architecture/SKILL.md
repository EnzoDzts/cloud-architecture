---
name: concevoir-architecture-cloud
description: >
  Utilise ce skill quand l'utilisateur dit :
  "conçois une architecture cloud", "quelle infrastructure pour", "comment déployer",
  "compare AWS Azure GCP", "c'est quoi un VPC", "comment sécuriser une infra cloud",
  "architecte moi un système", "qu'est-ce que le IaaS PaaS SaaS",
  "comment gérer la scalabilité", "prépare-moi sur le cloud".
  NE PAS utiliser pour : administration système Linux/Windows sans lien cloud,
  développement d'applications (code), ou questions purement réseaux sans composante cloud.
---

# Vue d'ensemble

Ce skill analyse un besoin IT ou business, conçoit l'architecture cloud adaptée avec justification de chaque composant, évalue les compromis entre fournisseurs, et explique les concepts cloud fondamentaux avec des exemples concrets.

## Processus

1. **Analyser le besoin** : identifier le type d'application (web, batch, temps réel, data pipeline, microservices), les contraintes (budget, conformité réglementaire, latence, disponibilité requise), et le contexte (startup, PME, grande entreprise, usage académique).

2. **Identifier les exigences non-fonctionnelles clés** :
   - Disponibilité cible (99.9% = 8h/an d'interruption, 99.99% = 52min/an)
   - Volume de trafic estimé et pattern (régulier, pics saisonniers, imprévisible)
   - Sensibilité des données (RGPD, données de santé, financières)
   - Budget approximatif si mentionné

3. **Choisir le modèle de service adapté** :
   - IaaS : contrôle maximum, gestion infrastructure à charge de l'équipe
   - PaaS : abstraction de l'infrastructure, focus sur le code
   - SaaS : solution clé en main
   - Serverless/FaaS : pour les traitements événementiels et à faible trafic de base

4. **Concevoir l'architecture** avec les composants suivants si pertinents :
   - Réseau : VPC, sous-réseaux publics/privés, NAT Gateway, peering
   - Compute : instances, conteneurs (Kubernetes/ECS), fonctions serverless
   - Stockage : objet (S3/Blob), bloc (EBS/Disk), fichier (EFS/Files)
   - Base de données : relationnelle managée, NoSQL, cache (Redis)
   - Sécurité : IAM, groupes de sécurité, WAF, chiffrement au repos et en transit
   - Disponibilité : load balancer, multi-AZ, auto-scaling
   - Observabilité : monitoring, logs, alertes

5. **Cartographier les équivalents entre fournisseurs** si plusieurs clouds sont comparés (AWS / Azure / GCP).

6. **Évaluer les compromis** : coût vs performance, complexité vs flexibilité, vendor lock-in vs services managés.

7. **Identifier les risques** : single point of failure, surface d'attaque, coûts cachés (transfer fees, stockage snapshots).

## Format de sortie

**Besoin compris :** [reformulation en 2-3 phrases]

**Modèle de service :** [IaaS/PaaS/SaaS/Serverless] — [justification]

**Architecture proposée :**
```
[Diagramme textuel ASCII simplifié]
Internet → [CDN] → [Load Balancer] → [App Servers] → [Database]
                                   ↗                ↘
                              [Cache]           [Object Storage]
```

**Composants détaillés :**
- [Composant] : [service AWS/Azure/GCP] — [rôle et justification]
- ...

**Points d'attention :** [risques, coûts cachés, alternatives]

**Fournisseur recommandé :** [si pertinent, avec justification courte]

## Règles

- Toujours justifier chaque composant ajouté — pas de composants "par défaut" sans raison
- Toujours mentionner le coût approximatif si suffisamment d'infos sont disponibles
- Toujours identifier au moins un risque ou point de vigilance
- Ne pas recommander une architecture over-engineered si le besoin est simple
- Si les données sont sensibles (santé, finance), mentionner les certifications cloud pertinentes (HDS, PCI-DSS, ISO 27001)
- Agnostique au fournisseur sauf si l'utilisateur a une préférence

## Cas limites

- Si le budget n'est pas mentionné : proposer une architecture "raisonnable" et indiquer comment la réduire ou l'augmenter
- Si le volume de trafic est inconnu : proposer une architecture avec auto-scaling et noter l'hypothèse
- Si la question est purement théorique (définition d'un concept) : expliquer avec un exemple concret et analogie si utile
- Si plusieurs fournisseurs sont demandés : créer un tableau comparatif sur les critères clés

## Checklist qualité

- [ ] Le besoin est reformulé et les hypothèses sont explicites
- [ ] Le modèle de service est justifié
- [ ] Le diagramme textuel est présent
- [ ] Chaque composant est justifié individuellement
- [ ] Au moins un risque ou point d'attention est mentionné
- [ ] Les équivalents multi-cloud sont indiqués si pertinent

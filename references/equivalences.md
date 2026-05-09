# Référence Cloud — Équivalences et concepts clés

## Modèles de service

| Modèle | Ce que le client gère | Ce que le cloud gère | Exemples |
|---|---|---|---|
| IaaS | OS, runtime, app, données | Hardware, réseau, virtualisation | EC2, Azure VM, GCP Compute Engine |
| PaaS | App, données | Tout le reste | App Engine, Azure App Service, Heroku |
| SaaS | Rien (config uniquement) | Tout | Gmail, Salesforce, Office 365 |
| FaaS/Serverless | Code de la fonction | Tout | Lambda, Azure Functions, Cloud Functions |
| CaaS | Conteneurs, app | Orchestration, infra | EKS, AKS, GKE |

## Équivalences AWS / Azure / GCP

| Catégorie | AWS | Azure | GCP |
|---|---|---|---|
| Compute VM | EC2 | Virtual Machines | Compute Engine |
| Serverless | Lambda | Azure Functions | Cloud Functions |
| Conteneurs managés | EKS (Kubernetes) | AKS | GKE |
| Stockage objet | S3 | Blob Storage | Cloud Storage |
| Stockage bloc | EBS | Managed Disks | Persistent Disk |
| BDD relationnelle managée | RDS | Azure SQL Database | Cloud SQL |
| BDD NoSQL | DynamoDB | Cosmos DB | Firestore / Bigtable |
| Cache | ElastiCache (Redis) | Azure Cache for Redis | Memorystore |
| CDN | CloudFront | Azure CDN | Cloud CDN |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| Load Balancer | ALB / NLB | Azure Load Balancer | Cloud Load Balancing |
| Réseau privé | VPC | VNet | VPC |
| IAM | IAM | Azure AD / Entra ID | IAM |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |
| ML managé | SageMaker | Azure ML | Vertex AI |
| Data warehouse | Redshift | Synapse Analytics | BigQuery |
| Message queue | SQS / SNS | Service Bus | Pub/Sub |

## Concepts de haute disponibilité

**Region :** zone géographique large (ex : eu-west-1 = Irlande)
**Availability Zone (AZ) :** datacenter indépendant dans une région (minimum 2-3 par région)
**Multi-AZ :** déploiement dans plusieurs AZ pour tolérance aux pannes
**Multi-region :** déploiement dans plusieurs régions pour disaster recovery

**SLA de disponibilité :**
- 99% → 87,6h de downtime/an
- 99.9% → 8,76h de downtime/an
- 99.99% → 52min de downtime/an
- 99.999% → 5,26min de downtime/an

## Modèles de responsabilité partagée

Le cloud est responsable de la sécurité **de** l'infrastructure.
Le client est responsable de la sécurité **dans** l'infrastructure.

Ce que le client doit toujours gérer : IAM, chiffrement des données, configuration des groupes de sécurité, patchs de l'OS (en IaaS), et les accès applicatifs.

## Patterns d'architecture courants

**Scalabilité horizontale :** ajouter des instances identiques derrière un load balancer
**Scalabilité verticale :** augmenter la puissance d'une instance (limité et avec downtime)
**Auto-scaling :** ajustement automatique du nombre d'instances selon des métriques (CPU, requêtes/s)
**Circuit breaker :** isoler un service défaillant pour éviter la propagation des erreurs
**Event-driven :** communication asynchrone via queues/topics (découplage des services)
**Strangler fig :** migration progressive d'un monolithe vers microservices

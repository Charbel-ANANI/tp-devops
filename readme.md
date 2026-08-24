# TP DevOps — Pipeline complet Docker → Kubernetes → GitOps → Cloud → Observabilité
 
Projet de démonstration DevOps déployant une application 3-tiers (frontend, backend, base de données) à travers une chaîne complète d'outils professionnels : conteneurisation, orchestration, intégration continue, GitOps, infrastructure as code et observabilité.
 
## Architecture
 
```
GitHub (code source) 
    │
    ├── GitHub Actions (CI) ──► Docker Hub (images)
    │
    └── GitHub (manifests K8s) ──► ArgoCD ──► Cluster K3s
                                                   │
                        ┌──────────────┬───────────┼───────────┬──────────────┐
                        │              │            │           │              │
                    Frontend       Backend          DB      Filebeat    ElasticSearch
                    (Nginx)        (Flask)      (PostgreSQL)  (logs)       + Kibana
```
 
## Stack technique
 
- **Conteneurisation** : Docker, Docker Compose
- **CI/CD** : GitHub Actions
- **Registry** : Docker Hub
- **Orchestration** : Kubernetes (K3s)
- **GitOps** : ArgoCD
- **Infrastructure as Code** : Terraform (AWS EC2, Security Groups)
- **Observabilité** : ElasticSearch, Kibana, Filebeat
- **Réseau/OS** : Ubuntu Server 24.04 LTS, VirtualBox, SSH, ufw
## Ce que le projet démontre
 
- Conteneurisation d'une application multi-services avec persistance des données (volumes Docker)
- Pipeline CI automatisé : build et push d'images à chaque commit
- Déploiement Kubernetes avec gestion des ConfigMaps, Secrets, Services et scaling
- Auto-healing et haute disponibilité (réplication de pods, recréation automatique)
- Déploiement continu via GitOps : synchronisation automatique entre Git et le cluster, sans intervention manuelle
- Provisioning d'infrastructure cloud reproductible et destructible à la demande (Terraform)
- Centralisation et recherche de logs applicatifs en temps réel (stack ELK)
## Checkpoints validés
 
| Étape | Checkpoint | Résultat |
|---|---|---|
| Docker | Persistance des données après `down`/`up` | ✅ Validé |
| CI | Push GitHub déclenche le build et le push vers Docker Hub | ✅ Validé |
| Kubernetes | Suppression d'un pod → recréation automatique (auto-healing) | ✅ Validé |
| Kubernetes | Scaling manuel de 2 à 4 replicas | ✅ Validé |
| ArgoCD | Modification Git → synchronisation automatique du cluster | ✅ Validé |
| Terraform | Cycle complet `apply` → `destroy` sur AWS EC2 | ✅ Validé |
| Observabilité | Erreur applicative provoquée → visible dans Kibana en quelques secondes | ✅ Validé |
 
## Reproduire ce déploiement
 
### Prérequis
- Docker et Docker Compose
- Un cluster Kubernetes (K3s recommandé pour un environnement local)
- Terraform + AWS CLI configuré
- Compte GitHub, Docker Hub
### Déploiement local (Docker Compose)
```bash
git clone https://github.com/Charbel-ANANI/tp-devops.git
cd tp-devops
docker-compose up -d
```
 
### Déploiement Kubernetes
```bash
curl -sfL https://get.k3s.io | sh -
kubectl apply -f k8s/
```
 
### GitOps avec ArgoCD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# Connecter ArgoCD au repo https://github.com/Charbel-ANANI/tp-devops-k8s-manifests.git via l'UI
```
 
### Infrastructure AWS (Terraform)
```bash
cd terraform-aws
terraform init
terraform apply
```
 
## Repos associés
 
- **Code applicatif + CI** : [tp-devops](https://github.com/Charbel-ANANI/tp-devops)
- **Manifests Kubernetes (GitOps)** : [tp-devops-k8s-manifests](https://github.com/Charbel-ANANI/tp-devops-k8s-manifests)
## Auteur
 
Charbel ANANI — projet réalisé en autoformation pratique, dans le cadre de la préparation à un stage DevOps/Cloud.

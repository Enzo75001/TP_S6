# S6 — Scalabilité & Résilience

Ce dossier contient les livrables pour le module S6 du TP Final, concentré sur la scalabilité et la résilience des applications dans Kubernetes.

## Objectifs

*   **Dimensionnement** : Configuration des `requests` et `limits` pour assurer la QoS (Quality of Service).
*   **Autoscaling** : Mise en œuvre du Horizontal Pod Autoscaler (HPA) basé sur le CPU et des métriques personnalisées.
*   **Résilience** : Protection contre les interruptions volontaires avec Pod Disruption Budget (PDB).
*   **Déploiement Avancé** : Stratégie de déploiement Canary utilisant Argo Rollouts.
*   **Observabilité & Performance** : Définition des SLI/SLO et tests de charge avec k6.

## Prérequis

*   Un cluster Kubernetes (ex: Minikube)
*   `kubectl` configuré
*   [Argo Rollouts](https://argoproj.github.io/argo-rollouts/) installé sur le cluster
*   Metrics Server activé (pour le HPA)
*   [k6](https://k6.io/) (ou Docker pour l'exécuter)

## Installation et Utilisation

### 1. Préparation de l'environnement

Assurez-vous que Minikube est lancé et que les extensions nécessaires sont activées :

```bash
minikube start
minikube addons enable metrics-server
kubectl create namespace workshop
# Installation d'Argo Rollouts si nécessaire
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

### 2. Déploiement des ressources

Appliquez les manifestes Kubernetes :

```bash
kubectl apply -f deployment.yaml
kubectl apply -f hpa.yaml
kubectl apply -f pdb.yaml
kubectl apply -f rollout.yaml
```

### 3. Tests de Charge (k6)

Pour lancer le scénario de test de charge (50 req/s pendant 5 minutes) :

**Option A : Avec k6 installé localement**
```bash
# Nécessite un port-forward dans un autre terminal : kubectl port-forward svc/api 8080:80 -n workshop
k6 run load_test.js
```

**Option B : Avec Docker**
```bash
# Assurez-vous que le service est accessible (port-forward ou network host)
docker run --rm -i --network host -v $(pwd):/src grafana/k6 run /src/load_test.js
```

### 4. Vérification

*   **HPA** : Surveillez la mise à l'échelle des pods :
    ```bash
    kubectl get hpa -n workshop -w
    ```
*   **Canary** : Observez le déroulement du rollout :
    ```bash
    kubectl argo rollouts get rollout api -n workshop --watch
    ```

## Fichiers

*   `deployment.yaml` : Déploiement de l'API `httpbin` avec configuration QoS.
*   `hpa.yaml` : Configuration de l'autoscaling horizontal.
*   `pdb.yaml` : Budget d'interruption de pod pour la haute disponibilité.
*   `rollout.yaml` : Définition du déploiement Canary.
*   `load_test.js` : Script de test de charge k6.
*   `slo_sli.md` : Documentation des indicateurs et objectifs de niveau de service.

# Fleetman-kubernetes

Projet 4KUBE : déploiement de l'application Fleetman sur un cluster Kubernetes construit avec kubeadm.

Groupe : Hyunah PARK, Mathys CARON, Fatima EL BOUZIANI

## Le cluster

3 VM Ubuntu 22.04 créées avec Vagrant + VMware Workstation (fichier [cluster/Vagrantfile](cluster/Vagrantfile)).

| Nœud        | Rôle                        | IP            | CPU | RAM  |
|-------------|-----------------------------|---------------|-----|------|
| k8s-master  | control-plane, serveur NFS  | 192.168.60.10 | 2   | 2 Go |
| k8s-worker1 | worker                      | 192.168.60.11 | 2   | 3 Go |
| k8s-worker2 | worker                      | 192.168.60.12 | 2   | 3 Go |

- Kubernetes v1.30 (kubeadm), containerd
- Réseau des Pods : Calico v3.28.2 (pour les NetworkPolicies)
- Stockage MongoDB : partage NFS `/srv/nfs/mongo` sur le master

## L'application

| Composant                   | Image                                  | Replicas | Service                  |
|-----------------------------|----------------------------------------|----------|--------------------------|
| fleetman-queue              | supinfo4kube/queue:1.1.0               | 1        | ClusterIP (8161, 61616)  |
| fleetman-position-simulator | supinfo4kube/position-simulator:1.1.0  | 1        | ClusterIP (8080)         |
| fleetman-position-tracker   | supinfo4kube/position-tracker:1.1.0    | 2        | ClusterIP (8080)         |
| fleetman-api-gateway        | supinfo4kube/api-gateway:1.1.0         | 2        | ClusterIP (8080)         |
| fleetman-webapp             | supinfo4kube/web-app:1.1.0             | 2        | NodePort 80:30080        |
| fleetman-mongodb            | mongo:3.6.23                           | 1        | ClusterIP (27017)        |

```
position-simulator ──→ queue ──→ position-tracker ──→ mongodb
navigateur ──→ webapp ──→ api-gateway ──→ position-tracker
```

Accès : http://192.168.60.10:30080 (le NodePort est aussi ouvert sur les workers).

## Contenu du dépôt

```
cluster/      Vagrantfile (création des 3 VM)
plateforme/   networkpolicies.yaml, stockage-nfs.yaml (PersistentVolume NFS)
donnees/      mongodb.yaml, position-tracker.yaml
web/          queue, position-simulator, api-gateway, webapp, pdb
docs/         notes de chaque partie
test-k3d/     StorageClass pour tester en local avec k3d
```

## Déploiement

Une fois le cluster prêt (kubeadm, Calico, NFS sur le master), sur `k8s-master` :

```bash
git clone https://github.com/Fati-glitch/fleetman-k8s.git
cd fleetman-k8s
sed -i "s/IP_DU_MASTER/192.168.60.10/" plateforme/stockage-nfs.yaml
kubectl apply -f plateforme/
kubectl apply -f donnees/
kubectl apply -f web/
kubectl get pods -o wide -w
```

Vérification :

```bash
kubectl get nodes
kubectl get deploy,svc,pvc,pv,netpol
```

Attendu : 6 Deployments, 6 Services, `mongo-pvc` Bound, 6 NetworkPolicies, tous les Pods Running sur les workers.

## Choix principaux

- **Un seul point d'entrée** : seule la webapp est exposée (NodePort 30080), le reste est en ClusterIP.
- **Haute disponibilité** : 2 replicas répartis sur les 2 workers (`topologySpreadConstraints`) + PodDisruptionBudget `minAvailable: 1` pour webapp, api-gateway et position-tracker.
- **MongoDB** : Deployment (et non StatefulSet) en stratégie `Recreate`, données sur NFS → recréé sur l'autre worker si un nœud tombe.
- **Tolérances de 30 s** sur `unreachable` / `not-ready` pour relancer rapidement les Pods d'un worker tombé.
- **NetworkPolicies** : tout est refusé par défaut, puis seuls les flux nécessaires sont autorisés.

## Remarques

- **Noms `fleetman-*`** (et non `trucks-*`) : les images appellent les autres services par ces noms DNS.
- **Namespace `default`** : il est écrit en dur dans les adresses utilisées par les images.
- **Images 1.1.0** : les tags 1.0.1 / 1.0.0 du sujet n'existent qu'en `linux/arm64` ; 1.1.0 existe en amd64.

# 3. Les données et l'isolation (personne 3)

## MongoDB : Deployment + PVC + NFS

- `mongo:3.6.23`, 1 replica, `strategy: Recreate` (jamais deux MongoDB sur les mêmes fichiers).
- Le PVC `mongo-pvc` (1 Gi, classe `fleetman-nfs`) est lié au PV `mongo-pv`, qui est un partage NFS sur le master.
- **Pourquoi un Deployment plutôt qu'un StatefulSet ?** Quand un nœud tombe brutalement, un StatefulSet attend la confirmation que l'ancien Pod est mort avant de le recréer : MongoDB resterait indisponible. Un Deployment recrée le Pod tout de suite sur l'autre worker, qui monte le même partage NFS.

## position-tracker

2 replicas répartis sur les deux workers. Ils lisent tous les deux `fleetman-queue` et écrivent dans `fleetman-mongodb`.

## Isolation réseau (NetworkPolicies)

Une politique `fleetman-refuser-tout` bloque tout le trafic entrant vers les Pods `projet: fleetman`, puis seuls les flux nécessaires sont rouverts :

```
navigateur ──80──→ webapp ──8080──→ api-gateway ──8080──→ tracker ──27017──→ mongodb
simulator ──61616──→ queue ←──61616── tracker
```

Associées aux Services ClusterIP, elles garantissent que MongoDB n'est joignable que par le tracker, et la queue uniquement par le simulator et le tracker.

![Services, PVC, PV, NetworkPolicies](images/capture4.png)

## Test de persistance

```bash
kubectl exec deploy/fleetman-mongodb -- mongo --quiet --eval "db.adminCommand('listDatabases')"
kubectl delete pod -l app=fleetman-mongodb
# attendre que le nouveau Pod soit Running
kubectl exec deploy/fleetman-mongodb -- mongo --quiet --eval "db.adminCommand('listDatabases')"
ls /srv/nfs/mongo
```

![Persistance avant/après suppression du Pod](images/capture5.png)

## Questions de l'étape 22

1. **Pourquoi les données ont-elles survécu à la suppression du Pod ?** MongoDB écrit dans `/data/db`, qui n'est pas dans le conteneur mais monté depuis le PVC. Supprimer le Pod ne supprime ni le PVC ni le PV (`Retain`) : le nouveau Pod remonte le même volume.
2. **Où se trouvent physiquement les fichiers de MongoDB ?** Sur le disque de la VM `k8s-master`, dans `/srv/nfs/mongo`, partagé en NFS vers le worker où tourne MongoDB.

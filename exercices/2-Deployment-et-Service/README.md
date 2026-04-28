# Exo2

## Objectifs

Créer un deployment (1 à n replica de pod) à partir d'un manifest puis exposer via un service local au cluster et y accéder

## Etapes à suivre

Création d'un namespace exo2:

```
kubectl create namespace exo2
```

Création du deployment à l'aide du fichier deployment.yaml dans le namespace `exo2`:
```
kubectl apply -f deployment.yaml -n exo2

```

Vérifié le status du deployment puis des pod, le nombre de replicas:
```
kubectl get deployment -n exo2
kubectl get pods -n exo2

```

Création du service de type `clusterIP` pour accéder à ces pods:
```
kubectl apply -f service.yaml -n exo2
```

Vérifier est bien créer et que le endpoint du service n'est pas vide, cela correspond au IP des pods que seront servis par le service.

```
kubectl get svc -n exo2
kubectl describe svc nginx-service -n exo2
```

Tester que le service est bien joinable en redirigeant le port sur le poste en local:
```
kubectl port-forward -n exo2 svc/nginx-service 8080:80
curl http://localhost:8080
```


Tester avec un pod temporaire avec une image curl si l'entrée dns `nginx-service.exo2.svc.cluster.local` est bien joinable:
```
kubectl run curl -it --rm --image=curlimages/curl -n exo2 -- sh
curl nginx-service.exo2.svc.cluster.local
```

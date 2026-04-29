# Exo1

## Objectifs

Créer un pod a partir d'un manifeste dans un namespace, se connecter dans le containeur associé et le supprimer.

## Etapes à suivre

Création d'un namespace `exo1`:

```
kubectl create namespace exo1
```

Création du pod à l'aide du fichier pod.yaml dans le namespace `exo1`:
```
kubectl apply -f pod.yaml -n exo1

```

Vérifié le status du pod:
```
kubectl get pods -n exo1

# ou bien avec k9s dans le bon namespace avec les raccourcis
k9s -> `:namespace exo1` -> `:pod`

```

Description du pod déployé, Observation de l'image deployée, des évènements ...
```
kubectl describe pod nginx-pod

# avec k9s, dans la vue pod, utiliser le raccourci `d`.
```

Obtenir un shell pou le containeur:
```
kubectl exec -it nginx-pod -- /bin/bash

# avec k9s, dans la vue pod, utiliser `s`
```

Suppression du pod
```
kubectl delete -f pod -n exo1
```

# Exo3

## Objectifs

Accéder à un service exposée par un loadbalancer avec un ip en externe donnée l'API d'ITC

## Prérequis

Utilisation de Contour comme gateway , reverse-proxy et Loadbalancer. Déja installé sur le cluster.

## Etapes à suivre

Créer route / vers l'application nginx avec un dns local `nginx.test.local` exposé via une ip externe du cluster

```
kubectl apply -f httproute.yaml -n exo2
```

Créer une entrée dns local sur le poste local et tester d'y accéder

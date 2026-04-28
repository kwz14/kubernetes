# Exo4

## Objectifs

Utiliser helm:
- deployer une application
- vérification des ressources créer par helm
- mise à jour de la configuration
- suppression de l'application

## Prérequis

Installation du client [helm](https://helm.sh/fr/docs/intro/install/) en local sur le poste.

## Etapes à suivre


Ajout du répertoire de la chart helm
```
# ajout du repo crowdsec pour deployer la chart hello-world
helm repo add crowdsec https://crowdsecurity.github.io/helm-charts
```

Installation
```
# upgrade sinon installation s'il n'y pas a encore de déploiments dans le namespace `hello-world`
helm upgrade my-helloworld crowdsec/helloworld --version 0.2.1 -n hello-world --create-namespace --install


```

Avant de déployer on peut vérifier les valeurs par défaut qui seront appliquées par la chart helm:
```
helm show values crowdsec/helloworld
```

ET les ressources qui seront déployées par la chart helm:
```
helm template crowdsec/helloworld
```

En regardant de la description du deployment , on remarque que la chart avec les valeurs par défaut , déploie un seul replica, pour la redondance , on va déployer l'app avec 3 replicas

```
# récupérer le fichier values.yaml
helm show values crowdsec/helloworld > values.yaml
# changer la valeur qui nous intéresse et mettre à jour
helm upgrade my-helloworld crowdsec/helloworld --version 0.2.1 -n hello-world --create-namespace --install -f values.yaml
```

On observe bien qu'il y a 3 pods my-helloworld dans le namespace `hello-world`

Enfin si on veut désintaller la release du namespace `hello-world`:
```
helm uninstall my-helloworld -n hello-world
```

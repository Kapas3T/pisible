# Raspberry PI Monitoring avec Grafana

Ce repo contient la configuration-as-code pour le **Un raspberry PI montitoré avec Prometheus et graphé avec Grafana**. Il utilise [Ansible] avec une commande custom appelée [pisible].

## Prérequis

* Git.
* Un rasberry PI.
* Une carte SD prête à être formatée.
* Ansible installé sur votre machine.
* Python3.13 ou plus.
* Rasberry PI imager.
* Open SSH
* [Une clé SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).


## TL;DR

```bash
./promethesible
```

## Guide d'installation

>Ce quide a pour but de vous guider pas à pas dans l'installation et de la configuration du pisible

### étape 1 : préparer le pi

1. Lancez RPI imager.
1. Insérez une carte SD dans votre lecteur.
1. Sélectionnez votre carte SD, le volume qui vient d'apparaître. **Faites bien attention à ne pas sélectionner votre disque car cette opération supprimera toutes les données présentes sur n'importe quel volume de stockage.**
1. Selectionnez l'OS qui correspond a votre PI et choissisez l'option **lite**.
1. Selectionnez suivant puis "*modifier les paramètres de configuration*"
1. Entrez vos préférences telles que vous le désirez. Veillez à cocher l'option 'activer la connection ssh' et entrez-y votre clé SSH. **Attention :** vous devez créer d'utilisateur nommé *root*. <u>Mes reccomandations de préférences </u>: Connection via ethernet, Mot de pase fort, etc...
1. Cliquez sur suivant et formatez le volume.
1. Une fois terminé, ejectez la carte SD et insérez la dans votre raspberry PI.
1. Branchez votre PI sur secteur puis connectez-y un câble Ethernet. Et attendez 1 à 2 minutes que votre PI se mette en route. _Cette opération peut prendre jusqu'à 5 minutes._
1. sur votre machine, ouvrez votre terminal et connectez-vous à votre pi en tapant `ssh [nom d'utilisateur du PI]@[nom d'hôte du PI].local`
1. si l'étape précédente n'a pas fonctionné, branchez un écran et un clavier et passez directement à la prochaine étape
1. Entrez cette commande et copiez-en l'adresse IPv4 qui commence généralement par `10.x.x.x`, `172.xx.x.x` ou par `192.xx.x.x` qui en ressort : `ip a | grep "eth0"`. ce que cette commande fait? elle liste toute les adresses assignées à la carte réseau de votre PI et trouve son [_IP locale_](https://en.wikipedia.org/wiki/IP_address) qui est essentielle au fonctionnement d'ansible.
1. Si l'étape N-3 à échoué, dans un terminal sur votre machine, entrez : 
    ```
    ssh-copy-id [nom d'utilisateur]@[adresse IP]
    ```

### étape 2 : préparer le pisible

1. Sur un _nouveau_ terminal, sur votre machine : tapez
    ```bash
    git clone https://github.com/Kapas3T/pisible.git && cd pisible/
    ```
1. Avec votre éditeur de texte preféré, ouvrez le fichier `inventory.ini` et remplacez l'adresse IP par celle de votre pi et le champ `ansible_user=` par votre nom d'utilisateur de PI. Ensuite ouvrez `imports/compose_project/grafana/conf/provisioning/datasources/prometheus.yaml` et remplacez le champ IP tout en gardant `https://[adresse IP de votre PI]:9090`. 
1. Dans le terminal, entrez :
    ```bash
    sudo chmod +x pisible
    ```
  

### étape 3 : relaxez-vous et appréciez l'informatique

1. Dans un terminal, sur votre machine : entrez
    ```bash
    ./pisible
    ```
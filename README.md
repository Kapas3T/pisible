# Raspberry PI Monitoring avec Grafana

Ce repo contient la configuration-as-code pour le **Un raspberry PI montitoré avec Prometheus et graphé avec Grafana**. Il utilise [Ansible] avec une commande custom appelée [pisible].

## Prérequis

* Un rasberry PI.
* Une carte SD prête à être formatée.
* Ansible installé sur votre machine.
* Python3.13 ou plus.
* Rasberry PI imager.
* [Une clé SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).


## TL;DR

```bash
./promethesible
```

## What `-i` (`--install`) configures

[`roles/Dashboard/tasks/setupEnv.yml`](./roles/Dashboard/tasks/setupeEnv.yml):

* sets the timezone to `Europe/Zurich` and the locale to `fr_CH.UTF-8`;
* stops and disables `lighttpd`, the local web server FullPageOS ships with;
* writes `https://dash.fsd.epfl.ch` to `/boot/firmware/fullpageos.txt`.
  **This file is the only place that decides which page the TV shows.**

Reboot the Pi afterwards (`ssh pi@<ip> sudo reboot`) for Chromium to pick up
the URL.

[Ansible]: https://www.ansible.com
[Raspberry Pi Imager]: https://www.raspberrypi.com/software/

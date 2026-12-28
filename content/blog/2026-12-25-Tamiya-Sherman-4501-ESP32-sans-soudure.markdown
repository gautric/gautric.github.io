---
title: "Tamiya Sherman 4501 : un ESP32 dans un char de 1974"
slug: "tamiya-sherman-4501-esp32-sans-soudure"
date: 2026-12-25
description: "Piloter en Wi-Fi le char Tamiya 4501 Computerized Tank (base RT-1601 de 1974) avec un ESP32 et MicroPython, sans soudure ou presque, et sans toucher à l'électronique d'origine."
categories: ["blog"]
tags: ["fr", "IoT", "GenAI"]
---
## L'histoire

Ce char est un jouet que nous avons récupéré chez un grand-oncle, vétéran de la Seconde Guerre mondiale. L'idée de lui redonner vie vient de mon frère. Il a fait tout l'assemblage de la maquette, la mécanique et la peinture. De mon côté, je me suis dit que je pouvais l'aider sur la partie microcontrôleur, le cerveau du Sherman.

---

## Le char

Le **Tamiya n° 4501 « Computerized Tank » U.S. M4 Sherman 105 mm Howitzer** est un char au 1/16, bâti sur la mécanique du kit [RT-1601 (56001)](https://www.scalemates.com/fr/kits/tamiya-rt1601-m4-sherman-105mm-howitzer--203645) : deux moteurs Mabuchi **RS-360G** pour les chenilles, un **RE-140** pour la tourelle. Notre exemplaire est **la version de 1974** : l'année est marquée sur les moules des pièces.

![Boîte du Tamiya 4501 Computerized Tank](/img/2026-12-25-tamiya-sherman-esp32/boite-tamiya-4501.jpg)

Le 4501 est piloté par une unité à **TMS1100** en ROM masquée et un clavier filaire, qui mémorise une trentaine de pas. Le but est de **le piloter depuis un téléphone, en Wi-Fi, avec la vitesse variable**, sans modifier cette électronique d'origine.

---

## Le montage

L'unité d'origine est débranchée et rangée intacte. Un ESP32 et deux ponts en H du commerce prennent sa place au connecteur moteurs. Il n'y a **aucune soudure, ou presque** : tout se branche sur des borniers à vis. Pour revenir à l'état d'origine, il suffit de rebrancher l'unité.

| Pièce | Rôle |
|---|---|
| **FeatherS2 Neo** d'Unexpected Maker (ESP32-S2) | Wi-Fi, serveur web, PWM |
| 2 × **TB6612FNG** | Ponts en H : chenilles et tourelle |
| **MP1584EN** réglé à 5 V | Alimentation de la carte |
| Interrupteur 10 A, fusible 5 A | Coupure et protection |
| Pack 2S 7,4 V | Énergie des moteurs, plafonnée à 5,9 V en moyenne |

Les modules avant câblage :

<table style="display:table;table-layout:fixed;width:100%">
  <tr>
    <td><img src="/img/2026-12-25-tamiya-sherman-esp32/esp32-c6-zero.jpg" alt="Carte ESP32-C6-Zero vue de dessus" style="width:100%"></td>
    <td><img src="/img/2026-12-25-tamiya-sherman-esp32/module-mp1584.jpg" alt="Module abaisseur de tension MP1584 sur une mini platine d'essai" style="width:100%"></td>
    <td><img src="/img/2026-12-25-tamiya-sherman-esp32/pont-en-h-tb6612.jpg" alt="Module pont en H TB6612FNG" style="width:100%"></td>
  </tr>
  <tr>
    <td style="text-align:center;vertical-align:top"><strong>ESP32-C6-Zero</strong>, première carte du projet : connecteur USB-C, boutons RST et BOOT, LED RGB</td>
    <td style="text-align:center;vertical-align:top"><strong>MP1584</strong>, convertisseur abaisseur de tension : sortie réglée à 5 V par potentiomètre</td>
    <td style="text-align:center;vertical-align:top"><strong>TB6612FNG</strong>, double pont en H : chaque module pilote deux moteurs à courant continu</td>
  </tr>
</table>

![Schéma de câblage avec l'ESP32-C6-Zero](/img/2026-12-25-tamiya-sherman-esp32/c1-cablage.jpg)

---

## Le logiciel

Le firmware est en **MicroPython 1.29.0**. Il est identique pour l'ESP32-C6-Zero et le FeatherS2 Neo : au démarrage, `board.py` reconnaît la carte et charge son brochage. Les planches de câblage sont générées en Python à partir de ces mêmes profils.

La vitesse est réglée par un PWM à 20 kHz sur chaque pont. `avant` et `arrière` montent en **2 s** pour ménager les réducteurs, et l'arrêt est immédiat.

```sh
cd firmware
make flash      # installe MicroPython
make upload     # copie le programme sur la carte
make test       # tests exécutés sur la carte
```

---

## Piloter

Le char crée le réseau Wi-Fi **Sherman-4501** et propose deux modes de pilotage, reliés par un lien d'une page à l'autre :

- **Boutons**, sur `http://192.168.4.1/` : avant, arrière, virages, rotation sur place, tourelle, vitesse et journal, en appui maintenu.
- **Joystick**, sur `http://192.168.4.1/index2.html` : un point rouge à glisser dans une rose des vents. Le nord fait avancer, l'est et l'ouest font tourner le char sur place, et la distance au centre donne la vitesse. Relâcher arrête le char.

Dans les deux cas, si le téléphone n'envoie plus rien pendant **800 ms**, les moteurs s'arrêtent.

<table style="display:table;table-layout:fixed;width:100%">
  <tr>
    <td style="vertical-align:top"><img src="/img/2026-12-25-tamiya-sherman-esp32/page-web.png" alt="Page de pilotage à boutons du Sherman 4501" style="width:100%"></td>
    <td style="vertical-align:top"><img src="/img/2026-12-25-tamiya-sherman-esp32/joystock.png" alt="Page de pilotage au joystick du Sherman 4501" style="width:100%"></td>
  </tr>
  <tr>
    <td style="text-align:center;vertical-align:top"><strong>Boutons</strong> : appui sur Avant, à 70 %</td>
    <td style="text-align:center;vertical-align:top"><strong>Joystick</strong> : poussée à 75 %, virage à droite</td>
  </tr>
</table>

Le réseau est ouvert par défaut : toute personne à portée peut piloter le char. Un mot de passe dans `config.py` le passe en WPA2.

---

## Les premiers essais

L'électronique fonctionne. Les premiers essais ont fait apparaître quelques erreurs de câblage, corrigées rapidement. Nous y avons quand même grillé l'ESP32-C6-Zero. Le char roule donc avec le FeatherS2 Neo : le firmware étant le même pour les deux cartes, rien n'a changé côté logiciel.

Le montage est d'abord réalisé hors du char, sur quatre mini platines d'essai recevant l'ESP32-C6-Zero, les deux ponts en H et le MP1584. Le journal de démarrage du firmware s'affiche sur l'ordinateur relié en USB.

![Quatre mini platines d'essai câblées avec des fils Dupont, reliées à un ordinateur portable](/img/2026-12-25-tamiya-sherman-esp32/platine-essai.jpg)

Démonstration :

<video controls muted playsinline preload="metadata" width="360" poster="/img/2026-12-25-tamiya-sherman-esp32/sherman-roule.jpg">
  <source src="/img/2026-12-25-tamiya-sherman-esp32/sherman-roule.mp4" type="video/mp4">
  <a href="/img/2026-12-25-tamiya-sherman-esp32/sherman-roule.mp4">Voir la vidéo</a>
</video>

Les platines sont ensuite installées sur le châssis, caisse supérieure retirée, près du pack de batteries et des deux moteurs RS-360G. À ce stade, le câble USB reste branché pour pouvoir corriger le code.

![Châssis du Sherman ouvert, avec les platines d'essai, les moteurs et les chenilles, devant un ordinateur portable](/img/2026-12-25-tamiya-sherman-esp32/chassis-ouvert.jpg)

Test d'intégration, caisse ouverte : les commandes sont envoyées depuis la page web affichée sur l'ordinateur et appliquées aux moteurs. Le test vérifie la chaîne complète, de l'interface à la transmission, avant la fermeture du char.

<video controls muted playsinline preload="metadata" width="360" poster="/img/2026-12-25-tamiya-sherman-esp32/sherman-test-integration.jpg">
  <source src="/img/2026-12-25-tamiya-sherman-esp32/sherman-test-integration.mp4" type="video/mp4">
  <a href="/img/2026-12-25-tamiya-sherman-esp32/sherman-test-integration.mp4">Voir la vidéo</a>
</video>

Test d'assemblage final, avant la finition : la page de diagnostic exécute à 70 % de la vitesse un scénario en six étapes, chenilles soulevées. Il couvre tous les modes de déplacement : moteur gauche, moteur droit, avant, rotation à gauche, rotation à droite et arrière.

<video controls muted playsinline preload="metadata" width="100%" poster="/img/2026-12-25-tamiya-sherman-esp32/sherman-test-assemblage-final.jpg">
  <source src="/img/2026-12-25-tamiya-sherman-esp32/sherman-test-assemblage-final.mp4" type="video/mp4">
  <a href="/img/2026-12-25-tamiya-sherman-esp32/sherman-test-assemblage-final.mp4">Voir la vidéo</a>
</video>

Le Sherman entièrement assemblé :

<video controls muted playsinline preload="metadata" width="360" poster="/img/2026-12-25-tamiya-sherman-esp32/sherman-assemble.jpg">
  <source src="/img/2026-12-25-tamiya-sherman-esp32/sherman-assemble.mp4" type="video/mp4">
  <a href="/img/2026-12-25-tamiya-sherman-esp32/sherman-assemble.mp4">Voir la vidéo</a>
</video>

Après la finition, essai de roulage en intérieur avec le char complet : déplacements et virages sur le carrelage.

<video controls  playsinline preload="metadata" width="100%" poster="/img/2026-12-25-tamiya-sherman-esp32/sherman-essai-final.jpg">
  <source src="/img/2026-12-25-tamiya-sherman-esp32/sherman-essai-final.mp4" type="video/mp4">
  <a href="/img/2026-12-25-tamiya-sherman-esp32/sherman-essai-final.mp4">Voir la vidéo</a>
</video>

Le firmware passe ses **109** tests sur le FeatherS2 Neo, sans échec (104 sur l'ESP32-C6-Zero avant qu'il ne grille). Reste à mesurer le courant consommé par les moteurs.

Le code, les schémas et la documentation sont sur [github.com/gautric/tamiya-sherman-4501-esp32](https://github.com/gautric/tamiya-sherman-4501-esp32).

---

## Retour d'expérience

### La LED de contrôle

Une fois le câble USB débranché, il n'y a plus de console, et la LED RGB de la carte est le seul retour. Elle permet de vérifier les étapes dans l'ordre : l'alimentation suffit à démarrer l'ESP32, le Wi-Fi est monté, un client s'est connecté, puis chaque commande arrive. La première étape qui ne s'affiche pas indique où chercher.

| LED | Ce que la LED montre | Ce que ça veut dire |
|:---:|---|---|
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-arc-en-ciel.svg" width="28" alt="arc-en-ciel"> | arc-en-ciel pendant 5 s | l'ESP32 a démarré, le programme tourne |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-repos.svg" width="28" alt="éclat terne"> | un éclat blanc terne toutes les 5 s | au repos, le programme tourne toujours |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-wifi.svg" width="28" alt="2 éclats"> | 2 éclats blancs | un appareil s'est connecté au Wi-Fi du char |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-page.svg" width="28" alt="3 éclats"> | 3 éclats blancs | un appareil a chargé la page |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-avant.svg" width="28" alt="bleu"> | bleu | avant |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-arriere.svg" width="28" alt="jaune clignotant"> | jaune clignotant | arrière |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-gauche.svg" width="28" alt="rouge"> <img src="/img/2026-12-25-tamiya-sherman-esp32/led-droite.svg" width="28" alt="vert"> | rouge / vert | virage à gauche / à droite |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-rotation-gauche.svg" width="28" alt="rouge clignotant"> <img src="/img/2026-12-25-tamiya-sherman-esp32/led-rotation-droite.svg" width="28" alt="vert clignotant"> | rouge / vert clignotant | rotation sur place à gauche / à droite |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-tourelle.svg" width="28" alt="blanc"> | blanc | tourelle |
| <img src="/img/2026-12-25-tamiya-sherman-esp32/led-failsafe.svg" width="28" alt="rouge rapide"> | rouge clignotant rapide | liaison perdue, le char s'est arrêté |

La luminosité suit la puissance envoyée aux moteurs : la montée en vitesse de 2 s se voit sur la LED, comme sur l'animation « avant ». Les animations reprennent les cadences du firmware ; les éclats de connexion et l'arc-en-ciel, joués une seule fois sur la carte, tournent ici en boucle.

### Un firmware pour plusieurs cartes ESP32

Garder une version compatible avec plusieurs cartes donne une solution de secours. Après le court-circuit qui a grillé l'ESP32-C6-Zero, le FeatherS2 Neo a pris sa place sans changer une ligne du firmware.

Le brochage est le seul élément qui change d'une carte à l'autre. Il est rangé dans un profil par carte, `board_c6.py` et `board_s2neo.py`. Au démarrage, `board.py` lit le nom de la puce (`os.uname().machine`) et charge le bon profil. Tout le reste, vitesses, rampes, couleurs et réseau, est dans `config.py`, commun aux deux cartes.

Changer de carte revient à recâbler d'après sa planche, puis à flasher :

```sh
make flash TARGET=s2neo   # MicroPython pour le FeatherS2 Neo
make upload               # le même programme que sur l'ESP32-C6-Zero
make pins                 # la carte annonce le profil reconnu et teste ses broches
```

### Le Makefile, le vrai outil de l'établi

L'IA a écrit la plus grande partie du code, mais l'outil dont je me suis le plus servi, c'est le Makefile. Je ne retiens jamais les options d'esptool ni de mpremote. Avec le char sur la table et la platine d'essai à côté, je tape `make` suivi de ce que je veux faire, et je passe au fil suivant.

```sh
make flash TARGET=s2neo   # installe MicroPython sur la carte
make upload               # envoie le programme
make pins                 # vérifie le brochage avant de câbler
make repl                 # console série : journal en direct
make weblog               # le même journal, par Wi-Fi, câble débranché
make stop                 # arrêt d'urgence du char, par Wi-Fi
```

---

## Et ensuite ?

- **Un circuit imprimé (PCB)**, peut-être, pour remplacer la platine d'essai et les fils Dupont et simplifier le câblage. Il faudra le faire fabriquer, ce qui a un coût.
- **Un nouveau modèle d'ESP32**, pour remplacer le FeatherS2 Neo, grillé à son tour. Il suffira de lui ajouter un profil de brochage, comme pour les deux premières cartes.
- **Une mise à jour par Wi-Fi (OTA, *over the air*)**, pour envoyer un nouveau programme, voire un nouveau MicroPython, sans ouvrir le char ni brancher de câble USB.

---

## Morale de cette histoire

La règle que tout électricien ou électronicien garde en tête pendant un montage, et que l'ESP32-C6-Zero nous a rappelée :

<img src="/img/2026-12-25-tamiya-sherman-esp32/smoke-machine.jpg" width="360" alt="Circuit imprimé : « Every machine is a smoke machine if you operate it wrong enough. »">

---

## Stack technique

| Brique | Rôle |
|---|---|
| **Tamiya 4501** (base RT-1601) | Châssis, 2 × RS-360G, 1 × RE-140 |
| **FeatherS2 Neo** (ESP32-S2) | Microcontrôleur Wi-Fi |
| **TB6612FNG** × 2 | Ponts en H |
| **MicroPython 1.29.0** | Firmware : moteurs, serveur web, LED |
| **schemdraw** | Planches de câblage générées |
| **Claude** | Assistant pour la conception et le code |


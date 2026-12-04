# Manual d'usuari del sandbox del Teclab

El **sandbox del Teclab** és un entorn de treball al núvol per a projectes d'intel·ligència
artificial de la Universitat Jaume I. Cada projecte té un **espai**: una màquina pròpia, amb
VS Code i notebooks al navegador, un agent de codi al terminal, una base de dades i accés a
models de llenguatge a través d'una **passarel·la** comuna.

Este manual és per a tu si entres per primera vegada i no coneixes Coder, l'eina que
gestiona els espais. No cal que instal·les res al teu ordinador.

## Per on començar

| Vols… | Ves a |
|---|---|
| Entrar i fer la primera prova, pas a pas | [El teu primer espai](tutorials/primer-espai.md) |
| Fer una tasca concreta (notebooks, base de dades, agent de codi…) | [Guies pràctiques](guies/vscode-local.md) |
| Saber què hi ha a l'espai: eines, variables, límits | [Referència](referencia/imatge.md) |
| Entendre per què funciona així | [Explicació](explicacio/passarel-la-i-catalog.md) |

## Tres coses que convé saber abans

- **No crees tu l'espai.** Te'l crea una persona administradora del Teclab, a nom teu i per al
  teu projecte. Tu l'engegues, hi treballes i l'atures, i si sou més d'una persona al
  projecte, el pots [compartir](guies/compartir-espai.md).
- **Només dades sintètiques o anonimitzades.** L'espai és un entorn d'experimentació: cap dada
  de producció. Vegeu [Dades permeses](referencia/dades.md).
- **Els models es criden per àlies**, no pel nom del model, i amb una clau del projecte que té
  un pressupost. Vegeu [La passarel·la i el catàleg](explicacio/passarel-la-i-catalog.md).

## Terminologia

Els termes fixos del manual (espai, passarel·la, sidecar, agent…) són al
[Glossari](referencia/glossari.md).

## Adreça

La plataforma és a **<https://plataforma.teclab.uji.es>**, només des de la xarxa de la UJI
(campus o VPN). El certificat és de HARICA, el proveïdor de la UJI: el navegador no ha
d'avisar de res.

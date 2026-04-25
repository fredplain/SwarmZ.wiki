# SwarmZ — Projet Voilier Autonome

## 🎯 PoC Complet — Bascule RC / Ordinateur Embarqué

Ce dépôt documente le **PoC complet** de la bascule de contrôle entre une télécommande RC et un ordinateur embarqué (Raspberry Pi), via un autopilote Cube Orange fonctionnant sous ArduRover.

### Ce que démontre ce PoC

Le système implémente **deux modalités de contrôle** basculables en temps réel grâce au levier CH3 de la télécommande J4C05 :

| Modalité | Position CH3 | Qui commande les servos |
|---|---|---|
| **Télécommande** | Levier haut (~2000µs) | Pilote via J4C05 → récepteur J5C01R → servos |
| **Ordinateur embarqué** | Levier bas (~900µs) | Raspberry Pi via MAVLink RC_CHANNELS_OVERRIDE → servos |

La bascule est instantanée, sans redémarrage ni reconnexion. La télécommande reste disponible à tout moment comme fallback de sécurité.

### Architecture


    J4C05 ──2.4GHz──► J5C01R ──PPM──► BCUBE ──► Cube Orange RC IN
                                                        │
                                                  ArduRover MANUAL
                                                        │
                              ┌─────────────────────────┴──────────────────────────┐
                         CH3 haut                                              CH3 bas
                      Télécommande directe                             Ordinateur embarqué
                       (passthrough RC)                          (RC_CHANNELS_OVERRIDE Pi)
                                                                              │
                                                                       Raspberry Pi 4
                                                                      pymavlink @ 57600


### Principe clé

Le Cube Orange joue le rôle de **multiplexeur matériel**. Le paramètre `SERVO1_FUNCTION=1` (RCPassThru) garantit qu'ArduPilot transmet exactement ce qu'il reçoit sur CH1, que cela vienne du RC physique ou de l'override MAVLink du Pi. Le Pi lit CH3 en temps réel via MAVLink et active ou libère son override en conséquence.

### Documentation complète

Schéma de câblage, paramètres Mission Planner, configuration Raspberry Pi et script Python validé (v8) :
→ [Focus PoC — Documentation](https://github.com/fredplain/SwarmZ/tree/main/PoC%20Full)

### Matériel utilisé

- Cube Orange · ArduRover 4.6.3
- Raspberry Pi 4 · pymavlink · `/dev/serial0`
- Télécommande J4C05 + Récepteur J5C01R
- Encodeur PPM BCUBE
- Liaison TELEM2 UART @ 57600 baud
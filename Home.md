# ⛵ StormWings 2026
## J-18 avant la première régate mondiale de voiliers autonomes pilotés par IA

> **Toulon · Fort Saint-Louis · 9-10 mai 2026**
> *4 équipes. 12 voiliers. Une mer. Un vent. Un vainqueur.*

---

## 🔥 La sélection est faite. La vraie course commence.

Parmi tous les dossiers reçus, **4 équipes ont été sélectionnées** pour faire passer leur code du simulateur à l'eau réelle. Chacune alignera **3 voiliers autonomes** sur la ligne de départ. Au total, **12 drones voiliers coordonnés par IA** s'affronteront dans l'anse du Lido, sous les yeux du public massé au Fort Saint-Louis.

Si vous lisez ce document, c'est que vous en faites partie. **Félicitations — et bienvenue dans la dernière ligne droite.**

---

## ⏱️ J-18

Dans **18 jours**, vos voiliers seront mis à l'eau pour de vrai. Plus de simulations parfaites, plus de conditions idéales : du vent qui tourne, du courant, des adversaires imprévisibles, et votre IA qui devra tout encaisser en temps réel.

```
   AUJOURD'HUI ────────────────────── J-18 ──────────────── 9 MAI 2026
        │                                                       │
   Intégration,                                              RÉGATE
   tests, réglages                                       BATTLEBOATS
```

Chaque jour compte. Chaque test sur l'eau vaut dix heures de simulation.

---

## 🎯 Votre mission, rappel

Faire naviguer un **essaim de 3 voiliers autonomes** qui :

- **Coopèrent** entre eux comme un véritable essaim intelligent
- **S'adaptent** en temps réel aux conditions de vent, de courant et aux manœuvres adverses
- **Respectent** (ou contournent intelligemment) les règles de course
- **Franchissent la ligne d'arrivée en premier**


---

## 🏆 Ce qui vous attend le 9 mai

### Du code à la réalité
Votre code va réellement tourner sur des **voiliers drones de 1 mètre** dans l'anse du Lido. Plus de simulation : la mer, le vent, et votre IA face à celle des 3 autres équipes.

### La vitrine
- **Diffusion live** sur écran géant devant le public du Fort Saint-Louis
- Couverture presse nationale et spécialisée (voile, tech, défense)

### Les récompenses
- **1 000 €** pour la 1ère place (500 € podium + 500 € bonus vainqueur)
- **500 €** chacun pour les 2ème et 3ème
- **Remise des prix** le 10 mai à 16h, parvis de la Préfecture Maritime de Toulon

---

## 🚤 Rappel plateforme

- **Drone voilier ~1 mètre** (base Joysway Focus V2)
- **Servos** : voile, safran, + propulsion électrique de secours
- **Plateforme d'intelligence embarquée** pour faire tourner vos algorithmes en temps réel
- **Charge utile libre jusqu'à 1 kg** : GPS, IMU, caméras, LiDAR, anémomètres... tout ce que vous voulez embarquer pour donner à votre essaim un avantage décisif

---

## 📡 Communications : un réseau Meshtastic privé pour la régate

Pendant toute la durée de la compétition, les 12 voiliers et la régie course communiqueront sur un **réseau Meshtastic privé**, dédié à l'événement. Ce réseau mesh radio (LoRa, faible débit mais longue portée et robuste) sera le canal officiel de l'information opérationnelle.

### Ce que votre essaim va **recevoir**

- 🌬️ **La direction du vent**, broadcastée par la régie **toutes les minutes**
  - Source unique et officielle : c'est cette valeur qui fait foi pour toutes les équipes
  - À intégrer directement dans votre moteur de décision tactique (bords, choix de trajectoire, angle de voile optimal)

### Ce que votre essaim devra **émettre**

- 📍 **La position GPS de chacun de vos 3 bateaux**, broadcastée **toutes les minutes**
  - Format et identifiants d'équipe/bateau à respecter (détails techniques fournis par les mentors)
  - Les positions de **tous les bateaux** (y compris les adverses) sont ainsi visibles de tous — à vous d'en tirer parti tactiquement

### Pourquoi c'est important

- **Équité** : tout le monde reçoit la même info vent au même moment, et tout le monde voit tout le monde
- **Transparence** : la régie et le public disposent du suivi complet de la régate en temps réel
- **Tactique** : savoir où sont les 9 autres voiliers ouvre un champ entier de stratégies de flotte (couvrir un adversaire, tendre un piège au vent, coordonner vos 3 bateaux selon les positions relatives...)

---

## ✅ Checklist des 18 jours qui viennent

Utilisez ce qui reste — chaque item peut faire la différence sur la ligne d'arrivée :

- [ ] **Tests en conditions réelles** : mer, vent variable, houle
- [ ] **Coordination inter-bateaux** : communication, latence, gestion des pertes de liaison
- [ ] **Intégration Meshtastic** : réception du vent (1/min), émission GPS (1/min), parsing robuste
- [ ] **Exploitation des positions adverses** : que fait votre IA avec les GPS des 9 autres voiliers ?
- [ ] **Robustesse des capteurs** : étanchéité, vibrations, reflets, pluie
- [ ] **Failsafe et récupération** : que fait votre essaim si un bateau décroche ?
- [ ] **Règles de course** : priorités, collisions, zones interdites
- [ ] **Scénarios adverses** : comment réagir aux manœuvres des 3 autres équipes ?
- [ ] **Gestion de l'énergie** : une régate complète sans tomber en rade
- [ ] **Plan B pour l'épreuve "contact autorisé"** : stratégie offensive + résilience mécanique
- [ ] **Répétition complète** du scénario dans des conditions proches du jour J

---

## 📅 Les dates qui comptent désormais

| Date | Étape |
|---|---|
| **D'ici le 9 mai** | Intégration finale, tests sur l'eau, réglages |
| **🏁 9 mai 2026** | **Régate BattleBoats — Anse du Lido, Toulon** |
| **🏆 10 mai 2026** | Remise des prix — 16h, parvis de la Préfecture Maritime |

---

## 📡 Rester connecté

- **Contact organisation** : kojakian@tvt.fr
- **Toulon Provence Regatta** : [https://toulonprovenceregatta.fr/](https://toulonprovenceregatta.fr/)
- **Écosystème SWARMz** : [https://www.swarmz.eu/](https://www.swarmz.eu/)

Pour toute question technique, logistique ou réglementaire de dernière minute : **votre mentor référent reste votre premier point de contact**.

---

## 💡 Le mot de la fin

Vous êtes 4 équipes. Vous avez été choisis parmi de nombreux candidats. Dans 18 jours, ce que vous aurez codé tiendra la mer — ou pas. Et tout Toulon regardera.

Les essaims de drones autonomes redéfinissent la souveraineté technologique européenne. La voile assistée par IA redéfinit l'America's Cup. Ces deux mondes se rencontrent ici, les 9 et 10 mai 2026.

**Vous avez le code. Vous avez les bateaux. Le vent fera le reste.**

**Bonne chance à tous les 4 équipages.** 🚤🚤🚤

---

### Nos partenaires

**NAVAL GROUP · MBDA · ALTEN · STMicroelectronics · OSE Engineering · TVT Innovation · Université de Toulon**

---

*StormWings 2026 — Challenge SWARMz · Toulon Provence Regatta · BattleBoats*

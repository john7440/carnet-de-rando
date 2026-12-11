# Carnet de rando

Planificateur de randonnées dans les Alpes françaises, avec un assistant IA intégré (Claude Haiku). On décrit sa sortie en une phrase (« deux jours dans le Beaufortain avec une nuit au bord d'un lac ») ; l'assistant choisit les étapes et les refuges, relève la météo au point haut et trace chaque jour sur les sentiers de l'IGN, avec son profil d'altitude

**[Ouvrir l'application](https://carnet-de-rando.carnet-de-rando.workers.dev)** · **[Wiki technique](../../wiki)** · projet personnel, sans publicité ni traceur · code source privé

![Accueil](captures/accueil.webp)

## Ce que fait l'application

- **Une demande en langage courant** : massif, envie, contrainte, durée de 1 à 5 jours et niveau (débutant, moyen, confirmé)
- **Des étapes vérifiées, pas inventées** : les lieux, refuges, distances, dénivelés et prévisions viennent d'outils interrogés pendant la génération, jamais de la mémoire du modèle
- **Le tracé sur les chemins** : itinéraire piéton de l'IGN, profil d'altitude au mètre près (RGE ALTI), durée selon la méthode suisse
- **Des refuges qui conviennent** : refuge gardé en priorité, cabane seulement si on la demande (avec l'avertissement et le matériel qui vont avec), cadre de la nuit vérifié (« au bord d'un lac » : refuge à moins d'1 km du lac)
- **La saison et la météo** : prévision au point haut de chaque étape, avertissement hors saison dès le formulaire, conseils adaptés
- **Ajuster sans repartir de zéro** : « plus court », « un autre refuge », « un jour de plus »… l'assistant garde ce qui convient et refait le reste
- **Sur le terrain** : sortie enregistrée sur l'appareil, carte disponible hors réseau le long du tracé, export GPX pour une appli GPS ou une montre, version imprimable

![Itinéraire](captures/itineraire.webp)

## Comment ça marche

```
Appli web installable (React, Leaflet)
   │  POST /api/plan  ◄── étapes de préparation en direct
   ▼
Serveur (Cloudflare Workers) ──► Claude, avec des outils exécutés par le serveur :
   │                                • géocodage           → Géoplateforme IGN
   │                                • refuges             → refuges.info (copie locale)
   │                                • météo               → Open-Meteo
   │                                • distance, dénivelé  → itinéraire piéton et altitudes IGN
   │                                • itinéraire final    → schéma JSON strict
   │                                • demande écartée     → hors sujet ou hors Alpes
   ▼
Profils d'altitude, tracés et prévisions recalculés par le serveur, puis envoyés à l'appli
```

## Choix techniques

- **Le modèle décide, les outils mesurent.** Claude choisit le parcours et rédige les conseils ; chaque chiffre affiché (distance, montée, durée, altitude, température) est recalculé par le serveur à partir des données de l'IGN et d'Open-Meteo
- **Un itinéraire qui suit les sentiers.** Le calcul d'itinéraire piéton de l'IGN relie les points de passage ; s'il fait un détour par la route (plus de trois fois la ligne droite), l'étape revient à une estimation prudente et la carte le signale
- **Des consignes testées.** Cinq scénarios (lac dans le Beaufortain, trois jours en Vanoise, cabane dans le Vercors, Écrins en hiver, journée débutant face au Mont-Blanc) sont générés et vérifiés automatiquement : type d'hébergement, massif, limites du niveau, avertissements
- **Coût maîtrisé.** Modèle rapide (Claude Haiku), consignes et outils mis en cache (deux tiers à 85 % des tokens d'entrée relus depuis le cache selon la longueur de la génération), quotas journaliers par visiteur et pour le site
- **Hors réseau.** Appli installable ; les sorties enregistrées, leurs profils et les tuiles de carte le long du tracé restent disponibles sans connexion
- **Accessibilité.** Contrastes WCAG 2.2 AA vérifiés avec axe, navigation au clavier, lien d'évitement, textes alternatifs pour la carte et les profils, animations réduites sur demande
- **Respect des données.** Ni compte, ni cookie, ni mesure d'audience ; seule une empreinte de l'adresse IP est gardée 48 heures pour les quotas

## En chiffres

| | |
|---|---|
| Génération d'un itinéraire | 4 à 8 allers-retours avec les outils, généralement moins d'une minute |
| Page d'accueil | 82 Ko de JavaScript compressé, la carte se charge avec l'itinéraire |
| Tests | 57 tests unitaires (mesure des étapes, validation, quotas, boucle avec Claude, export GPX, carte hors réseau, typographie) et 8 scénarios de génération vérifiés automatiquement, dont 3 demandes à écarter |
| Lighthouse | 100 / 100 / 100 / 100 sur l'accueil et les mentions légales, mobile et ordinateur ; page d'itinéraire à 100 partout sur ordinateur ([détail](../../wiki/Performance-et-Lighthouse)) |

## Mesures Lighthouse

Version de production, Lighthouse 13.7, parcours complet : accueil avec une sortie enregistrée, ouverture de la sortie, page d'itinéraire affichée. Méthode, chiffres détaillés et corrections apportées dans le [wiki](../../wiki/Performance-et-Lighthouse)

| Mobile (Moto G Power simulé, 4G lente, processeur ralenti 4 fois) | Ordinateur |
|---|---|
| ![Scores Lighthouse sur mobile](captures/lighthouse-mobile.webp) | ![Scores Lighthouse sur ordinateur](captures/lighthouse-ordinateur.webp) |

## Captures

| | |
|---|---|
| ![Formulaire et avertissement de saison](captures/formulaire.webp) | ![Profil d'altitude et météo d'une étape](captures/etape.webp) |
| ![Ajuster un itinéraire](captures/ajuster.webp) | ![Version mobile](captures/mobile.webp) |

## Avertissement

Les itinéraires sont générés automatiquement et restent indicatifs : vérifiez toujours le sentier sur une carte IGN et les conditions auprès du refuge ou de l'office de tourisme avant de partir. En cas d'accident en montagne, appelez le 112

## Sources et crédits

Lieux, itinéraires piétons et altitudes © IGN Géoplateforme (Licence Ouverte Etalab 2.0) · Hébergements © [refuges.info](https://www.refuges.info) (CC BY-SA 2.0) · Météo [Open-Meteo](https://open-meteo.com) (CC BY 4.0) · Fond de carte © contributeurs OpenStreetMap (ODbL), SRTM, style [OpenTopoMap](https://opentopomap.org) (CC BY-SA) · Itinéraires rédigés par Claude (Anthropic)

Photos visibles dans les captures, Wikimedia Commons, recadrées :

- Accueil : [« Massif du Mont-Blanc from Lac de Joux Plane 03 »](https://commons.wikimedia.org/wiki/File:Massif_du_Mont-Blanc_from_Lac_de_Joux_Plane_03.jpg), Krzysztof Golik, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Beaufortain : [« Refuge de Presset-Lac de Presset-Pierra Menta-2 »](https://commons.wikimedia.org/wiki/File:Refuge_de_Presset-Lac_de_Presset-Pierra_Menta-2.JPG), B. Brassoud, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Mont-Blanc : [« Chamonix - Lac Blanc 4 »](https://commons.wikimedia.org/wiki/File:Chamonix_-_Lac_Blanc_4.jpg), Tiia Monto, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
- Vanoise : [« Bouquetin en Vanoise, été 2023 01 »](https://commons.wikimedia.org/wiki/File:Bouquetin_en_Vanoise,_%C3%A9t%C3%A9_2023_01.jpg), Ibex73, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Vercors : [« Hauts plateaux du Vercors et mont Aiguille »](https://commons.wikimedia.org/wiki/File:Hauts_plateaux_du_Vercors_et_mont_Aiguille.jpg), Dan Coacolo, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Écrins : [« Vallée de la Séveraisse en amont de Gioberney (Parc national des Ecrins, Hautes-Alpes, France) DSC 0573 »](https://commons.wikimedia.org/wiki/File:Vall%C3%A9e_de_la_S%C3%A9veraisse_en_amont_de_Gioberney_(Parc_national_des_Ecrins,_Hautes-Alpes,_France)_DSC_0573.jpg), Pline, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Queyras : [« Maison le long du-GR58-pres des-lacs-de-Malrif-et d'Abries-Queyras-DSC 0531 »](https://commons.wikimedia.org/wiki/File:Maison_le_long_du-GR58-pres_des-lacs-de-Malrif-et_d%27Abries-Queyras-DSC_0531.jpg), Pline, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Bannière lac : [« Chamonix - Lac Blanc 6 »](https://commons.wikimedia.org/wiki/File:Chamonix_-_Lac_Blanc_6.jpg), Tiia Monto, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
- Bannière refuge : [« Refuge du Col de la Vanoise et Grande Casse (août 2022) »](https://commons.wikimedia.org/wiki/File:Refuge_du_Col_de_la_Vanoise_et_Grande_Casse_(ao%C3%BBt_2022).JPG), Florian Pépellin, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Bannière sommet : [« La vallée du Champsaur et le massif des Ecrins depuis le pic de Gleize (Hautes-Alpes, France) DSC01648 »](https://commons.wikimedia.org/wiki/File:La_vall%C3%A9e_du_Champsaur_et_le_massif_des_Ecrins_depuis_le_pic_de_Gleize_(Hautes-Alpes,_France)_DSC01648.jpg), Pline, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- Bannière hiver : [« Mont-Blanc vu des hauteurs du col de la Madeleine en hiver (2022) »](https://commons.wikimedia.org/wiki/File:Mont-Blanc_vu_des_hauteurs_du_col_de_la_Madeleine_en_hiver_(2022).JPG), Florian Pépellin, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

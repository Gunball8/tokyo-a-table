# Japon à table

Carte de 59 restaurants, cafés et bars à Tokyo (37), Kyoto (14), Osaka (7) et Nara (1), pensée pour le téléphone.

- Vraie carte, une ville à la fois (OpenStreetMap, ou Esri pour les noms en alphabet latin), épingles par catégorie.
- Position en direct : bouton ◎, point bleu et cône de direction (boussole du téléphone).
- « Près de moi » : liste triée du plus proche au plus loin.
- Par adresse : distance et direction, itinéraire Google Maps, tracé piéton sur la carte, étapes d'accès (immeuble, étage, sous-sol).

## Utilisation

Ouvrir la page sur le téléphone, toucher ◎ et accepter la localisation (et le mouvement sur iPhone, pour la boussole).
Pour l'avoir comme une appli : menu Partager du navigateur, puis « Sur l'écran d'accueil ».

## Données

- Notes et prix : guide perso.
- Localisation des adresses : Google Maps.
- Étage et immeuble : tirés de l'adresse de chaque restaurant ; « étage à vérifier » quand l'adresse ne le donne pas.
- Trajet piéton : OSRM via routing.openstreetmap.de. La position n'est envoyée qu'à ce service, et seulement quand on trace un trajet.

## Bibliothèques

Leaflet 1.9.4 (BSD-2-Clause) et Leaflet.markercluster 1.5.3 (MIT), copiées dans `vendor/` avec leurs licences.

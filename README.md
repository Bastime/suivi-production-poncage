# Suivi de production — Ponçage des mâts (webcam)

Outil web autonome (un seul fichier `index.html`, sans installation ni serveur) qui utilise la webcam d'un ordinateur pour suivre en temps réel le ponçage des mâts sur 4 faces : détection début/fin de ponçage, temps par mât, cadence horaire/journalière et taux d'efficacité de l'opérateur.

Tout tourne **dans le navigateur** : aucune vidéo n'est envoyée sur internet, aucun compte, aucune installation. Les données sont sauvegardées automatiquement dans le navigateur (localStorage) et exportables en CSV.

## Accès en ligne

Ce dépôt est conçu pour être servi directement par **GitHub Pages** :

https://bastime.github.io/suivi-production-poncage/

Une fois GitHub Pages activé sur ce dépôt (Settings → Pages → Source: Deploy from a branch → branch `main` → `/ (root)` → Save), cette adresse reste disponible en permanence. Ouvrez-la directement sur l'ordinateur du poste de ponçage — rien à installer, rien à relancer.

## Utilisation

1. Placez l'ordinateur/la webcam de façon à cadrer le poste de ponçage.
2. Cliquez sur **Démarrer le suivi** et autorisez l'accès à la caméra.
3. (Optionnel) Dessinez avec la souris un rectangle sur l'image pour cibler uniquement la zone de ponçage (évite les faux déclenchements liés au chariot élévateur ou à d'autres mouvements en arrière-plan). Cliquez sans glisser pour effacer la zone.
4. Le tableau de bord à droite se met à jour en temps réel :
   - **Statut** : ponçage en cours (vert) / pause-rotation du mât (orange) / en attente d'un mât (gris)
   - **Mâts aujourd'hui** et **mâts/heure en cours**
   - **Temps moyen par mât**
   - **Efficacité opérateur** = temps de ponçage actif ÷ temps total écoulé depuis le premier mât du jour
   - **Historique** détaillé de chaque mât (heure de début/fin, temps de ponçage réel, temps total avec pauses, nombre de segments actifs = approximation du nombre de faces/reprises)
5. **Exporter CSV** télécharge l'historique complet (tous les jours enregistrés) au format `.csv` (séparateur `;`, compatible Excel).
6. **Terminer le mât en cours** permet à l'opérateur/superviseur de forcer la fin d'un mât si la détection automatique tarde.
7. **Réinitialiser le jour** efface les données du jour affiché (à utiliser en fin de journée si besoin, ou laissez les données s'accumuler — elles sont conservées jour par jour).

## Comment fonctionne la détection

L'outil analyse le flux vidéo en continu (5 images/seconde) et calcule un score de mouvement par différence d'image (frame differencing) sur la zone ciblée :

- Si le score dépasse le seuil de **sensibilité** pendant au moins ~0,5 s → l'opérateur est considéré **actif** (ponçage).
- Si le score repasse sous le seuil pendant ~1,2 s → passage en **pause** (rotation du mât, changement de face...). Ce temps n'est pas perdu : si l'activité reprend avant le délai de fin de mât, on reste sur le même mât.
- Si l'immobilité dépasse le **délai fin de mât** (réglable, 20 s par défaut) → le mât est considéré terminé (évacué par le chariot élévateur), la fiche est enregistrée, et l'outil repasse en attente du mât suivant.
- Les mâts dont le temps de ponçage actif est inférieur à la **durée mini** (5 s par défaut) sont ignorés (filtre anti faux-positifs : passage rapide, vibration, etc.).

Ces trois réglages sont ajustables en temps réel dans le panneau de gauche et sont mémorisés d'une session à l'autre.

### Limites à connaître
Il s'agit d'une détection par **mouvement dans l'image**, pas d'une reconnaissance de geste de ponçage à proprement parler. Elle fonctionne bien si la caméra est stable et cadre le poste de travail. Pour fiabiliser :
- utilisez le cadrage par zone (rectangle) pour exclure le passage du chariot élévateur et le fond de l'atelier ;
- évitez les zones à forte variation de lumière (porte de quai, lumière extérieure changeante) dans la zone ciblée ;
- ajustez la sensibilité si des faux déclenchements apparaissent (vibrations machine, passages de personnes).

## Données & confidentialité

- Les mesures sont stockées uniquement dans le navigateur (`localStorage`), par journée.
- Aucune image ni vidéo n'est enregistrée ou transmise : seule une valeur numérique de mouvement est calculée image par image, en mémoire, puis jetée.
- L'export CSV se fait localement (téléchargement direct depuis le navigateur).

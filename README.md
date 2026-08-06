# Suivi de production — Ponçage des mâts (webcam)

Outil web autonome (un seul fichier `index.html`, sans installation ni serveur) qui utilise la webcam d'un ordinateur pour suivre en temps réel le ponçage des mâts sur 4 faces : détection début/fin de mât par passage du chariot élévateur, temps VA (valeur ajoutée = ponçage réel) et NVA (non valeur ajoutée = arrêts/manutention) par mât, cadence horaire/journalière et efficacité opérateur.

Tout tourne **dans le navigateur** : aucune vidéo n'est envoyée sur internet, aucun compte, aucune installation. Les données sont sauvegardées automatiquement dans le navigateur (localStorage) et exportables en CSV.

## Accès en ligne

Ce dépôt est conçu pour être servi directement par **GitHub Pages** :

https://bastime.github.io/suivi-production-poncage/

## Utilisation

1. Placez l'ordinateur/la webcam de façon à cadrer à la fois le poste de ponçage **et** l'endroit où passe le chariot élévateur (allée, porte de quai).
2. Cliquez sur **Démarrer le suivi** et autorisez l'accès à la caméra.
3. Définissez les **deux zones** sur l'image (obligatoire pour un suivi fiable) :
   - **🟦 Zone ponçage** : cliquez sur le bouton puis dessinez un rectangle sur le mât / poste de travail. C'est cette zone qui détecte le temps **VA** (ponçage actif).
   - **🟧 Zone chariot** : cliquez sur le bouton puis dessinez un rectangle sur l'allée/le passage du chariot élévateur, le plus resserré possible sur son trajet réel (évitez d'englober le poste de ponçage ou une zone de passage piéton). C'est le passage du chariot dans cette zone qui **termine automatiquement le mât en cours** — il n'y a plus de délai fixe.
   - Cliquez sur une zone sans glisser pour l'effacer.
4. Utilisez le panneau **Diagnostic mouvement** pour calibrer : la barre doit rester basse au repos et ne dépasser le seuil (trait blanc) que lors d'un vrai geste de ponçage ou d'un vrai passage de chariot. Ajustez les sensibilités en conséquence.
5. Le tableau de bord se met à jour en temps réel :
   - **Statut** : ponçage en cours / VA (vert) — arrêt / NVA (orange) — en attente d'un mât (gris)
   - **VA / NVA** affichés en direct pour le mât en cours, et en moyenne par mât dans les indicateurs
   - **Efficacité** = somme des temps VA ÷ somme des temps totaux (VA+NVA) des mâts du jour
   - **Passages chariot détectés** : compteur de diagnostic pour vérifier que la détection fonctionne
   - **Historique** détaillé de chaque mât avec la raison de fin détectée (🚜 chariot / ✅ manuel / ⏱ sécurité)
6. **Exporter CSV** télécharge l'historique complet (tous les jours enregistrés).
7. **Terminer le mât en cours** : bouton de secours pour clore manuellement un mât si le chariot n'a pas été détecté.
8. **Réinitialiser le jour** efface les données du jour affiché.

## Comment fonctionne la détection

L'outil analyse le flux vidéo en continu (5 images/seconde) et calcule un score de mouvement par différence d'image (frame differencing), **séparément** sur les deux zones :

- **Zone ponçage → VA** : si le score dépasse le seuil de sensibilité pendant ~0,5 s, l'opérateur est considéré actif (ponçage = VA). Sous le seuil pendant le **délai avant arrêt (NVA)** réglé (3 s par défaut, ajustable), on repasse en arrêt (NVA) — sans que le mât ne soit terminé pour autant. Si l'outil compte trop de NVA pendant du travail réel (micro-pauses de repositionnement, dépoussiérage...), augmentez ce délai.
- **Zone chariot → fin de mât** : la présence du chariot dans sa zone est confirmée dès ~0,3 s de mouvement soutenu, puis reste « active » tant que le mouvement ne s'arrête pas pendant au moins 1 s d'affilée — une brève interruption du signal pendant le passage (chariot qui ralentit, angle de caméra, reflet...) n'annule donc plus la détection. Une fois le chariot reparti, si sa présence totale a duré au moins la **durée mini de passage** réglée (1,5 s par défaut), un passage est validé. S'il y a un mât en cours, il est **immédiatement clôturé** à cet instant : VA = somme des temps actifs, NVA = temps total du mât moins VA.
- Un nouveau mât démarre automatiquement dès que du mouvement de ponçage est à nouveau détecté (pas besoin d'un nouvel événement chariot pour démarrer).
- Les mâts dont le temps VA est inférieur à la **durée mini pour valider un mât** (5 s par défaut) sont ignorés (filtre anti faux-positifs).
- **Filet de sécurité** : si aucun événement chariot n'est détecté et que l'opérateur ne reprend jamais (zone chariot non définie, panne de détection...), le mât est automatiquement clôturé au bout de 20 minutes d'inactivité pour ne pas fausser les données, et marqué « ⏱ Sécurité » dans l'historique — ce n'est pas le mode de fonctionnement normal. Si vous voyez apparaître ce tag en fin de journée, c'est le signe que la zone chariot n'a pas capté un passage réel : vérifiez son cadrage et sa sensibilité.

Ces réglages sont ajustables en temps réel dans le panneau de gauche et mémorisés d'une session à l'autre **par adresse** (voir ci-dessous).

### Important : les zones ne se mémorisent que par adresse
Les zones dessinées et les réglages sont stockés dans le navigateur, associés à l'adresse (URL) utilisée. Si vous passez d'une adresse à une autre — fichier local (`localhost:8000`), GitHub Pages, aperçu de test — **les zones ne sont pas transférées automatiquement** : il faut les redessiner une fois sur la nouvelle adresse. Si un mât reste bloqué en cours toute la journée (aucun historique), le premier réflexe est de vérifier que la zone 🟧 chariot est bien définie sur l'adresse que vous utilisez réellement (le badge « Zone chariot : non définie » sous la vidéo le confirme).

### Limites à connaître
Il s'agit d'une détection par **mouvement dans l'image**, pas d'une reconnaissance d'objet (le chariot n'est pas « reconnu » en tant que tel, seule sa présence prolongée dans sa zone dédiée est détectée). Pour fiabiliser :
- cadrez la zone chariot le plus étroitement possible sur son trajet réel, à l'écart de toute autre source de mouvement (piétons, autres machines) ;
- pendant un vrai passage, observez le panneau **Diagnostic mouvement** : la barre chariot doit clairement dépasser le seuil (trait blanc). Si elle ne le dépasse jamais, baissez la sensibilité chariot ; si elle dépasse en permanence même sans chariot, augmentez-la ;
- si des piétons empruntent le même passage, augmentez la « durée mini de passage chariot » pour ne réagir qu'aux passages assez longs/soutenus (un chariot qui charge/décharge reste généralement plus longtemps qu'un piéton qui traverse) ;
- évitez les zones à forte variation de lumière (porte de quai, lumière extérieure changeante) dans les deux zones ciblées ;
- utilisez le panneau de diagnostic pour vérifier visuellement que les seuils sont bien calibrés avant de laisser tourner l'outil sans surveillance.

## Données & confidentialité

- Les mesures sont stockées uniquement dans le navigateur (`localStorage`), par journée.
- Aucune image ni vidéo n'est enregistrée ou transmise : seule une valeur numérique de mouvement est calculée image par image, en mémoire, puis jetée.
- L'export CSV se fait localement (téléchargement direct depuis le navigateur).

# Jingle Duel — Bible du jeu

Version documentaire 1.0 · 13 décembre 2026.

> Cette bible consolide le concept et les règles décrits par les sources citées. Une fonction documentée n’est pas une nouvelle validation en jeu. Les pistes ajoutées pour la production sont signalées comme propositions ou critères.

## 1. Vision

Faire d’une courte imitation musicale un duel immédiatement compréhensible : écouter, retenir, reproduire, comparer et recommencer. La performance est évaluée sur la mélodie, le rythme, la durée et la netteté, avec un score sur 100 et des conseils que le joueur peut utiliser au prochain essai. [S1]

Le concept documenté est un jeu web musical et un atelier de création de duels. Cette bible reprend le fonctionnement publié ; elle ne transforme pas les rivaux de jeu en adversaires humains connectés et ne revendique pas un catalogue de jingles commerciaux.

Les échanges retrouvés confirment l’idée de **reproduire des jingles au micro**. Le 11 septembre 2026, l’utilisateur demande des collections cinéma et publicité ; le 22 septembre, il demande une présentation plus aboutie, avec menus, graphismes et icônes cohérents. Des livraisons historiques annonçaient un catalogue beaucoup plus large que les six originaux du dépôt actuel. Ces collections et le salon de soirée sont des éléments à retrouver dans leurs archives avant réintégration, pas des contenus déclarés présents ici. La bible conserve ainsi l’ambition utilisateur sans masquer l’écart de version.

## 2. Piliers de conception

- **Une référence courte.** Le défi doit pouvoir être mémorisé et retenté.
- **Un jugement explicable.** Une note globale est accompagnée d’indices sur ce qui a été bien ou mal reproduit.
- **Une entrée accessible.** Le microphone est le moyen principal ; un fichier audio est une solution de repli après l’écoute.
- **Un apprentissage gratifiant.** Maîtrises, records et progression valorisent l’amélioration.
- **Audio local.** L’enregistrement et l’analyse restent sur l’appareil.

## 3. Déroulement d’un duel

1. Choisir un jingle et une difficulté.
2. Écouter la référence sur une scène synchronisée.
3. Attendre le compte à rebours.
4. Reproduire le motif au microphone ou fournir le fichier de réponse.
5. Analyser la performance.
6. Lire le score, le rang, les métriques et le conseil.
7. Réécouter et comparer A/B.
8. Rejouer pour améliorer la maîtrise ou passer à un autre duel.

L’erreur audio doit être distinguée d’une mauvaise performance. Un refus de microphone ouvre une solution exploitable ; il ne constitue pas une défaite contre le rival.

## 4. Catalogue et rivaux

Le socle comprend six jingles originaux : **Arcade Spark**, **Cosmic Bloom**, **Retro Pulse**, **Neon Strike**, **Velvet Orbit** et **Prism Run**. Six rivaux proposent des objectifs adaptés à **Détente**, **Normal** et **Expert**. [S1]

Chaque jingle doit avoir une identité sonore distincte et une difficulté d’imitation compréhensible. Les variations utiles portent sur le contour mélodique, le rythme, les ruptures et la durée. Ajouter un jingle n’implique pas seulement une nouvelle image de scène : le motif lui-même doit élargir le défi.

## 5. Évaluation et équité

| Axe | Question posée au joueur |
|---|---|
| Mélodie | Le contour musical est-il reconnaissable ? |
| Rythme | Les événements arrivent-ils au bon moment ? |
| Durée | Le motif occupe-t-il une longueur cohérente ? |
| Netteté | Le signal est-il exploitable pour la comparaison ? |

Les coefficients exacts restent ceux du moteur. La bible n’invente pas de poids ni de seuil de validation. Toute évolution du barème devra conserver une version identifiable afin de ne pas comparer sans explication deux records calculés différemment.

**Critères de conception proposés :** un bruit de fond ne doit pas être décrit comme une mauvaise mémorisation ; une réponse décalée doit recevoir un conseil sur le timing ; une réponse trop longue doit être distinguée d’une hauteur incorrecte.

## 6. Progression et motivation

La progression locale conserve XP, niveaux, victoires, séries, duels, maîtrises et records par jingle et difficulté. L’historique retient les 50 derniers résultats classés. [S1]

Les difficultés permettent de progresser sur le même matériau. La recherche d’un meilleur score doit encourager l’écoute, et pas seulement la répétition mécanique d’un enregistrement. L’ajout éventuel de récompenses visuelles reste une proposition ; aucun système de boutique ou d’achat n’est défini par les sources retrouvées.

## 7. Mode Studio

Le Studio crée un duel à partir d’un audio original de **0,7 à 8 secondes**, avec un logo facultatif. Le parcours doit rendre le résultat préécoutable et distinguer référence et réponse.

La création reste un outil joueur. Les erreurs de décodage, les fichiers trop longs ou trop courts et l’absence de référence doivent être compréhensibles. La bible ne suppose pas de partage public, de galerie distante ou de service multijoueur : ces fonctions demanderaient un cadrage propre.

## 8. Direction visuelle et sonore

La scène synchronisée donne une présence au duel, accompagne la mémoire et marque le départ. Les informations de timing doivent rester lisibles malgré les effets. La comparaison A/B fournit un retour sonore direct ; elle ne doit pas imposer de relancer une partie entière.

Les six références sont synthétisées dans le navigateur. Les rivaux et l’identité Jingle Duel appartiennent au projet. La production future doit conserver une cohérence de niveau sonore entre références et réponses, sans confondre volume plus fort et performance meilleure. [S1][S2]

## 9. Interface, confidentialité et continuité

Le jeu est responsive, accessible et utilisable hors ligne après chargement. Le microphone nécessite un contexte sécurisé. Les problèmes de permission ou de périphérique doivent être expliqués avant la capture.

L’audio n’est ni envoyé à un serveur ni persisté dans la sauvegarde. Progression, records, historique et préférences restent dans le stockage local. Quitter une réécoute ne doit pas enregistrer un deuxième résultat ou recompter une victoire. [S1]

## 10. Production et recette

| Priorité | Chantier | Validation attendue |
|---|---|---|
| P0 | Écoute, capture et repli fichier | Duel réalisable dans les deux parcours |
| P0 | Analyse et résultat uniques | Pas de score doublé après retour/reprise |
| P1 | Conseils lisibles | Explication cohérente avec l’écart entendu |
| P1 | Matériel varié | Vérification sur microphones et appareils réels |
| P2 | Nouveau catalogue | Motifs originaux aux difficultés distinctes |

Le document fixe la direction ; il ne certifie pas une nouvelle campagne de mesures acoustiques. Les tests de moteur et de build mentionnés dans le dépôt doivent être complétés par l’écoute et les essais matériels nécessaires à chaque changement audio.

## Sources

- **[S1]** [README Jingle Duel](https://github.com/darknigthmare/jingle-duel/blob/main/README.md), consulté le 13 décembre 2026.
- **[S2]** [Provenance des contenus](https://github.com/darknigthmare/jingle-duel/blob/main/ASSET_PROVENANCE.md).
- Échanges des 11 et 22 septembre 2026 : collections cinéma/publicité et modernisation des menus, scènes et réglages ; volumes historiques séparés du catalogue actuel.

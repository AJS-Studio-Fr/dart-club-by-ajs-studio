# AJS Studio — Instructions permanentes pour les agents de développement

## 1. Priorité : fidélité graphique et qualité de production

La maquette Figma validée par le propriétaire du projet est la référence visuelle, pas une simple inspiration. Une interface fonctionnelle ou une compilation réussie ne constitue pas une validation graphique.

- Ne jamais simplifier, aplatir, remplacer ou supprimer un détail graphique validé sans autorisation explicite : illustrations, textures, reliefs, dégradés, ombres, reflets, contours, éclairages, typographie, animations et proportions.
- Ne pas remplacer une illustration originale par une forme géométrique approximative, un emoji, un pictogramme générique ou un composant Android standard moins fidèle.
- Respecter la direction artistique propre à chaque jeu. Réutiliser les composants communs uniquement lorsque leur apparence correspond à la maquette.
- Ne pas inventer de nouvelle direction artistique ou modifier l'ergonomie validée pendant une intégration fidèle.
- En l'absence de maquette validée ou de ressource nécessaire, identifier précisément ce qui manque. Ne pas présenter une approximation comme un résultat fidèle. Proposer une alternative pour validation si nécessaire.

## 2. Transmission Figma / Blender vers le code

Avant toute intégration ou refonte graphique :

1. Identifier la maquette exacte, sa version, ses écrans, ses dimensions de référence et les états des composants.
2. Si Figma est accessible, consulter son contexte de conception via Dev Mode / MCP : captures, structure, positions, tailles, contraintes, espacements, couleurs, polices, effets et ressources exportables. Ne pas traiter le code généré pour le Web comme du code Android prêt à l'emploi.
3. Récupérer les ressources originales Figma ou Blender, avec leur transparence et leur résolution adaptées. Conserver les sources ou leurs références et documenter les exports. Vérifier les licences des ressources et des polices.
4. Utiliser les images PNG/WebP pour les illustrations et effets complexes, les vecteurs compatibles pour les icônes simples, et les ressources Nine-Patch lorsque les bordures doivent rester intactes au redimensionnement. Ne pas convertir arbitrairement un SVG complexe en VectorDrawable.
5. Conserver les textes traduisibles et les données dynamiques (scores, niveaux, profils) séparés des images. Ne pas utiliser une capture d'écran complète comme interface interactive.
6. Maintenir des composants et paramètres graphiques réutilisables : couleurs, tailles, rayons, espacements, typographie et états normal, pressé, sélectionné et désactivé.
7. Si la récupération des assets ou du contexte Figma échoue, documenter le blocage et ne pas remplacer silencieusement les ressources par des approximations.

## 3. Intégration dans le projet existant

- Examiner l'architecture et les consignes locales avant modification ; préserver les choix techniques existants. Sur Android natif Java, conserver Java et les mécanismes de rendu existants (XML, vues personnalisées, Canvas, etc.) selon le projet ; ne pas imposer React, Compose ou un nouveau moteur sans autorisation.
- Séparer l'apparence des comportements. Préserver la navigation, les modes de jeu, les règles, les sauvegardes, les profils, les scores, les fonctionnalités en ligne et les contraintes publicitaires existantes.
- Ne pas supprimer ni désactiver une fonctionnalité pour faciliter la refonte. Ne pas modifier les règles du jeu, le moteur physique, les serveurs, la monétisation ou la configuration de publication hors du périmètre demandé.
- Respecter les formats d'écran, orientations, zones sûres, densités et dimensions existants ; adapter les mises en page sans étirer ni déformer les visuels.
- Préserver les traductions existantes, notamment français, anglais et espagnol lorsqu'elles sont disponibles ; vérifier les textes longs, le contraste, la lisibilité et les zones tactiles.
- Optimiser les textures, le décodage des images et les animations. Éviter les allocations inutiles à chaque image, notamment dans les boucles de rendu. Contrôler fluidité, mémoire et taille de l'application. Ne pas sacrifier silencieusement la fidélité pour optimiser.

## 4. Validation obligatoire avant de déclarer une refonte terminée

1. Vérifier le diff : aucun changement fonctionnel non demandé.
2. Compiler le projet avec ses outils réels et exécuter les tests pertinents.
3. Lancer l'application sur un émulateur ou un appareil compatible ; capturer chaque écran modifié et ses états importants.
4. Comparer les captures réelles à la référence Figma à taille et densité comparables. Contrôler alignements, proportions, polices, couleurs, illustrations, ombres, textures et effets ; utiliser superposition ou comparaison d'images si possible.
5. Corriger les écarts et refaire les captures. Tester plusieurs tailles d'écran, les langues disponibles, la navigation et les interactions.
6. Fournir les captures réelles, les résultats des tests et la liste des écarts résiduels avec leur justification. Ne pas déclarer un test, une compilation ou une comparaison réussis s'ils n'ont pas réellement été exécutés.
7. Si l'environnement ne permet pas de compiler, lancer l'application ou récupérer les ressources, indiquer explicitement les contrôles non réalisés et considérer la validation graphique comme incomplète.
8. Ne pas publier une refonte graphique sur Google Play tant que la validation visuelle n'a pas été obtenue et que la publication n'a pas été autorisée.

## 5. Livrables attendus

Pour chaque évolution graphique, fournir : référence de conception, ressources utilisées, fichiers modifiés, résultat des tests, captures comparatives avant/après, différences restantes et éventuelles limites. Respecter les instructions spécifiques au projet et signaler tout conflit au propriétaire avant de déroger à ces exigences.

La qualité recherchée est celle d'un jeu mobile commercial soigné, sans régression fonctionnelle. La fidélité visuelle est un critère d'acceptation à part entière.

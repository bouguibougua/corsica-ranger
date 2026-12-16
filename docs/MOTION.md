# Effets et interactions

Le rythme visuel s’inspire du site [Mallorquad](https://mallorquad.com/fr/) consulté le 6 octobre 2026 : grands titres contour/plein, panneaux arrondis, photos immersives, apparition décalée des blocs et mouvement des images au défilement. Les photos, le logo et les contenus restent ceux de Corsica Ranger.

`src/effects.css` complète la feuille principale. `src/motion.js` prépare les lignes des titres, le décalage des blocs, la profondeur des photos et une courte transition entre pages. Sur l’accueil, le survol des liens Buggy, Quad et Maisons affiche une autre photo. La photo choisie revient quand le pointeur quitte le lien.

`src/client.js` pilote le diaporama de l’accueil avec les flèches, le clavier ou le geste tactile. Les photos ne défilent pas automatiquement. Sur un écran de 760 px de large ou moins, la première photo change pour garder le buggy au centre du cadrage. Le fichier gère aussi le menu, la galerie et les flèches du carrousel d’avis.

Les mouvements des photos utilisent `requestAnimationFrame` et des transformations CSS ; seuls les éléments proches de l’écran sont suivis. Il n’y a pas de défilement forcé. Les titres se révèlent en environ 1,6 seconde et les changements de page attendent 320 ms. La navigation téléphone/e-mail, les liens externes, les ancres et les ouvertures dans un nouvel onglet conservent leur fonctionnement normal.

La préférence système `prefers-reduced-motion` désactive les déplacements, les bandeaux animés et les transitions, y compris si elle change en cours de visite. Un élément atteint au clavier se révèle immédiatement. Les contenus restent visibles sans JavaScript, et les masques de révélation ne s’activent qu’après l’installation de l’observateur du script principal.

Selon la demande du propriétaire du 7 octobre 2026, le bouton de pause a été retiré, ainsi que sa préférence de session. Le site ne conserve aucune préférence d’animation dans le navigateur. Le carrousel d’avis ne défile pas automatiquement : il utilise les flèches, le geste tactile ou les liens atteints au clavier.

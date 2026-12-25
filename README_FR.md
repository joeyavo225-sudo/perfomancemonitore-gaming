# Performance Monitor — Gaming Edition 1.0

Projet Android natif (Kotlin) pour un overlay horizontal transparent.

## Ce que fait cette version
- Affiche une ligne de texte en haut de l'écran, sans panneau ni fond opaque.
- Actualise CPU, RAM, batterie et température de batterie chaque seconde.
- Tente de lire la charge GPU via quelques chemins système connus.
- Affiche `--` lorsque GPU ou FPS ne sont pas accessibles.
- L'overlay est non tactile (`FLAG_NOT_TOUCHABLE`) afin de ne pas intercepter les commandes du jeu.
- Service au premier plan avec notification persistante et action d'arrêt.

## Limites Android
- Les FPS d'un jeu tiers ne sont pas accessibles de façon universelle à une application ordinaire.
- La charge GPU dépend du fabricant, du pilote et des permissions système. Sur beaucoup de téléphones, elle restera `--`.
- La température affichée est celle de la batterie, pas celle du processeur.
- Les données CPU peuvent être limitées par certaines versions du système.

## Compilation APK
Ce dépôt inclut un workflow GitHub Actions : `.github/workflows/build-apk.yml`.
1. Créer un dépôt GitHub vide.
2. Envoyer le contenu de ce dossier dans le dépôt.
3. Ouvrir l'onglet **Actions**.
4. Lancer **Build Android APK** (ou attendre le lancement automatique).
5. Télécharger l'artefact `PerformanceMonitor-debug-apk`.
6. Sur Android, autoriser l'installation depuis la source utilisée puis installer l'APK.

Le fichier APK généré est un APK debug non signé pour publication. Il convient aux essais et à l'installation manuelle.

## Utilisation
1. Installer et ouvrir l'application.
2. Appuyer sur **ACTIVER L'OVERLAY**.
3. Autoriser « Afficher par-dessus les autres applications ».
4. Revenir dans l'application et activer l'overlay.
5. Lancer le jeu. Pour arrêter, rouvrir l'application et appuyer sur ARRÊTER, ou utiliser l'action dans la notification.

## Configuration
- Application ID : `com.performancemonitor`
- Minimum Android : 8.0 (API 26)
- Cible : API 28 pour limiter les changements de permissions en arrière-plan sur les versions récentes.

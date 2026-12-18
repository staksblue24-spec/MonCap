MON CAP : projet Android (APK)

1. Crée un compte gratuit sur github.com, puis un nouveau dépôt (New repository), par exemple "mon-cap".
2. Envoie tout le contenu de ce dossier dans le dépôt (Add file > Upload files). Si le dossier caché ".github" n'est pas envoyé,
   crée le fichier ".github/workflows/build.yml" avec Add file > Create new file et colle le contenu de "workflow-build.yml".
3. Onglet Actions > "Build APK" > Run workflow. Attends 5 à 10 minutes.
4. Ouvre l'exécution terminée, section Artifacts, télécharge "MonCap-apk", décompresse : tu obtiens app-debug.apk.
5. Copie l'APK sur ton téléphone, autorise l'installation depuis cette source, installe.
6. Ouvre Mon cap, accepte les notifications, puis Agenda > "Activer les alarmes du téléphone".
   Sur Android 12 ou plus : autorise "Alarmes et rappels" pour l'application, et retire-la de l'économie de batterie.

Les données restent dans le téléphone. Aucune synchronisation avec la version en ligne.

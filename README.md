# Team Monitor pour Windows

[Télécharger Team Monitor pour Windows x64](https://github.com/SayMeWhat/team-monitor-releases/releases/latest/download/TeamMonitor-Windows-x64.zip) · [Toutes les versions](https://github.com/SayMeWhat/team-monitor-releases/releases)

1. Extrayez le ZIP dans un dossier où vous pouvez écrire.
2. Lancez **TeamMonitor.exe**. Le tableau de bord s’ouvre sur votre poste. L’icône près de l’horloge permet de le rouvrir ou de quitter le programme.
3. Configurez vos services dans **Réglages → Paramètres**. Le fichier `.env.example` est facultatif. Gardez vos identifiants sur votre poste.

À partir de la version 1.0.2, Team Monitor vérifie les mises à jour au démarrage puis toutes les 24 heures. Aucun compte GitHub n’est nécessaire. Dans **Réglages → Paramètres → Général**, vous pouvez aussi choisir **Vérifier maintenant**, puis **Mettre à jour et redémarrer**.

Pour une première mise à niveau depuis une version plus ancienne, quittez le programme depuis l’icône Windows et remplacez uniquement `TeamMonitor.exe`. Vos services et leur historique restent dans `%LOCALAPPDATA%\TeamMonitor`.

Le programme vérifie la signature Ed25519 avant chaque mise à jour. Il ne dispose pas de certificat Windows Authenticode. Si votre entreprise bloque son exécution, demandez la validation du support informatique.

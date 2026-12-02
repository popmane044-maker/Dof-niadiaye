# Dof Nidiaye — Android MVP

Assistant vocal personnel Android en Kotlin/XML.

## Fonctions
- Interface futuriste sombre.
- Voix féminine via le moteur TTS installé sur Android.
- Commandes vocales en français.
- Déclenchement par la phrase « Dof Nidiaye ».
- Mode écoute activable/désactivable.
- Service au premier plan pour maintenir l'écoute.
- Commandes intégrées : bonjour, identité, heure, date, stop.

## Installation
1. Ouvrir ce dossier dans Android Studio.
2. Laisser Gradle synchroniser.
3. Connecter un téléphone Android ou lancer un émulateur.
4. Exécuter l'application.
5. Autoriser le microphone et les notifications.
6. Activer « Activation Dof Nidiaye ».

## Important
SpeechRecognizer dépend du service de reconnaissance vocale disponible sur l'appareil. Le code ne garantit donc pas une reconnaissance 100 % hors ligne.

Pour une vraie activation hors ligne permanente par mot-clé, il faudra ensuite intégrer un moteur wake-word local et un modèle de reconnaissance vocale hors ligne.

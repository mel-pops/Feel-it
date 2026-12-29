# FEEL / FOOD V2

Journal web/PWA d'alimentation émotionnelle : check-ins datés, calendrier, tendances faim/envie, carte émotion/heure, compteur de jours suivis, expériences avant/après, alternatives personnalisables et bilans hebdomadaires.

## Web
GitHub Pages se déploie automatiquement après activation de Pages avec **GitHub Actions** dans Settings → Pages.

## Android
Le workflow Android compile un APK debug à chaque push et le publie dans Actions → dernier workflow → Artifacts. Le workflow crée aussi une Release v2.0.0 avec l'APK. APK debug pour installation personnelle/tests ; signature release dédiée nécessaire pour Play Store.

## Données
Stockage local du navigateur / WebView. Exporte régulièrement un JSON pour sauvegarder ou transférer les données.

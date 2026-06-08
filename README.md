
---

## Objectifs

- Écrire et lire des préférences avec SharedPreferences, en distinguant apply() et commit().
- Stocker un secret (token) chiffré avec EncryptedSharedPreferences et MasterKey.
- Enregistrer et lire des fichiers internes en texte UTF-8 et en JSON simple.
- Utiliser un cache temporaire via cacheDir et le purger proprement.
- Exporter un fichier vers le stockage externe app-specific et comprendre les permissions.
- Appliquer une checklist de sécurité : gestion des logs, MODE_PRIVATE, nettoyage, et protection du token.

---

## Technologies

- Android Studio
- Projet Android compatible API 24+
- Langage Java : classes, exceptions, IO

---

## Installation et exécution

```bash
git clone https://github.com/TON_USERNAME/SecureStorageLabJava.git
```

- Ouvrir le projet avec Android Studio
- Synchroniser Gradle
- Lancer l’application

---

## Dépendance principale

```gradle
implementation "androidx.security:security-crypto:1.1.0-alpha06"
```

---

## Fonctionnalités

### SharedPreferences

- Sauvegarde des données utilisateur suivantes : nom, langue, thème.
- apply() utilisé pour les enregistrements asynchrones.
- commit() utilisé pour les enregistrements synchrones.

### EncryptedSharedPreferences

- Protection sécurisée du token.
- Utilisation de MasterKey.
- Chiffrement AES256.

### Token

- Le token n’est jamais loggé.
- Le token n’est jamais affiché.
- Seule la longueur du token est exploitée.

### Stockage interne

- Fichier texte : note.txt
- Fichier JSON : students.json
- Encodage UTF-8 pour tous les fichiers

Emplacement :

`/data/data/<package>/files/`

### Cache

- Fichier temporaire : last_ui.txt
- Suppression via purge()

Emplacement :

`/data/data/<package>/cache/`

### Stockage externe app-specific

- Export de fichier vers le stockage externe dédié à l’application
- Aucune permission supplémentaire requise
- Accessible uniquement par l’application

---

## Interface utilisateur

- Champs : nom, langue, thème, token
- Boutons :
  - Sauvegarder prefs
  - Charger prefs
  - Sauvegarder JSON
  - Charger JSON
  - Effacer

---

## Fonctionnement

- Saisie des données utilisateur
- Sauvegarde des préférences
- Chiffrement du token
- Création et lecture des fichiers internes
- Lecture des données après redémarrage
- Nettoyage complet avec le bouton "Effacer"

---

## Vérification

- Données persistantes après redémarrage
- Aucun token visible dans Logcat
- Fichiers accessibles via Device File Explorer
- Cache supprimé correctement

---

## Sécurité

- Données sensibles chiffrées
- MODE_PRIVATE appliqué
- Aucune information sensible loggée
- Nettoyage complet implémenté
- Cache temporaire utilisé uniquement pour les données éphémères
- UTF-8 utilisé pour tous les fichiers
- Token masqué comme mot de passe

---

## Checklist

- Aucun token en clair
- EncryptedSharedPreferences utilisé
- MODE_PRIVATE respecté
- Nettoyage complet effectué
- Cache purgé
- Stockage externe sécurisé
- Exceptions gérées
- UTF-8 utilisé
- Token non affiché
- Vérification des fichiers OK

---

## Auteur

- Analyste : Youssra Norddine

# nap-release

Versions de l'application Android **NoteAndPlay**, qui enregistre des liens vers des films, séries, animes et notes,
avec leur progression de visionnage.

Ce dépôt ne contient que des **releases** : l'APK signé de chaque version, son empreinte SHA-256 et ses notes de
version. Elles sont publiées automatiquement depuis le dépôt de l'application. Il est public pour que l'application
puisse signaler une nouvelle version.

## Installer

1. Sur le téléphone, ouvrir la [dernière version](../../releases/latest) et télécharger `nap-X.Y.Z.apk`.
2. Ouvrir le fichier et accepter l'installation. La première fois, Android demande d'autoriser le navigateur (ou le
   gestionnaire de fichiers) à installer des applications inconnues.

**Mise à jour** : même procédure. La nouvelle version s'installe par-dessus l'ancienne et garde les notes. Ne pas
désinstaller l'application avant : cela efface les notes du téléphone qui ne sont pas synchronisées.

## Vérifier un APK (facultatif)

```bash
sha256sum -c nap-X.Y.Z.apk.sha256                    # fichier intact
apksigner verify --print-certs nap-X.Y.Z.apk         # signature (SDK Android, build-tools)
```

Toutes les versions sont signées avec la même clé : Android refuse une mise à jour signée autrement.

## Données et autorisations

- Sans compte, les notes restent sur le téléphone. Avec un compte, facultatif, elles sont aussi sauvegardées en ligne.
- L'application ne demande que l'accès à Internet. Ni publicité, ni mesure d'audience.

# Carte Offline avec MBTiles et MapLibre — React Native CLI

Guide complet pour afficher un fichier `.mbtiles` dans une application Android avec React Native CLI (sans Expo).

---

## Prérequis

- React Native CLI configuré
- Android Studio installé
- Un fichier `.mbtiles` (ex: `madagascar.mbtiles`)

---

## Étape 1 — Installation de MapLibre

```bash
npm install @maplibre/maplibre-react-native
```

---

## Étape 2 — Configuration Android

Dans `android/app/build.gradle`, ajouter l'option `noCompress` pour que le fichier `.mbtiles` ne soit pas compressé lors du build :

```gradle
android {
    ...
    aaptOptions {
        noCompress "mbtiles"
    }
}
```

> ⚠️ Sans cette ligne, le fichier sera compressé et illisible par MapLibre.

---

## Étape 3 — Placer le fichier MBTiles

Copier le fichier dans le dossier `assets` Android :

```
android/app/src/main/assets/madagascar.mbtiles
```

> Créer le dossier `assets/` s'il n'existe pas encore.

---

## Étape 4 — Créer le fichier de style

Créer un fichier `style.json` dans le même dossier `assets/` :

```
android/app/src/main/assets/style.json
```

Contenu du fichier :

```json
{
  "version": 8,
  "sources": {
    "madagascar": {
      "type": "raster",
      "tiles": ["mbtiles:///android_asset/madagascar.mbtiles/{z}/{x}/{y}"],
      "tileSize": 256
    }
  },
  "layers": [
    {
      "id": "background",
      "type": "background",
      "paint": { "background-color": "#e8f4f8" }
    },
    {
      "id": "madagascar-layer",
      "type": "raster",
      "source": "madagascar"
    }
  ]
}
```

> Le chemin `mbtiles:///android_asset/` est le chemin interne Android vers le dossier `assets/`.

---

## Étape 5 — Créer le composant Map

Créer un fichier `MapScreen.tsx` :

```tsx
import React, { useRef } from 'react';
import { StyleSheet, View, StatusBar } from 'react-native';
import MapLibreGL from '@maplibre/maplibre-react-native';

// Désactiver le message de télémétrie (pas de token requis pour offline)
MapLibreGL.setAccessToken(null);

// Coordonnées centrées sur Madagascar [longitude, latitude]
const MADAGASCAR_CENTER: [number, number] = [46.8691, -18.9249];

export default function MapScreen() {
  const mapRef = useRef<MapLibreGL.MapView>(null);
  const cameraRef = useRef<MapLibreGL.Camera>(null);

  return (
    <View style={styles.container}>
      <StatusBar translucent backgroundColor="transparent" />

      <MapLibreGL.MapView
        ref={mapRef}
        style={styles.map}
        styleURL="asset://style.json"
        logoEnabled={false}
        attributionEnabled={false}
        compassEnabled={true}
      >
        <MapLibreGL.Camera
          ref={cameraRef}
          centerCoordinate={MADAGASCAR_CENTER}
          zoomLevel={5}
          minZoomLevel={3}
          maxZoomLevel={14}
        />
      </MapLibreGL.MapView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  map: {
    flex: 1,
  },
});
```

---

## Étape 6 — Permissions Android (optionnel)

Dans `android/app/src/main/AndroidManifest.xml`, ajouter si besoin :

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

> Non obligatoire pour une carte 100% offline, mais utile si tu charges des données distantes en complément.

---

## Étape 7 — Lancer l'application

```bash
npx react-native run-android
```

---

## Récapitulatif des fichiers

```
android/
└── app/
    └── src/
        └── main/
            └── assets/
                ├── madagascar.mbtiles   ← Fichier carte
                └── style.json           ← Fichier de style MapLibre
```

---

## Tableau de référence

| Élément | Valeur |
|---|---|
| Librairie | `@maplibre/maplibre-react-native` |
| Format carte | `.mbtiles` |
| Chemin Android | `mbtiles:///android_asset/<fichier>.mbtiles/{z}/{x}/{y}` |
| Style URL | `asset://style.json` |
| `noCompress` | Obligatoire dans `build.gradle` |
| Token | `setAccessToken(null)` — aucun token requis |

---

## Notes iOS

Sur iOS, le chemin des tuiles est différent :

```json
"tiles": ["mbtiles:///bundle/madagascar.mbtiles/{z}/{x}/{y}"]
```

Et le fichier doit être ajouté dans Xcode via **Build Phases → Copy Bundle Resources**.

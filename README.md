# Tama-Blob

Un Tamagotchi pixel jouable dans le navigateur et installable sur Android sans passer par le Play Store.

## Les fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Le jeu entier — logique, dessin, sauvegarde. Aucune dépendance. |
| `manifest.webmanifest` | Nom, icône et mode plein écran une fois installé. |
| `sw.js` | Cache hors-ligne. |
| `icon-*.png` | Icônes de l'écran d'accueil. |

## Installer sur Android

### Le plus simple : GitHub Pages

L'installation et le mode hors-ligne exigent du HTTPS. GitHub Pages le fournit gratuitement.

1. Crée un dépôt public sur GitHub et dépose-y les six fichiers, à la racine.
2. Dans **Settings → Pages**, choisis la branche `main` et le dossier `/ (root)`.
3. Attends une minute, puis ouvre `https://<ton-pseudo>.github.io/<depot>/` dans Chrome sur ton téléphone.
4. Menu **⋮ → Ajouter à l'écran d'accueil**. L'icône apparaît, le jeu s'ouvre en plein écran, sans barre d'adresse.

N'importe quel hébergeur statique en HTTPS marche pareil : Netlify, Cloudflare Pages, Vercel, un dossier sur ton propre serveur.

### Sans hébergeur

Copie `index.html` sur le téléphone et ouvre-le depuis le gestionnaire de fichiers. Le jeu tourne, mais pas d'icône, pas de plein écran, et la sauvegarde en `file://` est effacée par Chrome plus facilement. À réserver pour un essai rapide.

### Et un vrai APK ?

Utile seulement si tu veux des notifications système quand l'app est fermée. Dans ce cas : [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap) emballe cette PWA en APK signé, sans réécrire une ligne. À installer via « sources inconnues ».

## Mettre à jour le jeu

Le service worker sert le cache en priorité. Après chaque modification d'`index.html`, incrémente la version dans `sw.js` :

```js
const CACHE = 'tamablob-v2';  // v1 -> v2
```

Sans ça, le téléphone garde l'ancienne version.

## Comment ça marche

**Sauvegarde.** L'état tient dans une clé `localStorage` (`tamablob:v1`), écrite à chaque action, toutes les 10 s, et quand tu quittes l'app.

**Temps réel.** Le jeu ne stocke pas d'horloge interne : il note l'instant de ta dernière visite. Au démarrage il rejoue le temps écoulé par tranches de 5 minutes simulées — c'est ainsi que le blob a faim, fait ses besoins et vieillit pendant que l'app est fermée. L'absence est plafonnée à 14 jours.

**Écran.** Rien n'est du HTML : les 40 × 30 points du LCD sont dessinés un par un sur un `<canvas>`, avec une police bitmap 3 × 5 définie dans le fichier. D'où l'absence totale de police à télécharger, et le rendu identique hors-ligne.

## Régler la difficulté

Tout est dans l'objet `CFG`, en haut du `<script>` :

```js
fullnessDrainTime: 8 * HOUR,   // temps pour passer de rassasié à affamé
happyDrainTime:   10 * HOUR,
poopEvery:       3.5 * HOUR,
deathNeglect: 40,              // ≈ 20 h d'abandon complet avant la fin
hatchAt:  3 * MIN,             // durée de l'œuf
stages: [ ... ],               // âges d'évolution
```

## Les stades

Œuf → Bébé (3 min) → Enfant (6 h) → Ado (24 h) → Adulte (3 j) → Ancien (14 j).

La forme adulte est décidée au passage Ado → Adulte, d'après le score de soin accumulé : au-dessus de 80 % il porte une couronne, entre 50 et 80 % il a une antenne, en dessous il est difforme. Le score baisse chaque demi-heure passée avec une jauge à zéro ou quatre crottes au sol, et remonte doucement le reste du temps.

## Avant de publier

Le fichier contient une case **« Accélérer le temps ×120 »** pour tester les évolutions sans attendre trois jours. Supprime le `<label class="dev">` et son écouteur `change` quand tu as fini de régler l'équilibrage.

**English** | [Français](#francais)

# Disco-Funk Loop for the M-VAVE FM-1

A single-page web app that composes a 32-bar disco-funk loop from your chord chart and plays it live on an [M-VAVE FM-1](https://www.m-vave.com/) synthesizer running the [SLOOP](https://github.com/isod89/sloop-fm1) firmware, over USB, from a phone or a computer.

Type the chords, set the tempo, choose a drum groove, a bass line, a harmony part and a pad, then play the melody yourself, on screen or on the FM-1, while the loop runs.

No FM-1 at hand? The page also plays the loop in the browser, using SLOOP's own sound engine compiled to WebAssembly.

> The user interface is in French.

## Features

- **Chord chart:** 32 bars, with verse, chorus and bridge labels, up to four chords per bar, in American notation (`Ab`, `F#m7`, `Bb7sus4`, `C/E`, `%` to repeat). Includes transposition, undo and five ready-made charts.
- **Drums:** 24 grooves in four families (disco and funk, pop, rock, new wave), with 9 kits, fills, swing and kick-driven pumping. An optional drum break closes each verse, chorus or bridge, over its last bar or its last two.
- **Bass:** 4 sounds (electric, slap, synth, FM) and 9 lines: three levels of complexity, plus original lines in the spirit of Chic, the Bee Gees and Daft Punk.
- **Harmony:** 15 piano, synth, brass section and guitar sounds and 22 playing styles, including disco guitar parts in the spirit of Nile Rodgers and the Bee Gees, six pop and rock rhythms and three horn section phrasings. Arpeggios can start on the root, third or fifth.
- **Pad:** 23 string, woodwind, synth and electric piano sounds, with one voice that follows the phrasing at three levels of complexity.
- **Melody:** 10 choir, lead and piano sounds, played live on two on-screen keyboards (C4–C6 and C2–C4, C4 = middle C) or on the FM-1's keys, with an optional scale or pentatonic lock.
- **Melody recorder:** record over the loop, add notes on each pass, replay, clear. Notes snap to the nearest sixteenth.
- **Octave shift:** −1 or +1 for bass, harmony, pad and melody.
- **Sheet music:** exports the 32 bars as a four-page A4 PDF: section labels, one staff per part, percussion notation, chord names and guitar chord diagrams.
- **Audio export:** renders the loop played twice as a stereo MP3 at 192 kbit/s, using the SLOOP sound engine built into the page. The FM-1 does not need to be connected.
- **Song search:** finds the verse, chorus and bridge chords of a song by title, arranges them over 32 bars, and saves them to your list of charts.
- **Lyrics:** paste lyrics you have found yourself. The app splits them into verse, chorus and bridge, aligns each line with its bars, and prints them in the score. Start a line with a bar number (`9: …`) to move it. The app never fetches lyrics; they stay in your browser.
- **Standalone mode:** writes the loop to the FM-1, which then plays it without the phone (see [Limitations](#limitations)).
- **Backup:** copies your current FM-1 loop before replacing it, and restores it on request.

## Requirements

- An FM-1 running **SLOOP 2.7 or later** (2.8.5 recommended). The stock firmware is not supported.
- A USB **data** cable.
- A browser with Web MIDI and SysEx support:

| Device | Browser |
|---|---|
| Android phone, such as a Pixel | Chrome |
| Mac, Windows or Linux computer | Chrome or Edge |
| iPhone or iPad | Safari has no Web MIDI. Use an app that adds it, such as [Web MIDI Browser](https://apps.apple.com/us/app/web-midi-browser/id953846217), with SysEx enabled in its settings |

Listening in the browser, without the FM-1, does not need Web MIDI.

## Installation

Everything is in `index.html`: there is nothing to build and no server code. The page must be served over **HTTPS**, because browsers only allow MIDI access on secure pages.

To host it on GitHub Pages:

1. Add `index.html`, `README.md` and `LICENSE` to the root of your repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then your main branch and the `/ (root)` folder.
4. Open `https://<your-username>.github.io/<your-repository>/`.

To try it on your own computer, run this in the project folder, then open `http://localhost:8000`:

```sh
python3 -m http.server 8000
```

## Usage

1. Connect the FM-1 by USB and turn it on.
2. Open the page and tap **Connecter le FM-1** (connect). Allow access to MIDI devices.
3. Enter your chords, or pick a chart from **Modèle** (template).
4. Tap **Lecture** (play). Every setting can be changed while the loop is running.
5. To play a melody, choose which part it replaces, then play on the on-screen keyboards or on the FM-1's keys. **Enregistrer** records, **Rejouer** replays, **Nettoyer la piste** clears the recording.
6. To keep the loop on the FM-1, tap **Graver la boucle** (write the loop).

Keep the screen on while playing. If the phone goes to sleep, the FM-1 repeats the last four bars it received.

### What it changes on your FM-1

- **Connecting** replaces the current loop, its sounds, tempo and levels.
- **Graver la boucle** also replaces sections A to D and the song order.

A backup is stored in your browser before each of these steps. **Rendre ma boucle d'origine** (restore my original loop) puts it back. Clearing your browser data deletes the backup.

## Song search

On a self-hosted page, the search calls the Anthropic API with **your own API key**, using Claude and its web search tool. Usage is billed to your Anthropic account, and the page shows an estimated cost after each search.

- The key is stored in your browser only, if you choose to keep it, and is sent only to Anthropic.
- Anyone using the same browser can read it. Use a dedicated key with a spending limit.
- On GitHub Pages, every page under the same `github.io` address shares the same browser storage.
- **Never commit an API key to this repository.**

Published chord charts are transcriptions. They may be simplified, transposed or wrong, so check them by ear.

## How it works

SLOOP has four tracks of 64 steps each, which is four bars of sixteenth notes. A 32-bar loop needs 512 steps, so the app streams it:

1. The music engine turns the chord chart and settings into 256 steps for each track.
2. The app sends them to the FM-1 with SLOOP's SysEx editor protocol, one request at a time.
3. As soon as a step has been played, it is overwritten with the one due four bars later.
4. When you change a setting, only the steps that differ are sent, nearest first.

The FM-1's own sequencer keeps the time, so USB delays do not affect the groove. In standalone mode, the loop is stored as up to four sections of four bars, chained by SLOOP's song mode; repeated passages share a section.

## Limitations

- **Four tracks for five parts:** the melody takes the place of either the pad or the harmony.
- **Standalone mode:** the FM-1 stores at most 16 different bars. All 32 bars fit when passages repeat enough (repeats then lose some drum fills, bass variations and sometimes breaks; the app says how many before writing); otherwise you choose which half to write. Live playback always covers all 32 bars.
- **Time signature:** 4/4 only, on a sixteenth-note grid.
- **Testing:** automated tests ran against SLOOP 2.8.5 code compiled as a simulated FM-1. Reports from real hardware are welcome in Issues.

## Privacy

The page has no analytics and no server of its own. Settings, saved songs, backups and the optional API key stay in your browser. The page contacts Google Fonts for its typefaces, and Anthropic only when you search for a song.

## Credits

- [SLOOP](https://github.com/isod89/sloop-fm1) by isod89: firmware, editor protocol, sounds and the WebAssembly sound engine embedded in this page.
- [Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita: the firmware SLOOP is based on.
- Samples included in that engine: Versilian Studios VSCO-2 CE and VCSL, and Sonic Pi (CC0). See SLOOP's [LICENSING.md](https://github.com/isod89/sloop-fm1/blob/main/LICENSING.md) for full details.
- App code written with Claude (Anthropic).
- [Bravura](https://github.com/steinbergmedia/bravura), © 2019 Steinberg Media Technologies GmbH: outlines of the music symbols in the PDF score, under the SIL Open Font License 1.1 (see [OFL.txt](OFL.txt)).
- [LAME](https://lame.sourceforge.io/) (LGPL), compiled to WebAssembly by [wasm-media-encoders](https://github.com/arseneyr/wasm-media-encoders) 0.7.0, © 2020-2024 arseneyr (MIT): MP3 encoding.

The bass and guitar parts "in the spirit of" an artist are original patterns and do not reproduce any existing song. This project is not affiliated with M-VAVE, Anthropic or any artist mentioned.

## License

GPL-3.0-only (see [LICENSE](LICENSE)), because the page embeds SLOOP's sound engine. Provided without warranty: use it at your own risk.

---

<a id="francais"></a>

# Boucle disco-funk pour le M-VAVE FM-1

Une application web d'une seule page qui compose une boucle disco-funk de 32 mesures à partir de votre grille d'accords et la fait jouer en direct, par USB, à un synthétiseur [M-VAVE FM-1](https://www.m-vave.com/) équipé du firmware [SLOOP](https://github.com/isod89/sloop-fm1), depuis un téléphone ou un ordinateur.

Saisissez les accords, réglez le tempo, choisissez un rythme de batterie, une ligne de basse, une partie d'harmonie et une nappe, puis jouez vous-même la mélodie, à l'écran ou sur le FM-1, pendant que la boucle tourne.

Pas de FM-1 sous la main ? La page joue aussi la boucle dans le navigateur, grâce au moteur sonore de SLOOP compilé en WebAssembly.

> L'interface est en français.

## Fonctions

- **Grille d'accords :** 32 mesures, avec repères de couplet, refrain et bridge, jusqu'à quatre accords par mesure, en notation américaine (`Ab`, `F#m7`, `Bb7sus4`, `C/E`, `%` pour répéter). Transposition, annulation et cinq grilles prêtes à l'emploi.
- **Batterie :** 24 rythmes en quatre familles (disco et funk, pop, rock, new wave), avec 9 kits, des relances, du swing et un effet de pompage déclenché par la grosse caisse. Un break de batterie, en option, conclut chaque couplet, refrain ou bridge, sur la dernière mesure ou les deux dernières.
- **Basse :** 4 sons (électrique, slap, synthé, FM) et 9 lignes : trois niveaux de complexité, ainsi que des lignes originales dans l'esprit de Chic, des Bee Gees et de Daft Punk.
- **Harmonies :** 15 sons de piano, de synthé, d'ensembles de cuivres et de guitare, et 22 façons de jouer, dont des guitares disco dans l'esprit de Nile Rodgers et des Bee Gees, six rythmiques pop et rock et trois phrasés de cuivres. Les arpèges peuvent partir de la fondamentale, de la tierce ou de la quinte.
- **Nappe :** 23 sons de cordes, de bois, de synthé et de piano électrique, à une seule voix, qui souligne le phrasé selon trois niveaux de complexité.
- **Mélodie :** 10 sons de chœur, de lead et de piano, joués en direct sur deux claviers à l'écran (C4–C6 et C2–C4, C4 = do central) ou sur les touches du FM-1, avec limitation facultative à la gamme ou à la pentatonique.
- **Enregistreur de mélodie :** enregistrement par-dessus la boucle, ajout de notes à chaque passage, reprise, effacement. Les notes se calent sur la double-croche la plus proche.
- **Octave :** −1 ou +1 pour la basse, les harmonies, la nappe et la mélodie.
- **Partition :** export des 32 mesures en PDF A4 de quatre pages : repères de section, une portée par partie, notation de percussion, noms d'accords et diagrammes de guitare.
- **Export audio :** la boucle jouée deux fois, en MP3 stéréo à 192 kbit/s, calculée par le moteur sonore de SLOOP inclus dans la page. Le FM-1 n'a pas besoin d'être relié.
- **Recherche de chansons :** trouve les accords du couplet, du refrain et du bridge d'après le titre, les répartit sur 32 mesures et les ajoute à votre liste de grilles.
- **Paroles :** collez un texte que vous avez trouvé vous-même. L'application le découpe en couplets, refrain et bridge, cale chaque vers sur ses mesures et l'imprime dans la partition. Un numéro de mesure en tête de vers (`9: …`) permet de le déplacer. L'application ne récupère jamais de paroles ; elles restent dans votre navigateur.
- **Mode autonome :** inscrit la boucle dans le FM-1, qui la joue ensuite sans le téléphone (voir [Limites](#limites)).
- **Copie de sécurité :** copie la boucle présente dans le FM-1 avant de la remplacer, et la rétablit à la demande.

## Matériel et navigateur requis

- Un FM-1 équipé de **SLOOP 2.7 ou plus récent** (2.8.5 recommandé). Le firmware d'origine n'est pas pris en charge.
- Un câble USB **de données**.
- Un navigateur compatible avec Web MIDI et SysEx :

| Appareil | Navigateur |
|---|---|
| Téléphone Android, tel que le Pixel | Chrome |
| Ordinateur Mac, Windows ou Linux | Chrome ou Edge |
| iPhone ou iPad | Safari ne gère pas Web MIDI. Utilisez une application qui l'ajoute, comme [Web MIDI Browser](https://apps.apple.com/us/app/web-midi-browser/id953846217), avec l'option SysEx activée dans ses réglages |

L'écoute dans le navigateur, sans le FM-1, ne nécessite pas Web MIDI.

## Installation

Tout se trouve dans `index.html` : il n'y a rien à compiler, ni aucun code serveur. La page doit être servie en **HTTPS**, car les navigateurs n'accordent l'accès au MIDI qu'aux pages sécurisées.

Pour l'héberger sur GitHub Pages :

1. Déposez `index.html`, `README.md` et `LICENSE` à la racine de votre dépôt.
2. Ouvrez **Settings → Pages**.
3. Sous **Build and deployment**, choisissez **Deploy from a branch**, puis votre branche principale et le dossier `/ (root)`.
4. Ouvrez `https://<your-username>.github.io/<your-repository>/`.

Pour l'essayer sur votre ordinateur, exécutez cette commande dans le dossier du projet, puis ouvrez `http://localhost:8000` :

```sh
python3 -m http.server 8000
```

## Mode d'emploi

1. Reliez le FM-1 par USB et allumez-le.
2. Ouvrez la page et touchez **Connecter le FM-1**. Autorisez l'accès aux appareils MIDI.
3. Saisissez vos accords, ou choisissez une grille dans **Modèle**.
4. Touchez **Lecture**. Tous les réglages peuvent être modifiés pendant que la boucle tourne.
5. Pour jouer une mélodie, choisissez la partie qu'elle remplace, puis jouez sur les claviers à l'écran ou sur les touches du FM-1. **Enregistrer** enregistre, **Rejouer** relance la mélodie, **Nettoyer la piste** l'efface.
6. Pour conserver la boucle dans le FM-1, touchez **Graver la boucle**.

Gardez l'écran allumé pendant la lecture. Si le téléphone se met en veille, le FM-1 répète les quatre dernières mesures reçues.

### Ce que l'application modifie dans votre FM-1

- **La connexion** remplace la boucle en cours, ses sons, son tempo et ses niveaux.
- **Graver la boucle** remplace aussi les sections A à D et l'ordre du morceau.

Une copie est conservée dans votre navigateur avant chacune de ces étapes. **Rendre ma boucle d'origine** la remet en place. Effacer les données du navigateur supprime cette copie.

## Recherche de chansons

Sur une page que vous hébergez, la recherche interroge l'API d'Anthropic avec **votre propre clé API**, au moyen de Claude et de son outil de recherche web. L'utilisation est facturée sur votre compte Anthropic, et la page affiche un coût estimé après chaque recherche.

- La clé n'est conservée que dans votre navigateur, si vous le souhaitez, et n'est envoyée qu'à Anthropic.
- Toute personne utilisant le même navigateur peut la lire. Réservez une clé à cet usage et fixez-lui un plafond de dépense.
- Sur GitHub Pages, toutes les pages d'une même adresse `github.io` partagent le même espace de stockage du navigateur.
- **Ne déposez jamais de clé API dans ce dépôt.**

Les grilles d'accords publiées en ligne sont des transcriptions. Elles peuvent être simplifiées, transposées ou erronées : vérifiez-les à l'oreille.

## Fonctionnement

SLOOP dispose de quatre pistes de 64 pas chacune, soit quatre mesures de doubles-croches. Une boucle de 32 mesures en demande 512 ; l'application les transmet donc au fur et à mesure :

1. Le moteur musical convertit la grille et les réglages en 256 pas pour chaque piste.
2. L'application les envoie au FM-1 par le protocole d'édition SysEx de SLOOP, une requête à la fois.
3. Dès qu'un pas a été joué, il est remplacé par celui qui doit venir quatre mesures plus tard.
4. Lorsque vous modifiez un réglage, seuls les pas qui changent sont envoyés, les plus proches d'abord.

Le séquenceur du FM-1 assure lui-même la mesure : les délais de l'USB n'altèrent donc pas le rythme. En mode autonome, la boucle est rangée dans quatre sections de quatre mesures au plus, enchaînées par le mode morceau de SLOOP ; les passages répétés partagent une section.

## Limites

- **Mode autonome :** le FM-1 garde au plus 16 mesures différentes. Les 32 mesures y tiennent si les passages se répètent assez (les reprises perdent alors quelques relances de batterie, variations de basse et parfois des breaks ; l'application en donne le nombre avant de graver) ; sinon, vous choisissez la moitié à graver. La lecture en direct couvre toujours les 32 mesures.
- **Quatre pistes pour cinq parties :** la mélodie prend la place de la nappe ou des harmonies.
- **Mesure :** 4/4 uniquement, sur une grille de doubles-croches.
- **Tests :** les tests automatiques ont été menés sur un FM-1 simulé à partir du code de SLOOP 2.8.5. Les retours d'essais sur un véritable appareil sont les bienvenus dans les Issues.

## Vie privée

La page ne contient aucun outil de mesure d'audience et n'a pas de serveur propre. Les réglages, les chansons enregistrées, les copies de sécurité et la clé API facultative restent dans votre navigateur. La page contacte Google Fonts pour ses polices de caractères, et Anthropic uniquement lorsque vous cherchez une chanson.

## Crédits

- [SLOOP](https://github.com/isod89/sloop-fm1), par isod89 : firmware, protocole d'édition, sons et moteur sonore WebAssembly intégré à cette page.
- [Felucca](https://github.com/hugelton/Felucca), par Leo Kuroshita : le firmware dont SLOOP est issu.
- Échantillons inclus dans ce moteur : VSCO-2 CE et VCSL de Versilian Studios, et Sonic Pi (CC0). Le détail figure dans le fichier [LICENSING.md](https://github.com/isod89/sloop-fm1/blob/main/LICENSING.md) de SLOOP.
- Code de l'application écrit avec Claude (Anthropic).
- [Bravura](https://github.com/steinbergmedia/bravura), © 2019 Steinberg Media Technologies GmbH : tracés des signes musicaux de la partition PDF, sous licence SIL Open Font License 1.1 (voir [OFL.txt](OFL.txt)).
- [LAME](https://lame.sourceforge.io/) (LGPL), compilé en WebAssembly par [wasm-media-encoders](https://github.com/arseneyr/wasm-media-encoders) 0.7.0, © 2020-2024 arseneyr (MIT) : encodage MP3.

Les parties de basse et de guitare « dans l'esprit de » sont des motifs originaux et ne reproduisent aucun morceau existant. Ce projet n'est affilié ni à M-VAVE, ni à Anthropic, ni à aucun des artistes cités.

## Licence

GPL-3.0 uniquement (voir [LICENSE](LICENSE)), car la page intègre le moteur sonore de SLOOP. Fourni sans garantie : vous l'utilisez à vos propres risques.

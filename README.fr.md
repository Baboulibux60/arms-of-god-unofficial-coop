![Arms of God, mod coop non officiel à deux joueurs](images/banner-fr.jpg)

# Arms of God – Mod coop à 2 joueurs (non officiel)

[English](README.md) · **Français**

Jouez à **Arms of God** avec un ami, en ligne ou sur le même PC. Mod de fan gratuit, créé par **Baboulibux**.

### [⬇ Télécharger la dernière version](../../releases)

![Deux façons de jouer : en ligne ou sur le même PC](images/coop-fr.jpg)

> **C'est une première version.** Elle a surtout été testée avec deux copies du jeu sur un seul PC : attendez-vous à des bugs. Voir [Limites connues](#limites-connues).

## Ce que fait le mod

- **Coop en ligne à 2** : chacun a son jeu et son écran. On invite son ami par Steam.
- **Coop locale à 2** : un écran commun, avec une caméra qui suit les deux templiers. Chacun a sa propre boutique, et sa vie, ses âmes et son niveau à l'écran.
- **Chacun son build** : armes, argent et achats sont séparés.
- **On se relève** : un joueur mort revient à la vague suivante. La croisade s'arrête si les deux meurent.
- **Vos règles** : dégâts, vie et nombre des monstres, durée des vagues, orbes et objectifs communs ou séparés.
- **Gardez le contact en ligne** : une flèche et une barre de vie pour votre allié, des messages rapides, une pause commune et des ressources à donner à la boutique.
- **Rejouer** : relancez une partie avec les mêmes personnages, armes et réglages.
- **En français et en anglais**, selon la langue du jeu.

![Choisir ses templiers ensemble, fixer ses règles, voir le build de son allié, comparer ses résultats](images/features-fr.jpg)

*Les captures montrent le mod en anglais.*

## Modes de jeu

![Les cinq modes](images/modes-fr.jpg)

| Mode | Ce qui vous attend |
|---|---|
| **Normal** | Les croisades du jeu, à deux. |
| **Surprise** | Une règle différente tirée au sort à chaque vague. |
| **Purgatoire** | Le mode sans fin du mod, à deux ou seul. Un portail sûr ou maudit au choix après chaque vague, et un boss toutes les 5 vagues. |
| **Infini** | La tour du jeu, à deux. |
| **Chaos** | Le mode Chaos du jeu, à deux. |

![Purgatoire : portails, boss, pactes et réanimation](images/purgatory-fr.jpg)

Dans Purgatoire, on peut relever son allié. Vous partagez aussi une jauge d'**ultime**, qui se remplit en combattant, plus vite à chaque monstre tué, même loin l'un de l'autre. Quand elle est pleine, l'un ou l'autre peut déclencher l'ultime (B à la manette, R au clavier).

Votez pour votre ultime à l'écran des personnages. En cas de désaccord, un tirage au sort décide :

| Ultime | Effet |
|---|---|
| **Onde de choc** | Balaie tout ce qui vous entoure. |
| **Jugement** | Douze piliers de feu tombent sur les monstres les plus forts. |
| **Sanctuaire** | Soigne et réduit les dégâts de moitié pendant 8 secondes. |
| **Temps suspendu** | Les monstres sont presque figés pendant 7 secondes. Les boss sont seulement ralentis. |
| **Résurrection** | Relève votre allié, ou soigne, et repousse les monstres. |
| **Fureur sacrée** | Vous tirez et bougez plus vite pendant 10 secondes. |

![Les six ultimes : Onde de choc, Jugement, Sanctuaire, Temps suspendu, Résurrection, Fureur sacrée](images/ultimates-fr.gif)

## Paliers de puissance

Plus votre templier devient fort, plus ça se voit. Votre palier dépend de votre niveau, de vos armes, de vos bénédictions et de vos attributs. Il est purement visuel et ne donne aucun bonus.

| Palier | Apparence |
|---|---|
| **Éveillé** | Une lueur |
| **Béni** | Des flammes |
| **Ardent** | Des anneaux d'énergie |
| **Exalté** | Des éclairs |
| **Ange** | De petites ailes argentées |
| **Archange** | De grandes ailes et une aura dorées |
| **Séraphin** | Une seule grande paire d'ailes, une auréole et des éclairs |

Une onde de lumière marque chaque nouveau palier, et votre ultime prend sa couleur. Si vous tombez, vos ailes se brisent jusqu'à ce qu'on vous relève. L'écran de fin montre le palier de chacun et votre meilleur palier, gardé sur votre PC.

![Les sept paliers de puissance : Éveillé, Béni, Ardent, Exalté, Ange, Archange, Séraphin](images/ranks-fr.gif)

## Installation

Il faut Arms of God sur Steam, sous Windows. **Les deux joueurs installent la même version du mod** (deux versions différentes ne marchent pas ensemble) et doivent avoir la même version du jeu.

1. Fermez le jeu.
2. Téléchargez le zip depuis la [page des versions](../../releases) et extrayez-le.
3. Dans Steam, clic droit sur **Arms of God** → **Gérer** → **Parcourir les fichiers locaux**.
4. Copiez le dossier `ArmsOfGod` du zip dans la fenêtre qui s'ouvre, et acceptez la fusion des dossiers. `dwmapi.dll` doit se trouver à côté de `ArmsOfGod-Win64-Shipping.exe`.
5. Lancez le jeu depuis Steam, comme d'habitude. Un bouton **COOP** apparaît en haut à droite du menu.

**Pour désinstaller**, supprimez `dwmapi.dll` et le dossier `ue4ss` dans `ArmsOfGod\Binaries\Win64`.

## Comment jouer

**En ligne :** l'hôte clique sur **COOP** → **CRÉER UNE PARTIE** → **INVITER UN AMI**. L'ami accepte l'invitation Steam, l'hôte peut changer le mode avec le bouton **MODE**, puis chacun clique sur **PRÊT**.

**Sur un seul PC :** branchez deux manettes, ou une manette en plus du clavier et de la souris. Cliquez sur **COOP** → **JOUER À DEUX ICI**.

**Purgatoire seul :** cliquez sur **COOP** → **PURGATOIRE EN SOLO**.

Le guide complet est dans `LISEZMOI.txt`, dans le zip.

## Comment ça marche

Le mod se greffe sur le jeu avec [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), un outil de mods pour les jeux Unreal Engine.

**En ligne**, chacun fait tourner le jeu sur son PC :

- **L'hôte décide.** La partie tourne sur son PC : monstres, dégâts reçus, gains et fin de chaque vague.
- **L'invité n'attend pas.** Ses déplacements et ses tirs s'affichent tout de suite sur son écran, puis l'hôte les valide.
- **Steam relie les deux PC.** Il envoie l'invitation et transporte les messages, mais ne décide rien.

![Schéma du netcode : l'hôte décide, Steam transporte les messages, le jeu de l'invité réagit tout de suite et l'hôte valide](images/netcode-fr.png)

**Sur un seul PC**, tout se passe dans le même jeu, sans réseau.

## Limites connues

- Les vraies parties en ligne entre deux PC ont révélé des bugs. Ils sont corrigés dans nos tests sur un seul PC, mais ce n'est pas encore confirmé entre deux PC.
- En ligne, un court délai reste visible sur l'allié, les orbes, le compteur de ressources, la vie et la réanimation.
- La coop locale n'a été testée qu'avec des manettes simulées, y compris les vibrations et le débranchement.
- En coop locale hors Purgatoire, la malédiction choisie n'est enregistrée que sur le joueur 1.
- Une fois, pendant les tests, la vague suivante n'a pas démarré après la boutique dans une partie en ligne.
- Les deux derniers paliers de puissance n'ont pas encore été atteints dans une vraie partie : la puissance qu'ils demandent est une estimation.
- Une mise à jour du jeu peut casser le mod.

## Bon à savoir

- Votre antivirus peut signaler `dwmapi.dll`. Ce fichier charge le mod dans le jeu et vient d'[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), un chargeur de mods open source.
- Le mod n'envoie aucun score aux classements Steam du jeu.
- Les couleurs d'armure du Supporter Pack restent réservées à ceux qui l'ont.
- Les captures ont été mises en scène pour montrer chaque fonction.

## Signaler un bug

Ouvrez une [issue](../../issues) en précisant ce que vous faisiez, le mode de jeu, et si vous étiez l'hôte ou l'invité. Le fichier `ArmsOfGod\Binaries\Win64\ue4ss\UE4SS.log` aide beaucoup. Les issues sont publiques et ce fichier peut contenir des chemins de dossiers de votre PC : vérifiez-le avant de l'envoyer.

## Crédits

- Mod créé par **Baboulibux**.
- Chargeur de mods : [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), licence MIT (incluse dans le zip).
- **Arms of God** est un jeu de Dark Jay Studio. Ce mod n'est ni affilié au studio ni approuvé par lui, et il faut posséder le jeu pour l'utiliser.

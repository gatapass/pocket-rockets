# Pocket Rockets

Course de petites voitures pour grandes andouilles. 1 à 8 joueurs : jusqu'à 4 en écran splitté sur le même PC, jusqu'à 8 en ligne, et on peut mélanger les deux.

## Deux jeux en un

Au salon, « Façon de jouer » : **Vue du dessus** (façon petites voitures sur la table) ou **Kart** (caméra derrière, petit saut, long dérapage, mini-turbo quand tu relâches). Tous les circuits, objets et modes marchent dans les deux.

## Compiler (GitHub)

1. Crée un dépôt vide, privé ou public.
2. Mets dedans, à la racine, les 3 éléments de cette archive : `.github`, `jeu.zip`, `README.md`. **Ne décompresse pas `jeu.zip`**, GitHub s'en charge.
3. Onglet **Actions** : « Compiler le jeu » démarre tout seul.
4. Quand la pastille est verte, ouvre l'exécution et télécharge **PocketRockets-Windows** en bas de page.

`Captures-et-journaux` contient les captures d'écran du jeu et les journaux, utiles en cas de pépin.

## Mettre à jour

Remplace `jeu.zip` par le nouveau. Rien d'autre à toucher, sauf indication contraire.

## Lancer le jeu

`PocketRockets.exe` suffit : un seul fichier, rien à installer. Sur un PC ancien, ou si l'écran reste noir, utilise « Lancer sur un vieux PC.bat » (à garder dans le même dossier) et choisis « Patate » dans les options.

Tes réglages et circuits sont rangés par Windows dans `%APPDATA%\Godot\app_userdata\Pocket Rockets`.

## Championnat

Au salon, bouton **Championnat** : prends une coupe toute prête ou compose ton programme (circuits, tes créations, arènes), règle la pause et lance. Barème par course : 10, 8, 6, 5, 4, 3, 2, 1. À 0 seconde de pause, c'est l'hôte qui lance la suite.

## Partager des circuits

Dans l'atelier, « Exporter en fichier » crée un `.pocket`. Pour en récupérer un : « Importer », ou glisse le fichier dans la fenêtre du jeu. « Choisir un circuit » puis « Mes circuits » permet de tout exporter d'un coup.

## Jouer en ligne

L'hôte ouvre le port **24242 en UDP** sur sa box, redirigé vers son PC. Le jeu tente de le faire tout seul (UPnP) et affiche le résultat dans le salon, avec les adresses à donner aux copains. Tout le monde doit avoir la même version.

## Commandes

| Action | Clavier 1 (AZERTY) | Clavier 2 | Manette |
|---|---|---|---|
| Rouler / freiner | Z / S | ↑ / ↓ | RT / LT, ou R2 / L2 |
| Tourner | Q / D | ← / → | Stick gauche ou croix |
| Déraper (remplit le turbo) | Espace | L | RB ou R1 |
| Turbo | F | M | A ou ✕ |
| Objet | E | K | X ou □ |
| Klaxon | A | J | Y ou △ |
| Pause | Échap | Échap | Start ou Options |

Tout se change dans Options, clavier et manettes. Pour les manettes, deux réglages tout prêts : « Gâchettes » (celui du tableau) et « Boutons » (A ou ✕ pour rouler, B ou ○ pour freiner, Y ou △ turbo, LB ou L1 klaxon). Dans les menus, B ou ○ revient en arrière. F11 bascule le plein écran dans les menus.

## Version 0.4.0

- Nouveau look : vieilles miniatures en métal, peinture écaillée, chromes, menus en boîte de jouet, compteur à aiguille, ticket et plan en papier
- Écran titre avec une course en direct et la collection complète
- 22 véhicules : la mini-pelle devient une chargeuse ; nouveaux venus : vieille monoplace, voiture de gangsters, camion de pompiers, side-car, triporteur à baguettes
- Nouveau décor, le Billard : grosses billes qui roulent, trous dans le tapis, 5 circuits et une arène (45 circuits et 9 arènes en tout)
- Passages étroits au-dessus du vide, murets, et vrais sauts avec un trou à franchir ; deux curseurs dans l'atelier
- Nouvel objet, le Boudin : qui touche ta voiture s'envole
- Mort subite en bataille après 90 secondes, pour que ça se termine toujours
- Championnats : coupes toutes prêtes ou programme au choix, pause réglable, enchaînement sans repasser par le salon, podium
- Circuits en fichiers `.pocket` : exporter, importer, glisser-déposer
- Points de passage avec ton écart, avertissement quand on coupe, retour sur la piste
- Placement des décors revu et contrôlé automatiquement : plus rien de planté dans un mur, un autre objet ou un trou
- En ligne : corrigé un cas où la voiture d'un invité partait en vrille après une remise en piste
- Les pilotes ordi coincés repartent plus vite
- Lanceur « vieux PC » avec un rendu simplifié

## Version 0.3.0

- Le jeu s'appelle maintenant Pocket Rockets
- Manettes Xbox, PS4 et PS5 reconnues automatiquement, avec les bons symboles à l'écran
- Deux réglages de base au choix, et chaque bouton peut être changé
- Rappel des commandes de chaque joueur au départ, pause automatique si une manette se débranche
- Passage à Godot 4.5.2, dont la gestion des manettes est plus récente

## Version 0.2.0

- Nouveau : façon de jouer « Kart », avec vue de derrière, ciel ou murs de la pièce, dérapage à étincelles (bleu, orange, rose) et mini-turbos
- Nouveau : vrai relief, avec collines dehors et dans la chambre, côtes et plateaux sur les tables et le carrelage ; on ralentit en montée, on accélère en descente ; curseur dans l'éditeur
- Décors beaucoup plus remplis : une soixantaine de nouveaux objets, des centaines de petits détails au sol, arrière-plans, panneaux dans les virages
- 10 nouveaux objets : lasso, marteau pouet, feu d'artifice, chantilly, abeille vexée, gaz hilarant, gonflette, gant à ressort, enclume, drap de fantôme

## Version 0.1.0

- 17 véhicules, 16 couleurs, 12 motifs, 4 peintures, un bruit de moteur par véhicule
- 40 circuits et 8 arènes dans 8 décors, plus la fabrique à circuits (curseurs, hasard, codes à partager)
- 10 objets, dérapage avec jauge de turbo
- Course, Élimination, Bataille

## Crédits

Moteur Godot 4.5.2 (licence MIT). Polices Anton et Bitter (SIL OFL), DejaVu Sans. Modèles, textures, sons et musiques fabriqués pour le jeu.

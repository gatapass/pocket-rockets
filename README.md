# Pocket Rockets

Course de petites voitures pour grandes andouilles. 1 à 8 joueurs : jusqu'à 4 en écran splitté sur le même PC, jusqu'à 8 en ligne, et on peut mélanger les deux.

## Deux jeux en un

Au salon, deux gros boutons : **Vue du dessus** (façon petites voitures sur la table) ou **Vue de derrière** (caméra derrière la voiture, petit saut, long dérapage, relances au bouton Turbo). Tous les circuits, objets et modes marchent dans les deux.

**Déraper en vue de derrière** : garde Déraper appuyé dans un virage. Un rond se remplit au-dessus de la jauge ; dès qu'il passe au vert, appuie sur Turbo sans lâcher le dérapage. Trois fois de suite, et la dernière poussée est la plus forte. Trop tôt, ça fait pfft.

**Le départ** : accélère pile quand le « 1 » disparaît, tu pars un poil devant. Trop tôt, les roues patinent.

**Le burn** : trop de gaz d'un coup et les roues patinent, tu perds de la vitesse. La jauge autour du compteur te le dit : vert ça accroche, jaune c'est la limite, rouge ça brûle. Lâche un peu, puis remets les gaz.

**L'aspiration** : colle-toi derrière quelqu'un, l'air te tire, décale-toi et double.

**La fin de course** : dès que le premier arrive, un compte à rebours de 15 secondes s'affiche en haut pour les autres (réglable jusqu'à 30).

**Mode « Tous à l'écran »** : une seule caméra, vue du dessus, qui suit la tête de course. Qui sort de l'image est éliminé.

- *Par manches* : le dernier encore là marque 2 points, le deuxième 1, le premier largué en perd 1 ; tout le monde repart du dernier point de passage.
- *Retour direct* : tu perds 1 point et tu reviens tout de suite ; passer en tête un point de passage sur trois rapporte 2 points.

## Pendant la course

**Événements et météo** : pluie, orage, neige, brouillard, tempête de sable, tornade, vague, chat qui donne des coups de patte, objets qui tombent, flaques… chaque monde a les siens. La pluie se coupe dans les réglages de la partie, onglet « Les règles ». Une cible rouge au sol annonce ce qui va tomber. Une soucoupe volante peut enlever le premier pour le reculer, ou le dernier pour l'avancer.

**Passages secrets** : la plupart des circuits en ont un ou deux. Cherche les indices : des traces de pneus qui partent dans le décor, un buisson ou des cartons suspects. Une fois trouvé, le passage apparaît en vert pointillé sur la carte.

**Les bacs** : sur certains circuits, la route s'arrête devant le vide, et il faut monter sur le bac (une éponge, un radeau, une palette…). Un panneau, puis un damier jaune et noir et un feu te préviennent. Attends le vert.

**Les passerelles** : la route se sépare en deux, avec le vide au milieu. L'une est large, l'autre est étroite et garnie de cadeaux.

**Le sol** : hors de la route, le sable freine, la glace glisse, le carrelage aussi. L'hôte règle la force de l'effet.

## Compiler (GitHub)

1. Crée un dépôt vide, privé ou public.
2. Mets dedans, à la racine, le dossier `.github`, tous les fichiers `jeu-1.zip`, `jeu-2.zip`… et `README.md`. **Ne décompresse pas les zips**, GitHub s'en charge et les réunit.
3. Onglet **Actions** : « Compiler le jeu » démarre tout seul.
4. Quand la pastille est verte, ouvre l'exécution et télécharge **PocketRockets-Windows** en bas de page.

Pour le jeu en ligne par relais, ajoute aussi les cinq secrets décrits plus bas. Sans eux, le jeu compile quand même et passe en connexion directe.

`Captures-et-journaux` contient les captures d'écran du jeu et les journaux, utiles en cas de pépin.

## Les secrets Epic

Dans le dépôt : **Settings**, **Secrets and variables**, **Actions**, **New repository secret**. Les valeurs viennent des paramètres du produit, sur le portail développeur d'Epic.

| Nom du secret | À copier depuis le portail |
|---|---|
| `EPIC_PRODUIT` | Identifiant du produit |
| `EPIC_BAC` | Identifiant du bac à sable « Live » |
| `EPIC_DEPLOIEMENT` | Identifiant de déploiement « Live » |
| `EPIC_CLIENT` | Identifiant du client |
| `EPIC_CLE` | Clé secrète du client |

Ne les écris jamais dans un fichier du dépôt.

## Mettre à jour

Remplace les fichiers `jeu-1.zip`, `jeu-2.zip`… par les nouveaux, et supprime ceux qui ne sont plus dans la livraison. En venant de la 0.9.2 ou avant, remplace aussi `.github/workflows/compiler.yml`.

## Lancer le jeu

Décompresse `PocketRockets.zip` dans un dossier et lance `PocketRockets.exe`. Rien à installer, mais garde les fichiers `.dll` à côté : ils servent au jeu en ligne. Sur un PC ancien, ou si l'écran reste noir, utilise « Lancer sur un vieux PC.bat » (à garder dans le même dossier) et choisis « Patate » dans les options.

Tes réglages et circuits sont rangés par Windows dans `%APPDATA%\Godot\app_userdata\Pocket Rockets`.

## Championnat

Au salon, bouton **Championnat** : prends une coupe toute prête ou compose ton programme (circuits, tes créations, arènes), choisis la vue (dessus, derrière ou mélangées), règle la pause et lance. Barème par course : 10, 8, 6, 5, 4, 3, 2, 1. À 0 seconde de pause, c'est l'hôte qui lance la suite.

**Championnat au hasard** : choisis une coupe, le nombre de courses, et tous les circuits sont fabriqués d'un coup. Le bouton ↻ remplace une course qui ne te plaît pas.

## Partager des circuits

Dans l'atelier, « Exporter en fichier » crée un `.pocket`. Pour en récupérer un : « Importer », ou glisse le fichier dans la fenêtre du jeu. « Choisir un circuit » puis « Mes circuits » permet de tout exporter d'un coup.

## Jouer en ligne

L'hôte clique sur « Héberger » et donne à ses copains le **code de 6 caractères** affiché au salon. Ils le tapent dans « Jouer en ligne », et c'est tout. Tout le monde doit avoir la même version.

**Relais internet** : la partie passe par Epic Online Services. Rien à régler sur la box, pas de compte à créer. Chaque joueur garde toujours le même code. S'il ne répond pas, le jeu passe en connexion directe.

**Donner la partie** : l'hôte peut la confier à un autre joueur, au salon ou en pause. S'il quitte ou si son PC plante, un autre prend la suite tout seul : la course se met en pause quelques secondes et repart du dernier point de passage. Seulement avec le relais.

**Rechercher une partie** : l'écran « Jouer en ligne » montre les parties ouvertes en ce moment, et on y entre sans code. Une partie est visible par tout le monde dès sa création : pour rester entre vous, décoche « Visible par tout le monde » avant d'héberger (ou plus tard, dans l'onglet « Le salon » des réglages), ou mets un mot de passe. Seulement avec le relais.

**Connexion directe** : décoche « Relais internet ». Le jeu demande alors à la box d'ouvrir le port (UPnP). Sans UPnP, redirige le port **24242 en UDP** vers le PC de l'hôte.

**Mes copains** : ajoute un copain avec son code. Quand il ouvre une partie, le jeu te prévient et tu le rejoins en un clic.

## Réglages de la partie

Bouton « Réglages de la partie » au salon, seul comme en ligne, et aussi en pause pour celui qui héberge. Tout change en direct, sauf les jauges marquées d'une étoile.

| Onglet | Dedans |
|---|---|
| La course | Vitesse, power-ups, doubles cadeaux, choses qui bougent, événements et météo, plateformes mobiles, décor fixe, durée du clignotement, temps pour finir |
| La conduite | Glisse et simulation (un réglage par vue), accélération, burn, aspiration, poids des voitures, effet des sols |
| Les règles | Nombre de voitures, aide aux derniers, chocs entre voitures, éclaboussures à l'écran, pluie et orages, circuit neuf à chaque course |
| Les armes | Chaque arme : présente ou non, puissance, durée, portée |
| Le salon | Vote du circuit, pause pour tous, verrou, partie visible par tous, places, nom, mot de passe (en ligne) |

## Les options

| Rubrique | Dedans |
|---|---|
| Image | Qualité, affichage, résolution, ombres, couleurs, effet maquette, compteurs. Le reste est sous « Réglages avancés » |
| Lumières | Une jauge pour chaque lumière : générale, lampes du décor, bord de route, phares, halo, ombres, brume. Plus deux effets pour les PC puissants |
| Sensations | Suspension, inclinaison, traits de vitesse, vibrations du sol, secousses, caméra |
| Son | Volumes |
| Commandes | Touches et manettes |
| Nouveautés | Un interrupteur par effet, avec « Tout activer » et « Tout couper » |

Ouvre les options en pleine course, avec Pause : dans Lumières et Nouveautés, la course reste visible derrière et change en direct.

## Les armes

Tu peux en porter deux : tu tires celle du grand rond, puis l'autre prend sa place. Tire en gardant une direction vers l'avant ou vers l'arrière pour choisir le sens. Leur mode d'emploi est dans Options, rubrique « Nouveautés ».

## Commandes

| Action | Clavier 1 (AZERTY) | Clavier 2 | Manette |
|---|---|---|---|
| Rouler / freiner | Z / S | ↑ / ↓ | RT / LT, ou R2 / L2 |
| Tourner | Q / D | ← / → | Stick gauche ou croix |
| Déraper (remplit le turbo) | Espace | L | LB ou L1 |
| Turbo | F | M | A ou ✕ |
| Objet | E | K | X ou □ |
| Klaxon | A | J | Y ou △ |
| Pause | Échap | Échap | Start ou Options |

Tout se change dans Options, clavier et manettes. Pour les manettes, deux réglages tout prêts : « Gâchettes » (celui du tableau) et « Boutons » (A ou ✕ pour rouler, B ou ○ pour freiner, Y ou △ turbo, RB ou R1 klaxon). F11 bascule le plein écran dans les menus.

## Les menus à la manette

| Bouton | Effet |
|---|---|
| Stick ou croix | Se déplacer (maintiens pour défiler) et bouger les curseurs |
| A ou ✕ | Valider, ouvrir une liste, ouvrir le clavier à l'écran sur un champ de texte |
| B ou ○ | Retour, fermer une liste, annuler |
| LB / RB, ou L1 / R1 | Changer d'onglet, ou sauter d'un panneau à l'autre quand il n'y a pas d'onglets (salon, championnat) |
| Y ou △, au salon | Aller au garage |
| X ou □, au salon en ligne | Écrire un message |
| Start ou Options | Lancer la course au salon, valider le garage |

**À plusieurs sur le même PC** : au garage ou au salon, appuie sur A ou ✕ avec une manette libre, son joueur entre tout seul dans la partie.

Avec une manette, « Exporter » range le fichier dans tes Documents, et « Importer » cherche dans Documents, Téléchargements et sur le Bureau : les fenêtres de fichiers de Windows ne se pilotent pas à la manette.

## Version 0.9.3

**Circuits**

- Plateformes mobiles obligatoires : la route s'arrête, on prend le bac. Panneaux, damier et feu avant chaque traversée
- Routes qui se séparent en deux passerelles, avec le vide au milieu
- Passages secrets plus nombreux, avec des indices pour les trouver
- Décor allégé : moins d'objets, mieux choisis, et des couleurs accordées dans chaque monde
- Les traces et les pièges s'effacent après un tour environ
- Ce qui tombe sur la piste est maintenant pendu à un portique
- Montagne refaite : vraies falaises, mer de nuages, route visible sous la neige
- Forêt et aquarium aux couleurs plus nettes, vides et talus bien dessinés, plus rien qui flotte au-dessus d'un trou

**Lumières**

- Les lumières du bord de route ne restent que dans les mondes de fête et l'espace
- Phares moins blancs
- Vue du dessus : sous un pont ou dans un tunnel, le toit s'ouvre en rond, en douceur, autour de ta voiture
- Une jauge pour chaque lumière
- Pour les PC puissants : lumière qui rebondit et brume épaisse, éteintes au départ

**Conduite**

- Une suspension par roue, une caisse qui penche et qui plonge
- Chaque voiture a son poids, chaque sol a son effet, son bruit et sa vibration
- Moteur vivant, traits de vitesse au turbo

**Véhicules**

- Ils s'écrasent à l'atterrissage, s'étirent au turbo, trépignent, tremblent et boudent
- Plus ronds, grosses roues, peinture vernie qui reflète le décor
- Antennes, tartines, glace, canard de bain : ça gigote
- Un coup de klaxon, et la voiture se cabre

**Armes et événements**

- Le marteau garde sa taille quand il frappe, les fusées sont couchées, prêtes à partir
- Les projectiles partent de l'arme que tu vois sur la voiture, à la même taille
- Pluie, tornade, brume, tempête de sable et flaques refaites
- La panne de lumière est supprimée. La pluie peut se couper

**Menus**

- Options en six rubriques : Image, Lumières, Sensations, Son, Commandes, Nouveautés
- Chaque nouvel effet s'active ou se coupe d'un clic

**Diffusion**

- `LICENCES.txt` accompagne le jeu, avec un mot sur la vie privée

## Version 0.9.2

**En ligne**

- Les parties sont visibles par défaut, avec une case « Visible par tout le monde » au moment d'héberger
- « Rechercher une partie » : les parties ouvertes s'affichent directement sur l'écran « Jouer en ligne »

**Image**

- Le turbo crache de vraies flammes
- Garde-corps propres à chacun des 27 mondes : bois, métal, carrelage, rayures de chantier…
- Plage, piscine, salle de bain et montagne : la route se détache bien du décor
- Lune et espace : les lampes ne brûlent plus la route
- Garage, volcan et dessous de ponts plus clairs, et des ombres moins noires partout
- Murs des pièces nets : plus de pointillés entre les bandes
- Nouvelle image d'accueil, avec les voitures d'aujourd'hui

**Lisibilité**

- La liste des joueurs a un fond sombre : elle se lit sur tous les décors
- Les pseudos ne se chevauchent plus dans le peloton, même en écran partagé
- Les menus se limitent à 60 images par seconde : la carte graphique souffle

## Version 0.9.1

- L'anneau sous la voiture suit le sol point par point : il ne s'enfonce plus en pente, en dévers ou sur les bosses

## Version 0.9.0

**Circuits**

- Un moment fort sur chacun des 135 circuits de course : saut géant, objets énormes qui tombent ou qui roulent, grande roue posée sur la route, géants qui montent la garde, long tunnel…
- Passages secrets, parfois cachés. Ils s'affichent sur la carte une fois trouvés
- Longues routes sur pilotis, dans la matière de chaque monde : pots de conserve, livres, sucres d'orge, jetons, échafaudage… On peut rouler dessous
- Six plateformes qui bougent : bascule, pont-levis, plateforme balancée, ascenseur, dalles qui tombent, tapis roulant
- Vingt vraies navettes, une par type de monde, à la place des disques colorés

**Événements**

- Météo et catastrophes propres à chaque monde, annoncées et réglables de 0 à 200 %
- Une soucoupe volante qui enlève le premier ou donne un coup de pouce au dernier

**En ligne**

- Relais Epic : plus rien à ouvrir sur la box, et un code qui ne change jamais
- L'hôte peut donner la partie. S'il s'en va, un autre la reprend, même en pleine course
- Parties ouvertes à tous

**Conduite et véhicules**

- Jauge d'accélérateur autour du compteur : trop de gaz et les roues brûlent. Jauges « Accélération » et « Burn » dans les réglages
- Nouveau véhicule, Le Trône : des toilettes à roulettes, lunette qui claque et papier qui se déroule
- Les roues restent au sol quand la voiture penche
- Armes centrées sur chaque voiture ; la triple roquette montre ce qu'il reste

**Image**

- Les 30 véhicules refaits : peinture vernie, vitres teintées, phares, calandres, rétroviseurs, pneus sculptés
- De vraies lumières : lampes et guirlandes éclairent le sol et les voitures, phares dans le noir et sous les tunnels
- Ambiances plus marquées à la foire, à Noël, au casino, au flipper, à Halloween, sur le volcan et dans l'espace
- Décors plus propres, sols plus fins, pigeon en 3D, éclaboussures réalistes sur l'écran

**Corrigé**

- En écran partagé, chacun ne voit que son propre cercle
- On n'entre plus dans la pente à la montagne, et la caméra ne traverse plus les objets
- Plus de vieilles boules sur les sapins de Noël

## Version 0.8.0

**Mondes et circuits**

- Douze nouveaux mondes : Lune (on y pèse moins lourd), station spatiale, aquarium, Halloween, train électrique, Far West, grenier, supermarché, chantier, cantine, volcan et montagne. 27 mondes, 152 circuits et 27 arènes
- Montagne : vraies courses de côte et descentes, avec un départ en bas et une arrivée en haut (ou l'inverse), neige au sommet et route abîmée
- Nouveau fabricant de circuits : formes bien plus variées, circuits nettement plus longs, un, deux ou trois étages, routes qui se séparent, tunnels, longues passerelles qui tournent, plateformes tournantes et navettes au-dessus du vide, jets et souffleries
- De vrais ciels dehors, de vraies pièces dedans : murs, fenêtres, objets accrochés. Des ampoules qui clignotent à la foire, à Noël, au casino, au flipper…
- Ponts, rampes et tunnels construits dans la matière de chaque monde
- Loopings refaits : tu gardes ta place et tu braques dedans, la caméra tourne en douceur, et trop lent tu tombes

**Armes et véhicules**

- Six nouvelles armes, 31 en tout : boîte de clous, pigeon voyageur, aimant géant, boule de bowling, sèche-cheveux et chewing-gum
- Toutes les armes se voient sur la voiture dès qu'elles sont prêtes, et leurs effets aussi : gant à ressort, tas de chantilly, vague de lessive, nuage rose du gaz hilarant
- Les pièges posés sur la piste y restent
- Cadeaux en papier brillant ; un double cadeau, c'est deux boîtes empilées
- Sept nouveaux véhicules, 29 en tout : bus scolaire, dépanneuse, voiturette de golf, van à fleurs, fauteuil de bureau, valise et rover lunaire
- Feux stop, feux de recul, pneu à plat visible, et klaxon au choix au garage parmi 22

**Conduite**

- Jauge Arcade / Simulation pour chaque vue : poids, freinage, roues qui patinent
- Aspiration derrière une voiture, petit coup de pouce au départ si tu accélères au bon moment

**Partie et menus**

- L'image ne se fige plus à l'arrivée : compte à rebours pour les autres, nom du gagnant en géant, confettis, et les voitures continuent de rouler derrière les résultats
- Remise des prix : un trophée pour chacun, et les plus beaux exploits au podium du championnat
- Championnat au hasard en un clic, nouvelles coupes, et choix de la vue
- Salon rangé en trois panneaux, avec un bavardage entre joueurs en ligne
- Navigation à la manette refaite : le bouton choisi grossit, le voisin est toujours celui qu'on voit, et LB / RB sautent d'un panneau à l'autre
- Une manette libre rejoint la partie toute seule ; jamais deux joueurs sur la même
- « Kart » s'appelle maintenant « Vue de derrière »
- Atelier en quatre onglets : forme, relief, pièges, bonus
- Tous les effets graphiques peuvent être vraiment coupés, résolution 3D jusqu'à 25 %, petites fenêtres, limite à 30 images/s, et « Patate » coupe tout
- Volume général, et musique bien plus douce au départ

**Corrigé**

- Les pointes rouges sous les ponts, les drapeaux enfoncés dans le sol, les pseudos les uns sur les autres
- Arbres, champignons et autres décors dont on voyait l'intérieur ; les nains de jardin ont enfin des mains ; le plancher de la chargeuse
- Le score ne dépasse plus l'objectif, et « 1 point » s'écrit sans s

## Version 0.7.0

- Quatre nouveaux mondes : piscine gelée, forêt, fête foraine et salon de Noël. 87 circuits en tout, plus les arènes
- Vrai dénivelé : grandes descentes, étages, ponts et circuits en huit où la piste passe au-dessus d'elle-même
- 25 armes. Nouvelles : mitraillette à bouchons, prout, chope de bière, tache d'huile et la chiasse, qui remplace la vinaigrette
- Le marteau est un vrai marteau géant qui s'abat, avec le bruit qui va avec
- Armes renforcées après mesure : l'enclume tombait toujours à côté d'une voiture qui roule, et bombe et feu d'artifice partaient dans le décor en virage. Elles touchent, maintenant
- Deux armes à la fois, doubles cadeaux, et tir vers l'avant ou vers l'arrière
- Réglages de la partie en quatre onglets, seul ou en ligne : jauges de course, règles, puissance, durée et portée de chaque arme
- Éclaboussures à l'écran selon ce sur quoi tu roules : boue, neige, huile… Une case permet de les couper
- Options en onglets, accessibles partout, même en pause : luminosité, contraste, couleurs, secousses, champ de vision, compteurs images/s, CPU, GPU, RAM, ping
- En ligne : code de 6 caractères, mot de passe, verrou, nombre de places, copains en favori, vote du circuit, exclure un joueur, et un retardataire attend la fin de la course au lieu d'être refusé
- En ligne : bien moins de saccades, les commandes perdues en route sont renvoyées
- L'hôte peut choisir que sa pause arrête tout le monde, avec reprise au dernier point de passage. En partie normale, ta voiture roule doucement toute seule pendant ta pause
- Circuits fabriqués au hasard depuis le salon et le championnat, avec un nom modifiable
- Corrigé : voitures qui glissaient avant le départ, accélérateurs sous les roues à la reprise, effets d'attaque qui restaient d'une manche à l'autre
- Corrigé : mer trop haute et bateaux en l'air sur la plage, nœud des cadeaux, suspensions du 4x4 et détails de plusieurs véhicules
- Nouvelle icône, une fusée sur roues, et une image Pocket Rockets au lancement à la place de l'écran rouge

## Version 0.6.0

- Les 22 véhicules sont redessinés : carrés, simples et fermés, comme les petites voitures d'époque. Plus de pilotes, de vrais passages de roues, et le cylindre du rouleau compresseur tourne enfin
- Nouveau mode « Tous à l'écran » : une seule image pour tout le monde. Trop loin derrière, tu sautes. Partie en 10, 15 ou 20 points, par manches ou avec retour direct
- Les voitures glissent vraiment : jusqu'ici leur élan suivait toujours le nez, donc les deux façons de jouer se conduisaient pareil
- Conduite Kart refaite : saut, long dérapage que tu resserres ou ouvres au volant, et jusqu'à trois relances en appuyant sur Turbo quand le rond passe au vert. Un beau saut donne aussi une poussée
- Déraper passe au-dessus du frein (LB ou L1). Les anciens réglages de manette sont convertis une seule fois
- Points de passage plus nombreux et obligatoires : couper à la corde te ramène juste avant
- Loopings : la voiture et la caméra entrent et sortent sans à-coup, et ils se jouent aussi vus du dessus
- Plus de pseudo géant devant la caméra en Kart, et une voiture collée derrière toi s'efface
- Plus rien ne tremble à la fin de la course
- Les pilotes ordi ont chacun leur couleur et leur motif, au hasard

## Version 0.5.0

- Manette dans tous les menus : valider, revenir, listes, onglets, clavier à l'écran, et un cadre jaune qui montre où tu es
- Sauts refaits : plus aucune bordure en travers de la piste, bord d'appel peint à plat, réception en pente, panneaux avant chaque tremplin
- Chasse à tout ce qui dépassait : damier, flaques, accélérateurs, lignes et bordures épousent maintenant le relief ; plus rien ne traîne dans les trous
- Billard refait : tapis uni, piste tracée à la craie, vrai paquet de billes à casser, une seule queue, un seul triangle, verres et craies sur le cadre, lampe au-dessus
- Planches au-dessus du vide sur le billard : elles étaient découpées avec le trou, c'est réparé
- Nouveau décor, le Casino : jetons, dés géants, roulettes, bandits manchots, plateaux tournants
- Nouveau décor, le Flipper : bumpers qui éjectent, batteurs, billes d'acier, ressorts, fronton lumineux
- 8 circuits à loopings et virages relevés, réservés à la vue Kart
- 63 circuits et 11 arènes en tout, trois nouvelles coupes
- Atelier : curseurs pour les bumpers et batteurs, les plateaux tournants, les virages relevés et les loopings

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

Moteur Godot 4.5.2 (licence MIT). Polices Anton et Bitter (SIL OFL), DejaVu Sans. Modèles, textures, sons et musiques fabriqués pour le jeu. Jeu en ligne : Epic Online Services et l'extension EOSG (licence MIT). Le détail est dans `LICENCES.txt`.

2.0.1
- Fiche Eminence : sous Firefox, les cases de valeur des atouts gardent leur place dans leur colonne au lieu d'être tassées vers la droite

2.0.0
### Nouvelles fonctionnalités
- Règle optionnelle « Le jeu des factions » (chapitre « La lutte au quotidien », p. 90-94), activée par le paramètre « Activer le Jeu des Factions » : relations avec jusqu'à 3 atouts collégiaux et une complication collégiale chacune, potentiel collégial, atouts de faction dans la fenêtre de jet (jeton pris dans la réserve collégiale), complication collégiale à la place de jetons dépensés ; une complication (individuelle ou collégiale) peut remplacer le jeton d'un atout collégial payant ; une complication collégiale créée lors d'un jet ne peut viser qu'une faction qui n'en a pas encore (une seule par faction, livre 2 p. 90), les autres sont grisées dans la fenêtre de jet, et si la cible n'est plus disponible au moment du lancer, le jet est annulé sans rien dépenser (issue #17)
- Réserve collégiale : avec les factions, la fenêtre reproduit la feuille collégiale étendue du livre (médaillon Potentiel, colonne Relations avec 3 lignes d'atouts et une ligne de complication par relation) ; le MJ saisit directement sur les lignes en mode édition, la colonne Relations garde sa position de défilement et le champ actif garde le focus à chaque modification ; en mode lecture, les noms sont centrés verticalement sur leur ligne ; en fenêtre détachée, la feuille est limitée à la hauteur de la fenêtre et la colonne Relations défile jusqu'en bas
- Factions : sur une fausse note, l'un des atouts collégiaux utilisés perd un niveau et disparaît à 0 (l'envolée n'a pas d'effet)
- Factions : un atout saisi sur une ligne vide est créé au niveau 1 sans rien dépenser ; le MJ reporte lui-même le coût éventuel (potentiel, case de complication), ce qui permet la création préalable, l'évolution de fin de scénario et les dépenses de potentiel en jeu
- Factions : un atout perdu pour des raisons narratives peut rendre ses points au potentiel collégial
- Factions : une complication dont plus aucune case n'est barrée reste sur la feuille jusqu'à ce que le MJ la retire (elle disparaît à la retraite suivante)
- Réserve collégiale : en mode lecture, seuls les atouts et complications renseignés sont affichés ; la fenêtre s'agrandit en hauteur
- Fiche Eminence : refonte globale pour se rapprocher du design de la fiche pdf
- Rappel des règles : chaque joueur choisit de l'afficher ou non en bas de la fiche Eminence (paramètre « Afficher le rappel des règles sur la fiche », quel que soit le style de jeu) ; un bouton « Rappel des règles » du menu Pénombre l'ouvre dans une fenêtre indépendante, pour tout le monde
- Compendiums Kit - Pouvoirs potentiels et Kit - Prétirés : pouvoirs réalignés sur le compendium Pouvoirs (noms, type peuple / clé / gamme / ton / naissance, citation dans son champ, texte du livre au nom du prétiré) ; la liste des pouvoirs gagnés sur une merveille (p. 31 du kit) est conservée
- Maîtrises magiques : la description reprend la mise en forme des cartes « … en action » des tirés à part (intitulés Prérequis, Harmonique, Action magique, Incident magique ; niveaux 1 à 5 dans des pastilles, verbe clé en gras italique ; deux colonnes), aussi dans l'infobulle de la fiche Eminence ; texte du compendium mis à jour d'après la version corrigée (ajouts, coquilles comme « omnium », fragment de la Brigue retiré de la Conjuration) ; les maîtrises des prétirés gardent leur texte avec la nouvelle mise en forme
- Fiche Eminence : l'infobulle des pouvoirs prend le style de celle des maîtrises (parchemin, nom en Cattedrale bleue avec son type, citation en italique, effet en Goudy) ; l'infobulle des maîtrises affiche le nom et l'harmonique en tête, comme le type dans celle des pouvoirs ; les deux infobulles sont 50 % plus larges ; noms des maîtrises en gras avec un léger contour, noms des pouvoirs avec un léger contour et des lettres légèrement espacées
- Guide d'utilisation mis à jour : pages Paramètres du système, Le jeu des factions, Le menu Pénombre, Le gestionnaire de groupe, La fiche d'Adversaire et Les compendiums ajoutées ; fiche d'Éminence, lancer de dés (effet magique, dé merveilleux, complication, atouts de faction) et réserve collégiale réécrits ; captures refaites pour Foundry V14 et la nouvelle fiche
- Sans MJ connecté : la fenêtre de jet le signale et rend la réserve collégiale et les factions indisponibles pour ce jet (on peut toujours payer avec sa conscience) ; le clic sur un jeton de la réserve, la relance payée par la réserve et la participation à une action collégiale affichent un avertissement au lieu d'échouer en silence ; si l'atout collégial à dégrader après une fausse note ne peut pas l'être, un message demande de le faire à la main
- Action collégiale : le MJ peut la clore depuis le message principal (bouton « Clore l'action collégiale », après confirmation) ; les Éminences qui n'ont pas répondu ne participent pas et le résultat s'affiche, au lieu de rester masqué si une joueuse se déconnecte ou ne répond pas
- Fiche Adversaire : en mode lecture, la description est enrichie (liens @UUID cliquables, comme dans les autres fiches) au lieu d'être affichée brute
- Fiches : le clic droit sur l'image demande confirmation avant de remettre l'image par défaut, et ne fait rien sur une fiche qu'on ne peut que consulter (la mise à jour échouait en erreur)
- Compendiums Palimpseste - Adversaires et Lorgol - Adversaires (dossier Scénarios, avec l'accord d'AEther Labs) : les 11 adversaires de la campagne Le palimpseste déchiré (livre 2, p. 100-199) et les 11 des scénarios de Lorgol, Cité des Mille Tours (Fugue en écriture, Il fantasmait l'Harmonde, Cacophonie en lutte majeure, Rhapsodie brisée), rangés par scénario (Cacophonie et Rhapsodie réunies sous Une symphonie urguemande), avec leurs actions adverses, actions de dissonance et intrigues ; portrait du livre et token encadré pour les adversaires illustrés (Maillin, Le Griot, Agone-spadassin, Ermence de Rochronde, le manoir de Rochronde, Sarangerel, Orchal, le père Demestre) ; compendiums Palimpseste - Journaux et Lorgol - Journaux : des journaux « Images » avec les portraits, plans et illustrations du livre à montrer aux joueuses (Palimpseste : un par scénario, 31 images, dont la carte de Rochronde avec et sans noms et le manoir de Rochronde en quatre pages à montrer séparément plus la planche légendée pour le MJ ; Lorgol : rangés en dossiers Lorgol, Scénarios et Une symphonie urguemande, avec les princes-marchands, les autorités, les barons du conclave, les personnages du Souffre-jour, les dix-sept blasons et les marqueurs du jeu des barons, puis un journal par scénario, 86 images ; d'après les fichiers haute définition de l'illustrateur) ; compendium Bestiaire et puissances (nouveau dossier) : journaux Bestiaire (9 images) et Les éternels (5 images) du livre 2 ; compendium Lorgol - Scènes : le Brisant au soleil, la tapisserie, le Brisant maritime en trois versions, Notre-Dame des Flots et le plateau du jeu des barons (p. 198), avec ses dix-sept blasons et ses marqueurs en tuiles posés sous le plateau, à déplacer par le MJ
### Corrections d'anomalies
- Réserve collégiale : sans l'image du panier (nombre de jetons différent de 10), les jetons ont la même taille qu'avec le panier
- Compendium Pouvoirs : Projection astrale, « lorsqu'elle annule sa projection » au lieu de « s'anime » (livre p. 60)
- Réserve collégiale : les modifications sont traitées l'une après l'autre par le MJ ; deux dépenses faites au même moment ne s'écrasent plus (un jeton pouvait ne pas être décompté)
- Jets : le paiement des jetons est vérifié au moment du jet ; s'il ne reste plus assez de jetons dans la réserve collégiale (une autre joueuse en a dépensé entre-temps) ou dans la conscience, le jet est annulé avec un message au lieu d'être publié en ne payant qu'une partie ; même vérification pour les relances
- Fenêtre de jet : une seule vérification active ou désactive le bouton « Lancer les dés » ; cocher un atout ou saisir la description d'une complication ne réactive plus le bouton quand on demande plus de jetons de conscience ou de réserve qu'il n'en reste
- Action collégiale : seules les Éminences des joueuses connectées sont attendues (plus le MJ, même s'il a un personnage associé, ni un personnage qui n'est pas une Éminence, ni l'Éminence qui lance) ; les boutons Participer ne s'affichent que pour elles
- Action collégiale : l'animation Dice So Nice du jet principal, jouée quand toutes les réponses sont arrivées, respecte le mode du jet (privé, à l'aveugle, pour soi) au lieu d'être montrée à tout le monde ; même correction pour l'animation des relances, qui comparait le mode du jet aux noms d'avant Foundry V14 et jouait donc toujours en public
- Action collégiale : le MJ vérifie chaque réponse (message principal d'une action collégiale, Éminence attendue et appartenant à la joueuse, jet lié à ce message) ; une réponse arrivée après la clôture ou une seconde réponse est refusée avec un message, seule la mise à jour des succès après une relance reste possible
- Action collégiale : « Autres succès » ne liste que les participantes, sans virgule finale quand la dernière Éminence n'a pas participé ; la ligne n'apparaît plus si personne n'a participé
- Réserve collégiale : une fenêtre fermée ne se rouvre plus à chaque modification de la réserve ; elle est seulement rafraîchie si elle est ouverte (réouverture depuis le menu Pénombre ou la macro)
- Paramètre « Nombre de jetons de la Réserve Collégiale » : nombre entier d'au moins 1 ; en Kit de démo, il est ramené à 10 avec un avertissement affiché au seul MJ (les joueuses recevaient une erreur permanente), et la réserve est ajustée en un seul endroit
- Tchat : un message dont l'utilisateur auteur a été supprimé s'affiche avec l'avatar par défaut au lieu de faire échouer l'affichage du message
- Conscience : toutes les modifications des jetons (dépense, envolée, clic, menu contextuel Ajouter / Perdre, fausse note) passent par le modèle de l'Éminence, qui garde les jetons non perdus en tête et leur nombre égal à la valeur de conscience ; le menu contextuel n'ajoute plus de jeton au-delà du maximum
- Kit - Prétirés : la maîtrise Prisme de la Dentelle affiche son icône (le chemin pointait vers maitrise.png, qui n'existe pas, au lieu de maitrise.webp)
- Macros : glisser une harmonique ou une Éminence déjà présente dans la barre de raccourcis place la macro existante sur la case visée (il ne se passait rien)
- Suivi de combat : glisser un combattant sur un autre le place exactement à cet endroit ; la cible n'était décalée que de 10 points d'initiative et pouvait passer par-dessus un troisième combattant proche
- Relance : un seul code pour la relance payée par la conscience et par la réserve ; la relance par la réserve d'un jet lié ne plante plus si l'Éminence n'existe plus
- Relance : cliquer sur « Relance (conscience) » ou « Relance (réserve) » sans avoir sélectionné de dé affiche un avertissement au lieu de ne rien faire ; aucun jeton n'est dépensé
- Fenêtre de jet : l'infobulle du nombre de jetons n'affiche les lignes « Complication » et « Reste à répartir » que si une complication couvre des jetons (plus de « Complication : -0 ») ; ses textes passent par le fichier de langue
- Fenêtre de jet : sur un écran de petite hauteur, son contenu défile et le bouton « Lancer les dés » reste visible ; le bas de la fenêtre était coupé
- Envolée : si la conscience de l'Éminence n'a aucun jeton dépensé, un jeton de la réserve collégiale est réactivé à la place (livre 1 : « conscience ou collégial »), sauf avec un timbre dissonant ; un message dans le tchat, avec la visibilité du jet, indique où est allé le jeton ou pourquoi aucun ne l'a été, et rappelle que le MJ peut le donner à la main à une autre Éminence (règle précisée par un auteur du jeu : le jeton peut aller sur n'importe quelle feuille). Auparavant, l'envolée était perdue sans avertissement (issue #18)
### Interne
- Échanges avec le MJ : l'édition des factions (création, suppression, noms, niveaux) n'est plus accessible par requête, elle est réservée au MJ ; les requêtes restantes (jeton de la réserve, paiement d'un jet, complication de faction créée en jeu, dégradation d'un atout collégial) vérifient leurs paramètres et refusent une demande invalide sans rien modifier
- Réserve collégiale : les clés des jetons sont réellement vérifiées (option `validateKey` mal orthographiée, donc ignorée), sans la limite de 10 jetons qui aurait supprimé les jetons au-delà
- Interne : les règles des jets (coût en jetons, vérification de la répartition, analyse des dés) sont dans module/regles/jets.mjs, en fonctions pures couvertes par des tests unitaires (`npm test`, sans Foundry)
- Interne : les règles des jetons de conscience sont dans module/regles/conscience.mjs, en fonctions pures testées (dont la règle « jetons non perdus en tête, en nombre égal à la valeur, sans dépasser le maximum » après une suite d'opérations)
- Interne : les règles des jetons de la réserve collégiale (paiement tout ou rien, taille de la réserve) sont dans module/regles/reserve.mjs, en fonctions pures testées
- Interne : code mort retiré (tableaux atouts et maitrises du modèle Éminence, remplacés depuis longtemps par les objets intégrés, et hasAtouts ; création d'un objet « description » sur l'Adversaire) ; le slug des maîtrises n'est plus enregistré, il est calculé à partir du nom
- Interne : les conséquences d'une fausse note et d'une envolée (jeton de conscience, atout collégial) et l'apparence Dice So Nice des dés sont calculées au même endroit pour le jet et la relance
- Traduction : le titre de la fenêtre de jet, le nom des macros de jet, les libellés de difficulté, « Acteur inconnu » et le nombre de succès en infobulle passent par le fichier de langue
- Interne : ESLint signale les variables non définies (règle no-undef) ; les variables globales du navigateur et de Foundry sont déclarées

1.8.4
- Fiche Eminence : refactoring interne de la mise en page (les float sont remplacés par flex et grid dans les blocs Personnage, Harmoniques, Conscience, Timbre et les tableaux), sans changement visuel
- Fiche Eminence : correction lorsque le nom du personnage est sur 2 lignes

1.8.3
- Fenêtre de jet : un nom d'atout trop long est tronqué (nom complet en infobulle) au lieu de déborder sur la ligne suivante
- Fiches Eminence et Adversaire : les barres de défilement (verticale et horizontale) sont plus larges et contrastées pour être repérées sur un petit écran
- Fiche Eminence : suppression de l'espace vide d'environ 300 px sous le contenu (la frise décorative verticale imposait sa hauteur à la fiche)
- Fiche Eminence : refactoring interne de la section Harmoniques (gabarit unique piloté par SYSTEM.HARMONIQUES_FICHE, mise en page en grille), sans changement visuel
- Fiche Eminence : le vide sous « Ton » (bloc Personnage) et sous le dé d'Etincelle (bloc Harmoniques) est réduit de moitié
- Fiche Eminence : lignes des tableaux Pouvoirs, Atouts et Maîtrises magiques resserrées d'environ 20 % (variables @item-row-padding et @item-header-padding)

1.8.2
- Fenêtre de dialogue : gestion de la complication

1.8.1
- Correction du compteur d'envolées/fausses notes lors des relances : les événements spéciaux d'un dé non relancé ne sont plus accumulés à tort à chaque relance

1.8.0
- Objet pouvoir : ajout de l'attribut Citation
- Ajout du compendium des pouvoirs : 127 pouvoirs au total (94 peuples classés dans l'ordre du livre + 5 gamme + 3 ton + 25 clés)
- Prétirés : mise à jour des pouvoirs par rapport aux citations
- Quelques correctifs css
- Optimisations techniques diverses
- Fiche Eminence en mode Edition : les icônes Editer/Supprimer s'affichent horizontalement et non plus verticalement

1.7.2
- Correction des maitrises magiques de Rio Rim et Tetras

1.7.0
- Ajout du journal Ecran qui contient l'image de l'écran et l'image de chacun des 4 volets de l'écran
- Ajout d'une macro qui permet d'afficher l'image de l'Harmonde
- Régénération des packs de scène pour être compatible avec Foundry V14

1.6.2
- Réserve collégiale : l'image avec les 10 jetons est utilisée pour les styles de jeu Standard et Règles avancées si le nombre de jetons est configuré à 10

1.6.1
- Mise à jour de l'url de l'api de release de package

1.6.0
- Compatibilité Foundry V14
- Style de jeu "Standard" ou "Règles avancées" : En mode édition, les attributs Gamme et Ton sont éditable. Un changement de Peuple réinitialise les valeurs par défaut pour ce peuple.
- Eminence en mode Edition et tous les types d'objets : un clic droit sur l'image réinitialise l'image par défaut (selon le type d'objet pour les objets)

1.5.2
- Dernière version compatible V13
- Gestionnaire de groupe au mode Sombre : ajout de la transparence

1.5.1
- Adaptation des couleurs du Gestionnaire de groupe au mode Sombre de Foundry

1.5.0
- Ajout du prétiré Dentelle
- Ajout des compendiums des scénarios Plénitude et Echos mélodiques : adversaires et images
- Ajout des images des tokens des nouveaux adversaires
- Correction du bug limitant les relances de dés à une seule par message. Les relances sont désormais illimitées, chaque relance coûtant un jeton. Possibilité de cumuler les envolés et les fausses notes.
- Ajout du Gestionnaire de groupe : fenêtre MJ affichant les éminences grises des joueuses connectées avec leurs harmoniques et leurs jetons de conscience
- Ajout du glisser-déposer d'une éminence vers la barre de raccourcis pour créer un raccourci vers sa fiche
- Drag and drop d'un acteur dans la hotbar : crée un raccourci qui ouvre la fiche correspondante
- Mise à jour du guide utilisateur par rapport aux relances

1.4.3
- Déplacement des maitrises magiques du compendium Pouvoirs potentiels dans le dossier Kit Demo vers un compendium Maitrises magiques dans le dossier Système
- Ajout des icônes des maitrises magiques

1.4.2
- Dice so Nice: Le système de dés Pénombre avec symboles est activé par défaut.

1.4.1
- Améliorations
  - Eminence : quelques améliorations sur l'alignement sur l'affichage des pouvoirs, atouts etc... 
  - Objets : l'ascenseur vertical apparait uniquement quand c'est nécessaire et meilleurs gestion de la place restante après le texte

1.4.0
- Ajout des dés virtuels Pénombre visibles sous Dice So Nice!
  - Ajout de l'option Activer les dés Pénombre
  - Ajout de l'option Activer les textures des dés Pénombre
- Mise à jour du Guide d'utilisation du système à propos des dés Pénombre
- Ajout de la fiche de l'éminence Tétras dans le compendium 'Kit - Prétirés'
- Ajout de la fiche de l'éminence Geysir dans le compendium 'Kit - Prétirés'
- Ajout de la fiche de l'éminence Phobos dans le compendium 'Kit - Prétirés'
- Ajout de la fiche de l'éminence Rio Rim dans le compendium 'Kit - Prétirés'
- Correction de la fiche de Nuane
- Ajout des fiches de synthèse des maîtrises magiques dans le compendium 'Kit - Pouvoirs potentiels'
- Correction du bug sur l'image des items qui n'est pas sauvegardée

1.3.2
- Configuration par défaut du token d'une éminence : Lié à l'acteur, Disposition Amicale, Vision activée, Mode de vision standard
- CombatTracker : gestion de l'initiative par drag'n'drop
  - Suppression de l'affichage de l'initiative
  - Suppression de boutons de relance de l'initiative
  - Au démarrage du combat, les éminences sont avant les adversaires
- Le Guide d'utilisation Foundry VTT dans les Journaux fait maintenant mention de la gestion du CombatTracker

1.3.1
- Correction du bug rendant le premier atout gratuit pour les autres éminences participant à une action collégiale
- Partie support : intégration du lien vers la vidéo YouTube de présentation du système par Carter
- Au chargement du monde : ajout d'un contrôle qui vérifie la configuration d'une éminence pour un utilisateur

1.3.0
- Bannières personnalisées pour les compendiums du Kit de Demo
- Compendiums : Adversaires non visibles par un joueur de confiance, Macros visibles par un joueur
- Effets magiques multiples autorisés pour un jet d'harmonique

Version complète du système débloquée sur GameOnTabletop : les autres styles de jeu sont débloqués (Standard et Règles avancées)
- Réserve collégiale : possibilité de dépasser 10 pour les styles de jeu Standard et Règles avancées
- Mise à jour du guide d'utilisation Foundry VTT
- Changements de la fiches Eminence
  - Possibilité de sélectionner le peuple : ce qui met à jour automatiquement la Gamme et le Ton
  - Possibilité de sélectionner la Clé
  - Ajout de la partition : 1 case Clé et 4 cases Notes. Possibilité de cocher ces 5 cases.
  - Timbre : Possibilité de cocher Harmonieux, Faux ou Dissonant
  - Peste : Champ éditable

1.2.2
- Ajout d'un compendium Macros avec la macro Réserve collégiale

1.2.1
- Le drop d'harmonique dans barre de raccourcis se fait à partir du dé et non plus du nom de l'harmonique

1.2.0
- Support de Popout. Limitation : la molette de la souris ne marche pas pour les dépenses automatiques de jetons
- Ajout du drop d'harmonique dans la barre de raccourcis

1.1.2
- Ajout prétiré bonus : Nuane (ajout fiche d'acteur dans le compendium + ajout description dans le journal du compendium)
- Correction du peuple de Céliana dans le compendium
- Correction du niveau de maîtrise magique de Noh dans le compendium
- Suppression de l'alternance de fonds pour les atouts dans le prompt de lancer de dés
- Suppression du trop plein de police gothique dans le tchat


1.1.1
- Correction de Fausse note (1 au dé) et Envolée (max au dé) qui était sur le dé merveilleux au lieu du dé harmonique
- Guide d'utilisation Foundry VTT dans les Journaux : clarification et correction de quelques fautes d'orthographe

1.1.0
- Mise à jour des tokens des prétirés (merci Prêtre)
- Amélioration pour permettre l'édition de l'image des acteurs par le module Tokenizer
- Jet collégial et Dice So Nice! : les dés du jet initial sont affichés en même temps que le dernier participant
- Ajout de compléments dans le guide d'utilisation Foundry VTT dans les Journaux
- Mise à jour des Github actions pour un déploiement automatique dans Foundry

1.0.0
- Release officielle de la version "Kit demo" du système
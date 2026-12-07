---
title: "Kitsugi : une application pour apprendre le japonais, recollée à l'or"
date: 2026-12-07T00:00:00Z
lang: fr
art: random
image: /images/kitsugi-accueil.png
duration: 9min
description: Kitsugi réunit révision espacée, kanjis, grammaire, lecture et trente-cinq jeux dans une application personnelle pour apprendre le japonais. Ce qu'elle fait et comment elle est construite.
---

> [English Version](/posts/kitsugi) | **Version Française** | [日本語版](/posts/kitsugi-ja)

Kitsugi est une application que je me suis construite pour apprendre le japonais. Le point de départ tenait en quelques lignes : le guide de grammaire de Tae Kim, des exercices de kanji et de kana, des textes à comprendre, des listes de vocabulaire par niveau, et de quoi récupérer les mots des textes étudiés.

Le nom vient du 金継ぎ (*kintsugi*), la réparation à l'or. On recolle ses connaissances, et les cassures font partie de l'objet. L'interface est en français.

![L'accueil de Kitsugi : les kanjis à réviser, les nouveaux kanjis et les entrées pour étudier](/images/kitsugi-accueil.png)

C'est une application personnelle. Le dépôt est privé et il n'y a pas de version en ligne à essayer.

## Réviser

Le cœur est une révision espacée des kanjis et du vocabulaire, réunie dans une « révision du jour ». Elle suit l'algorithme SM-2. Une nouvelle carte démarre avec un facteur de facilité de 2,5. Une bonne réponse la fait avancer d'un cran : première révision le lendemain, puis six jours plus tard, puis chaque écart vaut le précédent multiplié par le facteur de facilité, sans jamais être plus court que le précédent plus un jour. Le facteur monte avec les réponses faciles et baisse avec les hésitantes, mais jamais sous 1,3. Une mauvaise réponse renvoie la carte au début, avec un écart d'un jour, sans toucher au facteur.

En mode carte, on choisit soi-même la note (oublié, hésité, parfait). Dans les autres modes, elle vient de la réponse. Chaque révision est écrite dans un journal, dans la même transaction que la progression : les « révisés du jour » et l'historique ne comptent donc que de vraies révisions. Un mot qui n'est pas dû ne rapporte rien, même si on le renvoie deux fois : la vérification est atomique côté serveur. Les nouveaux mots sont plafonnés à 20 par jour, pour qu'une longue liste n'enterre pas les révisions du lendemain.

Le vocabulaire se range en 145 listes, du N5 au N1 : par thème, par niveau estimé, tirées de jeux vidéo, et huit listes de phrases de toutes sortes (avis, politesse formelle au travail, proverbes, expressions idiomatiques, langage familier, excuses et refus, téléphone et messages, style écrit soutenu).

![Les listes de vocabulaire : la progression par niveau de N5 à N1, les filtres et les thèmes](/images/kitsugi-vocabulaire.png)

Les mots se révisent de quatre façons : carte à retourner, choix du sens, saisie de la lecture, et écoute. En écoute, le mot est prononcé sans être écrit. La saisie accepte toutes les lectures valides : 日本 se lit にほん ou にっぽん.

Une règle m'a servi partout : le serveur n'envoie la réponse qu'après la question. En mode choix ou saisie, ni la lecture ni le sens ne sont dans la réponse HTTP, et la correction se fait côté serveur.

![Une carte de révision du vocabulaire : un mot à traduire, quatre choix](/images/kitsugi-revision-mots.png)

## Les kanjis

Chaque fiche donne le sens en français et en anglais, les lectures, l'ordre des traits animé, les mots qui emploient le kanji, des phrases d'exemple et une histoire pour retenir, construite avec ses composants.

![La fiche de 時 : le sens, l'ordre des traits, l'histoire avec le soleil et le temple, puis les lectures](/images/kitsugi-kanji.png)

La base contient 13 108 kanjis. Les 2 230 kanjis classés JLPT ont chacun une histoire, en plus des 214 clés. On peut aussi les tracer de mémoire, à partir du sens et de la lecture : chaque trait est corrigé pour son ordre, son sens et sa forme.

La page « Tracer de mémoire » entraîne aussi les kana et les 214 clés. On choisit l'aide dont on bénéficie : aucune, quelques traits, un contour pâle, ou un tracé guidé trait par trait. Un quadrillage léger ou complet est disponible, et chaque trait est corrigé pour son ordre, son sens et sa forme.

![Tracer de mémoire : le sens et les lectures sont donnés, la zone de tracé reste vide](/images/kitsugi-tracer.png)

## Grammaire

La section Grammaire compte 257 leçons en 49 chapitres. Le premier bloc est le guide de Tae Kim, 27 leçons que j'ai seulement remises en forme. Autour, douze cours rédigés pour l'application, découpés en chapitres qui vont de l'idée aux pièges :

- **Kana** : les hiragana de base, les sons à compléter (dakuten, petits kana), les katakana, puis les mots étrangers, les caractères qui se ressemblent et la lecture rapide.
- **Clés** : ce qu'est une clé, les 214 clés de Kangxi en huit leçons, et une révision.
- **Particules** : le rôle d'une particule, puis lieu, temps, moyen et limites, relier, énumérer, questionner, limiter et nuancer, et un dernier chapitre sur les confusions habituelles (は et が, に et で).
- **Verbes** : les groupes et les formes de base, les formes en て et en た, la négation, le potentiel et le passif, le causatif et le causatif-passif, les conditionnels, le volitif et l'impératif.
- **Nombres et dates**, **compteurs**, **lectures des kanjis** (principes, séries phonétiques, changements de son, lectures spéciales), **keigo** (politesse de base, langage honorifique, humble, puis situations réelles), **onomatopées** (sons, états et sensations, manga) et **prononciation** (les mores, l'accent de Tokyo, de la phrase à l'oreille).
- **Structures du JLPT** : les tournures qui tombent à l'examen, en six leçons du N3 au N1 : décisions et changements, probabilité, cause et concession, moment et conditions, nécessité et risque, style écrit soutenu.
- **Kanjis scolaires** : 102 leçons pour les niveaux 1 à 6, générées depuis la base, dix kanjis par leçon.

Chaque leçon a la même forme : une explication courte, des points à retenir, des exemples annotés avec furigana sur chaque kanji, et de petites vérifications placées dans le texte. On peut mettre une leçon en favori et y joindre des notes. Les exercices (plusieurs milliers, de tous types : choix, trou à remplir, réponse tapée en japonais) sont rattachés à une leçon, ce qui permet de la pratiquer seule.

![Une des leçons rédigées : explication, points clés et exemples annotés](/images/kitsugi-lecon.png)

La grammaire utilise la même révision espacée que le reste. Quand une séance d'exercices tire au moins trois exercices d'une même leçon, son score programme la leçon : 80 % ou plus compte comme une réponse parfaite, 60 % comme une hésitation, moins comme un échec. Une leçon terminée depuis un jour et jamais révisée remonte aussi. La liste « à réviser » contient alors des leçons, pas seulement des mots. Les cours et les parties de chaque leçon se replient, et l'application retient ce qu'on a fermé. Une page réunit toutes les notes et toutes les leçons en favori, avec recherche, modification et suppression.

Un objectif quotidien suit le nombre de leçons qu'on veut terminer chaque jour, avec une série et le temps passé. Un panneau « à réviser » liste les leçons dues. Sur la page d'une leçon, on peut la mettre en favori et y écrire des notes.

![La page Notes et favoris : toutes les notes avec leur leçon, modifiables et consultables par recherche](/images/kitsugi-notes.png)

## Entraînement et frappe

Une séance d'entraînement mixte tire dans une même séance des exercices de kanji, de kana et à trous, et se termine par un score. Le même moteur fait tourner les exercices rattachés à une leçon de grammaire ou à une leçon de Genki.

Le jeu de frappe a deux modes, les mots et les phrases. On tape la lecture, en rōmaji ou au clavier japonais, et l'application la convertit en kana au fil de la frappe. Un indice montre la prochaine touche, qu'on peut désactiver. On choisit l'origine des mots : d'abord ses propres mots en révision, ou les listes d'un niveau, de N5 à N1. La vitesse se mesure en frappes justes par minute, d'après les seuls intervalles entre touches, et le serveur refuse tout ce qui dépasse 900 par minute. Une séance rapporte des points et un record personnel, mais aucune révision : taper un mot affiché n'est pas s'en souvenir.

![Le jeu de frappe au niveau N2 : le mot, sa lecture en kana et la prochaine touche à presser](/images/kitsugi-frappe.png)

## Lecture

La section Lecture propose 67 textes courts, du N5 au N1 : récits, sketchs, messages, articles et deux recueils de haïkus classiques de Bashō, Buson, Issa et Shiki. Chacun a des furigana masquables, une traduction phrase par phrase, de l'audio et des questions. On peut aussi coller son propre texte : les mots connus reçoivent leur lecture et leur sens. Quand l'application ne sait pas, elle n'affiche rien, plutôt qu'une lecture inventée.

Les recueils de haïkus ont un poème par ligne, avec le nom du poète et une traduction, et les lectures classiques (蛙 se lit かわず).

![Un texte de niveau N5 avec furigana, boutons d'écoute et traduction à la demande](/images/kitsugi-lecture.png)

![Un recueil de haïkus au niveau N1, avec furigana, audio et traduction](/images/kitsugi-haiku.png)

![Coller un texte : les mots connus sont soulignés et donnent leur lecture et leur sens](/images/kitsugi-coller.png)

## Dictionnaire, phrases et son

Une page de dictionnaire interroge Jisho.org depuis l'application, avec un cache et un délai entre les requêtes pour ne pas surcharger le service. La fiche d'un mot indique les listes et les leçons où il apparaît et montre des phrases d'exemple : d'abord celles rédigées dans les leçons, puis celles écrites pour le mot, puis celles de Tatoeba, chacune avec sa source.

Partout où du japonais s'affiche, un clic sur un kanji ouvre sa fiche dans une petite fenêtre. Les furigana se masquent, et un bouton lit un mot ou une phrase à voix haute avec la voix du navigateur. Le thème est clair ou sombre, et la barre du haut garde onze entrées pour ne pas défiler sur un ordinateur portable.

## Progression

La progression est calculée à partir de l'historique réel, jamais stockée en double : XP, niveaux et 124 succès, d'une première révision à 365 jours d'étude, d'un premier texte sans faute à un cours terminé. Certains sont ludiques, comme réviser avant 8 h ou après 22 h.

L'accueil montre le prochain kanji dû et votre avancement, et la page Succès regroupe les 124 succès par catégorie. Quelques exemples : une première révision, dix textes sans faute, un mois d'étude, un cours terminé.

![La page Succès : niveau, XP et succès par catégorie](/images/kitsugi-succes.png)

## Genki

Les manuels Genki sont pris en charge pour qui les possède : audio, pages et exercices restent sur la machine et ne sont jamais dans le dépôt.

## Trente-cinq jeux

La partie qui a le plus grossi. Aucun jeu ne compte comme une révision : taper un mot affiché n'est pas s'en souvenir. La page Jeux a une recherche, des filtres par famille, une rangée « Reprendre » et des favoris, et chaque jeu a une vignette prise dans le jeu lui-même.

![La page Jeux : recherche, filtres par famille et une carte illustrée par jeu](/images/kitsugi-jeux.png)

**Autour des kanjis.** *Recoller les morceaux* fait glisser des composants qui se soudent seulement dans le bon sens : 日 à gauche de 月 donne 明. *L'atelier à kanjis* applique la même règle à une petite usine, où la soudeuse assemble selon le côté par lequel arrive chaque pièce. Chaque niveau est vérifié par un solveur ou par une solution rejouée dans les tests.

![L'atelier à kanjis : 日 arrive par la gauche, 月 par la droite, et 明 sort de la soudeuse](/images/kitsugi-atelier.png)

**De grandes aventures.** Sept jeux avec sauvegarde, chacun autour d'un genre plutôt que d'une seule mécanique. On se lie à des esprits-mots et on les fait combattre. On tient une ferme de montagne, avec ses saisons, la pêche et une mine. On rallume un bourg thermal en apprenant à qui parler avec quel niveau de politesse. On vend le jour et on descend dans les réserves la nuit. On apprend des mots en photographiant un quartier en 3D, on fait voler une grue de papier dans un vent endormi, ou on voyage de Hakodate à Kagoshima pendant que l'interface passe au japonais, mot après mot, à mesure qu'on sait les employer.

![Une ferme en terrasses au printemps : champs, muret, roue à eau et barre d'outils](/images/kitsugi-ferme.png)

![Le jeu du voyage à Hakodate sous la neige, avec des enseignes en japonais et un habitant qui a une demande](/images/kitsugi-voyage.png)

**Des mondes.** *Le village de la rivière* est une vie de village en vue isométrique, où l'on cultive, pêche et parle aux habitants avec les bons compteurs et le bon niveau de politesse. *Le jardin des blocs* est un monde en 3D à explorer et construire, avec un moteur WebGL2 écrit pour l'occasion. Tout ce qu'on vise a son nom japonais.

![Le village de la rivière au printemps : les maisons de chaume, le champ, les cerisiers et les villageois](/images/kitsugi-village.png)

![Le jardin des blocs : deux échoppes, des torii et des lanternes dans un monde en cubes](/images/kitsugi-blocs.png)

**Le reste.** Un RPG d'action en 3D, une plateforme en pixel art, une gestion de chemin de fer, une formation en dix jours au konbini, une enquête à Edo où la politesse choisie change les réponses, des contes en papier découpé, un karuta des cent poètes, une maquette de Kyoto.

![Kyoto en maquette : les montagnes, les rivières et trente-cinq lieux à toucher](/images/kitsugi-kyoto.png)

![La ligne des vallées : une carte avec rivières et villages où poser des voies](/images/kitsugi-train.png)

Les dessins et les sons sont produits par le code.

## Sous le capot

- **Interface** : Vue 3, Vite, Pinia, CSS natif avec des variables, three.js pour les scènes en 3D.
- **Serveur** : NestJS, Prisma et PostgreSQL.
- **Types partagés** entre les deux, dans un monorepo npm.
- **Tests** : environ 770 tests unitaires côté serveur, 1 100 côté interface, des tests fonctionnels sur une vraie base et des parcours dans un vrai navigateur. Tout est rejoué à chaque envoi.
- **Poids** : chaque page se charge à la demande, ainsi que les moteurs 3D et le graphique de l'accueil. Le code nécessaire pour ouvrir l'application est passé de 602 Ko à 191 Ko.

Les règles des jeux sont du calcul pur, séparé du dessin. C'est ce qui permet de prouver qu'un niveau est faisable sans ouvrir un navigateur. Cela a aussi rendu simple un tour de performances : un jeu en pause ou hors de l'écran cesse de dessiner, une scène 3D libère son contexte graphique quand on la quitte, et le son s'arrête quand l'onglet est caché.

Mon exemple préféré vient du karuta. Les cent poèmes ont été saisis sans fichier de référence. Au karuta, chaque poème a un 決まり字, le plus court début qui le distingue des 99 autres, et la répartition de leurs longueurs est connue : 7, 42, 37, 6, 2 et 6. Un test la recalcule à partir des textes. Il a d'abord échoué, et la cause était une règle de prononciation oubliée : 逢ふ se lit おう. Ce contrôle ne couvre que les débuts des poèmes, mais il les vérifie bien mieux qu'une relecture rapide.

## Sources

- Guide de grammaire de [Tae Kim](https://guidetojapanese.org), CC BY-NC-SA.
- Tracés [KanjiVG](https://kanjivg.tagaini.net) d'Ulrich Apel, CC BY-SA 3.0.
- [KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project) et [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) de l'EDRDG, CC BY-SA.
- Données des kanjis : [kanji-data](https://github.com/davidluzgouveia/kanji-data).
- Phrases d'exemple de [Tatoeba](https://tatoeba.org), CC BY 2.0 FR.
- Les manuels Genki appartiennent à The Japan Times et ne sont pas distribués.

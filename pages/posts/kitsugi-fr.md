---
title: "Kitsugi : une application pour apprendre le japonais, recollée à l'or"
date: 2026-12-07T00:00:00Z
lang: fr
art: random
image: /images/kitsugi-accueil.png
duration: 7min
description: Kitsugi réunit révision espacée, kanjis, grammaire, lecture et trente-cinq jeux dans une application personnelle pour apprendre le japonais. Ce qu'elle fait et comment elle est construite.
---

> [English Version](/posts/kitsugi) | **Version Française** | [日本語版](/posts/kitsugi-ja)

Je voulais une application pour apprendre le japonais, et je l'ai décrite en quelques lignes : le guide de grammaire de Tae Kim, des exercices de kanji et de kana, des textes à comprendre, des listes de vocabulaire par niveau, et de quoi récupérer les mots des textes étudiés. Elle a beaucoup grossi depuis.

Elle s'appelle Kitsugi, du 金継ぎ (*kintsugi*), la réparation à l'or. L'interface prend le nom au sérieux : papier crème, encre bleu nuit, et une fissure sur les cartes qui se recolle en or quand la réponse est bonne.

![L'accueil : le nombre de kanjis qui attendent d'être recollés, et de quoi commencer](/images/kitsugi-accueil.png)

C'est une application personnelle, en français. Le dépôt est privé et il n'y a pas de version en ligne à essayer.

Trois minutes pour faire le tour, sans son :

<video controls muted playsinline preload="metadata" poster="/images/kitsugi-accueil.png" src="/videos/kitsugi-demo.mp4" style="width:100%"></video>

## Réviser

Tout tourne autour de la révision du jour : les kanjis dus, puis les mots dus, programmés par l'algorithme SM-2. Une bonne réponse repousse la carte de plus en plus loin. Une mauvaise la ramène au lendemain. Les nouveaux mots sont plafonnés à 20 par jour, pour qu'une longue liste n'enterre pas les révisions de la semaine suivante.

Les mots se révisent de quatre façons : carte à retourner, choix du sens, saisie de la lecture, et écoute, où le mot est prononcé sans être écrit. La saisie accepte toutes les lectures valides : 日本 se lit にほん ou にっぽん.

![Réviser un mot : écrire sa lecture en hiragana](/images/kitsugi-revision-mots.png)

Une règle m'a servi partout : le serveur n'envoie la réponse qu'après la question. En mode choix ou saisie, ni la lecture ni le sens ne figurent dans la réponse HTTP, et la correction se fait côté serveur.

## Les kanjis

La base contient 13 108 kanjis. Chaque fiche donne le sens, les lectures, l'ordre des traits animé, les mots qui l'emploient et des phrases d'exemple. Les 2 230 kanjis classés JLPT ont aussi une histoire pour retenir, construite avec leurs composants, comme les 214 clés.

![La fiche de 時 : le sens, l'ordre des traits, et l'histoire avec le soleil et le temple](/images/kitsugi-kanji.png)

On peut aussi les tracer de mémoire, à partir du sens et de la lecture. Chaque trait est corrigé pour son ordre, son sens et sa forme. L'aide se règle : aucune, quelques traits, un contour pâle ou un tracé guidé.

![Tracer de mémoire : le sens et les lectures sont donnés, la zone de tracé reste vide](/images/kitsugi-tracer.png)

## Vocabulaire et grammaire

Environ 4 300 mots rangés en 221 listes : par thème, par niveau, tirées de jeux vidéo, par fréquence, plus des listes de phrases (politesse au travail, proverbes, langage familier, téléphone…).

![Les listes de vocabulaire, avec la progression par niveau](/images/kitsugi-vocabulaire.png)

La grammaire compte 257 leçons en 49 chapitres. Il y a le guide de Tae Kim, que j'ai seulement remis en forme, et des cours rédigés pour l'application : kana, clés, particules, verbes, nombres, compteurs, lectures des kanjis, keigo, structures du JLPT, onomatopées et prononciation.

![Une leçon sur は, が et を : explication, tableau et points clés](/images/kitsugi-lecon.png)

Les exercices d'une leçon la programment dans la révision espacée. Une leçon mal réussie revient donc d'elle-même, comme un mot.

## Lire et taper

67 textes courts, du N5 au N1, avec furigana masquables, traduction, audio et questions de compréhension. Parmi eux, des haïkus de Bashō, Buson, Issa et Shiki.

![Un texte de niveau N5, avec ses mots et les questions à côté](/images/kitsugi-lecture.png)

![Des haïkus de Bashō et d'Issa, un par ligne](/images/kitsugi-haiku.png)

On peut coller son propre texte : les mots connus reçoivent leur lecture et leur sens. Quand l'application ne sait pas, elle n'affiche rien, plutôt qu'une lecture inventée.

![Un texte collé : les mots reconnus sont soulignés](/images/kitsugi-coller.png)

Le jeu de frappe demande de taper la lecture d'un mot ou d'une phrase, en rōmaji ou au clavier japonais. La vitesse se calcule sur les intervalles entre les touches. Il rapporte des points, mais aucune révision : taper un mot affiché n'est pas s'en souvenir.

![Le jeu de frappe au niveau N2, avec la prochaine touche en indice](/images/kitsugi-frappe.png)

## Trente-cinq jeux

C'est la partie qui a le plus débordé. La page des jeux a une recherche, des familles et des favoris.

![La page Jeux](/images/kitsugi-jeux.png)

Certains travaillent les kanjis. Dans *Recoller les morceaux*, des composants glissent et ne se soudent que dans le bon sens : 日 à gauche de 月 donne 明. *L'atelier à kanjis* applique la même règle à une petite usine.

![L'atelier à kanjis : 日 arrive par la gauche, 月 par la droite, 明 sort de la soudeuse](/images/kitsugi-atelier.png)

D'autres sont de vraies parties qui se sauvegardent : une ferme de montagne avec ses saisons, un voyage de Hakodate à Kagoshima où l'interface passe au japonais mot après mot, un village où le niveau de politesse choisi compte, un monde de blocs en 3D.

![La ferme en terrasses au printemps](/images/kitsugi-ferme.png)

![Le voyage, à Hakodate sous la neige](/images/kitsugi-voyage.png)

![Le village de la rivière](/images/kitsugi-village.png)

![Le jardin des blocs](/images/kitsugi-blocs.png)

![Kyoto en maquette](/images/kitsugi-kyoto.png)

![La ligne des vallées, un jeu de chemin de fer](/images/kitsugi-train.png)

Les dessins et les sons sont produits par le code.

## La progression

XP, niveaux et 124 succès sont recalculés depuis l'historique réel et jamais stockés en double. On ne peut donc pas avoir un compteur qui raconte autre chose que les révisions faites.

![La page des succès](/images/kitsugi-succes.png)

Pour qui possède les manuels Genki, l'application accompagne aussi leurs leçons. Les fichiers restent sur la machine et ne sont jamais dans le dépôt.

## Sous le capot

- **Interface** : Vue 3, Vite, Pinia, CSS natif avec des variables, three.js pour la 3D.
- **Serveur** : NestJS, Prisma, PostgreSQL, et des types partagés dans un monorepo npm.
- **Tests** : 784 tests unitaires côté serveur, 1 258 côté interface, des tests fonctionnels sur une vraie base et des parcours dans un navigateur.

Après la refonte visuelle, j'ai mesuré chaque écran sur un téléphone simulé et lent. Deux surprises. Une police japonaise de 1,4 Mo se téléchargeait sur toutes les pages, même sans un seul kanji : la page de connexion mettait 8 secondes à s'afficher, contre 1,2 après correction. Et la liste des kanjis dessinait ses 13 108 cases d'un coup : 24 secondes. Elle en montre 500, avec un bouton pour la suite, et s'affiche en 2 secondes.

Les règles des jeux sont du calcul pur, séparé du dessin. On peut ainsi prouver qu'un niveau est faisable sans ouvrir un navigateur.

Mon exemple préféré vient du karuta. J'avais saisi les cent poèmes sans fichier de référence. Au karuta, chaque poème a un 決まり字, le plus court début qui le distingue des 99 autres, et la répartition de leurs longueurs est connue : 7, 42, 37, 6, 2 et 6. Un test la recalcule à partir des textes. Il a d'abord échoué, à cause d'une règle de prononciation oubliée : 逢ふ se lit おう. Ce contrôle ne couvre que les débuts des poèmes, mais il les vérifie bien mieux qu'une relecture rapide.

## Sources

- Guide de grammaire de [Tae Kim](https://guidetojapanese.org), CC BY-NC-SA.
- Tracés [KanjiVG](https://kanjivg.tagaini.net) d'Ulrich Apel, CC BY-SA 3.0.
- [KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project) et [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) de l'EDRDG, CC BY-SA.
- Données des kanjis : [kanji-data](https://github.com/davidluzgouveia/kanji-data).
- Phrases d'exemple de [Tatoeba](https://tatoeba.org), CC BY 2.0 FR.
- Les manuels Genki appartiennent à The Japan Times et ne sont pas distribués.

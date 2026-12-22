## Brief de design - BLF Lab's, tour 3 (mascotte)

**Résumé** : BLF Lab's est le studio de développement indépendant d'Adam Beloucif (micro-entreprise, Île-de-France) : sites, applications mobiles et web, jeux (dont La Taverne). Il remet au client le code, le nom de domaine et les accès.
**Audience** : un mélange équilibré de TPE et PME franciliennes, de startups et porteurs d'apps, et de joueurs.
**Demande d'Adam** : une mascotte. Sa référence est Pépin (Helio) : un personnage neuf, une tête simple et pleine, un regard de côté, un clin d'œil, lisible en icône d'app.
**Caractère** : malicieux et enthousiaste. La tension fiable et ludique reste portée par une construction nette (aplats, deux couleurs) au service d'un personnage espiègle.
**Trois registres** : 1, l'erlenmeyer devenu personnage (Erlen) ; 2, un animal inattendu pour un studio de dev (Biquette, une chèvre) ; 3, une créature inventée, née au labo (Démo, petit démon en forme de dé).
**Bannis** : bulles, fumée, molécules, liquide qui déborde, blouse et lunettes de savant fou, chevrons de code ; chat, renard, hibou, poulpe, pieuvre.
**Doit fonctionner sur** : icône d'app, favicon, avatar social, en-tête du site, facture, écran titre de jeu, autocollant.
**Contraintes** : aplats construits en chemins ; lisible à 32 px ; violet #7a2fa3 en accent ; logotype « BLF Lab's » en Barlow Condensed 800 vectorisée (police du site, licence OFL qui permet l'usage en logo), apostrophe violette.
**Décideur** : Adam Beloucif.

### Test de familiarité
- **Bibliothèque du skill** : 54 mascottes passées en revue. Écartés car déjà pris par une marque tech :
  - singe (Mailchimp Freddie, Sagui, Apache CloudStack) ;
  - panda (Panda, BigPanda) ;
  - hibou (ESDoc, Nightwatch) ;
  - chats (Octocat, Tomcat) ;
  - chiens (Pug, Puppy Linux, le doberman de Snyk) ;
  - pieuvres (Octocat, Argo, Testing Library, React Styleguidist) ;
  - gopher (Go), manchot (Tux), canard (DuckDuckGo) ;
  - dinosaures (Deno, Docusaurus) ;
  - alligator, mouton, dragon, morse, gnou, sanglier, yéti, fourmis, souris, oiseau de Bower ;
  - les têtes de robot et les visages carrés (Android, Bitrise, Nodebots, Sameroom, Geekbot, Discord).
- **Hors bibliothèque, de mémoire** :
  - baleine Docker, crabe Ferris (Rust), éléphants (PHP, PostgreSQL, Hadoop), dauphin MySQL, chameau Perl ;
  - Duo (Duolingo), Firefox, tanuki GitLab, hérisson PostHog ;
  - lamas, capybara, axolotl et raton laveur, devenus des mascottes de mode chez les devs ;
  - Clyde (Discord), Slack.
- **Écarté pendant le tour** : un furet masqué, dessiné en première version, qui se lisait panda ou raton laveur. Il a été remplacé par la chèvre.
- **Mascottes de labo clip-art** écartées : fiole bouillonnante, savant fou en blouse, atome souriant, molécule.
- **Proximités restantes signalées** : Démo, tête carrée à visage, reste dans la famille des personnages carrés (Discord, Sameroom), mais la queue de diable et le croc l'en éloignent. Erlen et Biquette ne ressemblent à aucune mascotte connue de moi.
- Je n'ai pas comparé à Pépin lui-même, dont je n'ai pas le fichier : Adam doit vérifier qu'aucune piste ne lui ressemble trop.
- Une recherche d'antériorité professionnelle reste nécessaire avant tout dépôt.

### À reprendre au kit
- Les visages sont des formes blanches posées sur l'aplat noir. Ils devront devenir de vrais trous pour que la version une couleur garde le visage.
- Les clins d'œil et sourires sont dessinés en traits, à convertir en contours.
- PRODUCT.md et DESIGN.md devront être mis à jour si une mascotte est retenue.

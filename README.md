# YouTube pour iDrive

Client non officiel pour BMW iDrive 7. **Work in progress.**

Base de depart : [RideTube de JustAnotherPU](https://github.com/JustAnotherPU/ridetube),
revision `cad4a9b` (RideTube 0.7.1, service 0.5.12). Son application, son
service et son decodeur sont distribues sous GPL-3.0-or-later ; les autres
licences et credits sont dans [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES).

La lecture video est reservee au stationnement, sauf si le reglage upstream
"Video while driving" est active a l'arret (voitures codees pour la video en
mouvement, passagers uniquement). Une vitesse inconnue bloque l'image sur le
MGU. Le service upstream conserve son identifiant technique `jap-ridetube-d`
pour compatibilite ; seul l'identifiant de l'app qu'il
reconnait (`APP_ID` dans `ytd.js`) est adapte a `oussem_youtube`. Le paquet
`store/jap-ridetube-d` est la release upstream 0.5.12 avec ce correctif et les
textes visibles renommes en YouTube (sha256 recalcules dans `component.json`).

Dans le Store, utiliser la source `Oussemf/idrive-apps` sur `main` :
l'application est construite sur le MGU avec son SDK local. Le catalogue
des releases correspond encore a l'ancienne application. Le service peut
necessiter la source `JustAnotherPU/mgu-apps` pour `jap-node22`.

# redirect-clash-of-myths

Ce dépôt ne contient pas de site. Il sert uniquement à rediriger l'ancien domaine
**clash-of-myths.com** vers le site officiel **https://clashofmyths.com**.

## Pourquoi il existe

`clash-of-myths.com` était l'ancienne adresse du projet, hébergée chez Webador.
Elle est encore citée par des liens extérieurs, dont une page Facebook suivie par
plus de 5 000 personnes. Sans redirection, ces visiteurs tombent sur une erreur.

## Comment ça marche

GitHub Pages n'attribue pas d'adresse IP par site : tous partagent les mêmes
quatre adresses (185.199.108.153 à 185.199.111.153). C'est le fichier **CNAME**
présent ici qui indique à GitHub quel domaine ce dépôt doit servir.

Le fichier `index.html` renvoie ensuite le visiteur vers le nouveau domaine, par
trois moyens successifs pour qu'aucun cas ne passe à travers : une balise
`meta refresh`, un lien cliquable visible, et un `location.replace` en JavaScript.
La balise `canonical` indique à Google que l'adresse de référence est le nouveau
domaine, afin qu'il ne mette pas les deux en concurrence.

## Configuration

| | |
|---|---|
| Domaine servi | `www.clash-of-myths.com` (contenu du fichier `CNAME`) |
| Destination | `https://clashofmyths.com/` |
| GitHub Pages | branche `main`, dossier `/` (root) |

Le domaine sans `www` est redirigé vers le `www` par Webador. Le jour où
l'enregistrement `A` de `clash-of-myths.com` pointera vers les quatre adresses de
GitHub, il faudra remplacer le contenu du fichier `CNAME` par `clash-of-myths.com`
(sans `www`) — mais **pas avant**, sinon les deux redirections se renvoient la
balle et le navigateur affiche « trop de redirections ».

## À surveiller

Le domaine `clash-of-myths.com` **expire le 21 octobre 2026**. S'il n'est pas
renouvelé, cette redirection cesse de fonctionner et le domaine redevient
disponible à l'achat.

---

Réalisé par [Impact-NVA](https://impact-nva.fr) pour Wreck Heaven Prod.

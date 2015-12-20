# Pourquoi un système de balisage ?

Le site Ishimaru Design a toujours été bilingue, et ce dès sa première version, à l'époque où j'en étais encore aux pages statiques mises en ligne avec le module HTML de ForumActif.
Depuis ce temps, beaucoup de choses ont changé, puisque le site a depuis déménagé sur un hébergement FTP un an plus tard et j'ai appris le langage PHP, dans lequel je continue à apprendre de nouvelles choses, que ce soit en lisant des tutoriels ou en modifiant des forums et CMS.
Dans mes débuts en PHP, je n'utilisais pas de fichiers de langue et j'utilisais une table par langue pour chaque module, ce qui faisait des fichiers plus volumineux.  Puis je me suis mise à migrer tous mes textes en dur vers un fichier séparé que je chargeais au début des pages.  Quant aux tables, je ne voulais plus les multiplier, et je trouvais que même encore là, utiliser un champ par langue n'était pas assez souple.

D'où l'idée de ce système de balisage pour faire en sorte de réunir toutes les langues dans un seul champ, pour chaque donnée à stocker.  Pour cela, il m'a fallu trouver des caractères qu'il était peu probable qu'un membre les utilise dans les contextes donnés. Ainsi, j'ai choisi d'utiliser les crochets ([]), les accolades ({}), les pipes (|) et les codes de nouvelles lignes (\n) pour arriver à mes fins. Ensuite, j'ai créé une librairie de fonctions afin de prélever la partie à afficher selon la langue et de convertir en code HTML, au moment de l'affichage.

J'ai donc créé ce guide afin de montrer le fonctionnement de ce système qui est surtout utilisé par les administrateurs et les modérateurs.

## Textes courts (titres, descriptions courtes, etc.)

Pour les données utilisant les champs unilignes. La syntaxe est donc plutôt simple :

```
{fr|Exemple de titre}||{en|Sample title}
```

Certaines exceptions, comme la description du site, utilisent un champ multiligne.  Dans ce cas, la syntaxe est comme ceci :

```
{fr|Description du site}
{en|Site description}
```

## Textes longs comportant ou non du BBCode

Ces textes risquant d'utiliser des retours chariot, c'est cette fois-ci un double saut de ligne qui sert de séparateur entre les langues.

```
{fr|Ceci est un exemple de description longue}

{en|This is a sample long description}
```

## Cas particulier : Liens sociaux

Situé dans la configuration générale, les liens sociaux se présentent comme une liste de liens, qui portent chacun une information : l'URL du lien, l'URL de l'image et le nom du réseau social qui sera affiché dans l'alternative textuelle de l'image.

```
[fr|{http://facebook.com/MaPage|styles/facebook.png|Facebook}
{http://twitter.com/MonFil|styles/twitter.png|Twitter}]

[en|{http://facebook.com/MyPage|styles/facebook.png|Facebook}
{http://twitter.com/MyTimeline|styles/twitter.png|Twitter}]
```

## Cas particulier : Les forums de news

Aussi simple que les textes courts, pour assigner un forum de news à sa langue :

```
{fr|100}||{en|101}
```

Le chiffre étant l'ID du forum.

## Cas particulier : Les liens du footer (Liens du site et Partenaires)

C'est la structure la plus complexe puisqu'il s'agit d'ensemble de plusieurs listes de liens, dont on doit avoir un maximum de souplesse pour organiser et répartir les liens. Le nombre de sauts de ligne consécutifs devient donc d'une importance capitale.  Trois sauts de ligne sépare chaque langue, deux sauts de ligne sépare chaque liste, et un saut de ligne sépare chaque lien.

```
[fr]{resources.php|Ressources}
{tutorials.php|Tutoriels}
{http://github.com|GitHub}

{http://fluxbb.fr|FluxBB Fr}
{http://validator.w3.org|Validation HTML}


[en]{resources.php|Resources}
{tutorials.php|Tutorials}
{http://github.com|GitHub}

{http://fluxbb.org|FluxBB}
{http://validator.w3.org|HTML validator}
```

Ce qui donne au final pour chacun deux listes de liens, l'une avec trois liens et l'autre avec deux liens.

# Conclusion

Ce système semble complexe pour un non-habitué, mais une fois que l'on se fait la main et que l'on s'habitue à la syntaxe, cela devient assez simple à utiliser, puisque le système rappelle un peu les codes Wiki et le Markdown.
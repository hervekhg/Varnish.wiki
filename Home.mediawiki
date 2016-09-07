= Welcome to the Varnish wiki! =

![](http://wiki.tuxunix.com/images/c/c4/VarnishInfo.jpg])


[image:http://wiki.tuxunix.com/images/c/c4/VarnishInfo.jpg]
=== Source ===
https://www.varnish-cache.org

http://ayeba.fr/2011/07/comprendre-et-configurer-un-cache-varnish/

http://wiki.tuxunix.com/index.php/Introduction_Varnish

=== Utilisation ===
Varnish est :
* Un système de cache permettant de soulager un serveur d’applications générant des contenus dynamiques ;
* Un point d’entrée unique de l’application, permettant d’ajouter une couche d’abstraction supplémentaire entre Internet et le serveur cible, et donc, avec une configuration adéquate, de renforcer la sécurité de l’architecture ;
* Un outil de répartition de charge : Varnish intègre une fonction de répartition de charge qui peut être intéressante si l’on dispose de plusieurs machines et que le choix d’un mécanisme de répartition n’a pas été réalisé.

=== Fonctionnement ===
Les principaux paramètres sur lesquels il est possible de jouer au démarrage du service sont les suivants :
* le type de mécanisme de cache : Varnish peut utiliser un cache mémoire ou un cache fichier ;
* la taille de cache allouée : il y a là un petit calcul à faire par rapport à la taille du contenu que l’on souhaite mettre en cache. On exclut généralement les ressources statiques car le serveur Web derrière est assez performant pour les servir seul ;
* une IP et un port d’administration : permet à l’administrateur de passer des commandes d’administration sans arrêter le service ;
* une IP et un port d’écoute : le point d’entrée de l’application.

Toute la configuration se fait ensuite dans un fichier, dans un langage propriétaire spécifique à Varnish et permet d’agir sur le cycle de vie d’une requête, chaque étape de ce cycle de vie disposant d’une fonction correspondante permettant d’affiner le comportement de Varnish. Ces intercepteurs évènementiels sont les suivants :
* '''vcl_recv''' : première étape d’une requête entrante, permet notamment de décider si le contenu doit être servi ou pas, et si oui comment (permet par exemple de forcer le cache ou de ne surtout pas cacher tel type de contenu).
* '''vcl_fetch''': quand une requête entrante sollicite un contenu qui n’est pas dans le cache, Varnish la passe au serveur cible, et cet intercepteur évènementiel permet de définir le comportement à appliquer au retour de ce contenu (permet par exemple de définir en fonction de certains éléments comme des cookies si on veut cacher ou pas le contenu).
* '''vcl_pass''' : cas où l’on renvoie la réponse au client sans passer par la vérification ni la mise en cache
* '''vcl_hit''' : étape intermédiaire où l’on vient de trouver le contenu demandé dans le cache
* '''vcl_miss''' : étape intermédiaire où l’on ne trouve pas le contenu demandé dans le cache
* '''vcl_deliver''' : étape intermédiaire où l’on va renvoyer côté client le contenu remonté du cache
* '''vcl_error''' : étape intermédiaire où une erreur est survenue

== Installation Varnish 4.0 (for RHEL 7) ==
<pre> 
yum install epel-release
rpm --nosignature -i https://repo.varnish-cache.org/redhat/varnish-4.0.el6.rpm
yum install varnish 
</pre>

== Exemple de configuration simple : /etc/varnish/default.vcl ==
* '''Configuration par défaut'''
<pre>
backend www {
.host = "127.0.0.1";
.port = "8001";
}

sub vcl_recv {
return(lookup);
}

sub vcl_fetch {
return(deliver);
}
</pre>
* '''Changer l'adresse du serveur applicatif qui héberge le site web'''
<pre>
backend default {
    .host = "www.varnish-cache.org";
    .port = "80";
}
</pre>
== Commande d'administration Varnish ==
{|class="datatable" width="100%"
!Commande!!Description
|-
|service varnish start|| Demarrage de Varnish
|-
|service varnish stop|| Arrêt de varnish
|-
|service varnish reload|| Rechargement de varnish
|-
|service varnish status|| Statut de varnish
|-
|VarnishTop|| Outils qui permet d'afficher des statistiques, représentant les évènements de trace les plus récurrents par ordre d'importance
|-
|VarnishStat|| Statistique sur le nombre de requêtes, le nombre de requêtes envoyées depuis le cache, le nombre de requêtes envoyées au backend, etc...
|-
|VarnishLog|| Accès aux logs détaillé de Varnish.
|-
|VarnishHist|| Affiche un histogramme temps réel (en secondes) qui indique le temps mis par Varnish pour desservir le contenu, qu'il provienne du cache ou non.
|-
|varnishlog -w /var/log/varnish.log|| Redirige les logs vers un fichier
|-
|varnishlog -r /var/log/varnish.log -c -m 'RxURL:^/$'|| Affiche les logs des requêtes uniquement
|-
|varnishlog -c -m TxStatus:503|| Afficher les erreurs 503
|}
# 2015-11-05

Unser eine Server wird bei kimsufi gehostet. Tristan weiß nicht warum, aber der Server liegt im kanadischen Datenzentrum. Die hatten in den letzten Tagen Probleme und hier ist die Fehlermeldung: 
http://mj.ovh.com/nl2/4umv/xi.html?a=1yGAmGaoIx&b=091de532&c=4umv&d=b1b786c7&e=3a355948

Bonjour,

Ce Lundi 2 novembre, le Datacentre de BHS a subi un nouveau problème de réseau impactant l'ensemble des clients du Datacentre BHS. Comme il y a 5 mois, il s'agit de la coupure de nos 3 paires de fibres optiques entre Beauharnois et Montréal, sur le chemin Nord.

Il y a 2 ans, nous avons lancé les travaux pour créer la redondance sur ces 103 km par la boucle Sud, mais ces travaux ont pris beaucoup de retard : 24 mois au lieu des 12 mois prévus. Ils se sont terminés seulement cette semaine et, dans l'urgence de la panne, nous avons forcé la mise en production de cette nouvelle fibre optique Sud ce qui a réduit la durée de la panne de de 10h51 à 4h55 pour le réseau public.

Désormais le Datacentre est connecté en totale redondance par la boucle Nord et par la boucle Sud. Nous avons 5 directions : 2 vers New York, 1 vers Chicago et 2 vers Montréal.

Nous continuons les travaux pour améliorer la 2e route vers New York où il ne reste plus qu'à souder la fibre optique sur la frontière Canada/USA, 3 ans après le démarrage du projet. Puis nous continuons les négociations pour connecter Toronto à Détroit, MI.

Voici à quoi ressemble notre réseau connectant BHS et voici roadmap sur les 18 mois à venir.

Aujourd'hui nous avons en propre (les fibres noires et notre réseau DWDM) :
- 4x10 Gbps entre BHS et Montréal via la boucle Nord
- 4x10 Gbps entre BHS et Montréal via la boucle Sud
- 6x100 Gbps vers New York/Newark via la boucle Sud
Et nous avons en location :
- 10x10 Gbps vers Chicago via la boucle Sud
- 20x10 Gbps vers Newark via la boucle Nord
- 4x10 Gbps vers Londres (par le Canada) via la boucle Sud
- 4x10 Gbps vers Paris (par les USA) via la boucle Nord

Sous 3-4 semaines, nous allons terminer la 2e route (en rouge) en propre vers New York/Newark et nous allons activer le failover optique de 6x100 Gbps à travers les 2 chemins BHS/NYC-NWK. Ceci nous permettra de mettre fin à la location de 20x10 Gbps vers Newark.

Nous allons augmenter la capacité Montréal/Chicago à 2x100 Gbps/4x100 Gbps en attendant de terminer la route (en bleu) en propre de BHS vers Chicago par Toronto/Détroit. Nous n'avons pas encore d'ETA sachant qu'il nous manque 800km entre Toronto et Détroit,MI et que nous avons déjà BHS vers Toronto, et Detroit, MI vers Chicago, IL. 
	
 
	
	
 
	

En parallèle, nous travaillons sur le réseau aux USA entre New York/Newark (NY) et Chicago (IL) + Ashburn (VA) Ce nouveau réseau USA prévu pour Q2 2016 sera déployé en propre et nous permettra de faire la redondance de BHS vers Chicago par Toronto mais aussi de construire un Datacentre aux USA.
	
	

Nous sommes sincèrement désolés pour cette nouvelle panne de BHS. Nous avons sous-estimé le temps et la complexité des projets de construction de réseaux en fibre optique au Canada et du coup nous avons pris un retard non-raisonnable dans la sécurisation de chaque kilomètre connectant le Datacentre BHS. Même si aujourd'hui, ça y est c'est fait, nous sommes 100 % redondés, nous sommes vraiment tristes de l'annoncer dans ce genre de circonstances.

Sous 10 jours, nous vous préciserons la procédure d'indemnisation conforme à nos SLA pour le mois de novembre.

Les heures exactes :
- coupure à 11h53 GMT-5 (17h53 GMT+1)
- à partir de 16h48 GMT-5 (22h48 GMT+1), le trafic depuis le datacentre de BHS vers l'extérieur est revenu à la normale grâce à la fibre optique par le Sud
- en revanche, les liens entre BHS et les autres centres de données d'OVH et le VAC (Anti-DDoS) ont, eux, été impactés jusqu'à la réparation complète de la fibre par le Nord. Et le trafic a pu reprendre à 22h44 GMT-5 (04h44 GMT+1).

Amicalement,
Octave 
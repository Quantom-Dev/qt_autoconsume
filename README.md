Auto Consume - ESX Legacy & ox_inventory
Salut à tous! Après des heures de galère à oublier de manger/boire sur le serveur et mourir bêtement, j'ai développé cette petite ressource qui vous sauvera la vie (littéralement).
Qu'est-ce que c'est?
Auto Consume est un script FiveM qui utilise automatiquement la nourriture et les boissons de l'inventaire du joueur quand sa faim ou sa soif atteint un niveau critique. Plus besoin de paniquer quand t'es en plein braquage et que ton perso commence à crever de soif! 😂
Ça fonctionne avec:

ESX Legacy
ox_inventory
esx_status

Installation

Téléchargez ou clonez ce repo
Mettez le dossier qt_autoconsume dans votre dossier resources
Ajoutez ensure qt_autoconsume à votre server.cfg (assurez-vous de le mettre APRÈS ox_inventory et ox_lib)
Redémarrez votre serveur ou utilisez refresh suivi de start qt_autoconsume

Et voilà! Profitez de votre nouvelle vie où vous n'aurez plus à vous soucier de mourir de faim au milieu d'un RP important.
Configuration
J'ai essayé de rendre tout paramétrable dans le fichier config.lua:

Changez les seuils de faim/soif qui déclenchent la consommation auto
Ajustez l'intervalle de vérification
Modifiez la liste des aliments et boissons qui peuvent être utilisés
Personnalisez les messages de notification

N'hésitez pas à modifier les items dans les listes selon ce que vous avez sur votre serveur! Par défaut, j'ai mis les trucs classiques mais c'est à vous de l'adapter.
luaConfig.FoodItems = {
    "bread",
    "sandwich",
    "hamburger",
    -- Ajoutez vos propres items ici
}
Notes et conseils

Le script privilégie le premier item trouvé dans la liste, donc mettez les aliments/boissons dans l'ordre de priorité que vous souhaitez
Si vous n'aimez pas les notifs, vous pouvez les désactiver avec Config.EnableNotifications = false
Pour les devs: j'ai essayé de tout commenter dans le config pour que vous puissiez facilement comprendre et modifier

Problèmes connus
Si vous avez des soucis avec le script:

Vérifiez que vos items ont exactement les mêmes noms que dans votre ox_inventory
Confirmez que esx_status fonctionne correctement (c'est lui qui gère les niveaux de faim/soif)
Si vous avez un inventaire personnalisé, des ajustements peuvent être nécessaires

Voilà!
J'espère que ce script vous sera utile! J'en avais marre de crever de faim/soif pendant des sessions RP importantes, alors j'ai fait ce petit truc pour me faciliter la vie.
Si vous avez des suggestions ou des améliorations à proposer, n'hésitez pas! Je ne prétends pas être un dev parfait mais je fais de mon mieux pour aider la communauté.
Bon jeu à tous et à toutes! 🎮

PS: Si vous aimez mon travail, un petit merci dans le chat Discord fait toujours plaisir!

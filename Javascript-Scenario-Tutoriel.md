# Tutoriel de création des scenarii Javascript

## I) Fonctions Obligatoires:

* `function inputButton(idPylon, idButton)`

Cette fonction est appellée à chaque fois qu'un bouton d'un des pylones est appuyé. Elle prends en entrée, l'ID du Pylone ainsi que id du bouton (pour le moment sa couleur).

* `function tick(nbTick)`

Cette fonction est appellée toutes les secondes. Elle peut servir par exemple a décompter du temps, retirer des points à une équipe régulièrement etc... Elle prends en entrée un entier nbTick qui correspond au nombre de ticks écoulés depuis le début de la partie. Utiliser ce paramètre ainsi que l'opérateur "%" - reste de la divison euclidienne - afin de calculer des durées.

* `function checkVictory()`

Cette fonction est appellée toutes les secondes. Elle doit retourner un boolean. Tant que le boolean est à false, le scenario continue, si le boolean est à true, le scenario s'arrête.


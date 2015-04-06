Élaboration et listing des différentes structures et méthodes du projet : Dorian, Romain et Guillaume
- Structure Coordonnee  ===> Une case
- Structure Sommet      ===> Un sommet contient une case,  un prédécesseur et au max 4 successeurs
- Structure Element     ===> Contient un sommet et l'adresse de l'élément suivant 
- Structure File        ===> L'adresse de la tête et de la queue de file (ce sont des éléments)
- Structure Labyrinthe  ===> Structure pivot du projet : - contient la matrice (le labyrinthe)
                                                         - la case (coordonnee) de départ et d'arrivée
                                                         - le graphe construit a partir du labyrinthe
                                                         - le nbre de ligne et de col du labyrinthe

Méthodes liées aux files :
- initialiseFile
- ajouteSommetDansFile
- retireElementFile
- isFileVide

Méthodes liées aux graphes :
- parcoursGrapheEnLargeur  ===> Fonction pivot de notre projet
- degreExt ===> Voir poly de cours
- iSuccesseur ===> Voir poly de cours
- sommetsEquals ==> Pour savoir quand on a atteint l'arrivée
- ajouteSommetDansMarque
- sommetPresentDansMarque

Méthodes de conversions de la matrice en graphe 
- matriceToGraphe 
- sucesseurs ==> Pour Remplir les successeurs du sommet

Implémentation des méthodes liées aux Files et au Graphe : Guillaume 
                                                   + relecture et correction : Romain

Implémentation des méthodes liées à la conversion d'une matrice en graphe : Romain

Implémentation et modification du code donné par le prof pour nos besoins : Guillaume

Implémentation des méthodes d'affichages : Dorian ?!

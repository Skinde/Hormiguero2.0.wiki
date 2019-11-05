* SFML (a diferencia de pygames) funciona de una manera en la que primero hay que crear una figura y luego la puedes dibujar

1. Creas la figura con:

        sf::RectangleShape FIGURA(sf::Vector2f(tamano_x.f, tamano_y.f));

> siendo `Vector2f()` necesaria para sfml para crear vectores 

2. luego de esto puedes dibujar la figura en la pantalla con 

        window.draw(**FIGURA**);

como notaran es muy estresante tener que dibujar cada figura a cada rato por lo que cree la clase "funciones_de_miguel"
esta tiene un array con todas las **FIGURAS**


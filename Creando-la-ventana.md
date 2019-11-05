* SFML utiliza `sf::` para acceder a sus funciones como iostream utiliza `std::`

* Para crear la "ventana" con SFML se utliza

    `sf::RenderWindow Ventana(sf::VideoMode(800, 600), "My window");`

> RenderWindow es un  tipo de SFML

> VideoMode es otra de esas funciones que no se que hacen pero SFML parece necesitarlas

Luego de eso entramos al loop principal. En este, tenemos que verificar en cada momento si el usuario a cerrado la ventana



        while (Ventana.isOpen())
        {
        sf::Event event;
        while (Ventana.pollEvent(event))
        {
            
            if (event.type == sf::Event::Closed)
                Ventana.close();
         }


> Como podemos observar SFML tiene un bool (boleano) que verifica si la ventana esta cerrada o abierta y esto se cambia atravez de el metodo Ventana.close() y se lee con Ventana.isOpen() ademas SFML tiene un objeto del tipo evento que es alertado por el cpu en caso de que la ventana se hubiera cerrado
 
Por ultimo hay que dibujar la pantalla y limpiarla cada vez que el programa recorre el bucle

    window.clear(sf::Color::Black);
    Ventana.display();

> Basicamente llena la pantalla entera del color negro

[siguiente ->](https://github.com/Skinde/Hormiguero2.0/wiki/Entendiendo-SFML)

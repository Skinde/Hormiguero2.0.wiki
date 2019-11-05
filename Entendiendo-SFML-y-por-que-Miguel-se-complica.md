* SFML (a diferencia de pygames) funciona de una manera en la que primero hay que crear una figura y luego la puedes dibujar

1. Creas la figura con:

        sf::RectangleShape FIGURA;

> RectangleShape es un tipo de SFML

2. luego de esto puedes dibujar la figura en la pantalla con 

        Ventana.draw(FIGURA);

como notaran es muy estresante tener que dibujar cada figura a cada rato por lo que cree **la clase "funciones_de_miguel"** (que alguien le cambio el nombre a mundo y no se por que por que no tiene nada que ver) esta simplemente **maneja un vector con todas las FIGURAS que quieres dibujar** y las dibuja todas al final del codigo 


    class mundo

    {
    private:

    std::vector<sf::RectangleShape> array_de_rectangulos; 

> Crea un vector del tipo RectangleShape (de SFML) y dale el nombre "array_de_rectangulos"

* Es asi que, cuando quieres crear un rectangulo solo llamas a la funcion

`
int rectangulo(int x,int y,int tamano_x,int tamano_y)
`

esta lo que simplemente hace es:

1. Crea un rectangulo
2. Dale al rectangulo su tamaño: tamano_x tamano_y siendo estos su largo y su alto respectivamente 
3. Pon el rectangulo en su pocision x,y
4. mete al rectangulo que has creado dentro del vector array_de_rectangulos
5. retorna la "posicion en la memoria" aka la posicion dentro del vector del "array_de_rectangulos"

luego el codigo al final de completar su Loop dibuja todo lo que esta dentro del vector "array_de_rectangulos"
    

    mundo fm;
    if (fm.retornar_figuras().size() > 0)

        {

            for (auto figurin: fm.retornar_figuras())

            {

                Ventana.draw(figurin);

            }

        }

para ello llama a la funcion retornar_figuras() la cual retorna el vector de figuras. y luego, recorre todas las figuras dentro del vector dibujandolas una por una 

       
        


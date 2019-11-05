Ahora podemos utilizar rectangulos como en pygames **desde el Main.cpp (o cualquier otro archivo que importe head.h donde está mundo aka funciones de miguel )**

### 1) Dibujar un rectangulo

    int rectangulo(int x,int y,int tamano_x,int tamano_y)

crea un rectangulo y te devuelve su posición en la memoria

Ejemplo:
     
    mundo fm;
    int figura;
    figura = fm.rectangulo(1,1,10,10);

### 2) Eliminar el rectangulo   

    void eliminar_rectangulo(int figura)

toma como entrada la posición en la memoria de la figura (la posición en el vector array_de_rectangulos) y elimina el rectangulo (lo elimina del vector)

Ejemplo:

    mundo fm;
    int figura;
    figura = fm.rectangulo(1,1,10,10);
    fm.eliminar_rectangulo(figura);

### 3) Cambiar el color del rectangulo

    void cambiar_color(int figura, int r, int g, int b)

toma como valores la figura y el color rojo, verde y azul que quieres ponerle y le pone dicho color

Ejemplo:

    mundo fm;
    int figura;
    figura = fm.rectangulo(1,1,10,10);
    fm.cambiar_color(figura,255,255,255)

> Creo que el imite es 255





    

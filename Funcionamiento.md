Hemos tratado de implementar gran parte de los procedimientos aprendidos en clase.
## Funciones
Encontramos la implementación de funciones principalmente para desarrollar los juegos.Cada juego mantiene una función donde se basa en el argumento del dinero, su función es desarrollar la aplicación de cada juego mantiendo el dinero que se va decretando según se avanza el juego
```
long long int tragaperras(long long int dinero);
long long int ruleta(long long int dinero);
long long int blackjack(long long int dinero);
long long int atrapa(long long int dinero);
```
## Estructuras
Hemos tratado de utilizar estructuras con ``typedef struct ``,con fin de emplearlas para acortar el código principal y para almacenar diferentes tipos de datos en un identificador.
Este caso es el ejemplo de una estructura con fin de recopilar el registro personal de una persona  
```
typedef struct
{
	int dia,mes,year,edad;
	char nombre[30];
	long long int dinero;
	cartas j[48];
	int puntos;
	int carta1,carta2;
}jugador;
```

## Ficheros

En cuanto a la implementación de ficheros:

El primero de ellos se basa en las cartas del blackjack.

[Cartas Blackjack](https://github.com/aigora/twE105_1920-doncomedia/blob/master/cartas.txt)

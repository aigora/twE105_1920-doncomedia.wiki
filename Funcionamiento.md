Hemos tratado de implementar gran parte de los procedimientos aprendidos en clase.
## Funciones
Encontramos la implementación de ```funciones``` principalmente para desarrollar los juegos: Tragaperras,ruleta,blackjack y atrapa un millón. Cada juego mantiene una función donde se basa en el argumento del dinero, su función es desarrollar la aplicación de cada juego mantiendo el dinero que se va decretando según se avanza el juego.
```
long long int tragaperras(long long int dinero);
long long int ruleta(long long int dinero);
long long int blackjack(long long int dinero);
long long int atrapa(long long int dinero);

```
## Estructuras
Hemos tratado de utilizar estructuras con ``typedef struct ``,con fin de emplearlas para acortar el código principal y para almacenar diferentes tipos de datos en un identificador.
Este caso es el ejemplo de una estructura con fin de recopilar el registro personal de una persona.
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

En cuanto a la implementación de ```ficheros```:

El primero de ellos se basa en las cartas del blackjack.

[Cartas Blackjack](https://github.com/aigora/twE105_1920-doncomedia/blob/master/cartas.txt)

En este fichero comprobamos el valor de cada carta y lo aplicamos al juego con fin de llevar acabo y ejecutar la aplicación de forma correcta.
```
FILE *pf;
	pf = fopen("cartas.txt","r");
	for(i=0;i<48;i++)
	{
		fscanf(pf,"%d,%[^\n]\n",&j1.j[i].valor,j1.j[i].carta);
	}
	fseek(pf, 0, SEEK_SET);
	for(i=0;i<48;i++)
	{
		fscanf(pf,"%d,%[^\n]\n",&j2.j[i].valor,j2.j[i].carta);
	}
	fclose(pf);
```

El siguiente fichero implementado es en el juego de atrapa un millón. En este se recopilan todas las preguntas de la aplicación con sus correspondientes apartados. Se presenta una pregunta con sus cuatro posibles respuestas, si se acierta la pregunta, el participante accede a la siguiente

[Preguntas atrapa un millón](https://github.com/aigora/twE105_1920-doncomedia/blob/master/preguntas.txt)
```
FILE *pf;
	pf = fopen("preguntas.txt", "r");
	
	for(i=0;i<10;i++)
		fscanf(pf, " %[^\n]\n%[^;];\n%d",p[i].pregunta,p[i].respuesta,&p[i].correcta);
```
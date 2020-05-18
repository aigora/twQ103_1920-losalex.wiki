Bienvenidos a la WIKI de nuestro proyecto de la asignatura de informática en la Escuela Técnica Superior de Ingeniería y Diseño Industrial(UPM). El proyecto que presentaremos a continuación es un programa realizado con la aplicación "Dev C++" donde se usa lenguaje C. 

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/logo.png)

El **objetivo** del programa es crear **banners de texto** de tamaño 6x6 con las palabras, **en minúscula**, suministradas por el usuario. El texto que solicite el programa al usuario no se excederá de los 25 caracteres y la tipografía a utilizar para los banners serán: **#, $, &**. 

## FUNCIONALIDADES DEL PROGRAMA 
### Uso de los ficheros. 
Fichero "_Hashtag.txt_": En este fichero se encuentran almacenadas todas las letras del abecedario en forma de hashtag. Es un fichero de solo lectura.

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/hashtagtxt.png)

Fichero "*ficheroresultante.txt*": En este fichero se almacenarán todas las matrices con la tipografía y el texto seleccionado por el usuario. Es un fichero de solo escritura.

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/resultantetxt.png)

### Uso de las funciones:
**1.void LeerTextoDeBanner(int posicion, struct letrabanner cadenadebanners[100])**: El objetivo de esta función es buscar dentro del fichero **hashtag.txt** las letras introducidas por el usuario e introducirlas dentro de la matriz que se presentará al final del programa.Esta función recibe un entero y una estructura y devuelve un void. La posición nos indica donde va cada letra seleccionada del fichero.

**2.void transformarletra(int posicion, struct letrabanner cadenadebanners[100], char tipograf)**: Esta función recibe las letras de la funciona anterior (**Leertextodebanner**), en formato de matriz 6X6, y las transforma en la tipografía seleccionada por el usuario.Esta función recibe un entero, una estructura y una cadena de caracteres y devuelve un void.
La posición nos indica donde va cada letra seleccionada del fichero.La tipografía es una de las opciones introducidas por el usuario.

**3.void escritorenfichero(char texto[80], struct letrabanner cadenadebanners[100], int cont)**: El objetivo de esta función es imprimir en el fichero denominado **ficheroresultante.txt** la matriz 6X6 resultante,una vez que el usuario haya elegido la tipografía y el texto a exponer.Esta función recibe una cadena de caracteres, una estructura y un entero y devuelve un void. El texto es introducido por el usuario. El cont es la cantidad de veces que se lleva a cabo el programa.

##  DIAGRAMA DE FLUJO 
A modo de guía para el usuario de como usar el programa, mostramos el siguiente diagrama de flujo: 

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/DIAGRAMA%20DE%20FLUJO.png)

##  MENÚ RESULTANTE EN CONSOLA 
A continuación mostraremos los resultados de las distintas opciones que pide la consola.
- OPCIÓN 1 y 2 

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/pantallazo%201.png)

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/pantallazo%202.png)

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/pantallazo%203.png)

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/pantallazo%204.png)

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/pantallazo%205.png)

- OPCIÓN 3

![](https://github.com/aigora/twQ103_1920-losalex/blob/master/pantallazo%206.png)


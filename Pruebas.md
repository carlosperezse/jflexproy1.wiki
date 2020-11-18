# Analizador léxico y semántico #
## Pruebas ## 
En el text area grande, podemos ingresar código, que el programa interpreta gracias al uso de jflex y jcup, para arrojar un desglose de la estructura semántica del código.

**1)** En esta primera prueba se crea una sentencia para iniciar el programa, un _main_. Como se puede observar, el programa gracias al uso de jflex y jcup, desglosa cada elemento del código en el área de abajo, identificando cada elemento, desde el _int_ como tipo de dato, el _main_ como una palabra reservada, los paréntesis, las llaves, operadores, identificadores según su posición, entre otros. Inluso en qué línea está cada uno.

<a href="https://ibb.co/gSbh6CQ"><img src="https://i.ibb.co/WkNjs17/Captura-de-pantalla-1566.png" alt="Captura-de-pantalla-1566" border="0"></a>

**2)** Agregamos una sentencia _if_. Igual que su funcionamiento en otros lenguajes, justo entre los paréntesis debemos meter un booleano. Como podemos observar, el programa en su Sintax.cup tiene reservado que _true_ es un booleano y, por lo tanto, se indica que el análisis se ha completado correctamente.


<a href="https://ibb.co/kq8KcPJ"><img src="https://i.ibb.co/6DPYsq8/Captura-de-pantalla-1568.png" alt="Captura-de-pantalla-1568" border="0"></a>

Claro está, que tanto _true_, como _false_ están reservadas como booleanas, pero, ¿qué sucedería si escribiéramos algún elemento del código mal? A continuación se ve el resultado:

<a href="https://ibb.co/k3J0z6k"><img src="https://i.ibb.co/SQc0H7W/Captura-de-pantalla-1570.png" alt="Captura-de-pantalla-1570" border="0"></a>

Como observamos, el programa no detecta _treu_, por lo tanto al _if_ no estar recibiendo un elemento booleano, directamente el cuadro nos indica que hay un error de sintaxis.

**3)** Aquí observamos un ejemplo con la sentencia _while_. Observamos que recibe una sentencia booleana y que el análisis se completa correctamente.

<a href="https://ibb.co/L6K1wZk"><img src="https://i.ibb.co/zbdZc4n/Captura-de-pantalla-1575.png" alt="Captura-de-pantalla-1575" border="0"></a>
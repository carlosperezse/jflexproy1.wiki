## Librerías utilizadas ## 

Estas son las librerías utilizadas:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/sjDNJZZ/Captura-de-pantalla-1577.png" alt="Captura-de-pantalla-1577" border="0"></a>

**1)** jflex-full-1.8.2.jar

La primera se utiliza para el analizador léxico, que justo identifica las palabras de manera individual.
Para usarla creamos una empty class donde reservamos cada caracter según se quiera usar después.

En la imagen podemos observar algunos elementos identificados.

<a href="https://ibb.co/KmkJmcq"><img src="https://i.ibb.co/kMftMV8/Captura-de-pantalla-1579.png" alt="Captura-de-pantalla-1579" border="0"></a>

**2)** java-cup-11.jar y java_cup

Estas librerías nos permiten hacer uso del analizador de sintxis. Una vez que ya tenemos palabras y caracteres reservados e identificados, lo que sigue es analizar la relación entre cada una de éstas y su manera de combinarse. Esta librería nos sirve para identificar si el código esta bien estructura según indiquemos en el Sintax.cup
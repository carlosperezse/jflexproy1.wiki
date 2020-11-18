## Librerías utilizadas ## 

Estas son las librerías utilizadas:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/sjDNJZZ/Captura-de-pantalla-1577.png" alt="Captura-de-pantalla-1577" border="0"></a>

**1)** **jflex-full-1.8.2.jar**

La primera se utiliza para el analizador léxico, que justo identifica las palabras de manera individual.
Para usarla creamos una empty class donde reservamos cada caracter según se quiera usar después.

En la imagen podemos observar algunos elementos identificados, como las palabras reservadas _do_, _while_, _for_, los operadores matemáticos, operadores lógicos, etc.

<a href="https://ibb.co/KmkJmcq"><img src="https://i.ibb.co/kMftMV8/Captura-de-pantalla-1579.png" alt="Captura-de-pantalla-1579" border="0"></a>

**2)** **java-cup-11.jar** y **java_cup.jar**

Estas librerías nos permiten hacer uso del analizador de sintxis. Una vez que ya tenemos palabras y caracteres reservados e identificados, lo que sigue es analizar la relación entre cada una de éstas y su manera de combinarse. Esta librería nos sirve para identificar si el código esta bien estructura según indiquemos en el Sintax.cup

En la imagen se observa cómo reservamos ciertas estructuras sintácticas para que el programa las identifique. Podemos ver como se indican las sentancias de inicio, las del if o las declaraciones de datos.

<a href="https://ibb.co/PWBwGM7"><img src="https://i.ibb.co/xgVJqYp/Captura-de-pantalla-1584.png" alt="Captura-de-pantalla-1584" border="0"></a>

**3)** **rsyntaxtextarea-3.1.1.jar**
Esta librería nos ayuda a poner efectos en el text area. Como mostrar los números de línea del archivo, o poner color a las distintas palabras reservadas y de más caracteres. La librería, de hecho, permite colorear las palabras en base a los léxicos utilizados en distintos lenguajes. Para este ejemplo al ser el que creamos un lenguaje similar a Java, seleccionamos esa opción, teniendo como resultado lo mostrado en las imágenes.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/gjYFmF5/Captura-de-pantalla-1586.png" alt="Captura-de-pantalla-1586" border="0"></a>
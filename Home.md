# Un poco de Compiladores

## - Descripción del proyecto

¡Un saludo!
 
El presente proyecto tiene como finalidad obtener un poco de conocimiento sobre el funcionamiento de los analizadores léxicos y sintácticos, para ello se nos ha asignado la tarea de elaborar un prototipo de compilador.

Ahora bien el resumiendo la interfaz de este proyecto podemos empezar diciendo que fue hecho en NetBeans 12.4, en la interfaz de nuestro proyecto contamos con una área de texto donde se nos mostrara el nombre del archivo que subimos para analizar, además tenemos 3 botones, el primero para cargar el archivo a analizar, el segundo botón tiene la función de limpiar los campos de texto y poder activar de nuevo el primer botón, y por ultimo tenemos el botón de analizar este hace la función de leer el texto del archivo subido y revisar la  sintaxis. En la parte de abajo contamos con las áreas de texto donde se nos mostrara el resultado del análisis.


[Imgur](https://imgur.com/ufSCaqH) - Imagen de la interfaz

## - Pruebas de la aplicación

A continuación unas imágenes de como funciona nuestro pequeño programa

 - Prueba 1 : 
En esta prueba escribimos una sentencia if mal a propósito podemos ver que esta doble declarada y nuestro programa si detecta donde esta el error y nos manda a la columna y fila del mismo 

[Imgur](https://imgur.com/OZ2hzLe) - Prueba 1 IMG


 - Prueba 2 : 
En en la siguiente imagen vemos como en el programa la sentencia if esta de forma correcta declarada y podemos observar que nuestro programa lo detecta sin problemas

[Imgur](https://imgur.com/nL4nZC5) - Prueba 2 IMG

 - Prueba 3 :
Por ultimo escribamos una sentencia nueva, una sentencia for y algunas otras declaraciones

[Imgur](https://imgur.com/hr6W0P6) - Prueba 3 IMG

## - Librerías utilizadas

Hacer uno de estos analizadores desde 0 sin duda es todo un reto, para ahorrarnos un poco de tiempo nos hemos apoyado en las siguientes librerías
 - **JFlex:** Es una librería que toma un archivo de entrada y con este nos ayuda en la generación de un código fuente que puede ser utilizado como analizador léxico
- **JCup:** Por su parte esta herramienta es un parser-generador con esto hago referencia a que construye un parser para revisar la gramática tipo LALR(1)
- **rsyntaxtextarea:** Por ultimo utilizamos esta librería para darle un mejor formato visual a nuestro compilador

## - Conclusiones
¿Qué puedo decir de este proyecto? que sin duda fue algo muy interesante por aprender, aunque al principio fue todo un reto pero gracias a las herramientas que tenemos hoy en día y al esfuerzo que hacen otras personas tenemos la oportunidad de no tener que sufrir creando nuestros propios compiladores.
Para concluir solo puedo decir que ha sido un excelente curso donde pude adquirir mas conocimiento de no solo las diferencias entre compilador e interprete si no también hasta el gusto de experimentar un poco lo que es elaborar de forma sencilla uno, sin duda este proyecto lo seguiré mejorando añadiendo nuevas sentencias y algunas otras cosas divertidas 👍 

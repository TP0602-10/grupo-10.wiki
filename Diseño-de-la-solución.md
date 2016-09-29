## Introducción

En esta sección se realizará una breve descripción de las clases e interfaces involucradas para implementar los juegos.

En primer lugar se especificará la estructura general de los juegos, y en un segundo lugar se añadirá una descripción más detallada de las clases que vayan siendo mencionadas.

## Breve descripción del diseño

Una vez que la clase **Main** recibe la orden de comenzar a correr el programa, se crea una instancia de la clase **MainMenuView**. Aquí el usuario deberá elegir cual juego de los proporcionados por el programa desea jugar.
Una vez que el usuario selecciona el juego, se crea una instancia de la clase **SudokuController** o **KakuroController** (para esta primera entrega del TP, luego creara la relacionada al juego a correr). Esta clase recibirá por parámetro en su constructor una instancia de la clase **Grid** la cual estará configurada mediante el método _createGridFromScratch(int)_ perteneciente al **Sudoku/KakuroFactory**. Luego de esto, el controlador se encargara de generar el nexo entre las vistas y el modelo para que cada vez que el jugador realice una acción a través de la vista, esta se vea reflejada en el modelo y para que los cambios que se generen en el modelo a causa de la acción que realizo jugador se vean reflejados en la vista.

## Descripción del diseño
**MainMenuView:**

Se encarga de crear el menú para que el usuario seleccione el tipo de juego que desea jugar. Mediante el método _createStartButton()_ se instancian los controladores necesarios para llevar adelante el juego seleccionado por el usuario.

**_GameName_Factory:**

Esta clase tiene como función establecer la estructura necesaria para llevar adelante el modelo del juego. Se encarga de crear y configurar clases tales como: **Grid**, **Cell**, **Content**, **GridRuleManager**, **GridBuilder** y **GridRule** entre las mas importantes. En resumen, es la clase encargada de generar la forma del juego, sus reglas y condiciones de fin (juego ganado o juego perdido).

**Grid:**

Representa el tablero principal del juego. Contiene una lista de objetos del tipo **Celda** organizada en filas y columnas. Utiliza el patrón Observer y se le notifica a cada observador suscrito cada vez que un cambio se realiza en la clase **Grid**.

**Cell:**

Clase abstracta que representa una celda en el juego. Contiene un mapa con su contenido representado por la clase **Content**. Es extendida por las clases **ImmutableCell** y **MutableCell** que representan celdas cuyo contenido no puede variar o puede aceptar cambios respectivamente. Contienen el metodo _isContentEditable()_ que permite ver en cada caso con que tipo de celda estamos trabajando.

**Content:**

Clase abstracta que representa el contenido de una celda en el tablero o cuadricula. Funciona como contenedor de un valor genérico (numero, cadena de caracteres, colores, formas, imágenes, etc.). El valor queda almacenado en un atributo del tipo genérico T. Mediante el atributo _tag_ se identifica a cada contenido -su nombre-, como por ejemplo color, numero, etc. Al igual que la clase **Cell**, es extendida por **ImmutableContent** y **MutableContent** que representan contenidos cuyo valor no puede variar o puede aceptar cambios respectivamente.

**GridRule:**

Se trata de una regla que debe ser satisfecha dentro del tablero del juego. Contiene un parámetro del tipo genérico T que es el tipo de resultado esperado por la clase **RuleOperation** para comparar si se cumple o no con el objetivo mediante el método _doesValueMatchesWithRuleGoal(T)_.

**GridRuleOperation:**

Clase abstracta. Representa una operación a realizar en un iterador que retorna un resultado que se va acumulando. La operación sabrá también qué contenido de esas células deberá utilizar. El método _perform(...)_ acepta un número ilimitado de argumentos, además del iterador sobre la que se aplicará la operación. Cada operación debe saber cómo utilizar (o no) este argumento.

**GridBuilder:**

Clase que permite realizar la configuración del tablero o cuadricula del juego de manera mas sencilla. Establece los valores de las filas, columnas, celdas, observadores, entre otros.

## Introducción

En esta sección se realizará una breve descripción de las clases e interfaces involucradas para implementar los juegos.

En primer lugar se especificará la estructura general de los juegos, y en un segundo lugar se añadirá una descripción más detallada de las clases que vayan siendo mencionadas.

## Breve descripción del modelo

Una vez que la clase **Main** recibe la orden de comenzar a correr el programa, se crea una instancia de la clase **MainMenuView**. Aquí el usuario deberá elegir cual juego de los proporcionados por el programa desea jugar.
Una vez que el usuario selecciona el juego, se crea una instancia de la clase **SudokuController** o **KakuroController** (para esta primera entrega del TP, luego creara la relacionada al juego a correr). Esta clase recibirá por parámetro en su constructor una instancia de la clase **Grid** la cual estará configurada mediante el método _createGridFromScratch(int)_ perteneciente al **Sudoku/KakuroFactory**. Luego de esto, el controlador se encargara de generar el nexo entre las vistas y el modelo para que cada vez que el jugador realice una acción a través de la vista, esta se vea reflejada en el modelo y para que los cambios que se generen en el modelo a causa de la acción que realizo jugador se vean reflejados en la vista.

## Descripción del modelo
**MainMenuView:**
Se encarga de crear el menú para que el usuario seleccione el tipo de juego que desea jugar. Mediante el método _createStartButton()_ se instancian los controladores necesarios para llevar adelante el juego seleccionado por el usuario.

**_GameName_Factory:**
Esta clase tiene como función establecer la estructura necesaria para llevar adelante el modelo del juego. Se encarga de crear y configurar clases tales como: **Grid**, **Cell**, **Content**, **GridRuleManager**, **GridBuilder** y **GridRule** entre las mas importantes. En resumen, es la clase encargada de generar la forma del juego, sus reglas y condiciones de fin (juego ganado o juego perdido).

**Grid:**

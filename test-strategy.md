 # Allan Sitan 2025 Resolucion Prueba Tecnica
 ## Análisis y Corrección de Errores en el Código

Este documento detalla los errores encontrados en el código proporcionado, su impacto, y las soluciones implementadas. Además, se incluye el razonamiento detrás de las correcciones para demostrar un enfoque técnico claro y bien fundamentado.

## Errores Encontrados

### Error 1: Hoja de estilos y logica de programacion en un mismo documento
**Ubicación:** Línea 8 y 43 del archivo `index.html`.

**Descripción del error:**  
Edicion de hoja de estilos y logica de programacion con JavaScript en el mismo archivo html. Esta no es una practica correcta, se debe separar en archivos independientes para mantener estandares de calidad y funcionalidad. 

**Impacto:**  
Darle mantenimiento al codigo en un futuro puede ser mas dificil y tomar mucho mas tiempo. Edicion de estilos para cada archivo desencadenara un consumo excesivo de tiempo.

**Solución Implementada:**  
Se crearon carpetas independientes para la hoja de estilos(css) y la logica de programacion(JavaScript) y cada una contiene su archivo correspondiente. Unicamente se realiza la importacion con las lineas `link y script`
```javascript
<link rel="stylesheet" href="./css/styles.css">
<script src="./js/scripts.js"></script>
```

### Error 2: Generacion de numero en intervalo incorrecto.
**Ubicación:** Línea 44 y 114 del archivo `index.html`.

**Descripción del error:**  
El numero se genera pero en un intervalo incorrecto ya que lo hace unicamente entre 0-9 y ademas genera numeros decimales lo cual es incorrecto para los requerimientos descritos.

**Impacto:**  
Si el numero es un decimal muy especifico el cliente nunca podra acertar en la prediccion y la dificultad podria ser muy alta.

**Solución Implementada:**  
Se corrige el intervalo para generar numeros 1-100, como el metodo random genera numeros decimales se utiliza un multiplicador por 100 para obtener numeros del 0-99 y se suma 1 para mover el rango a 1-100. Todo esto apoyado por el metodo Floor de la Libreria Math que nos permite aproximar al entero anterior mas cercano y con esto cumplimos la condicion de numeros enteros en el intervalo indicado. Estas son las lineas 44 y 134 respectivamente.
```javascript
let randomNumber = Math.floor(Math.random() * 100) + 1;
randomNumber = Math.floor(Math.random()) + 1;
```

### Error 3: Numero de intentos incorrectos
**Ubicación:** Línea 46 del archivo `index.html`.

**Descripción del error:**  
Numero de intentos incorrecto, especificado en requisitos 10. En el codigo se colocaban 5.

**Impacto:**  
El cliente no obtendra todos los intentos que indican los requerimientos.

**Solución Implementada:**  
Se coloca 10 en lugar de 5 
```javascript
const ATTEMPS = 10;
```

### Error 4: Seleccion erronea de la clase
**Ubicación:** Línea 49 del archivo `index.html`.

**Descripción del error:**  
Se olvida colocar el "." para acceder a la clase.

**Impacto:**  
La variable no puede mapear la clase ya que falta el punto.

**Solución Implementada:**  
Se procede a colocar el punto para acceder a la clase.
```javascript
const lowOrHi = document.querySelector('.lowOrHi');
```

### Error 5: Mala sintaxis de Event Listener
**Ubicación:** Línea 87 y 95 del archivo `index.html`.

**Descripción del error:**  
Se escribe de manera incorrecta el metodo "Event Listener".

**Impacto:**  
No se reconocera el metodo como uno valido y no se realizaran las acciones programadas tras el clic al boton.

**Solución Implementada:**  
Se reescribe el metodo con la sintaxis correcta.
```javascript
guessSubmit.addEventListener('click', checkGuess);
resetButton.addEventListener('click', resetGame);
```

### Error 6: Mensajes de victoria y derrota invertidos, colores incorrectos.
**Ubicación:** Línea 65 y 70 del archivo `index.html`.

**Descripción del error:**  
El mensaje al ganar el juego sera el de la derrota y el mensaje al perder el juego sera el de la victoria. Ademas los colores para la victoria y las pistas estan invertidos.

**Impacto:**  
Confusion al entregar el resultado. 

**Solución Implementada:**  
Se reescribe el metodo con la sintaxis correcta.
```javascript
if(userGuess === randomNumber) {
    lastResult.textContent = 'Felicitaciones! adivinaste el número!';
    lastResult.style.backgroundColor = 'green';
    lowOrHi.textContent = '';
    setGameOver();
} else if(guessCount === ATTEMPS) {
    lastResult.textContent = '!!!Pérdistes!!!';
    lastResult.style.backgroundColor = 'red';
    setGameOver();
} else {
    lastResult.textContent = 'Incorrecto! ';
    lastResult.style.backgroundColor = 'black';
    if(userGuess < randomNumber) {
    lowOrHi.textContent = 'El número es mayor!';
    } else if(userGuess > randomNumber) {
    lowOrHi.textContent = 'El número es menor!';
    }
}
```

### Error 7: Comparacion cadena con entero
**Ubicación:** Línea 58 del archivo `index.html`.

**Descripción del error:**  
Se realiza la comparacion de el valor de una cadena con un entero.

**Impacto:**  
Nunca concidira el numero ingresado por el usuario y por lo tanto nunca podra ganar.

**Solución Implementada:**  
Se parsea a entero la entrada del usuario.
```javascript
let userGuess = parseInt(guessField.value);
```

## Detalles a Considerar

- Trabajar siempre con hojas de estilos y logica de programacion en archivos separados para mejorar el orden y ahorrar tiempo en futuros errores.
- Las pruebas exhaustivas con entradas extremas ayudan a identificar vulnerabilidades ocultas en el código.


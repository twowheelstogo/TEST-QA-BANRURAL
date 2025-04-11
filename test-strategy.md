## Correciones QA

### 1.Generación del número aleatorio incorrecta:

##### Math.random() \* 10 unicamente genera números entre 0 y 10, no entre 1 y 100 como se requiere

### 2. Falta usar Math.floor() para obtener enteros

### 3. Lógica del juego invertida:

##### Muestra "Perdiste" cuando se acierta y viceversa. El número máximo de intentos es 5 en lugar de 10

### 4.Errores de sintaxis:

##### addeventListener debería ser addEventListener (case sensitive)

### 5.Selector incorrecto para lowOrHi (falta el punto antes de la clase)

### 6.Validaciones faltantes:

##### - No verifica si el input es un número entero

##### - No muestra alerta cuando el input no es válido

##### - Problemas de estilo: los colores de los mensajes no coinciden con los requerimientos, el mensaje de "Perdiste" debería ser rojo, no negro

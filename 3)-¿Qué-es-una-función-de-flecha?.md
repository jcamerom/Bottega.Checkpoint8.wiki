### 3) ¿Qué es una función de flecha?
Una función flecha o _arrow functions_ es una alternativa más compacta a una expresión de función. Sin embargo su uso es limitado, y no sustituirán la estructura tradicional de una función.
Algunas de esas diferencias y limitaciones se pueden encontrar en la documentación de [MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Arrow_functions).
Fue una de las características más populares de la actualización de Javascript en ES6 (EcmaScript 6) en 2015, y se explicó con ella distintas sintaxis posibles para escribir una función de manera más simplificada. 
Empecemos observando, paso a paso, la descomposición de una "función tradicional" hasta la "función flecha" más simple:  
**Nota**: Cada paso a lo largo del camino es una "función flecha" válida
```javascript
// Función tradicional
function (a){
  return a + 100;
}

// Desglose de la función flecha

// 1. Elimina la palabra "function" y coloca la flecha entre el argumento y el corchete de apertura.
(a) => {
  return a + 100;
}

// 2. Quita los corchetes del cuerpo y la palabra "return" — el return está implícito.
(a) => a + 100;

// 3. Suprime los paréntesis de los argumentos
a => a + 100;
```
**Nota:** Como se muestra arriba, los { corchetes }, ( paréntesis ) y "return" son opcionales, pero pueden ser obligatorios.

Ahora vamos a ver una a una las variantes de las funciones flecha más utilizadas:

#### 1) Función de un solo parámetro.
Al crear una arrow function de un solo parámetro no es necesario escribír los paréntesis, tampoco es necesario escribír las llaves. Ello se puede hacer cuando la función es de una sola línea y devuelve un solo valor. Ejemplo:
```javascript
let saludo = nombre => `Hola ${nombre}`;

console.log(saludo('Jonathan'));  
//Imprime: Hola Jonathan
```
#### 2) Función de varios parámetros
Cuando la función tenga más de un parámetro es necesario envolver el nombre de ellos entre paréntesis.
```javascript
let sumar = (a, b) => a + b;

console.log(sumar(10, 9));  
//Imprime: 19
```
#### 3) Función sin parámetros
Cuando la función no reciba parámetros también necesita paréntesis. Ejemplo:
```javascript
let saludo = () => `Hola a tod@s`;

console.log(saludo());  
//Imprime: Hola a tod@s
```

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

#### 4) Función con cuerpo
Cuando la función tiene más de una línea (o no devuelve ningún valor) es necesario utilizar las llaves.
```javascript
let fecha = new Date(), hora = fecha.getHours(); 
let saludo = (hr) => {  
	if (hr <= 5) { 
		return 'Qué me dices!!!';
	} else  if(hr >= 6 && hr <= 11) {
		return  'Buenos días!!!';
	} else  if(hr >= 12 && hr <= 18) {
		return  'Buenas tardes!!!';
	} else {
		return  'Buenas noches!!!';
	} 
};

console.log(saludo(hora));
//Imprime el saludo dependiendo la hora del día
```

#### 5) Sintaxis avanzada
También admite sintaxis más concretas para casos especiales:
_**a) Para `objetos literales`**_
Para devolver una expresión de objeto literal, se requieren paréntesis alrededor de la expresión:
```javascript
(params) => ({ foo: "a" }); 
// devuelve el objeto {foo: "a"}
```
_**b) Los  `parámetros rest`  son compatibles**_
```javascript
(a, b, ...r) => expression;
```
_**c) Se admiten los  `parámetros predeterminados`**_
```javascript
(a = 400, b = 20, c) => expression;
```
_**d) `Desestructuración`  dentro de los parámetros admitidos**_
```javascript
([a, b] = [10, 20]) => a + b; 
// el resultado es 30
({ a, b } = { a: 10, b: 20 }) => a + b; 
// el resultado es 30
```

#### ¿Cuándo usar una función flecha y cúando no?
#### _a) No se recomiendan para el uso de métodos en objetos:_
Para entender mejor esta circunstancia, empezaremos hablando del correcto uso de `this`en una función flecha.
En una función regular,  `this` se define por cómo se llama la función. En cambio, las funciones flecha **heredan el valor de `this` del contexto donde se las define**, no de dónde se las invoca.

Veamos un ejemplo:
```javascript
const persona = {
  nombre: "Juan",
  saludar: function() {
    console.log("Hola, mi nombre es", this.nombre);
  }
}

persona.saludar(); // "Hola, mi nombre es Juan"

const saludarFlecha = () => {
  console.log("Hola, mi nombre es", this.nombre);
}

persona.saludarFlecha(); // Error!
```
En el primer caso,  `this.nombre` dentro de la función `saludar` se refiere a `"Juan"` porque la función se llama como un método del objeto `persona`.

En el segundo caso, la función flecha `saludarFlecha` no hereda el `this` de `persona` porque se define dentro del objeto. Entonces,  `this.nombre` dentro de la función flecha no apunta a nada y generará un error.

Y por la misma causa, no es recomendable usar la función flecha para definir métodos. Como por ejemplo en este caso:
```javascript
const coche = { 
	velocidad: 0, 
	acelerarFlecha: () => { 
		this.velocidad += 10; } 
}; 
coche.acelerarFlecha(); 
console.log(coche.velocidad); // Imprime NaN 
``` 
Porque `this` no tiene contexto en la función flecha y tampoco está dentro de otra función padre para que así lo tenga.

#### _b) No pueden usarse para crear constructores_
Las funciones flecha tampoco se recomiendan como constructores porque no tienen su propio objeto `prototype` . Al crear objetos con `new`, la función debe proporcionar un objeto prototype para que las nuevas instancias hereden las propiedades y métodos. Las funciones regulares sí poseen esa propiedad heredable, pero la función flecha no pueden hacer esto de manera confiable. Por ejemplo:
```javascript
var Foo = () => {};
var foo = new Foo(); // TypeError: Foo no es un constructor
```
#### _c) Funciones que utilizan el objeto `arguments`_
`Arguments` es un objeto similar a un array que se usa en funciones que reciben un numero variable de argumentos. Sin embargo, debido a que las funciones flecha no tienen su propio objeto `arguments`, se recomienda evitar usar funciones que no sean las regulares para esta funcionalidad. Ejemplo:
```javascript
function sumar() { 
	// Accedemos a los argumentos pasados a la función
	const argumentos = arguments; 
	let total = 0; 
	// Recorremos los argumentos y los sumamos 
	for (let i = 0; i < argumentos.length; i++) { 
		total += argumentos[i]; } return total; 
	} 
	// Llamamos a la función con varios argumentos 
	const resultado = sumar(5, 7, 3, 2); 
	console.log(resultado); // imprime 17
```
NOTA FINAL: 
Es importante tener en cuenta que las funciones flecha anónimas conllevan que puedan originarse algunos problemas:
1.  Más difíciles de depurar:
Si se obtiene un error, es difícil rastrear el nombre de la función o el número de línea exacto donde ocurrió.
2. Sin autorreferencia:
Si la función necesita tener autorreferencia en algún punto (por ejemplo, recursión, controlador de evento que necesita desvincularse), no funcionará.

_Fuentes utilizadas:_  
[MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
[FreeCodeCamp](https://www.freecodecamp.org/espanol/news/cuando-y-por-que-debes-usar-las-funciones-flecha-de-es6-y-cuando-no/)
[Ed Team](https://ed.team/blog/arrow-functions-en-javascript)
[Javascript.info](https://es.javascript.info/constructor-new)

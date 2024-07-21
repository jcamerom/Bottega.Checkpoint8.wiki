## Checkpoint 8

### 1) ¿Qué tipo de bucles hay en JS?
Los bucles ofrecen una forma rápida y sencilla de hacer algo repetidamente. Puedes pensar en un bucle como una versión computarizada del juego en la que le dices a alguien que dé _X_ pasos en una dirección y luego _Y_ pasos en otra.
Los diversos mecanismos de los bucles en Javascript ofrecen distintas formas de determinar los puntos de inicio y terminación del bucle. Dependiendo de las situaciones, serán atendidas por un tipo de bucle o por otros.

Para abarcar los tipos de bucles, vamos a hacer dos grandes bloques, los **bucles básicos** y los **bucles de objetos**.

#### BUCLES BÁSICOS:

#### a) El bucle "for"
- Se utiliza para repetir una serie de sentencias internas, tantas veces como bucles se determinen. El número de veces que se repite está prefijado, controlando sus límites de cuándo comienza y cuándo finaliza.
- Su diagrama de flujo es el siguiente: ![Diagrama de Flujo de un bucle For](https://www2.eii.uva.es/fund_inf/cpp/_images/for.jpg)
- La sintaxis de la declaración del bucle `for`tiene el siguiente aspecto:
	```
	for ([expresiónInicial]; [expresiónCondicional]; [expresiónDeActualización]) {
	  // Sentencias internas
	}
	```
- En la **expresión inicial** se declara una variable iteradora para determinar el punto inicial del bucle. 
	Por ejemplo: _let i = 1;_ _let i = 0;_ _let i = -30_ , _etc._
- En la **expresión condional** se impone un criterio que es necesario cumplir para dar acceso a las sentencias internas.
	Por ejemplo: _i < 10; i => array.length, etc._
	-> Si i = 10, ya no se cumple la condición, y se termina el bucle. 
- En la **expresión de actualización**, se hace avanzar la variable iteradora al siguiente bucle (puede avanzar en sentido positivo o negativo).
	Por ejemplo: _i++, i- -, i = i + 2, etc_
	Es la amplitud y el sentido de cada iteración del bucle. 

- Un ejemplo:
	```javascript
	for (var i = 0; i < 5; i++) {
	   console.log(i);
	};

	Resultado:
	0
	1
	2
	3
	4
	```
Explicación: 
i comienza en la posición "0", cumple con la condición, y se actualiza sumando un valor más en positivo. En cada paso, imprime el valor de i.  Y como se aprecia, cuando _i = 5_ no se  cumple la condición y por tanto, no inicia el código interno del bucle. Es por tanto el final del bucle. 

#### b) El bucle "while"
- El bucle while no tiene un número de repeticiones definido. Se seguirá repitiendo indefinidamente hasta que la condición inicial deje de cumplirse. 
- Su diagrama de flujo realiza el siguiente esquema:
![Diagrama de Flujo de un bucle While](https://www2.eii.uva.es/fund_inf/cpp/_images/while.jpg)
- Su sintaxis guarda la siguiente estructura:
```javascript
while  (condition)  {  
	// Sentencias internas o "cuerpo del bucle"  
}
```
- Entre paréntesis se escribe la **condición** que debe resultar _**True**_ para que se ejecuten las sentencias internas. Si resultan _**False**_, no se ejecuta el cuerpo del bucle y se cierra, continuando el flujo hacia abajo.
-  Un ejemplo:
	```javascript
	let i = 0; 
	while (i < 3){ 
		console.log(i); 
		i++;
	};

	Resultado:
	0
	1
	2
	```
Explicación: 
Comienza la variable _**i**_ con un valor _cero_, por tanto se cumple la condición `(i < 3)`, se imprimirá con la sentencia `console.log`, para después aumentar el valor de _i_ en 1. En el siguiente bucle, `ì = 1`, por tanto, cumple de nuevo, se imprime y aumenta el valor de _i_. 
Así entra en un nuevo bucle que imprimirá un 2, hasta que _i_ incrementa en 3, momento en que la condición ya no se cumple, resulta _False_ y no se ejecutan las sentencias internas, saliendo del bucle. 

NOTA IMPORTANTE: Mucho cuidado con codificar bucles infinitos, pues haría que el programa nunca se termine de ejecutar. **En algún momento, la condición debe resultar _False_**.

#### c) El bucle do...while
- El bucle do...while es muy similar al bucle while, porque determina un número indeterminado de bucles hasta que la condición establecida sea falsa. Sin embargo su estructura hace que al menos las sentencias internas o cuerpo del bucle, se ejecuten una vez.
- Su diagrama de flujo sería el siguiente:
![Diagrama de Flujo de un bucle Do...While](https://www2.eii.uva.es/fund_inf/cpp/_images/do_while.jpg)
- Su sintaxis guarda la siguiente estructura:
	```javascript
	do {
		// cuerpo del bucle
	} while (condition);
	```
- Como se puede apreciar, el flujo del programa entra antes en las sentencias del cuerpo del bucle que en la condición necesaria a cumplir. Por ello, siempre ejecuta su cuerpo una primera vez y a partir de ahí en cada bucle, se comprueba si la condición sigue resultando _True_.
- Un ejemplo:
	```javascript
	let ​​i = 0; 
	do { 
		console.log(i);
		i++; 
	} while (i < 3);

	Resultado:
	0
	1
	2
	```
Explicación: 
El flujo del programa entra en el cuerpo del bucle con `i = 0`, se imprime 0 y aumenta su valor a `i = 1`. Se evalúa la condición en `(i < 3)`, resulta _True_, y vuelve a entrar en un nuevo bucle. 
En el nuevo nuevo bucle, se imprime 1 y vuelve a aumentar a 2. Como aún cumple la condición, entra en el siguiente bucle. 
En el último bucle, imprime el valor 2, aumenta a 3, pero no cumple en este momento la condición, momento en el cual, sale del bucle. 

#### Etiquetas break/continue
Estas etiquetas nos sirven para controlar el flujo de bucles de un programa. 
- **Break** a grandes rasgos, nos permite salir en un punto determinado del bucle saltándose los pasos inferiores del resto del cuerpo del bucle. Por ejemplo:
```javascript
	let i = 0; 
	while (i < 5){
		if (i % 3 === 0) { 
			console.log("Es múltiplo de 3"); 
			break; // Hace terminar el bucle
		} 
		console.log(i); 
		i++;
	};
Resultado:
0
1
2
Es múltiplo de 3
(No se imprime el número 3 por sí sólo)
```
En el ejemplo vemos que cuando `i = 3`es múltiplo de 3, cumple la condición del condicional y entra el flujo del programa en el cuerpo del condicional. Imprime "Es múltiplo de 3", y con break, sale del bucle sin imprimirse el `console.log(i)` del final del interior del bucle.

- **continue** sin embargo, hace que salte el flujo del bucle en el que se encuentra y pase al siguiente bucle. Por ejemplo:
```javascript
	let i = 0; 
	while (i < 5){
		if (i % 3 === 0) { 
			continue; // Hace saltar al siguiente bucle
		} 
		console.log(i); 
		i++;
	};
Resultado:
0
1
2
4
```
Podemos comprobar que en el caso de de el valor de _i_ sea múltiplo de 3, salta el bucle al siguiente y no llega a imprimirse con `console.log`.

#### BUCLES DE OBJETOS:
Además de estos bucles básicos, JavaScript también dispone de unos bucles especializados para iterar sobre elementos de arrays y objetos:

#### d) Bucle for...in
- Se usa para iterar sobre las **propiedades** (nombres y valores) de los objetos en general.
- La sintaxis general sería:
```javascript
for (key in object) {
	// Se ejecuta el cuerpo para cada clave entre las 		propiedades del objeto
}
```
En cada vuelta de bucle, se asigna una propiedad a una nueva variable `key`, que tomará inicialmente la clave de la misma. Con ella también podemos obtener los valores que están asociados en cada una de las iteraciones.
- Veamos un ejemplo:
```javascript
let user = {
	name:"John",
	age: 30,
	isAdmin: true
};
for (let key in user) {
	// claves
	console.log( key ); // name, age, isAdmin
	// valores de las claves
	console.log(user[key]); // John, 30, true
}
```
Podemos observar que con el bucle for..in podemos iterar en un bucle de número determinado por cada pareja de clave-valor.

#### e) Bucle for...of
- Este tipo de bucle puede operar sobre cualquier tipo de objeto iterable como arrays, strings, colecciones DOM (NodeList), maps, sets, etc. 
- La sintaxis general es muy similar a la anterior:
```javascript
for (key of object) {
	// Cuerpo del bucle
}
```
En cada iteración, `key`toma el valor de cada uno de los elementos del objeto iterable.

- Veamos un ejemplo:
```javascript
const frutas = ['manzanas', 'naranjas', 'uvas'];

for (let element of frutas) {
  console.log(element);
}

// Resultado: manzanas, naranjas, uvas
```
Como se puede comprobar, no toma los índices del array, sino que sólamente opera sobre los valores de dichas iteraciones.

*Fuentes utilizadas:*
[MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration#declaraci%C3%B3n_for...in)
[JavaScript.info](https://es.javascript.info/while-for)
[UVA Escuela de Ingenierías Industriales](https://www2.eii.uva.es/fund_inf/cpp/temas/6_control_flujo_iterativo/for.html)

### 2) ¿Cuáles son las diferencias entre const, let y var?
Aunque para declarar una variable no sea necesario ninguna palabra previa al nombre de la variable, se recomienda para evitar errores, utilizar estas tres palabras claves: const, let y var.
Se utilizan por tanto, a la hora de declarar una variable, pero no podemos confundirlo tampoco con una tipificación de variables. En lugar de asignar un tipo de dato a la variable, lo que asignamos son dos cosas básicamente: 
	- El **alcance** o **scope** de la variable para ser utilizada.
	- Y la posibilidad de **reasignar** valores a dichas variables. 
	
Para poder comprender bien sus diferencias, vamos a comentar unos conceptos previos:

- **Alcance o "Scope"**: Puede definirse como  **el alcance que una variable tendrá en el código**. En otras palabras, el scope de las variables decide **a qué variables se tiene acceso en cada parte del código.** 
Dependiendo de dónde sean declaradas las variables, existen tres tipos de scope o alcance: el  **scope global** fuera de toda función o bloque, el  **scope local**, dentro de una función,  y el **scope de bloque**, que puede darse en un bloque if o for por ejemplo. 
Determinando dos tipos de variables, las de **alcance global** o las de **alcance local o de bloque**.
En un ejemplo de **variable local** o de alcance o ámbito local, si es declarada dentro de un bloque o una función, dará un error si la queremos utilizar fuera de ese bloque, que dirá que la variable no está definida. Por ejemplo:
```Javascript
function alumno() { 
	const soyEstudiante = true;
	console.log(soyEstudiante); 
} 
alumno(); // true  
console.log(soyEstudiante); // soyEstudiante is not defined
```
En el caso de **variable global** o de alcance global, serán siempre declaradas fuera de una función o de un bloque. Será posible acceder a este tipo de variables desde cualquier parte del código, ya sea dentro o fuera de una función. Por ejemplo:
```javascript
const soyEstudiante = true; 
function alumno() { 
	console.log(soyEstudiante); 
} 
alumno(); //true  
console.log(soyEstudiante); //true
```
**Diferencias entre let, const y var**
Cuando declaramos una variable **_let_  o  _const_** dentro de un bloque, **el alcance o scope que tendrá será sólo dentro de ese bloque**. 
Veamos este ejemplo para entenderlo mejor:
```javascript
let ejemplo = 'Esto está fuera del bloque'; 
if (true) { 
	let ejemplo = 'Esto está dentro del bloque';
	console.log(ejemplo); //Esto está dentro del bloque } 
console.log(ejemplo) //Esto está fuera del bloque
```
Como podemos ver, podemos declarar dos variables con el mismo nombre y no colapsaron, porque cada una de ellas está declarada dentro de un bloque distinto y sólo es posible acceder a su valor dentro de éste. 
Por otro lado, si ambas variables estuvieran declaradas dentro del mismo scope, un mensaje de error sería mostrado en nuestra consola.
```javascript
let ejemplo = 'Esto está afuera del bloque'; 
if (true) { 
	... } 
let ejemplo = 'Misma variable declarada dos veces'; 
// Error, ejemplo has already been declared
```
Sin embargo, cuando declaramos una variable con **_var_**, con la salvedad de declararlo entre llaves dentro de una función, **aunque se declare dentro de un bloque como if o for, se pueden  comportar como variables globales**, pudiendo actuar en cualquier punto del código, por tanto, puede ser más susceptible de provocar bugs. 
Ello es debido al **hoisting**, al que ya aludimos en otro Checkpoint anterior cuando hablamos de las funciones, que hace referencia al comportamiento de la ejecución de Javascript del código, que "eleva" las declaraciones de var y de funciones, y luego las inicializa. De este modo, el ámbito de una variable var se hace global. Con este gráfico tendremos una visión más general:
![Hoisting en Javascript](https://res.cloudinary.com/practicaldev/image/fetch/s--QzCv1bXR--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://thepracticaldev.s3.amazonaws.com/i/kaf11wh85tkhfv1338b4.png)
En el ejemplo anterior, si cambiamos las variables declaradas con  _let_  por variables declaradas con  _var_, nos resulta:
```javascript
var ejemplo = 'Esto está fuera del bloque'; 
if (true) { 
	var ejemplo = 'Esto está dentro del bloque';
	console.log(ejemplo); //Esto está dentro del bloque } 
console.log(ejemplo) //Esto está dentro del bloque
```
- La **reasignación**: es la última característica a tener en cuenta para entender bien el uso de las diferencias entre let, const y var. 
Lo primero a tener en cuenta es que redeclaración y reasignación no son lo mismo. Redeclaración es volver a declarar la misma variable con otro valor, y ello sí que lo permite la variable var, pero no es posible con let o const. 
```javascript
var x = 1;
var x = 2;
// No da ningún tipo de error
```
Sin embargo, la reasignación es posible en var y en let, son sin embargo con const.
```javascript
var x = 1;
x = 2;
// No da ningún tipo de error
let y = 1;
y = 2;
// No da ningún tipo de error
const z = 1;
z = 2;
// TypeError: invalid assignment to const
```
Por tanto, la variable const permite declarar e inicializar sólo una vez una variable, y la guarda como **valores inmutables** en el caso de valores primitivos (number, strings, booleans..) o como **referencias mutables** en el caso de arrays u objetos, porque ellos en sus valores internos que almacenan, sí pueden cambiar, pero la referencia no. 

Como recomendación final, normalmente si queremos que un valor no se cambie, utilizaremos variables **const** y si vamos a requerir que cambien, utilizaremos variables **let**. Las variables  **var** pocas veces son recomendables porque pueden originar bugs fácilmente, sobre todo si el código es muy extenso.

*Fuentes utilizadas:*
[FreeCodeCamp](https://www.freecodecamp.org/espanol/news/var-let-y-const-cual-es-la-diferencia/)
[MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/let)
[Platzi](https://platzi.com/blog/la-diferencia-entre-let-y-var/)
[Patrick's blog](https://writesbypatrick.hashnode.dev/redeclaring-variables-in-javascript)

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

### 4) ¿Qué es la deconstrucción de variables?
Existe un concepto en Javascript denominado **desestructuración**. Si no estás familiarizado con esta palabra, puede ser compleja de entender, pero como su propio nombre indica, se trata de desestructurar, es decir, **separar una estructura**, que en Javascript es o un array o un objeto.

#### A ) Desestructuración de arrays

Empecemos por las más sencillas, que son las operaciones de  **desestructuración de arrays**. En los siguientes ejemplos vamos a separar elementos de un array y sacarlo a variables individuales.

#### _a) Destructuración básica_
```js
const elements = [5, 2];
const [first, last] = elements;    
// first = 5, last = 2

const elements = [5, 4, 3, 2];
const [first, second] = elements;  
// first = 5, second = 4, rest = discard

const elements = [5, 4, 3, 2];
const [first, , third] = elements; 
// first = 5, third = 3, rest = discard

const elements = [4];
const [first, second] = elements;  
// first = 4, second = undefined
```

En el primer caso, bastante obvio, extraemos el primer y segundo valor del array  `elements`  en una variable denominada  `first`  y otra llamada  `last`.

En el segundo caso, hacemos lo mismo en las variables  `first`  y  `second`, pero como el array tiene más elementos y sólo hemos indicado dos variables (_first y second_), el resto son descartadas.

En el tercer caso pasa muy parecido, excepto que en el segundo parámetro de la parte izquierda, no colocamos ningún elemento, por lo tanto, ese dato se descartará.

En el cuarto caso, nos pasa al contrario, y hay menos elementos que variables, por lo que  `first`  toma el primer (_y único_) elemento y  `second`  se queda sin ningún valor (_obtiene el valor  `undefined`_).

> El truco en estos cuatro casos está en que en la parte derecha utilizamos los  `[]`  para indicar que se trata de un array, pero en la parte izquierda los utilizamos para indicar que hacemos una  **desestructuración**.

#### _b) Intercambio de variables_

Veamos otro ejemplo donde utilizamos la desestructuración. En este caso, haremos un clásico intercambio de variables, donde el valor inicial de  `a`  debe estar en  `b`  y viceversa. Sin utilizar desestructuración, debemos utilizar una  **variable auxiliar**  `aux`  donde guardar uno de los valores temporalmente, mientras hacemos el cambio de variables:
```js
// Sin desestructuración
let a = 10;
let b = 5;

let aux = a;
a = b;
b = aux;
```
Sin embargo, si utilizamos desestructuración, este ejemplo es mucho más sencillo:
```js
// Con desestructuración
let a = 10;
let b = 5;

[a, b] = [b, a];
```
Utilizamos la misma estrategia explicada en el apartado anterior, sólo que en este caso los arrays sólo se están utilizando para hacer la operación de una sola vez, lo único que termina existiendo son las variables  `a`  y  `b`.

#### _c) Spread/rest_
Aunque es una funcionalidad individual, el  **spread**  /  **rest**  se suele utilizar mucho con la desestructuración y resulta un sistema muy cómodo y versátil en Javascript.

Para explicar el  **spread**  vamos a crear una función muy sencilla e ilustrar el ejemplo. Dicha función se llamará  `debug()`  y recibirá un parámetro  `param`, el cuál se imprimirá por consola mediante un  `console.log()`:
```js
function debug(param) {
  console.log(param);
}

// O lo que es lo mismo:
const debug = (param) => console.log(param);
```
Como ves, muy sencillo. Sin embargo, vamos a hacer un pequeño cambio, primero en el  `param`  que pasamos por parámetro a la función, y luego en otro ejemplo, en el  `param`  que utilizamos en el  `console.log()`, en el cuerpo de la función.

En primer lugar, colocaremos los  `...`  en el  `param`  del  `console.log()`:
```js
const debug = (param) => console.log(...param);
const array = [1, 2, 3, 4, 5];
debug(array);

// 1 2 3 4 5
```
Analicemos lo que ha ocurrido. Le hemos pasado un  **array de 5 elementos**  a la función  `debug()`  la cuál  **ha desestructurado**  el array y lo ha  **expandido**  en elementos individuales.

Sin embargo, veamos en el siguiente ejemplo, como colocamos los  `...`  en los parámetros de la función. Luego, al llamar a la función  `debug()`  le pasamos los 5 datos individuales:
```js
const debug = (...param) => console.log(param);
debug(1, 2, 3, 4, 5);

// [1, 2, 3, 4, 5]
```
En este caso, el  `...param`  está  **agrupando**  esas 5 variables en un array.

Si aún no lo vemos claro, repasemos uno de los primeros ejemplos de este artículo. Ahora vamos a hacer una pequeña modificación para utilizar los  `...`  en  **modo rest**  (_agrupación de varios elementos individuales, en un array_):

```js
const elements = [5, 4, 3, 2];
const [first, ...rest] = elements;  // first = 5, rest = [4, 3, 2]
```
Observa que el primer elemento del array se guarda en la variable  `first`, sin embargo, el resto de valores, se almacena en la variable  `rest`  y se agrupa en un array, de modo que  `rest`  contiene el array  `[4, 3, 2]`.

#### _d) Reestructuración de arrays_

Aprovechando estas características que hemos visto de desestructuración, también podríamos aprovecharlas para  **reestructurar**  un array y  **recrear arrays**. Veámoslo con un ejemplo.

Tenemos un array de 2 elementos  `[3, 4]`  y queremos aprovecharlo para crear un nuevo array del  `1`  al  `5`. Vamos a hacer uso de la desestructuración para reaprovecharlo:
```js
const pair = [3, 4];

// Usando desestructuración + spread
const complete = [1, 2, ...pair, 5];  // [1, 2, 3, 4, 5]

// Sin usar desestructuración
const complete = [1, 2, pair, 5];     // [1, 2, [3, 4], 5]
```
En este caso, tendríamos que  `complete`  es el nuevo array  `[1, 2, 3, 4, 5]`  que buscábamos si usamos la desestructuración, pero ten en cuenta que si no utilizaramos el  `...`  previo al  `pair`, conseguiríamos algo muy diferente:  `[1, 2, [3, 4], 5]`.

#### B ) Desestructuración de objetos
#### _a) Casos básicos_
Empecemos por el caso más sencillo. Imaginemos que tenemos una estructura de datos que es un objeto. Utilizando la desestructuración de objetos podemos  **separar**  en variables las propiedades que teníamos en el objeto:
```js
const user = {
  name: "Manz",
  role: "streamer",
  life: 99
}

const { name, role, life } = user;

console.log(name);
console.log(role, life);
```

En este ejemplo, separamos las propiedades  `name`,  `role`  y  `life`  en variables individuales, «sacándolas» de  `user`. Observa también, que en lugar de hacer varios  `console.log()`  como tenemos en las dos últimas líneas, podemos hacer lo siguiente:
```js
console.log({ name, role, life });
```
En esta línea, «volvemos a estructurar» en un objeto, uniendo las diferentes variables en un objeto a la hora de mostrarlo por consola.

Además, ten en cuenta que también es posible renombrar las propiedades si lo deseamos:
```js
const { name, role: type, life } = user;

console.log({ name, type, life });
```
Ten en cuenta que, para los casos en los que una de esas propiedades no exista (_o tenga un valor undefined_), también podemos establecerle un valor por defecto como solemos hacer en los parámetros de una función, de la siguiente forma:
```js
const { name, role = "normal user", life = 100 } = user;

console.log({ name, role, life });
```
Esto hará que, si no existe la propiedad  `role`  en el objeto  `user`, se cree la variable  `role`  con el  `"normal user"`.

####  _b) Reestructurando nuevos objetos_
Esta característica de  **desestructuración**  podemos aprovecharla a nuestro favor, para reutilizar objetos y  **recrear nuevos objetos**  a partir de otros, basándonos en objetos ya existentes, añadiéndole nuevas propiedades o incluso sobreescribiendo antiguas.

Observa el siguiente ejemplo:
```js
const user = {
  name: "Manz",
  role: "streamer",
  life: 99
}

const fullUser = {
  ...user,
  power: 25,
  life: 50
}
```
En este ejemplo, creamos un nuevo objeto  `fullUser`  con las mismas propiedades de  `user`, sin embargo, además de poseer las anteriores, añadimos la nueva propiedad  `power`  y sobreescribimos la propiedad  `life`  con el valor  `50`.

> Ten en cuenta que en el caso de hacer  `...user`  al final (_en lugar de al principio_), le estarías dando preferencia a las propiedades de  `user`, que sobreescribirían las propiedades definidas anteriormente en el caso de coincidir.

#### _c) Haciendo copias de objetos_
Hasta ahora hemos puesto ejemplos muy sencillos, donde siempre entran en juego valores primitivos (_números, strings, booleanos..._), con los que no hay mucho problema porque en Javascript se pasan  **por valor**. Sin embargo, valores más complejos (_no primitivos: objetos, arrays, etc..._) se  **pasan por referencia**.

Vamos a explicar esto partiendo del ejemplo anterior:
```js
const user = {
  name: "Manz",
  role: "streamer",
  life: 99,
  features: ["learn", "code", "paint"]
}

const fullUser = {
  ...user,
  power: 25,
  life: 50
}
```
Observa que ahora tenemos en  `user`  una propiedad  `features`  que contiene un array , el cual es un tipo de dato más complejo en Javascript. Ahora fijémonos en el objeto  `fullUser`. Cuando hacemos la desestructuración  `...user`, estamos separando todas las propiedades de  `user`  y añadiéndolas a nuestro  `fullUser`  una por una.

Todas las propiedades originales se pasan por valor (_se copia el valor en el nuevo objeto_), sin embargo, el array es un tipo de dato complejo, y Javascript lo que hace es poner una referencia al valor original. En  **resumen**, los tipos de datos complejos  **no son copias**,  **son referencias**  (_algo así como accesos directos_).

Vamos a verlo en código, partiendo del ejemplo anterior:
```js
console.log(user.features);       
// ["learn", "code", "paint"]
console.log(fullUser.features);   
// ["learn", "code", "paint"]

fullUser.features[0] = "program";

console.log(fullUser.features);   
// ["program", "code", "paint"]
console.log(user.features);       
// ["program", "code", "paint"]
```

Como se puede ver, hemos cambiado el primer elemento del array  `features`  del objeto  `fullUser`, sin embargo, si comprobamos el contenido del objeto  `user`, comprobaremos que también ha cambiado. Esto ocurre porque realmente la propiedad  `features`  del objeto  `fullUser`  es una referencia a la propiedad  `features`  del objeto  `user`, y es realmente la que se está modificando, alterando así ambos objetos.

Para solucionar esto, podemos hacer lo siguiente:
```js
const user = {
  name: "Manz",
  role: "streamer",
  life: 99,
  features: ["learn", "code", "paint"]
}

const fullUser = {
  ...structuredClone(user),
  power: 25,
  life: 50
}
```

Observa que la diferencia es que, en lugar de hacer el  `...user`, utilizamos la función  `structuredClone()`  a la cuál le pasamos el objeto a copiar. Esta función hará, ahora si, una copia, devolviendo un nuevo objeto,  **y no la referencia**.

Podemos comprobarlo haciendo lo mismo de antes:
```js
console.log(user.features);       
// ["learn", "code", "paint"]
console.log(fullUser.features);   
// ["learn", "code", "paint"]

fullUser.features[0] = "program";

console.log(fullUser.features);   // ["program", "code", "paint"]
console.log(user.features);       // ["learn", "code", "paint"]
```

Comprueba que, ahora sí, el objeto modificado ha sido  `fullUser`, sin embargo,  `user`  no ha sido alterado.

#### _d) Estructuras anidadas_
Como ves, esto suele pasar sobre todo cuando tenemos estructuras anidadas. Imaginemos que tenemos el siguiente objeto:
```js
const user = {
  name: "Manz",
  role: "streamer",
  attributes: {
    height: 183,
    favColor: "blueviolet",
    hairColor: "black"
  }
}
```

Si queremos «sacar» la propiedad  `attributes`  podríamos hacerlo como vimos anteriormente, y al ser propiamente un objeto, lo extraeríamos como tal. Sin embargo, si queremos sacar una de sus propiedades, podemos hacerlo de la siguiente forma:
```js
// Extraemos propiedad attributes (objeto con 3 propiedades)
const { attributes } = user;
console.log(attributes);

// Extraemos propiedad height (number)
const { attributes: { height } } = user;
console.log(height);

// Extraemos propiedad height (number) y la cambiamos por nombre size
const { attributes: { height: size } } = user;
console.log(size);
```

#### _e) Desestructuración (rest)_

Al igual que vimos en el tema de desestructuración con arrays, podemos hacer las operaciones equivalentes con objetos. Por ejemplo, observa como hacemos una operación  **rest**:
```js
const user = {
  name: "Manz",
  role: "streamer",
  life: 99
}

const { name, ...rest } = user;
```

En este caso, la propiedad  `name`  la desestructuramos como variable y en el caso de  `rest`  la desestructuramos como un objeto que contiene las propiedades  `role`  y  `life`.

#### _e) Parámetros desestructurados_
La  **desestructuración de parámetros**  es algo muy interesante a la hora de simplificar código, ya que podemos separar en variables individuales un objeto que en un ámbito específico es muy complejo de utilizar, y sería mucho más sencillo usarlo como variable.

Esto se ve mejor en un ejemplo, partamos del siguiente código:
```js
const user = {
  name: "Manz",
  role: "streamer",
  life: 99
}

function show(data) {
  const stars = "⭐".repeat(data.life / 20);
  return `Nombre: ${data.name} (${data.role}) ${stars}`;
}

show(user);   // "Nombre: Manz (streamer) ⭐⭐⭐⭐"
```

El punto clave en este ejemplo es el parámetro  `data`  de la función  `show()`. Localiza donde se define y donde lo utilizamos en el interior de la función  `show`. Ahora, lo que vamos a hacer es desestructurar los parámetros para que sea más fácil de escribir:
```js
const user = {
  name: "Manz",
  role: "streamer",
  life: 99
}

function show({ name, role, life }) {
  const stars = "⭐".repeat(life / 20);
  return `Nombre: ${name} (${role}) ${stars}`;
}

show(user);   // "Nombre: Manz (streamer) ⭐⭐⭐⭐"
```
Como ves, en lugar de definir  `data`  en los parámetros, desestructuramos definiendo sólo las propiedades que vamos a utilizar, en este caso todas, por lo que establecemos  `{ name, role, life }`. Luego, en su interior, en lugar de estar indicando el prefijo  `data.`  continuamente, hacemos simplemente referencia a la variable.

Si lo necesitasemos, también podríamos usar  **rest**  en este caso.

> Recuerda que la  **desestructuración**  solo funciona para  **estructuras de datos**. Si tienes un objeto que contiene  **métodos**  o  **elementos del DOM**, por ejemplo, no se copiarán y lanzará una excepción.

_Fuentes utilizadas:_
[MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
[FreeCodeCamp](https://www.freecodecamp.org/espanol/news/desestructuracion-de-arreglos-y-objetos-en-javascript/)
[LenguajeJS](https://lenguajejs.com/javascript/objetos/desestructuracion-objetos/)


### 5) ¿Qué hace el operador de extensión en JS?
El **operador spread** que incorpora ECMAScript 6 en JavaScript es un operador que simplifica la recogida de valores en una estructura de datos. Su representa con tres puntos:`...`

> La definición que nos da MDN es: "La sintaxis spread permite que un iterable, como una expresión de matriz o una cadena, se expanda en lugares donde se esperan cero o más argumentos (para llamadas de función) o elementos (para literales de matriz), o que una expresión de objeto se expanda en lugares donde se esperan cero o más pares clave-valor (para literales de objeto)".

Al igual que el operador  _rest_, del que ya hemos hablado, utiliza la misma sintaxis de los tres puntos seguidos. Veamos algunos ejemplos en distintos tipos de casos:
#### _Copiar una matriz_

Podemos utilizar el operador spread para copiar arrays:  

```js
let animales = ['perro', 'caballo', 'gato', 'oso', 'jirafa'];
console.log(animales); 
// Resultado -> 'perro', 'caballo', 'gato', 'oso', 'jirafa'

let copiaDeAnimales = [...animales];
console.log(copiaDeAnimales); 
// Resultado -> 'perro', 'caballo', 'gato', 'oso', 'jirafa'
```

#### _Copiar una matriz y agregarle elementos_

Podemos hacer copias de arrays y además añadir elementos al array, tanto al principio como al final de éste.  
```js
let poblaciones = ['Benicasim', 'Castellón', 'Alcocebre'];
console.log(poblaciones);
// Resultado -> ["Benicasim", "Castellón", "Alcocebre"]

let nuevasPoblaciones = ['Oropesa', ...poblaciones];
console.log(nuevasPoblaciones);
// Resultado -> ["Oropesa", "Benicasim", "Castellón", "Alcocebre"]

let masPoblacionesNuevas = [...poblaciones, 'Madrid'];
console.log(masPoblacionesNuevas);
// Resultado -> ["Benicasim", "Castellón", "Alcocebre", "Madrid"]

```

#### _Concatenar matrices_

De una forma sencilla, podemos concatenar arrays (esto lo vemos en el artículo:  
```js
let peces = ['emperador', 'salmón'];
let insectos = ['hormiga', 'mosquito'];
console.log([...peces, ...insectos]);
// Resultado -> ["emperador", "salmón", "hormiga", "mosquito"]
```

Esto también funciona con matrices de diferentes tipos de datos, por ejemplo:  
```js
let numeros = [1, 2, 3];
let meses = ['enero', 'febrero', 'marzo'];
console.log([...numeros, ...meses]);
// Resultado -> [1, 2, 3, "enero", "febrero", "marzo"]

```

#### _Funciones_
```js
let algunosNumeros = [12, 56, 88];

const addNumeros = (a, b, c) => {
    console.log(a + b + c);
}

addNumeros(...algunosNumeros);
// Resultado -> 156

```

#### _Copiar objetos_
```js
const usuario = {
    nombre: 'Alex',
    apellido: 'Tomás',
    edad: 40
}

const copiaDeUsuario = {...usuario};
console.log(copiaDeUsuario);
// Resultado:
// Object {
//   apellido: "Tomás",
//   edad: 40,
//   nombre: "Alex"
// }

```

#### _Concatenar y añadir nuevas propiedades a un objeto_

Tal como se puede hacer con los arrays, pasa con los objetos:  
```js
const coche = {
    marca: 'Peugeot',
    modelo: '207',
}
const caracteristicas = {
    color: 'Azul',
    cv: '115',
}

const automovil = {...coche, ...caracteristicas};
console.log(automovil);
// Resultado
// Object {
//   color: "Azul",
//   cv: "115",
//   marca: "Peugeot",
//   modelo: "207"
// }

const extras = {...automovil, 'aacc': true };
console.log(extras);
// Resultado
// Object {
//   aacc: true,
//   color: "Azul",
//   cv: "115",
//   marca: "Peugeot",
//   modelo: "207"
// }
```
_Fuentes utilizadas:_
[MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
[Arsys](https://www.arsys.es/blog/operador-propagacion-spread-javascript)
[Javascript.info](https://es.javascript.info/rest-parameters-spread)
[Dev.to](https://dev.to/alextomas80/el-operador-spread-en-javascript-12hc)

### 6) ¿Qué es la programación orientada a objetos?
La **Programación Orientada a Objetos** (_POO, o en inglés OOP_) es un estilo de programación muy utilizado, donde creas y utilizas estructuras de datos de una forma **muy similar a la vida real**, lo que facilita considerablemente la forma de planificar y preparar el código de tus programas o aplicaciones.

Cuando comenzamos a programar, nuestros ejemplos son bastante sencillos y faciles de controlar y modificar. Sin embargo, a medida que tenemos que programar cosas más complejas, todo se vuelve más complicado de organizar. Uno de los problemas más faciles de observar, es que comenzamos a tener una gran cantidad de variables y funciones, que al estar inconexas en nuestro código, es fácil que al seguir añadiendo más variables y funciones, nuestro código se descontrole y se vuelva muy difícil de entender.

Por esa razón, necesitamos una forma de organizar las variables y constantes, las funciones y tenerlo todo bien agrupado, de modo que con el tiempo, sea sencillo de entender, modificar y ampliar. Esa agrupación, en programación, se denomina  **Clase**.

El concepto de  **orientación a objetos**  se ve muy claro cuando tenemos en nuestra mente el concepto de  **Clase**. Todos los elementos relacionados con esa Clase los vamos a incluir en su interior. Por un lado, las variables y constantes que teníamos «sueltas» en nuestro programa, las agruparemos dentro de una clase, donde también incluiremos todas las funciones.

> Las variables y constantes incluidas en una clase se denominan  **propiedades**, y se utilizan para guardar información relacionada (_se suele denominar estado_). Por otro lado, las funciones incluidas en una clase se denominan  **métodos**  y se utilizan para realizar una acción relacionada con la clase.

Piensa, por ejemplo, en el protagonista (_héroe_) de un juego. Tiene una serie de **variables** relacionadas con él (_vidas, fuerza, energía, etc..._), pero también tiene una serie de **funciones** relacionadas con él (_hablar, disparar, curar, etc..._). Todas ellas, las podríamos agrupar en una clase porque tienen relación con ese concepto de **personaje**.

Sin embargo, el concepto de **Clase** es un concepto abstracto. En el juego, por ejemplo, podríamos tener dos héroes que podemos elegir al principio. Ambos héroes tienen los mismos atributos y funciones, pero son dos personajes diferentes. Por esa razón, en la **programación orientada a objetos** se tiene un concepto llamado **Clase** y otro concepto llamado **Objeto**.

El primero de ellos, la **Clase** se refiere al concepto abstracto de personaje, mientras que el segundo de ellos, el **objeto** se refiere a un elemento **particular**. Por ejemplo, la **clase** podría ser `Personaje`, mientras que los **objetos** serían `Mario` y `Luigi`, ya que ambos se basan en un `Personaje`, pero tienen sus detalles particulares (_Mario podría tener más vida, o Luigi más energía, diferentes velocidades, etc..._).

Todo esto puede complicarse bastante, pero una vez sentadas estas bases, ya podemos comenzar a ver un poco de código para entender como funciona la **Programación orientada a objetos** en Javascript.

Se le llama **instanciar una clase**, **crear un objeto** o **crear una instancia** a la acción de crear un nuevo objeto basado en una clase particular. Lo veremos mejor con un ejemplo gráfico:

![Creación de objetos a partir de clases](https://lenguajejs.com/javascript/oop/clases/clases-objetos.png) 

Sin embargo, **JavaScript tiene una POO no basada en clases, sino que es un lenguaje con POO basado en prototipos**.

Según la documentación de Mozilla:

>   
> "Un  [lenguaje basado en prototipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Details_of_the_Object_Model#lenguajes_basados_en_clases_vs._basados_en_prototipos)  toma el concepto de  _objeto prototípico_, un objeto que se utiliza como una plantilla a partir de la cual se obtiene el conjunto inicial de propiedades de un nuevo objeto."

La **Programación basada en prototipos**,​ también llamada **programación basada en instancias** o **classless**, es un estilo de programación orientada a objetos en el cual **los objetos no son creados mediante la instanciación de clases sino mediante la clonación de otros objetos**. De esta forma los objetos ya existentes pueden servir de prototipos para los que el programador necesite crear.

Veámoslo con un ejemplo:
 ```javascript
let person = {
    nombre: "Juan",
    apellido: "Pérez"
}
console.log(person.nombre);
console.log(person.apellido);
// Resultado esperado:
// Juan
// Pérez
```
Ello se debe porque **en JavaScript, a cada objeto se le hereda un prototipo, que es otro objeto de donde toma propiedades y métodos**.  Esto permite a los objetos compartir comportamiento entre sí de manera eficiente, en lugar de tener que definir todas sus propiedades y métodos individualmente.  

Este prototipo por defecto es el objeto `Object.prototype`. En el ejemplo anterior, `person` tiene propiedades (`nombre` y `apellido`), pero no métodos. Si intentamos llamar a un método que no está definido en tu objeto `person`, JavaScript buscará en el objeto `Object.prototype` (u otro prototipo de su cadena de objetos más alta) para ver si lo encuentra allí.

Si desglosamos el objeto _prototype_, nos dará la siguiente imagen:
![prototype](https://www.freecodecamp.org/espanol/news/content/images/2021/01/obj-prototype.png) 

Verás un conjunto de propiedades en el constructor `Object`. Todas estas propiedades provienen del _prototipo_ `Object` global.

En otras palabras, todos los objetos tienen acceso al prototipo de `Object`. No poseen estas propiedades, pero se les concede acceso a las propiedades del prototipo.

Vamos a ver ahora algunas de las diferencias más importantes entre la POO basada en Clases y la basada en prototipos:
#### Comparación de los prototipos y modelos de clase

_**Objetos de clases:**_
-   Una clase definida por su código fuente es estática.
-   Representa una definición abstracta del objeto.
-   Cada objeto es una instancia de una clase.
-   El legado se encuentra en las clases.

_**Objetos prototipos:**_

-   Un prototipo definido en su código fuente es mutable.
-   Es en sí mismo un objeto, así como otros.
-   Tiene una existencia física en la memoria.
-   Puede ser modificado y llamado.
-   Debe ser nombrado.
-   Un prototipo puede ser visto como un modelo ejemplar de una familia objeto.
-   Un objeto hereda propiedades (valores y métodos) de su prototipo.

#### La herencia en el Javascript moderno
Finalmente, JavaScript introdujo la palabra clave  `class`  en ECMAScript 2015. Hace que JavaScript parezca un lenguaje POO. Pero solo es azúcar sintáctico sobre la técnica de creación de prototipos existente. Continúa con la creación de prototipos en segundo plano, pero hace que el cuerpo exterior parezca POO. Ahora veremos cómo es posible.

El siguiente ejemplo es un uso general de una  `class`  en JavaScript:

```javascript
class Animales {
    constructor(nombre, especie) {
        this.nombre = nombre;
        this.especie = especie;
    }
    canta() {
        return `${this.nombre} puede cantar`;
    }
    baila() {
        return `${this.nombre} puede bailar`;
    }
}

let lobo = new Animales("Bongo", "Peludo");
console.log(lobo);
```

Este es el resultado en consola:

![class-Animales](https://www.freecodecamp.org/espanol/news/content/images/2021/01/class-Animales.png)


El  **`<prototype>`** hace referencia al prototipo de  `Animales`  (que a su vez hace referencia al prototipo de  `Object`).

A partir de esto, podemos ver que el constructor define las características principales, mientras que todo lo que está fuera del constructor (`canta()`  y  `baila()`) son las características adicionales.

_Fuentes utilizadas_:
[FreeCodeCamp](https://www.freecodecamp.org/espanol/news/programacion-orientada-a-objectos-en-javascript-explicado-con-ejemplos/)
[Wikipedia](https://es.wikipedia.org/wiki/Programaci%C3%B3n_basada_en_prototipos)
[Platzi](https://platzi.com/tutoriales/2332-javascript-poo/21297-programacion-orientada-a-objetos-en-javascript-3/)
[MDN Web Docs](https://developer.mozilla.org/es/docs/Learn/JavaScript/Objects/Object_prototypes)


### 7) ¿Qué es una promesa en JS?
JavaScript es un lenguaje de programación que destaca por su versatilidad y eficacia, lo que se debe en parte a su capacidad de realizar **operaciones asincrónicas**. Al ser «**_single threaded_**» (un solo hilo), **sólo puede ejecutar una acción al mismo tiempo**, y para ello, el uso de promesas facilita, en buena medida, el control de flujos de datos asíncronos en una aplicación.

Antes de las promesas de JavaScript, las operaciones como las solicitudes de red o la lectura de archivos se manejaban utilizando **callbacks**, lo que podía llevar a un código confuso y anidado (también conocido como «callback hell»). Las **promesas** se diseñaron para resolver precisamente el problema de **asincronía** de una forma mucho más elegante y práctica que por ejemplo, utilizando **funciones callbacks** directamente. 

Como su propio nombre indica, una  **promesa**  es algo que, en principio pensamos que se va a cumplir, pero en el futuro pueden ocurrir varias cosas:
![enter image description here](https://lenguajejs.com/javascript/asincronia/promesas/promises.png)

-   La promesa  **se cumple**  (_promesa resuelta_)
-   La promesa  **no se cumple**  (_promesa rechazada_)
-   La promesa se queda en un  **estado incierto**  indefinidamente (_promesa pendiente_)

Con estas sencillas bases, podemos entender el funcionamiento de una promesa en Javascript. Antes de empezar, también debemos tener claro que existen dos partes importantes de las promesas:  **como consumirlas**  (_utilizar promesas_) y  **como crearlas**  (_preparar una función para que use promesas y se puedan consumir_).

### 7) ¿Qué es una promesa en JS?
JavaScript es un lenguaje de programación que destaca por su versatilidad y eficacia, lo que se debe en parte a su capacidad de realizar **operaciones asincrónicas**. Al ser «**_single threaded_**» (un solo hilo), **sólo puede ejecutar una acción al mismo tiempo**, y para ello, el uso de promesas facilita, en buena medida, el control de flujos de datos asíncronos en una aplicación.

Antes de las promesas de JavaScript, las operaciones como las solicitudes de red o la lectura de archivos se manejaban utilizando **callbacks**, lo que podía llevar a un código confuso y anidado (también conocido como «callback hell»). Pero ... 

#### ¿Y qué es un callback y qué significa la asincronía de JS?
Los callbacks (a veces denominados _funciones de retrollamada o funciones callback_) no son más que un tipo de **funciones** que se pasan por parámetro a otras funciones. El objetivo de esto es tener una forma más reutilizable de escribir funciones, que además entra bastante en consonancia con el concepto de asincronía de Javascript.

Veámoslo con un ejemplo. Imaginemos el siguiente bucle tradicional para recorrer un  array:
```js
const list = ["A", "B", "C"];

for (let i = 0; i < list.length; i++) {
  console.log("i=", i, " list=", list[i]);
}
```
Ahora veamos, como podemos hacer este mismo bucle utilizando el método  `forEach()`   al cuál le pasamos una función callback:
```js
const list = ["A", "B", "C"];

function action(element, index) {
  console.log("i=", index, "list=", element);
}

list.forEach(action);
```

Y esto se suele reescribir habitualmente de la siguiente forma:
```js
const list = ["A", "B", "C"];
list.forEach((element, index) => {
  console.log("i=", index, "list=", element)
});
```
Lo importante de este ejemplo es que se vea que la  **función callback**  que le hemos pasado por parámetro a  `forEach()`  se va a ejecutar por cada uno de los elementos del array, y en cada iteración de dicha  **función callback**, los parámetros  `element`  e  `index`  van a tener un valor especial:

-   `element`  es el elemento del array
-   `index`  es el índice (_posición_) del array

Una vez entendido esto, vamos a profundizar un poco con las  **funciones callbacks**  utilizadas para realizar tareas asíncronas. Probablemente, el caso más fácil de entender es utilizar un temporizador mediante la función  `setTimeout(``callback,` `time)`.

Dicha función nos exige  **dos parámetros**:

-   La función  `callback`  a ejecutar
-   El tiempo  `time`  que esperará antes de ejecutarse

Observa el siguiente ejemplo. Simplemente, le decimos a  `setTimeout()`  que ejecute la  **función callback**  que le hemos pasado por primer parámetro cuando transcurran  `2000`  milisegundos (_es decir, 2 segundos_):
```js
function action() {
  console.log("He ejecutado la función");
}
setTimeout(action, 2000);
```

Utilizando  arrow functions se puede simplificar el callback y hacerlo más fácil de escribir:
```js
setTimeout(() => {
  console.log("He ejecutado la función");
}, 2000);
```
En cualquiera de los casos, lo importante es darse cuenta que estamos usando una  **función callback**  para pasársela a  `setTimeout()`, que es otra función. En este caso, se trata de «programar» un suceso que ocurrirá en un momento concreto del futuro, pero muchas veces desconociendo cuando se producirá exactamente (_o incluso si se llegará a producir_).

Si probamos el código que verás a continuación, comprobarás que el segundo  `console.log()`  se ejecutará  **antes**  que el primero, dentro del  `setTimeout()`, mostrando primero  `Código síncrono`  y luego  `Código asíncrono`  en la consola del navegador:
```js
setTimeout(() => {
  console.log("Código asíncrono.");
}, 2000);

console.log("Código síncrono.");
```

El último  `console.log`  del código se ejecuta primero (_forma parte del flujo principal de ejecución del programa_). El  `setTimeout()`  que figura en una línea anterior, aunque se ejecuta antes, pone en espera a la función callback, que se ejecutará cuando se cumpla una cierta condición (_transcurran 2 segundos desde ese momento_).

Esto puede llegar a sorprender a desarrolladores que llegan de otros lenguajes considerados  **bloqueantes**. Javascript sin embargo se considera un lenguaje  **asíncrono y no bloqueante**. ¿Qué significa esto? Al ejecutar la línea del  `setTimeout()`, el programa no se queda bloqueado esperando a que terminen los 2 segundos y se ejecute la función callback, sino que continúa con el flujo general del programa para volver más adelante cuando sea necesario a ejecutar el  `callback`, aprovechando así mejor el tiempo y  **realizando tareas de forma asíncrona**.


#### Asincronía con callbacks

Las  **funciones callback**  pueden utilizarse como un primer intento de manejar la asincronía en un programa. De hecho, eran muy utilizadas en la época dorada de  [jQuery](https://jquery.com/), donde muchas funciones o librerías tenían una estructura similar a esta (_en jQuery se usaba algo similar_):

```js
function doTask(number, callback) {
  /* Código de la función */
}

doTask(42, function(err, result) {
  /* Trabajamos con err o result según nos interese */
});
```

Observa que  `doTask()`  es la función que realiza la tarea en cuestión. Puede tener los parámetros que se consideren adecuados, como cualquier otra función, la diferencia es que establecemos un  `callback`  que usaremos para controlar lo que se debe hacer.

Más adelante, llamamos a la función  `doTask()`  y en su parámetro  `callback`  pasamos una función con dos parámetros;  `err`  y  `result`. El primero de ellos,  `err`, utilizado para controlar un error y el segundo de ellos,  `result`, utilizado para manejar los valores devueltos.

Vamos a utilizar el ejemplo del  **lanzamiento de 10 dados**  para adaptarlo a funciones callbacks. En primer lugar, veamos la implementación de la función  `doTask`:

```js
const doTask = (iterations, callback) => {
  const numbers = [];

  for (let i = 0; i < iterations; i++) {
    const number = 1 + Math.floor(Math.random() * 6);
    numbers.push(number);
    if (number === 6) {
      callback({
        error: true,
        message: "Se ha sacado un 6"
      });
      return;
    }
  }

  /* Termina bucle y no se ha sacado 6 */
  return callback(null, {
    error: false,
    value: numbers
  });
}
```

Como se puede ver, estamos utilizando  arrow functions  para definir la función  `doTask()`. Le pasamos un parámetro  `iterations`  que simplemente indica el número de iteraciones que tendrá el bucle (_número de lanzamientos del dado_). Por otro lado, el segundo parámetro es nuestro  `callback`, que recordemos que es una función, por lo que podremos ejecutarla en momentos concretos de nuestro código. Lo hacemos en dos ocasiones:

-   En el  `if`  cuando  `number`  es  `6`  (_detectamos como error cuando obtenemos un 6_). Le pasamos un objeto por parámetro que contiene un  `error`  y  `message`, el mensaje de error.
    
-   Tras el  `for`, con dos parámetros. El primer parámetro:  , ya que en este caso no hay error. El segundo parámetro: un objeto que contiene un campo  `value`  con el array de resultados.
    

Teniendo claro esto, veamos la llamada a la función  `doTask()`, donde le pasamos esa función  `callback`  e implementamos el funcionamiento, que en nuestro caso serán dos simples  `console.error()`  y  `console.log()`:

```js
doTask(10, function(err, result) {
  if (err) {
    console.error("Se ha sacado un ", err.message);
    return;
  }
  console.log("Tiradas correctas: ", result.value);
});
```

Esto es una forma clásica donde utilizamos una  **función callback**  para gestionar la asincronia y facilitar la reutilización, pudiendo reutilizar la función con la lógica, aplicando diferentes  **funciones callback**  según nos interese.

> Observa que aunque en este ejemplo se ha utilizado un parámetro  `err`  y otro  `result`  en el callback para gestionar un objeto de error y un objeto de resultados, esto puede modificarse a gusto del desarrollador, aunque lo habitual suele ser este esquema.

#### Desventajas de los callbacks

A pesar de ser una forma flexible y potente de controlar la asincronía, que permite realizar múltiples posibilidades, las  **funciones callbacks**  tienen ciertas desventajas evidentes. En primer lugar, el código creado con las funciones es algo caótico y (_quizás subjetivamente_) algo feo. Por ejemplo, el tener que pasar un _null_ por parámetros en algunas funciones, no es demasiado elegante.

Pero sobre todo, uno de los problemas evidentes viene a la hora de tener que gestionar la asincronía varias veces en una misma función, donde al introducir varias funciones con callbacks en su interior, conseguimos una  **estructura anidada**  similar a la siguiente:

![Callback Hell](https://lenguajejs.com/javascript/asincronia/callbacks/ryuu-callback.gif)

La forma triangular que produce es conocida como  **Callback Hell**  o  **Pyramid of Doom**, debido a su forma, resultando un código muy poco elegante que se puede complicar demasiado de cara a la legibilidad. Es cuando entran en juego  **las promesas**, que veremos ahora mucho mejor.

#### Las promesas
Las **promesas** se diseñaron para resolver precisamente el problema de **asincronía** de una forma mucho más elegante y práctica que por ejemplo, utilizando **funciones callbacks** directamente. 

Como su propio nombre indica, una  **promesa**  es algo que, en principio pensamos que se va a cumplir, pero en el futuro pueden ocurrir varias cosas:
![enter image description here](https://lenguajejs.com/javascript/asincronia/promesas/promises.png)

-   La promesa  **se cumple**  (_promesa resuelta_)
-   La promesa  **no se cumple**  (_promesa rechazada_)
-   La promesa se queda en un  **estado incierto**  indefinidamente (_promesa pendiente_)

#### Estados posibles de una promesa en JavaScript

Una promesa tiene tres estados posibles:

#### a) Pendiente (pending)

El estado «Pendiente» (pending) es uno de los tres posibles estados en los que una promesa puede encontrarse en JavaScript.  **Una promesa está en estado pendiente cuando se crea, pero la operación asíncrona asociada aún no ha sido completada ni ha fallado.**  En otras palabras, la promesa está en espera de que la operación asíncrona se resuelva o se rechace.

Durante el estado «Pendiente», la promesa está en una especie de limbo. Aunque la operación asincrónica está en curso, la promesa misma no tiene acceso directo al resultado final ni al error que pueda ocurrir. Sin embargo, la promesa se mantiene receptiva a su futuro estado cumplido (**fulfilled**) o rechazado (**rejected**).

Cuando la operación asíncrona se completa satisfactoriamente, la promesa pasa del estado «Pendiente» al estado «Cumplido» (fulfilled). En este punto, el valor resultante de la operación se convierte en el resultado de la promesa y puede ser accedido mediante el método  **.then()**.

Por otro lado, si la operación asíncrona encuentra un error, la promesa cambia de estado «Pendiente» al estado «Rechazado» (rejected). En este caso, se llama al método  **reject()** en la definición de la promesa o en cualquier lugar donde se rechace explícitamente, y el error proporcionado se convierte en el motivo del rechazo. El manejo de errores se realiza comúnmente usando el método .**catch()**  o utilizando bloques  **try/catch**  en combinación con  **async/await** (que veremos en el siguiente apartado).

#### b) Cumplida (fulfilled)

Una promesa entra en el estado «Cumplida» cuando la operación asíncrona asociada se ha completado con éxito y ha producido un valor resultante.

En este estado, la promesa contiene el valor resultante de la operación asíncrona. Esto significa que la promesa ha cumplido su propósito y tiene un resultado con el que trabajar. Este valor puede ser cualquier tipo de dato, como un número, una cadena de texto, un objeto o incluso otra promesa. El valor cumplido se pasa como argumento a la función **resolve()** cuando se crea la promesa.

Para acceder al valor cumplido de una promesa, se utiliza el método  **.then()** y se proporciona una función que se ejecutará una vez que la promesa esté en el estado «Cumplida».

**Es importante destacar que una vez que una promesa está en el estado «Cumplida» no puede cambiar a otro.**  Esto significa que si una promesa se cumple con un valor, permanecerá en ese estado y no se puede volver a «Pendiente» ni cambiar a «Rechazada».

#### c) Rechazada (rejected)

Una promesa entra en el estado «Rechazada» cuando la operación asíncrona asociada ha fallado y se ha producido un error.

En este estado, la promesa contiene información sobre el motivo del fallo, es decir, el error que ocurrió durante la operación asíncrona. El motivo del rechazo se pasa como argumento a la función **reject()** cuando se crea la promesa.

Para manejar el estado «Rechazada» y el motivo del rechazo, se utiliza el método  **.catch()**  o se pueden manejar errores con bloques  **try/catch** en combinación con **async/await**.

#### Estructura básica de una promesa en JavaScript
Con estas sencillas bases, podemos entender el funcionamiento de una promesa en Javascript. Se puede crear una promesa con el  **constructor _Promise_**  y pasándole una función con dos parámetros:  _resolve_  y  _reject_, que nos deja decirle si ha sido resuelta o rechazada.

```javascript
const myPromise = new Promise((resolve, reject) => {
  // Aquí se realiza la operación asíncrona
  // Si la operación es exitosa, se llama a resolve(valor)
  // Si ocurre un error, se llama a reject(error)
});

myPromise
  .then(resultado => {
    // Manejar el resultado si la promesa se cumple
  })
  .catch(error => {
    // Manejar el error si la promesa es rechazada
  });

```

La función  **resolve** se utiliza para cumplir la promesa con un valor, mientras que la función  **reject** se utiliza para rechazar la promesa con un error.

Las promesas también permiten encadenar múltiples operaciones asíncronas usando el método  **.then()**, lo que hace que el código sea más legible y evita el anidamiento excesivo.

Por ejemplo:
```js
const promise = new Promise((resolve, reject) => { 
	const number = Math.floor(Math.random() * 12); 
	setTimeout(() => { 
		if (number > 4) { 
			resolve(number); 
		} else { 
			reject(new Error('Menor a 4')); 
		} 
	}, 2000); 
});
 
promise 
	.then(number => console.log(number)) 
	.catch(error => console.error(error));
```
En el ejemplo, hemos creado una promesa que se completará en  **2 segundos**. Si el número aleatorio que hemos generado es  **mayor a 4**, se resolverá; en caso contrario, se rechaza y se muestra un error.

#### En el Javascript moderno
Con las funciones modernas, adjuntamos nuestras funciones callback a las promesas de vueltas, formando una cadena de promesa:
```js
hazAlgo()
  .then(function (resultado) {
    return hazAlgoMas(resultado);
  })
  .then(function (nuevoResultado) {
    return hazLaTerceraCosa(nuevoResultado);
  })
  .then(function (resultadoFinal) {
    console.log("Obtenido el resultado final: " + resultadoFinal);
  })
  .catch(falloCallback);

```

Los argumentos a `then`son opcionales, y `catch(falloCallBack)`es un ataque para `then(null, falloCallBack)`. 

También es posible que veas esto expresado con funciones de flecha:
```js
hazAlgo()
  .then((resultado) => hazAlgoMas(resultado))
  .then((nuevoResultado) => hazLaTerceraCosa(nuevoResultado))
  .then((resultadoFinal) => {
    console.log(`Obtenido el resultado final: ${resultadoFinal}`);
  })
  .catch(falloCallback);

```

**Importante** : Devuelve siempre resultados, de otra forma las funciones callback no se encadenarán, y los errores no serán capturados.

#### Limpieza: finally

Al igual que hay una cláusula  `finally`  en un  `try {...} catch {...}`  normal, hay un  `finally`  en las promesas. La llamada  `.finally(f)`  es similar a  `.then(f, f)`  en el sentido de que  `f`  siempre se ejecuta cuando se resuelve la promesa: ya sea que se resuelva o rechace.

La idea de  `finally`  es establecer un manejador para realizar la limpieza y finalización después de que las operaciones se hubieran completado. Por ejemplo, detener indicadores de carga, cerrar conexiones que ya no son necesarias, etc.

Puedes pensarlo como el finalizador de la fiesta. No importa si la fiesta fue buena o mala ni cuántos invitados hubo, aún necesitamos (o al menos deberíamos) hacer la limpieza después.

El código puede verse como esto:

```js
new Promise ((resolve,reject) => {
  /* hacer algo y luego llamar a resolve o reject */
})
 // cuando la promesa concluye, no importa si con éxito o no`
  .finally(() => stop loading indicator)
  // así el indicador de carga siempre es detenido antes de que sigamos adelante
  .then(result => show result, err => show error)
```
#### Para qué sirven las promesas en JavaScript

Las promesas en JavaScript sirven para manejar operaciones asíncronas de manera más estructurada y legible. Cuando realizas tareas que no se completan de inmediato, como llamadas a API, lecturas de archivos o consultas a bases de datos,  **JavaScript necesita una forma de gestionar estas operaciones sin bloquear la ejecución del código**.

Las promesas cumplen varias funciones clave:

#### _Manejo del flujo asíncrono óptimo_

Te permiten escribir un código más limpio y comprensible al evitar el anidamiento excesivo de callbacks. En lugar de anidar múltiples callbacks, puedes encadenar métodos **.then()** de manera más legible.

#### _Gestión de errores_

Brindan un mecanismo más efectivo para manejar errores en operaciones asíncronas. Puedes usar el método **.catch()** para capturar errores que ocurren en cualquier parte de la cadena de promesas.

#### _Encadenamiento de operaciones_

Permiten encadenar múltiples operaciones asíncronas de una manera más intuitiva. El resultado de una promesa puede ser pasado como entrada a la siguiente promesa en la cadena utilizando el método .**then()**.

#### _Manejo de paralelismo_

Puedes utilizar constructores como  **Promise.all()**  y  **Promise.race()** para manejar múltiples promesas al mismo tiempo. El primero espera a que todas las promesas se cumplan antes de continuar, mientras que el segundo se resuelve tan pronto como una de las promesas se cumple.

#### _Legibilidad y mantenibilidad_

Las promesas hacen que el código asíncrono sea más fácil de leer y mantener, ya que proporcionan una estructura clara para manejar resultados exitosos y errores, en lugar de tener que rastrear flujos de control complejos en callbacks anidados.

#### _Compatibilidad con async/await_

Asimismo, forman la base de las funciones  **async**  y  **await,**  una característica introducida en versiones más recientes de JavaScript.  **async/await** simplifica aún más el manejo de código asíncrono al hacer que parezca código síncrono, mejorando la legibilidad.

_Fuentes utilizadas_
[MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Using_promises)
[Hubspot](https://blog.hubspot.es/website/promesas-javascript)
[LenguajeJS](https://lenguajejs.com/javascript/asincronia/promesas/)
[Arsys](https://www.arsys.es/blog/promesas-javascript)
[Javascript.info](https://es.javascript.info/promise-basics)

### 8) ¿Qué hacen async y await por nosotros?
Las palabras clave `async` y `await`, implementadas a partir de ES2017, son una sintaxis que simplifica la programación asíncrona, facilitando el flujo de escritura y lectura de código; por lo que es posible escribir código que funcione de forma asíncrona, pero que se lea y estructure de forma síncrona. `Async/await` funciona con código basado en Promises, pero oculta las promesas para que la lectura sea más fluida y sencilla de entender.

#### Funciones async
Comencemos con la palabra clave  `async`. Puede ser ubicada delante de una función como aquí:

```js
async function f(){
	return 1;
} 
```

La palabra “async” ante una función significa solamente una cosa: que la función siempre devolverá una promesa. Otros valores serán envueltos y resueltos en una promesa automáticamente.

Por ejemplo, esta función devuelve una promesa resuelta con el resultado de  `1`. Probémosla:

```js
async function f(){
	return 1;
}

f().then(alert); // 1
```
Podríamos explícitamente devolver una promesa, lo cual sería lo mismo:

```js
async function f(){
  return Promise.resolve(1);
}

f().then(alert); // 1
```

Entonces,  `async`  se asegura de que la función devuelva una promesa, o envuelve las no promesas y las transforma en una. Pero no solo eso. Hay otra palabra,  `await`, que solo trabaja dentro de funciones  `async`  y es muy interesante.

#### Await
`await`  hace que JavaScript espere hasta que la promesa responda y devuelve su resultado. La sintaxis:
```js
// funciona solamente dentro de funciones async
let value = await promise;
```
Aquí hay un ejemplo con una promesa que resuelve en 1 segundo:
```js
async function f(){
	let promise = new Promise((resolve,reject) => {
	    setTimeout(() => resolve("¡Hecho!"), 1000)
	});

	let result = await promise; // (*) espera a que se resuelva 

	alert(result); // "¡Hecho!"
}

f();
```

La ejecución de la función es pausada en la línea  `(*)`  y se reanuda cuando la promesa responde, con  `result`  volviéndose su resultado. Entonces el código arriba muestra “¡Hecho!” en un segundo.

Enfaticemos:  `await`  literalmente suspende la ejecución de la función hasta que se establezca la promesa, y luego la reanuda con el resultado de la promesa. Eso no cuesta ningún recurso de CPU, porque el motor de JavaScript puede hacer otros trabajos mientras tanto: ejecutar otros scripts, manejar eventos, etc.

Es simplemente una sintaxis más elegante para tener el resultado de una promesa que  `promise.then`, es más fácil de leer y de escribir. Por tanto, no son más que una forma de **azúcar sintáctico** para gestionar las promesas de una forma más similar a lo que suelen estar acostumbrados a interpretar los programadores en otros lenguajes.

Recordar también que no se puede usar  `await`  en funciones comunes. Si tratamos de usar  `await`  en una función no async, tendremos un error de sintaxis:

```js
function f() {
	let promise = Promise.resolve(1);
	let result = await promise; // Syntax error
}
```

Y esto lo recordamos porque es posible que obtengamos este error si olvidamos poner  `async`  antes de una función. Como se dijo, “await” solo funciona dentro de una función  `async`.

#### Resolviendo varias promesas

En el caso de múltiples promesas que se pueden hacer en paralelo (por ejemplo, algunos datos en diferentes  _endpoints_  REST), puedes usar  `async/await`  junto con  `Promise.all`:

```js
async function getUser(userId) {
 let response = await fetch(`https://api.com/api/user/${userId}`);
 let userData = await response.json();
 return userData;
}

let [user1, user2] = await Promise.all([getUser(1), getUser(2)])
```
#### ¿Hay diferencias entre .then() y async/await?

En términos de sintaxis, el método  `.then()`  posee una sintaxis con más sentido cuando se usa JavaScript de manera funcional, mientras que el flujo de declaraciones con  `async/await`  tiene sentido cuando se usa en métodos de clase.

`async/await`  surgió como una opción de "lectura más fácil" que  `.then()`, pero es importante tener en cuenta que  **estos métodos no son lógicamente equivalentes**: mientras que  `async/await`  realiza el procesamiento secuencialmente, las promesas con  `.then()`  se procesan en paralelo , lo que hace que este método sea más rápido.  `async/await`  simplifica la escritura y la interpretación del código, pero no es tan flexible y solo funciona con una Promesa a la vez.

Cómo resolver este tipo de casos, por ejemplo, solicitar una matriz de id de pedido de un cliente en particular de una tienda:

```js
async function getCustomerOrders(customerId) {
 const response = await fetch(`https://api.com/api/customer/${customerId}`)
 const customer = await response.json()

 return await Promise.all(customer.orders.map(async (orderId) => {
   const response = await fetch(`https://api.com/api/order/${orderId}`)
   const orderData = await response.json()
   return orderData.amount
 }))
}
```

En el caso anterior, usamos  `Promise.all`  para hacer las peticiones en paralelo, sin esperar a que vuelva la anterior para hacer la siguiente.

#### Iteraciones con async/await

Pero, ¿y si necesitamos manejar varias Promesas, pero no queremos hacerlo en paralelo? Un ejemplo clásico de esta situación es acceder a una base de datos con miles de registros. En este caso, no queremos que todas las solicitudes se realicen en paralelo, ya que el exceso de solicitudes simultáneas puede causar problemas de rendimiento e incluso la caída del servicio.

En este caso,  `async/await`  es más adecuado, ya que resolverá una Promesa a la vez.

```js
async function printCustomer(customerId){
 //lógica fictícia de la función
}

async function getAndPrintAllCustomers() {
 const sql = 'SELECT id FROM customers'
 const customers = await db.query(sql, [])
 for (const customer of customers) {
   await printCustomer(customer.id)
 }
}
```

En el caso anterior, no queremos hacer todas las solicitudes a la base de datos a la vez, sino secuencialmente.

#### Cómo usar Async/Await con manejo de errores

Podemos manejar errores usando un bloque try catch como este:

```jsx
const cargarDatos = async () => {
  try{
	  const url = "https://jsonplaceholder.typicode.com/todos/1";
	  const res = await fetch(url);
	  const datos = await res.json();
	  console.log(datos);
  } catch(err) {
    console.log(err)
  }
};

cargarDatos();
```

El try-catch anterior solamente manejará errores al obtener los datos, como una sintaxis incorrecta, nombres de dominio incorrectos, errores de red, etc.

Cuando quieras manejar un mensaje de error del código de respuesta de la API, puedes usar  `res.ok`  (  `res`  es la variable en la que se almacena la respuesta). Te dará un Boolean con el valor verdadero si el código de respuesta está entre 200 y 209.

```js
const cargarDatos = async () => {
  try{
	  const url = "https://jsonplaceholder.typicode.com/todos/qwe1";
	  const res = await fetch(url);
	  if(res.ok){ 
	    const datos = await res.json();
	    console.log(datos);
	  } else {
	    console.log(res.status); // 404
	  }
  } catch(err) {
    console.log(err)
  }
};

cargarDatos();

// OUTPUT
// 404
```

_Fuentes utilizadas_
[MDN Web Docs](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/async_function)
[FreeCodeCamp](https://www.freecodecamp.org/espanol/news/como-usar-async-await-para-escribir-un-codigo-mejor-en-javascript/)
[LenguajeJS](https://lenguajejs.com/javascript/asincronia/async-await/)
[Aluracursos](https://www.aluracursos.com/blog/asyncawait-en-javascript-que-es-y-cuando-usar-programacion-asincrona)
[KeepCoding](https://keepcoding.io/blog/async-y-await-en-javascript/)


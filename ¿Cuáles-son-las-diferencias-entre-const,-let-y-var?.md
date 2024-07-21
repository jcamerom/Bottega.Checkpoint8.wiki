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
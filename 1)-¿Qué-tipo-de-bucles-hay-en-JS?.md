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

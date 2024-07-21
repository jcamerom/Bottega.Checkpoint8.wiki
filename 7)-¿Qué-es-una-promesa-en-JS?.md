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

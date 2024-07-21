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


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


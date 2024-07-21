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

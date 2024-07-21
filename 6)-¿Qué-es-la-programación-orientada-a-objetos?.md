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


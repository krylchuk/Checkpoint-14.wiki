# 1. ¿Cuál es el comando para instalar un módulo de nodo?

El comando para instalar un módulo en **Node.js** es `npm install` seguido del nombre del módulo que deseas instalar. Por ejemplo, si quieres instalar un módulo llamado `moment`, utilizarías el siguiente comando:

```npm install moment```

Existen dos comandos `npm install` y _npm i_ y Ambos comandos son equivalentes. npm install es la forma completa, mientras que npm i es una abreviatura. Ambos comandos realizan la misma acción, por lo que podemos usar cualquiera de los dos. Cuando ejecutamos el comando `npm install moment`, npm (Node Package Manager) descarga el paquete `moment` desde el registro oficial de `np`m y lo coloca en una carpeta llamada `node_modules` dentro del proyecto.
El módulo `moment` ahora está disponible para ser utilizado en el proyecto y podemos importarlo ya en el código. 

Al instalar un módulo con `npm install`, npm también agrega automáticamente el nombre del `módulo` y su versión a la sección dependencies del archivo `package.json`. Esto asegura que, si alguien más clona tu proyecto, pueda instalar todas las dependencias necesarias ejecutando simplemente `npm install`, sin tener que saber qué módulos específicos necesita instalar.

# 2. ¿Cuáles son los dos tipos de componentes de React?

En React, los dos tipos principales de componentes son:
* -Componentes Funcionales (Functional Components)
* -Componentes de Clase (Class Components)

## Componentes Funcionales 

Es un componente creado de manera más sencilla y concisa que los componentes de clase. Usamos cuando necesitamos solo reproducir el contenido.  La sintaxis de crear un componente de función es importar la biblioteca de React y  crear una función y exportarla. 


```
import React from 'react';

export default function() {
  return (
    //contenido
  );
}
```
Para usar este componente, se puede importar a otros partes de programa y llamarlas por el nombre dentro de la función `render()` del otro componente.


## Componentes de Clase
 Los componentes de clase usamos cuando necesitamos que los elementos del componente sean dinámicos, por ejemplo cuando hay que comunicar con API para obtener algunos datos o para poder actualizar los elementos.  Los componentes de clase permiten gestionar el estado y el ciclo de vida del componente, lo cual es útil para aplicaciones más complejas. 
```
import React, { Component } from 'react';

export default class Checkpoint extends Component {
 render() {
    return (
      <div>
       //Contenido
      </div>
    );
  }
}
```
Componentes de Clase pueden tener:
* **Estado**: Se define en el constructor utilizando `this.state.` Podemos actualizar el estado utilizando `this.setState()`.
* **Ciclo de Vida:** Podemos utilizar métodos de ciclo de vida como `componentDidMount`, `componentDidUpdate`, y `componentWillUnmount `para manejar diferentes etapas en la vida de un componente.
* **Métodos:** Podemos definir métodos dentro de la clase que pueden ser utilizados en el renderizado o en eventos `onClick `.
* **Props:** Los componentes de clase también pueden recibir propiedades (props) que pueden ser accedidas a través de this.props.

# 3. ¿Por qué usamos props en React?
Props (abreviatura de "properties") son un mecanismo que permite pasar información desde un componente a otro en React. Estas "propiedades" se pasan como atributos en el JSX y se reciben como un objeto en el componente hijo. Las props son inmutables, lo que significa que el componente hijo no puede cambiarlas. Esto promueve la separación de responsabilidades y ayuda a mantener un flujo de datos unidireccional en la aplicación.

```
import React from 'react';

function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  return <Greeting name="Ivan" />;
}

export default App;

```

En este ejemplo, `App `es el componente padre que pasa la prop `name `al componente `Greeting`.
`Greeting `recibe `props `y utiliza `props.name` para mostrar "Hello, Ivan!".

Usar props permite que un componente sea más flexible y reutilizable. Puedes pasar diferentes props al mismo componente para que se comporte de manera diferente según la situación.
```
function App() {
  return (
    <div>
      <Greeting name="John" />
      <Greeting name="Robert" />
      <Greeting name="Denis" />
    </div>
  );
}

```
Aquí, el componente `Greeting `se reutiliza para mostrar diferentes saludos según la prop `name`.

# 4.¿Qué es JSX?

JSX es una sintaxis utilizada en bibliotecas como React para describir la apariencia de la interfaz de usuario. Permite a los desarrolladores escribir código que se asemeja a HTML dentro de archivos JavaScript, facilitando la creación de componentes de interfaz de usuario de manera más clara y legible. JSX se parece a HTML, lo que hace que sea más fácil para los desarrolladores web acostumbrados a HTML entender y trabajar con el código. Tambien permite la integración de expresiones JavaScript dentro de la sintaxis. Por ejemplo, puedes insertar variables y llamar a funciones directamente en el JSX.
Se utiliza para definir componentes en React. Cada componente puede devolver JSX que describe cómo debería verse esa parte de la interfaz de usuario.

Un ejemplo simple de JSX en un componente de React podría ser:

```jsx
function HelloWorld() {
    return <h1>¡Hola, mundo!</h1>;
}
```

En este ejemplo, el componente `HelloWorld` devuelve un elemento `<h1>` que se renderiza en la interfaz de usuario.

Aunque JSX no es JavaScript puro y no se puede ejecutar directamente en el navegador, herramientas como Babel pueden compilar JSX a JavaScript estándar. Esto permite que el código se ejecute correctamente en cualquier entorno que soporte JavaScript.

# 5.¿Qué es el estado?

El estado (o state) es un mecanismo que permite a los componentes almacenar y gestionar datos que pueden cambiar con el tiempo, afectando así la forma en que el componente se renderiza y se comporta. Los estados son fundamentales para hacer que las aplicaciones sean interactivas y dinámicas. A diferencia de las props, que son pasadas desde un componente padre a un componente hijo y son inmutables, el estado es mutable y puede cambiar en respuesta a eventos o interacciones del usuario.

En los componentes de clase, el estado se define en el constructor y se inicializa con `this.state.` Puedes modificar el estado usando `this.setState().`
```
import React, { Component } from 'react';

export default class Button extends Component {
  constructor() {
    super();

    this.state={
      title: "Title"
    };

    this.titleUpdate=this.titleUpdate.bind(this)
  }

  titleUpdate() {
    this.setState({
      title: "New Title"
    })
  }

  render() {
    return (
      <div>
        <h1>{this.state.title}</h1>
        <button onClick={this.titleUpdate}>Update Title</button>
      </div>
    );
  }
}
```
#  6. ¿Con qué tipo de componente usamos un constructor?

El constructor se utiliza en los componentes de clase, El constructor se utiliza principalmente para inicializar el estado local del componente. Usando `this.state`, se puede definir un objeto que contendrá los valores del estado que necesitemos. Si tenemos métodos que van a ser utilizados como manejadores de eventos, hay que vincularlos al contexto de la clase dentro del constructor, para que `this` funcione correctamente. Un ejemplo de esto sería:
```
this.handleClick = this.handleClick.bind(this);
```
En este caso, `handleClick `sería un método definido en la clase que necesita acceder al estado de la clase. Es importante llamar a `super(props)` en el constructor para asegurarse de que el constructor de la clase base (`React.Component`) se ejecute, lo que  permite a React establecer las propiedades del componente.
# Repaso JavaScript M4

## Indice

- [Objetivo del curso](#objetivo-del-curso)
- [Descripcion general](#descripcion-general)
- [Estructura del curso](#estructura-del-curso)
- [Lecciones 1 y 2: ES6 y POO](#lecciones-1-y-2-es6-y-poo)
- [Ejercicio practico: gestor de tareas](#ejercicio-practico-gestor-de-tareas)
- [Leccion 3: DOM y eventos](#leccion-3-dom-y-eventos)
- [Lecciones 4 y 5: asincronia y APIs](#lecciones-4-y-5-asincronia-y-apis)
- [Temas pendientes para profundizar despues](#temas-pendientes-para-profundizar-despues)

## Objetivo del curso

El objetivo de este curso es repasar y reforzar conceptos importantes de JavaScript moderno, aplicandolos en ejercicios practicos. La idea principal es comprender como organizar codigo, trabajar con objetos, manipular elementos de una pagina web, responder a eventos del usuario y consumir datos externos usando asincronia.

## Descripcion general

Este repositorio contiene ejercicios separados por lecciones. Cada carpeta trabaja una parte distinta del modulo: primero se revisan clases y Programacion Orientada a Objetos, luego se practica manipulacion del DOM y eventos, y finalmente se estudia asincronia, promesas, `async/await` y consumo de APIs.

Tambien incluye un ejercicio practico de gestion de tareas donde se integran varios contenidos: clases, modulos, formularios, DOM, JSON y almacenamiento en `localStorage`.

## Estructura del curso

- `lecciones-1-2-es6-poo`: ejercicios de JavaScript moderno, clases, herencia, polimorfismo y encapsulamiento.
- `practica-gestor-tareas`: aplicacion practica para crear y listar tareas usando clases, DOM, JSON y `localStorage`.
- `leccion-3-dom-eventos`: ejercicios de seleccion de elementos, manipulacion del DOM y eventos.
- `lecciones-4-5-asincronia-apis`: ejercicios de asincronia, promesas, `async/await` y consumo de APIs.

## Lecciones 1 y 2: ES6 y POO

En estas lecciones se repasan caracteristicas modernas de JavaScript y los fundamentos de la Programacion Orientada a Objetos.

Temas principales:

- Clases y objetos.
- Constructores.
- Propiedades y metodos.
- Instancias.
- Herencia.
- Polimorfismo.
- Encapsulamiento.
- Abstraccion.
- Modulos con `export` e `import`.
- JSON.
- Arrow functions.
- Parametros por defecto.
- Destructuring.
- Spread y rest.

Descripcion breve:

La Programacion Orientada a Objetos permite representar elementos del mundo real mediante clases. Una clase funciona como una plantilla, y cada objeto creado desde ella puede tener datos y comportamientos propios. En esta parte del curso tambien se revisa como reutilizar codigo mediante herencia y como organizar mejor los archivos usando modulos.

## Ejercicio practico: gestor de tareas

Este ejercicio une varios contenidos vistos en las primeras lecciones. Consiste en una pequena aplicacion donde se pueden crear tareas desde un formulario y mostrarlas en pantalla.

Temas aplicados:

- Creacion de una clase `Tarea`.
- Uso de modulos.
- Captura de datos desde formularios.
- Eventos de formulario.
- Manipulacion del DOM.
- Creacion dinamica de elementos.
- Uso de arrays.
- Uso de JSON.
- Persistencia de datos con `localStorage`.

Descripcion breve:

El gestor de tareas sirve para practicar como conectar la logica de JavaScript con una interfaz HTML. Tambien permite entender como guardar informacion en el navegador para que no se pierda al recargar la pagina.

## Leccion 3: DOM y eventos

Esta leccion se enfoca en trabajar directamente con elementos HTML desde JavaScript.

Temas principales:

- Seleccion de elementos por ID.
- Seleccion de elementos por clase.
- Seleccion de elementos por etiqueta.
- Uso de `querySelector`.
- Uso de `querySelectorAll`.
- Modificacion de texto.
- Modificacion de estilos.
- Agregar y quitar clases.
- Eventos de click.
- Delegacion de eventos.
- Carga dinamica de elementos.

Descripcion breve:

El DOM permite que JavaScript lea y modifique el contenido de una pagina web. Con estos ejercicios se aprende a seleccionar elementos, cambiar su contenido, aplicar estilos y responder a acciones del usuario, como hacer click en un boton o en un elemento de una lista.

## Lecciones 4 y 5: asincronia y APIs

Estas lecciones trabajan con operaciones que no ocurren de forma inmediata, como temporizadores o solicitudes a servicios externos.

Temas principales:

- Codigo sincrono.
- Codigo asincrono.
- Codigo bloqueante.
- Temporizadores con `setTimeout`.
- Promesas.
- Manejo de errores.
- `async` y `await`.
- Secuencia de operaciones asincronas.
- Consumo de APIs con `fetch`.
- Conversion de respuestas a JSON.
- Mostrar datos externos en el DOM.

Descripcion breve:

La asincronia permite ejecutar tareas que toman tiempo sin detener completamente el resto del programa. En esta parte del curso se aprende a trabajar con promesas y con `async/await`, ademas de consumir una API externa para obtener datos y mostrarlos en una pagina.

## Temas pendientes para profundizar despues

Estos temas quedan como buena continuacion para seguir practicando despues del repaso:

- Diferencias entre `var`, `let` y `const`.
- Scope y hoisting.
- Template literals.
- Funciones constructoras y prototipos.
- Iteradores y generadores.
- Sets y Maps.
- Manejo mas avanzado de errores.
- Validaciones de formularios.
- Separacion de responsabilidades en archivos.
- Buenas practicas para organizar proyectos JavaScript.
- Metodos de arrays como `map`, `filter`, `find`, `reduce` y `forEach`.
- Eventos de teclado y formularios mas completos.
- Consumo de APIs con estados de carga y mensajes de error.
- CRUD completo: crear, leer, actualizar y eliminar datos.
- Persistencia mas avanzada usando `localStorage` o bases de datos.
- Introduccion a testing en JavaScript.

# Formularios en la construcción de páginas web (UF1304)

> **Unidad formativa:** UF1304 – Elaboración de plantillas y formularios  
> **Área:** Confección y publicación de páginas web  
> **Tecnologías:** HTML5, CSS3 y JavaScript  
> **Objetivo:** Comprender, diseñar e implementar formularios web interactivos, accesibles y usables.

---

## 📑 Sumario

- [1. Introducción a los formularios web](#1-introducción-a-los-formularios-web)
- [2. Características de los formularios](#2-características-de-los-formularios)
  - [2.1. La interactividad de las páginas web](#21-la-interactividad-de-las-páginas-web)
  - [2.2. La variabilidad de los datos](#22-la-variabilidad-de-los-datos-de-la-página-web)
  - [2.3. El envío de información a servidores](#23-el-envío-de-información-a-servidores)
- [3. Elementos y atributos de formulario](#3-elementos-y-atributos-de-formulario)
  - [3.1. Elementos de un formulario](#31-elementos-de-un-formulario)
  - [3.2. Utilización de campos y textos](#32-utilización-de-campos-y-textos)
  - [3.3. Etiquetas de los formularios](#33-etiquetas-de-los-formularios)
  - [3.4. Tamaños, columnas y filas](#34-tamaños-columnas-y-filas-de-los-formularios)
  - [3.5. Atributos principales](#35-atributos-principales-de-los-formularios)
- [4. Controles de formulario](#4-controles-de-formulario)
  - [4.1. Descripción de los controles](#41-descripción-de-los-controles)
  - [4.2. Botones de acción](#42-utilización-de-botones-de-acción)
  - [4.3. Listas desplegables](#43-utilización-de-listas-desplegables)
  - [4.4. Casillas de verificación](#44-utilización-de-casillas-de-verificación)
  - [4.5. Campos de texto](#45-utilización-de-campos-de-texto)
- [5. Formularios y eventos](#5-formularios-y-eventos)
- [6. Accesibilidad y usabilidad](#6-criterios-de-accesibilidad-y-usabilidad)
  - [6.1. Agrupación de datos](#61-agrupación-de-datos)
  - [6.2. Adecuación del tamaño del formulario](#62-adecuación-del-tamaño-del-formulario)
  - [6.3. Identificación de campos obligatorios](#63-identificación-de-campos-obligatorios)
  - [6.4. Ordenación lógica de los datos](#64-ordenación-lógica-de-la-petición-de-datos)
  - [6.5. Información correcta al usuario](#65-información-correcta-al-usuario)
  - [6.6. Páginas de error y confirmación](#66-utilización-de-páginas-de-error-y-confirmación)
- [7. Ejemplo práctico completo](#7-ejemplo-práctico-completo)
- [8. Buenas prácticas](#8-buenas-prácticas)
- [9. Referencias](#9-referencias)

---

# 1. Introducción a los formularios web

Los formularios web son elementos fundamentales en la construcción de páginas web, ya que permiten establecer una comunicación entre el usuario y el sitio web.

Un formulario está compuesto por una serie de controles que permiten introducir, seleccionar y enviar información.

Se utilizan habitualmente en:

- Registros de usuarios.
- Inicio de sesión.
- Formularios de contacto.
- Encuestas.
- Solicitudes de información.
- Compras en tiendas online.
- Búsquedas.
- Inscripciones en cursos.

El elemento HTML principal para construir un formulario es `<form>`.

![Ejemplo de formulario web](https://commons.wikimedia.org/wiki/Special:FilePath/Sample_web_form.png)

*Figura 1. Ejemplo de formulario web con campos de texto, botones de opción, listas desplegables, casillas de verificación y botón de envío. Fuente: Wikimedia Commons, Cburnett, licencia CC BY-SA 3.0.*

Ejemplo básico:

```html
<form action="/procesar" method="post">
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre">

    <button type="submit">Enviar</button>
</form>
```

El formulario permite al usuario introducir su nombre y enviarlo a una dirección del servidor.

---

# 2. Características de los formularios

Los formularios web presentan tres características fundamentales:

1. Interactividad.
2. Variabilidad de los datos.
3. Envío de información a servidores.

## 2.1. La interactividad de las páginas web

La interactividad es la capacidad de una página web para responder a las acciones realizadas por el usuario.

Los formularios permiten que el usuario participe activamente en el funcionamiento de la página.

Por ejemplo:

- Introducir datos personales.
- Seleccionar opciones.
- Marcar casillas.
- Pulsar botones.
- Recibir mensajes de validación.
- Modificar campos según las opciones seleccionadas.

HTML proporciona los controles básicos, CSS permite mejorar su presentación y JavaScript añade comportamientos dinámicos.

Ejemplo de interactividad con JavaScript:

```html
<label for="nombre">Nombre:</label>
<input type="text" id="nombre">

<button type="button" onclick="saludar()">Saludar</button>

<p id="mensaje"></p>

<script>
function saludar() {
    const nombre = document.getElementById("nombre").value;

    document.getElementById("mensaje").textContent =
        "Hola, " + nombre + ".";
}
</script>
```

Cuando el usuario pulsa el botón, se muestra un saludo personalizado.

## 2.2. La variabilidad de los datos de la página web

La variabilidad de los datos consiste en que el contenido o comportamiento de una página web puede cambiar dependiendo de la información introducida por el usuario.

Los datos pueden ser:

- Textos.
- Números.
- Fechas.
- Direcciones de correo electrónico.
- Opciones seleccionadas.
- Archivos.
- Datos de configuración.

Ejemplo:

```html
<form>
    <label for="edad">Edad:</label>

    <input
        type="number"
        id="edad"
        name="edad"
        min="18"
        max="100"
        required
    >

    <button type="submit">Enviar</button>
</form>
```

En este ejemplo, el usuario introduce una edad comprendida entre 18 y 100 años.

Los atributos `min`, `max` y `required` permiten establecer restricciones sobre los datos.

La variabilidad también puede utilizarse para adaptar el contenido de la página:

```javascript
const edad = 25;

if (edad >= 18) {
    console.log("Usuario mayor de edad");
} else {
    console.log("Usuario menor de edad");
}
```

## 2.3. El envío de información a servidores

Los formularios permiten enviar información desde el navegador hasta un servidor web.

El envío se realiza normalmente mediante los métodos HTTP `GET` o `POST`.

### Método GET

El método GET transmite los datos mediante parámetros incluidos en la URL.

Ejemplo:

```html
<form action="/buscar" method="get">
    <label for="consulta">Buscar:</label>
    <input type="search" id="consulta" name="consulta">

    <button type="submit">Buscar</button>
</form>
```

Si el usuario introduce `HTML`, la petición puede generar una URL como:

```text
https://ejemplo.com/buscar?consulta=HTML
```

Características de GET:

- Los datos aparecen en la URL.
- Es adecuado para búsquedas y filtros.
- Permite guardar y compartir la URL.
- No debe utilizarse para enviar contraseñas.
- No debe utilizarse para operaciones que modifican datos.

### Método POST

El método POST envía los datos en el cuerpo de la petición HTTP.

Ejemplo:

```html
<form action="/registro" method="post">
    <label for="email">Correo electrónico:</label>
    <input type="email" id="email" name="email" required>

    <button type="submit">Registrarse</button>
</form>
```

Características de POST:

- Los datos no aparecen directamente en la URL.
- Es adecuado para registros, formularios de contacto y operaciones de modificación.
- Puede transportar cantidades mayores de información.
- No implica por sí mismo que los datos estén cifrados.

**Importante:** Para proteger la información transmitida debe utilizarse HTTPS. Además, el servidor debe validar y tratar adecuadamente todos los datos recibidos.

---

# 3. Elementos y atributos de formulario

## 3.1. Elementos de un formulario

Los principales elementos HTML utilizados en formularios son:

| Elemento | Descripción |
|---|---|
| `<form>` | Define el formulario. |
| `<input>` | Permite introducir datos mediante distintos tipos de controles. |
| `<label>` | Identifica un campo. |
| `<textarea>` | Permite introducir texto de varias líneas. |
| `<select>` | Crea una lista desplegable. |
| `<option>` | Define una opción dentro de una lista. |
| `<optgroup>` | Agrupa opciones relacionadas. |
| `<button>` | Crea un botón de acción. |
| `<fieldset>` | Agrupa controles relacionados. |
| `<legend>` | Define el título de un grupo de controles. |
| `<output>` | Representa el resultado de un cálculo. |
| `<datalist>` | Proporciona sugerencias para un campo de entrada. |

Ejemplo:

```html
<form action="/contacto" method="post">

    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre">

    <label for="mensaje">Mensaje:</label>
    <textarea id="mensaje" name="mensaje"></textarea>

    <button type="submit">Enviar</button>

</form>
```

## 3.2. Utilización de campos y textos

Los campos de texto permiten al usuario introducir información.

El elemento `<input>` puede adoptar distintos tipos mediante el atributo `type`.

| Tipo | Función |
|---|---|
| `text` | Texto de una línea. |
| `password` | Contraseña, visualizada de forma oculta. |
| `email` | Dirección de correo electrónico. |
| `number` | Número. |
| `tel` | Número de teléfono. |
| `url` | Dirección web. |
| `date` | Fecha. |
| `time` | Hora. |
| `search` | Campo de búsqueda. |
| `checkbox` | Casilla de verificación. |
| `radio` | Botón de opción. |
| `file` | Selección de archivos. |
| `color` | Selector de color. |
| `range` | Selector de valores mediante deslizador. |

Ejemplo:

```html
<form>
    <label for="email">Correo electrónico:</label>
    <input type="email" id="email" name="email">

    <label for="fecha">Fecha de nacimiento:</label>
    <input type="date" id="fecha" name="fecha">

    <label for="telefono">Teléfono:</label>
    <input type="tel" id="telefono" name="telefono">
</form>
```

Para introducir textos largos se utiliza `<textarea>`:

```html
<label for="comentario">Comentario:</label>

<textarea
    id="comentario"
    name="comentario"
    rows="5"
    cols="40"
    placeholder="Escribe tu comentario..."
></textarea>
```

## 3.3. Etiquetas de los formularios

La etiqueta `<label>` identifica el propósito de un campo.

Es importante asociar cada etiqueta con su control correspondiente mediante los atributos `for` e `id`.

Ejemplo:

```html
<label for="usuario">Nombre de usuario:</label>

<input
    type="text"
    id="usuario"
    name="usuario"
>
```

El valor de `for` debe coincidir exactamente con el valor de `id`.

La asociación permite:

- Mejorar la accesibilidad.
- Facilitar el uso de lectores de pantalla.
- Ampliar el área clicable de algunos controles.
- Evitar confusiones sobre la finalidad de cada campo.

También existe la asociación implícita:

```html
<label>
    Nombre:
    <input type="text" name="nombre">
</label>
```

Se recomienda utilizar la asociación explícita mediante `for` e `id` por su claridad.

## 3.4. Tamaños, columnas y filas de los formularios

Los formularios pueden organizarse mediante CSS para controlar su distribución y dimensiones.

Los atributos `rows` y `cols` de `<textarea>` permiten indicar inicialmente el número de filas y columnas visibles.

Ejemplo:

```html
<textarea
    name="descripcion"
    rows="6"
    cols="50"
></textarea>
```

Para organizar un formulario en columnas se puede utilizar CSS Grid.

```html
<form class="formulario">
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre">

    <label for="apellidos">Apellidos:</label>
    <input type="text" id="apellidos" name="apellidos">

    <label for="email">Correo:</label>
    <input type="email" id="email" name="email">
</form>
```

```css
.formulario {
    display: grid;
    grid-template-columns: 150px 1fr;
    gap: 12px;
    max-width: 600px;
}

.formulario input {
    width: 100%;
    box-sizing: border-box;
}
```

El resultado es un formulario organizado en dos columnas: una para las etiquetas y otra para los campos.

Para adaptarlo a dispositivos móviles:

```css
@media (max-width: 600px) {
    .formulario {
        grid-template-columns: 1fr;
    }
}
```

## 3.5. Atributos principales de los formularios

| Atributo | Descripción |
|---|---|
| `action` | URL de destino de los datos. |
| `method` | Método HTTP utilizado (`get` o `post`). |
| `enctype` | Tipo de codificación de los datos. |
| `target` | Lugar donde se muestra la respuesta. |
| `autocomplete` | Permite controlar el autocompletado. |
| `name` | Nombre utilizado para identificar los datos enviados. |
| `id` | Identificador único del elemento. |
| `value` | Valor del control. |
| `placeholder` | Texto orientativo dentro de un campo. |
| `required` | Indica que el campo es obligatorio. |
| `disabled` | Desactiva el control. |
| `readonly` | Impide modificar el valor del control. |
| `min` | Valor mínimo permitido. |
| `max` | Valor máximo permitido. |
| `maxlength` | Longitud máxima de texto. |
| `pattern` | Expresión regular para validar el valor. |

Ejemplo de formulario con atributos:

```html
<form
    action="/registro"
    method="post"
    autocomplete="on"
>

    <label for="nombre">Nombre:</label>

    <input
        type="text"
        id="nombre"
        name="nombre"
        placeholder="Introduce tu nombre"
        maxlength="50"
        required
    >

    <button type="submit">Enviar</button>

</form>
```

---

# 4. Controles de formulario

Los controles de formulario son los elementos que permiten al usuario interactuar con la página web.

## 4.1. Descripción de los controles

Los controles más habituales son:

- Campos de texto.
- Botones.
- Listas desplegables.
- Casillas de verificación.
- Botones de opción.
- Áreas de texto.
- Selectores de fecha.
- Selectores de archivos.

![Ejemplo de formulario HTML](https://commons.wikimedia.org/wiki/Special:FilePath/Mostra_formulario.gif)

*Figura 2. Captura de un formulario HTML. Fuente: Wikimedia Commons, Nilopa, dominio público.*

## 4.2. Utilización de botones de acción

Los botones permiten ejecutar acciones dentro de un formulario.

Existen tres tipos principales:

| Tipo | Función |
|---|---|
| `submit` | Envía el formulario. |
| `reset` | Restablece los valores iniciales. |
| `button` | Ejecuta una acción personalizada. |

Ejemplo:

```html
<form>
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre">

    <button type="submit">Enviar</button>

    <button type="reset">Limpiar</button>

    <button type="button" onclick="alert('Hola')">
        Saludar
    </button>
</form>
```

El botón `submit` provoca el envío del formulario, mientras que `reset` restaura los valores iniciales.

El botón `button` no realiza ninguna acción de envío por defecto.

## 4.3. Utilización de listas desplegables

Las listas desplegables permiten seleccionar una opción entre varias.

Se construyen mediante `<select>` y `<option>`.

Ejemplo:

```html
<label for="provincia">Provincia:</label>

<select id="provincia" name="provincia" required>
    <option value="">Selecciona una provincia</option>
    <option value="lugo">Lugo</option>
    <option value="a-coruna">A Coruña</option>
    <option value="ourense">Ourense</option>
    <option value="pontevedra">Pontevedra</option>
</select>
```

Para agrupar opciones se utiliza `<optgroup>`:

```html
<label for="curso">Curso:</label>

<select id="curso" name="curso">

    <optgroup label="Desarrollo web">
        <option value="html">HTML</option>
        <option value="css">CSS</option>
        <option value="javascript">JavaScript</option>
    </optgroup>

    <optgroup label="Bases de datos">
        <option value="sql">SQL</option>
        <option value="mysql">MySQL</option>
    </optgroup>

</select>
```

## 4.4. Utilización de casillas de verificación

Las casillas de verificación (`checkbox`) permiten seleccionar una o varias opciones independientes.

Ejemplo:

```html
<fieldset>
    <legend>Lenguajes que conoces</legend>

    <label>
        <input type="checkbox" name="lenguajes" value="html">
        HTML
    </label>

    <label>
        <input type="checkbox" name="lenguajes" value="css">
        CSS
    </label>

    <label>
        <input type="checkbox" name="lenguajes" value="javascript">
        JavaScript
    </label>
</fieldset>
```

Cada casilla puede marcarse o desmarcarse de forma independiente.

### Diferencia entre checkbox y radio

| Checkbox | Radio |
|---|---|
| Permite seleccionar varias opciones. | Permite seleccionar una opción del grupo. |
| Las opciones son independientes. | Las opciones comparten el mismo atributo `name`. |
| Se utiliza para preferencias. | Se utiliza para elecciones excluyentes. |

Ejemplo de botones de opción:

```html
<fieldset>
    <legend>Modalidad del curso</legend>

    <label>
        <input type="radio" name="modalidad" value="presencial" required>
        Presencial
    </label>

    <label>
        <input type="radio" name="modalidad" value="online">
        Online
    </label>

</fieldset>
```

## 4.5. Utilización de campos de texto

Los campos de texto permiten introducir datos mediante el teclado.

### Campo de texto de una línea

```html
<label for="nombre">Nombre:</label>

<input
    type="text"
    id="nombre"
    name="nombre"
    required
>
```

### Campo de contraseña

```html
<label for="password">Contraseña:</label>

<input
    type="password"
    id="password"
    name="password"
    minlength="8"
    required
>
```

El tipo `password` oculta visualmente los caracteres introducidos, pero no cifra los datos por sí mismo.

### Campo de texto de varias líneas

```html
<label for="mensaje">Mensaje:</label>

<textarea
    id="mensaje"
    name="mensaje"
    rows="5"
    maxlength="500"
    required
></textarea>
```

### Campo de correo electrónico

```html
<label for="email">Correo electrónico:</label>

<input
    type="email"
    id="email"
    name="email"
    required
>
```

El navegador puede comprobar que el formato del correo electrónico es válido antes de enviar el formulario.

---

# 5. Formularios y eventos

Los eventos son acciones que ocurren en el navegador y que pueden ser detectadas por JavaScript.

Los formularios permiten utilizar diferentes eventos para controlar la interacción del usuario.

| Evento | Descripción |
|---|---|
| `submit` | Se produce al intentar enviar el formulario. |
| `input` | Se produce cuando cambia el valor de un campo. |
| `change` | Se produce cuando un control cambia de valor y se confirma el cambio. |
| `focus` | Se produce cuando un campo recibe el foco. |
| `blur` | Se produce cuando un campo pierde el foco. |
| `reset` | Se produce al restablecer el formulario. |

### Evento input

Permite detectar cambios en un campo de texto.

```html
<label for="nombre">Nombre:</label>

<input type="text" id="nombre">

<p id="resultado"></p>

<script>
const nombre = document.getElementById("nombre");
const resultado = document.getElementById("resultado");

nombre.addEventListener("input", function () {
    resultado.textContent = "Has escrito: " + nombre.value;
});
</script>
```

### Evento submit

Permite controlar el envío del formulario.

```html
<form id="formulario">
    <label for="email">Correo:</label>

    <input type="email" id="email" name="email" required>

    <button type="submit">Enviar</button>
</form>

<script>
const formulario = document.getElementById("formulario");

formulario.addEventListener("submit", function (event) {
    event.preventDefault();

    alert("Formulario enviado correctamente.");
});
</script>
```

En este ejemplo se utiliza `event.preventDefault()` para impedir el envío normal del formulario.

**Nota:** Este ejemplo es una demostración del evento. No transmite los datos a un servidor.

---

# 6. Criterios de accesibilidad y usabilidad

La accesibilidad y la usabilidad son aspectos esenciales en el diseño de formularios.

La accesibilidad permite que personas con diferentes capacidades puedan utilizar el formulario.

La usabilidad facilita que el usuario complete las tareas de manera sencilla, rápida y eficaz.

Entre las principales recomendaciones se encuentran:

- Utilizar etiquetas descriptivas.
- Agrupar los campos relacionados.
- Identificar los campos obligatorios.
- Mantener un orden lógico.
- Evitar formularios excesivamente largos.
- Mostrar mensajes de error comprensibles.
- Facilitar la navegación mediante teclado.
- Proporcionar información de confirmación.

## 6.1. Agrupación de datos

Los datos relacionados deben agruparse mediante `<fieldset>` y `<legend>`.

Ejemplo:

```html
<form>

    <fieldset>
        <legend>Datos personales</legend>

        <label for="nombre">Nombre:</label>
        <input type="text" id="nombre" name="nombre">

        <label for="apellidos">Apellidos:</label>
        <input type="text" id="apellidos" name="apellidos">
    </fieldset>

    <fieldset>
        <legend>Datos de contacto</legend>

        <label for="email">Correo electrónico:</label>
        <input type="email" id="email" name="email">

        <label for="telefono">Teléfono:</label>
        <input type="tel" id="telefono" name="telefono">
    </fieldset>

</form>
```

La agrupación permite organizar visual y semánticamente la información.

## 6.2. Adecuación del tamaño del formulario

Los formularios deben tener un tamaño adecuado a la cantidad de información solicitada.

Un formulario demasiado largo puede provocar que el usuario abandone el proceso.

Para mejorar su usabilidad se recomienda:

- Solicitar únicamente los datos necesarios.
- Dividir formularios extensos en varias páginas o pasos.
- Agrupar los campos por temática.
- Mostrar una barra de progreso cuando sea útil.
- Permitir revisar la información antes de enviarla.

Ejemplo de estructura de un formulario dividido en pasos:

```text
Paso 1: Datos personales
        ↓
Paso 2: Datos de contacto
        ↓
Paso 3: Preferencias
        ↓
Paso 4: Confirmación
```

Si se utiliza un formulario multipágina, debe conservarse la información introducida previamente.

## 6.3. Identificación de campos obligatorios

Los campos obligatorios deben identificarse claramente.

Se utiliza el atributo `required`.

Ejemplo:

```html
<label for="nombre">
    Nombre <span aria-hidden="true">*</span>
</label>

<input
    type="text"
    id="nombre"
    name="nombre"
    required
>
```

También es conveniente explicar el significado del asterisco:

```html
<p>Los campos marcados con * son obligatorios.</p>
```

No se debe indicar que un campo es obligatorio únicamente mediante el color.

## 6.4. Ordenación lógica de la petición de datos

Los campos deben organizarse siguiendo un orden natural.

Un ejemplo de orden lógico sería:

1. Datos personales.
2. Datos de contacto.
3. Información específica de la solicitud.
4. Preferencias.
5. Consentimientos necesarios.
6. Confirmación y envío.

Se recomienda mantener un orden de navegación coherente con el orden visual.

No debe utilizarse el atributo `tabindex` de forma indiscriminada para alterar la secuencia natural del teclado.

## 6.5. Información correcta al usuario

El usuario debe recibir información clara durante todo el proceso.

Los mensajes deben indicar:

- Qué datos debe introducir.
- Qué formatos son válidos.
- Qué campos son obligatorios.
- Qué errores se han producido.
- Cómo corregirlos.
- Si el envío se ha completado correctamente.

Ejemplo de mensaje de ayuda:

```html
<label for="dni">DNI:</label>

<input
    type="text"
    id="dni"
    name="dni"
    aria-describedby="ayuda-dni"
>

<p id="ayuda-dni">
    Introduce tu DNI con 8 números y una letra.
</p>
```

Ejemplo de mensaje de error:

```html
<p role="alert">
    El correo electrónico introducido no es válido.
</p>
```

El atributo `role="alert"` permite que determinados lectores de pantalla anuncien el mensaje cuando aparece.

## 6.6. Utilización de páginas de error y de confirmación

Las páginas de error y confirmación informan al usuario sobre el resultado de una operación.

### Página de error

Debe mostrar:

- Una descripción del problema.
- Los campos que deben corregirse.
- Instrucciones para solucionarlo.
- Una forma de volver al formulario.

Ejemplo:

```html
<h1>Error en el formulario</h1>

<p>
    No se ha podido procesar tu solicitud.
    Comprueba los campos marcados.
</p>

<a href="/contacto">Volver al formulario</a>
```

### Página de confirmación

Debe informar de que la operación se ha completado correctamente.

Ejemplo:

```html
<h1>Solicitud enviada</h1>

<p>
    Tu solicitud se ha enviado correctamente.
    Gracias por contactar con nosotros.
</p>

<a href="/">Volver al inicio</a>
```

La página de confirmación debe mostrarse únicamente cuando el servidor haya confirmado el procesamiento satisfactorio de la solicitud.

---

# 7. Ejemplo práctico completo

A continuación se presenta un formulario de contacto que integra los principales elementos estudiados en UF1304.

El ejemplo incluye:

- Campos de texto.
- Correo electrónico.
- Lista desplegable.
- Casillas de verificación.
- Área de texto.
- Campos obligatorios.
- Agrupación mediante `fieldset`.
- Validación HTML5.
- Eventos JavaScript.
- Estilos CSS adaptables.

## 7.1. Código HTML

Archivo: `index.html`

```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Formulario de contacto</title>

    <link rel="stylesheet" href="styles.css">
</head>

<body>

    <main>
        <h1>Formulario de contacto</h1>

        <p>
            Los campos marcados con * son obligatorios.
        </p>

        <form id="formulario-contacto">

            <fieldset>
                <legend>Datos personales</legend>

                <div class="campo">
                    <label for="nombre">Nombre *</label>

                    <input
                        type="text"
                        id="nombre"
                        name="nombre"
                        autocomplete="name"
                        required
                    >
                </div>

                <div class="campo">
                    <label for="email">Correo electrónico *</label>

                    <input
                        type="email"
                        id="email"
                        name="email"
                        autocomplete="email"
                        required
                    >
                </div>
            </fieldset>

            <fieldset>
                <legend>Información de la solicitud</legend>

                <div class="campo">
                    <label for="asunto">Asunto *</label>

                    <select
                        id="asunto"
                        name="asunto"
                        required
                    >
                        <option value="">
                            Selecciona un asunto
                        </option>

                        <option value="consulta">
                            Consulta
                        </option>

                        <option value="incidencia">
                            Incidencia
                        </option>

                        <option value="sugerencia">
                            Sugerencia
                        </option>
                    </select>
                </div>

                <div class="campo">
                    <label for="mensaje">Mensaje *</label>

                    <textarea
                        id="mensaje"
                        name="mensaje"
                        rows="5"
                        maxlength="500"
                        required
                    ></textarea>
                </div>
            </fieldset>

            <fieldset>
                <legend>Preferencias</legend>

                <label>
                    <input
                        type="checkbox"
                        name="newsletter"
                        value="si"
                    >

                    Deseo recibir información adicional.
                </label>
            </fieldset>

            <div class="campo">
                <label>
                    <input
                        type="checkbox"
                        name="privacidad"
                        value="aceptada"
                        required
                    >

                    Acepto la política de privacidad. *
                </label>
            </div>

            <div class="botones">
                <button type="submit">
                    Enviar formulario
                </button>

                <button type="reset">
                    Limpiar
                </button>
            </div>

            <p id="resultado" role="status"></p>

        </form>
    </main>

    <script src="script.js"></script>

</body>
</html>
```

## 7.2. Código CSS

Archivo: `styles.css`

```css
/* Estilos generales */

body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 20px;
}

main {
    max-width: 700px;
    margin: auto;
    background-color: white;
    padding: 25px;
    border-radius: 8px;
}

/* Agrupación de campos */

fieldset {
    border: 1px solid #cccccc;
    border-radius: 5px;
    padding: 15px;
    margin-bottom: 20px;
}

legend {
    font-weight: bold;
}

/* Campos del formulario */

.campo {
    display: flex;
    flex-direction: column;
    margin-bottom: 15px;
}

label {
    margin-bottom: 5px;
}

input,
select,
textarea {
    padding: 10px;
    border: 1px solid #999999;
    border-radius: 4px;
    font-size: 16px;
}

input[type="checkbox"] {
    margin-right: 8px;
}

/* Foco accesible */

input:focus,
select:focus,
textarea:focus,
button:focus-visible {
    outline: 3px solid #005fcc;
    outline-offset: 2px;
}

/* Botones */

.botones {
    display: flex;
    gap: 10px;
}

button {
    padding: 10px 15px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

/* Adaptación a móviles */

@media (max-width: 600px) {
    main {
        padding: 15px;
    }

    .botones {
        flex-direction: column;
    }

    button {
        width: 100%;
    }
}
```

## 7.3. Código JavaScript

Archivo: `script.js`

```javascript
const formulario = document.getElementById("formulario-contacto");
const resultado = document.getElementById("resultado");

formulario.addEventListener("submit", function (event) {

    // Impedir el envío tradicional durante la demostración
    event.preventDefault();

    // Comprobar la validez de los campos
    if (!formulario.checkValidity()) {
        formulario.reportValidity();
        return;
    }

    // Obtener los datos del formulario
    const datos = new FormData(formulario);

    const nombre = datos.get("nombre");
    const email = datos.get("email");
    const asunto = datos.get("asunto");
    const mensaje = datos.get("mensaje");

    // Mostrar mensaje de confirmación de demostración
    resultado.textContent =
        "Gracias, " + nombre +
        ". El formulario se ha validado correctamente.";

    console.log({
        nombre,
        email,
        asunto,
        mensaje
    });

});

formulario.addEventListener("reset", function () {
    resultado.textContent = "";
});
```

**Nota técnica:** Este código valida el formulario en el navegador y muestra un mensaje de demostración. No envía los datos a un servidor. En una aplicación real, sería necesario implementar el envío mediante una petición HTTP y realizar la validación en el servidor.

---

# 8. Buenas prácticas

Para construir formularios web profesionales se recomienda aplicar las siguientes buenas prácticas:

## Diseño

- Mantener una estructura clara.
- Utilizar títulos y agrupaciones.
- Evitar solicitar información innecesaria.
- Adaptar el diseño a móviles.
- Mantener un tamaño adecuado de los campos.

## Accesibilidad

- Asociar cada campo con su etiqueta.
- Utilizar elementos semánticos.
- Permitir la navegación mediante teclado.
- Mantener visibles los indicadores de foco.
- Identificar claramente los campos obligatorios.
- Proporcionar instrucciones comprensibles.
- No utilizar únicamente el color para indicar errores.

## Validación

- Utilizar los atributos HTML5 de validación.
- Validar también en el servidor.
- Comprobar los tipos y formatos de los datos.
- Mostrar mensajes de error concretos.
- Evitar perder la información introducida por el usuario.

## Seguridad

- Utilizar HTTPS.
- No confiar exclusivamente en la validación del navegador.
- Validar y sanear los datos en el servidor.
- Evitar mostrar información sensible en la URL.
- Proteger las operaciones que modifican datos.
- Implementar medidas contra ataques como XSS y CSRF cuando proceda.

---

# 9. Referencias

Las siguientes referencias permiten ampliar los conocimientos relacionados con los formularios web y el contenido de la UF1304.

| Referencia | Descripción |
|---|---|
| [MDN Web Docs – HTML Forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_forms) | Guía general sobre formularios HTML. |
| [MDN – Elemento form](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form) | Definición, atributos y funcionamiento del elemento `<form>`. |
| [MDN – Tu primer formulario](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Your_first_form) | Tutorial práctico de creación de formularios. |
| [MDN – Controles nativos](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Basic_native_form_controls) | Descripción de los controles de formulario. |
| [MDN – Validación de formularios](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation) | Validación de datos mediante HTML y JavaScript. |
| [W3C WAI – Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/) | Guía de accesibilidad para formularios. |
| [W3C WAI – Labeling Controls](https://www.w3.org/WAI/tutorials/forms/labels/) | Asociación de etiquetas con controles. |
| [W3C WAI – Grouping Controls](https://www.w3.org/WAI/tutorials/forms/grouping/) | Agrupación de controles con `fieldset` y `legend`. |
| [W3C WAI – Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/) | Instrucciones y ayudas accesibles. |
| [WHATWG – HTML Living Standard](https://html.spec.whatwg.org/) | Especificación oficial del lenguaje HTML. |
| [W3C – WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Criterios internacionales de accesibilidad web. |
| [UF1304 – Temario de elaboración de plantillas y formularios](https://editorial.tutorformacion.es/es/confeccion-y-publicacion-de-paginas-web/632-elaboracion-de-plantillas-y-formularios-uf1304.html) | Referencia del temario específico de la unidad formativa. |

### Referencias de las imágenes

- [Sample web form – Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sample_web_form.png). Autor: Cburnett. Licencia: CC BY-SA 3.0.
- [Mostra formulario.gif – Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mostra_formulario.gif). Autor: Nilopa. Licencia: dominio público.

---

**Apuntes de la UF1304 – Formularios en la construcción de páginas web.**
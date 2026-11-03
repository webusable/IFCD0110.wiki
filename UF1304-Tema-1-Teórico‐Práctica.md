# Formularios en la construcción de páginas web (UF1304)
 
> **Resumen:** un formulario es el mecanismo estándar con el que una página web recoge datos del usuario y los envía a un servidor. Este artículo cubre sus características, elementos y atributos, controles, y los criterios de accesibilidad y usabilidad que debe cumplir un buen diseño.
 
**Contenido**
 
1. [Características de los formularios](#1-características-de-los-formularios)
2. [Elementos y atributos de formulario](#2-elementos-y-atributos-de-formulario)
3. [Controles de formulario](#3-controles-de-formulario)
4. [Formularios y eventos. Accesibilidad y usabilidad](#4-formularios-y-eventos-accesibilidad-y-usabilidad)
5. [Ejemplo completo](#5-ejemplo-completo)
6. [Referencias](#6-referencias)
---
 
## 1. Características de los formularios
 
### 1.1. La interactividad de las páginas web
 
Una página HTML sin formularios es, básicamente, un documento de lectura. Los formularios son la herramienta que convierte la web en **bidireccional**: el usuario no solo consume contenido, también aporta información (iniciar sesión, registrarse, comentar, comprar, buscar, contactar...).
 
Ejemplos habituales:
 
| Tipo de formulario | Uso típico |
|---|---|
| Búsqueda | Introducir términos y filtrar resultados |
| Registro / login | Crear cuenta o autenticarse |
| Contacto | Enviar una consulta al responsable del sitio |
| Pedido / pago | Recoger datos de envío y facturación |
| Encuesta | Recoger opiniones con preguntas cerradas y abiertas |
 
### 1.2. La variabilidad de los datos de la página web
 
Los datos de un formulario **cambian en cada envío**: dos usuarios rellenan los mismos campos con valores distintos. Por eso el contenido que devuelve el servidor (un listado filtrado, un perfil personalizado, un recibo) es **dinámico** y no fijo en el HTML.
 
Cada control aporta un par **nombre = valor**. El atributo `name` es la clave que usará el servidor para leer el dato; sin `name`, el campo **no se envía**.
 
```html
<input type="text" name="ciudad" value="Lugo">
<!-- Se envía como: ciudad=Lugo -->
```
 
### 1.3. El envío de información a servidores
 
Al pulsar el botón de envío, el navegador empaqueta los pares `name=value` y los manda a la URL indicada en `action`, con el método indicado en `method`.
 

<img width="664" height="371" alt="image" src="https://github.com/user-attachments/assets/e6c61ee1-c039-41d8-af1e-7bdfcea35d15" />


 
| Método | Dónde viajan los datos | Cuándo usarlo |
|---|---|---|
| `GET` | En la URL (`?q=html&pagina=2`) | Búsquedas y filtros; datos no sensibles y repetibles |
| `POST` | En el cuerpo de la petición | Registro, login, pedidos, subida de archivos, datos sensibles |
 
```html
<form action="/buscar" method="get">
  <input type="search" name="q">
  <button type="submit">Buscar</button>
</form>
<!-- Genera: /buscar?q=formularios -->
```
 
Atributos de `<form>` relacionados con el envío:
 
- `action`: URL que procesa los datos.
- `method`: `get` o `post`.
- `enctype`: codificación en `POST`. Por defecto `application/x-www-form-urlencoded`; para subir archivos se usa `multipart/form-data`.
- `target`: dónde se muestra la respuesta (`_self`, `_blank`...).
- `novalidate`: desactiva la validación nativa del navegador.
> **Importante:** la validación en el navegador mejora la experiencia, pero **nunca sustituye** a la validación en el servidor, porque el usuario puede manipular el cliente.
 
---
 
## 2. Elementos y atributos de formulario
 
### 2.1. Descripción y definición de los elementos de un formulario
 
Un formulario se compone de tres piezas básicas:
 
1. Un contenedor `<form>` que agrupa todo.
2. Pares **etiqueta + control** (`<label>` y `<input>`, `<select>`, `<textarea>`...).
3. Un botón para enviar (`<button type="submit">`).

<img width="774" height="225" alt="Ciclo de vida de un formulario: petición del usuario, procesado y página de confirmación o error" src="https://github.com/user-attachments/assets/8a7ad61b-6d1a-407f-9194-2f311165874a" />
 
| Elemento | Función |
|---|---|
| `<form>` | Define el formulario y su comportamiento de envío |
| `<input>` | Control de entrada; su aspecto depende de `type` |
| `<label>` | Texto asociado a un control |
| `<textarea>` | Texto de varias líneas |
| `<select>`, `<option>`, `<optgroup>` | Lista desplegable y sus opciones |
| `<button>` | Botón (enviar, restablecer o acción) |
| `<fieldset>`, `<legend>` | Agrupar controles relacionados y titular el grupo |
| `<datalist>` | Sugerencias para un `<input>` |
| `<output>` | Resultado de un cálculo |
 
Atributos globales útiles en los controles:
 
| Atributo | Descripción |
|---|---|
| `name` | Nombre con el que se envía el dato |
| `id` | Identificador único (enlaza con `<label for>`) |
| `value` | Valor inicial o valor enviado |
| `placeholder` | Pista breve dentro del campo (no sustituye a la etiqueta) |
| `required` | Campo obligatorio |
| `disabled` | Deshabilitado: no se puede usar y **no se envía** |
| `readonly` | Solo lectura: no se edita, pero **sí se envía** |
| `autofocus` | Recibe el foco al cargar la página |
| `autocomplete` | Ayuda al navegador a autorrellenar (`email`, `name`...) |
 
### 2.2. Utilización de campos y textos
 
El elemento `<input>` cambia de comportamiento según `type`:
 
```html
<input type="text"     name="nombre">
<input type="email"    name="correo">
<input type="password" name="clave">
<input type="tel"      name="telefono">
<input type="url"      name="web">
<input type="number"   name="edad" min="0" max="120">
<input type="date"     name="nacimiento">
<input type="search"   name="q">
<input type="hidden"   name="token" value="abc123">
<input type="file"     name="foto" accept="image/*">
```
 
Para textos largos se usa `<textarea>`:
 
```html
<textarea name="mensaje" rows="5" cols="40" maxlength="500"
          placeholder="Escribe tu consulta"></textarea>
```
 
Atributos de validación: `required`, `minlength`, `maxlength`, `min`, `max`, `step` y `pattern` (expresión regular).
 
```html
<input type="text" name="cp" pattern="[0-9]{5}" title="5 dígitos" required>
```
 
### 2.3. Etiquetas de los formularios
 
Toda entrada debe tener un `<label>` asociado. Hay dos formas equivalentes:
 
```html
<!-- Asociación explícita (recomendada): for + id -->
<label for="correo">Correo electrónico</label>
<input type="email" id="correo" name="correo">
 
<!-- Asociación implícita: el control dentro del label -->
<label>Correo electrónico
  <input type="email" name="correo">
</label>
```
 
Ventajas:
 
- Los lectores de pantalla anuncian el campo correctamente.
- Al hacer clic en la etiqueta se activa el control, lo que agranda el área pulsable (muy útil en casillas y botones de radio).
- Si no se puede mostrar un texto visible, existen alternativas como `aria-label` o `aria-labelledby`.
### 2.4. Tamaños, columnas y filas de los formularios
 
**Tamaño de los controles**
 
```html
<input type="text" size="30">            <!-- ancho aprox. en caracteres -->
<textarea rows="6" cols="50"></textarea> <!-- filas y columnas visibles -->
<select size="4"> ... </select>           <!-- filas visibles de la lista -->
```
 
En diseño moderno se prefiere controlar el tamaño con CSS. Un formulario a **dos columnas** con CSS Grid:
 
```html
<form class="rejilla" action="/registro" method="post">
  <div>
    <label for="nom">Nombre</label>
    <input id="nom" name="nombre" type="text">
  </div>
  <div>
    <label for="ape">Apellidos</label>
    <input id="ape" name="apellidos" type="text">
  </div>
  <div class="completo">
    <label for="dir">Dirección</label>
    <input id="dir" name="direccion" type="text">
  </div>
  <button type="submit" class="completo">Registrarme</button>
</form>
```
 
```css
.rejilla {
  display: grid;
  grid-template-columns: 1fr 1fr;   /* dos columnas */
  gap: 1rem;
  max-width: 600px;
}
.rejilla .completo { grid-column: 1 / -1; }  /* ocupa toda la fila */
.rejilla input { width: 100%; box-sizing: border-box; padding: .5rem; }
 
/* En móvil, una sola columna */
@media (max-width: 480px) {
  .rejilla { grid-template-columns: 1fr; }
}
```
 
> Los formularios de **una columna** se completan más rápido y con menos errores que los de varias, especialmente en móvil. Usa dos columnas solo para campos cortos y relacionados (nombre y apellidos, código postal y localidad).
 
---
 
## 3. Controles de formulario
 
### 3.1. Descripción de los controles de los formularios
 
| Familia | Controles |
|---|---|
| Texto | `text`, `password`, `email`, `tel`, `url`, `search`, `textarea` |
| Numéricos y fechas | `number`, `range`, `date`, `time`, `datetime-local`, `month`, `week` |
| Selección | `checkbox`, `radio`, `<select>`, `<datalist>` |
| Archivos y otros | `file`, `color`, `hidden` |
| Botones | `submit`, `reset`, `button`, `image` |
 
### 3.2. Utilización de botones de acción
 
```html
<button type="submit">Enviar</button>   <!-- envía el formulario -->
<button type="reset">Borrar todo</button> <!-- restablece valores iniciales -->
<button type="button" id="calcular">Calcular</button> <!-- sin acción por defecto -->
 
<!-- Equivalentes con <input> -->
<input type="submit" value="Enviar">
<input type="reset"  value="Borrar todo">
<input type="button" value="Calcular">
```
 
Recomendaciones:
 
- Prefiere `<button>` frente a `<input type="button">`: admite contenido HTML (iconos, texto con formato).
- Si no indicas `type`, un `<button>` dentro de un formulario se comporta como `submit`.
- Usa `reset` con cautela: pulsarlo por error borra todo el trabajo del usuario.
- Dale al botón principal un texto descriptivo ("Crear cuenta", mejor que "Enviar").
### 3.3. Utilización de listas desplegables
 
```html
<label for="pais">País</label>
<select id="pais" name="pais" required>
  <option value="">-- Selecciona --</option>
  <optgroup label="Europa">
    <option value="es" selected>España</option>
    <option value="pt">Portugal</option>
  </optgroup>
  <optgroup label="América">
    <option value="mx">México</option>
    <option value="ar">Argentina</option>
  </optgroup>
</select>
```
 
Selección múltiple y sugerencias con `<datalist>`:
 
```html
<label for="lenguajes">Lenguajes (Ctrl + clic)</label>
<select id="lenguajes" name="lenguajes[]" multiple size="4">
  <option>HTML</option><option>CSS</option>
  <option>JavaScript</option><option>PHP</option>
</select>
 
<label for="navegador">Navegador</label>
<input list="navegadores" id="navegador" name="navegador">
<datalist id="navegadores">
  <option value="Firefox"><option value="Chrome">
  <option value="Edge"><option value="Safari">
</datalist>
```
 
El `value` es lo que se envía; el texto de `<option>` es lo que ve el usuario. Si hay pocas opciones (hasta 5 o 6), suelen ser más usables los botones de radio.
 
### 3.4. Utilización de casillas de verificación
 
**Casillas (`checkbox`)**: permiten marcar **cero, una o varias** opciones. **Botones de radio (`radio`)**: permiten **una sola** opción de un grupo (mismo `name`).
 
```html
<fieldset>
  <legend>Intereses</legend>
  <label><input type="checkbox" name="interes" value="web"> Desarrollo web</label>
  <label><input type="checkbox" name="interes" value="bd" checked> Bases de datos</label>
  <label><input type="checkbox" name="interes" value="redes"> Redes</label>
</fieldset>
 
<fieldset>
  <legend>Nivel</legend>
  <label><input type="radio" name="nivel" value="basico" checked> Básico</label>
  <label><input type="radio" name="nivel" value="medio"> Medio</label>
  <label><input type="radio" name="nivel" value="alto"> Avanzado</label>
</fieldset>
 
<label><input type="checkbox" name="acepto" required>
  Acepto la política de privacidad</label>
```
 
Una casilla **sin marcar no se envía**. Si no se indica `value`, el valor enviado por defecto es `on`.
 
### 3.5. Utilización de campos de texto
 
Resumen de buenas prácticas para los campos de texto:
 
- Elige el `type` adecuado: `email`, `tel` o `number` activan teclados específicos en móvil y validación nativa.
- Usa `autocomplete` con los tokens estándar (`given-name`, `family-name`, `email`, `postal-code`...).
- Los campos de contraseña deben usar `type="password"` y `autocomplete="current-password"` o `new-password`.
- No pongas el texto de ayuda solo en `placeholder`: desaparece al escribir y suele tener poco contraste.
```html
<label for="mail">Correo electrónico</label>
<input type="email" id="mail" name="mail"
       autocomplete="email" required
       aria-describedby="ayuda-mail">
<small id="ayuda-mail">Te enviaremos la confirmación a esta dirección.</small>
```
 
---
 
## 4. Formularios y eventos. Accesibilidad y usabilidad
 
### 4.1. Eventos en formularios
 
JavaScript permite reaccionar a lo que hace el usuario. Los eventos más usados:
 
| Evento | Se dispara cuando... |
|---|---|
| `submit` | Se envía el formulario (en el `<form>`) |
| `reset` | Se restablece el formulario |
| `input` | Cambia el valor mientras se escribe |
| `change` | Cambia el valor y se pierde el foco o se confirma la selección |
| `focus` / `blur` | Un control gana o pierde el foco |
| `click` | Se pulsa un botón, casilla, etc. |
| `invalid` | Un campo no supera la validación nativa |
 
```html
<form id="registro" action="/registro" method="post" novalidate>
  <label for="clave">Contraseña (mínimo 8 caracteres)</label>
  <input type="password" id="clave" name="clave" required minlength="8">
  <p id="error-clave" role="alert" hidden>La contraseña es demasiado corta.</p>
  <button type="submit">Crear cuenta</button>
</form>
 
<script>
  const form   = document.getElementById('registro');
  const clave  = document.getElementById('clave');
  const aviso  = document.getElementById('error-clave');
 
  // Validación al enviar
  form.addEventListener('submit', (e) => {
    if (clave.value.length < 8) {
      e.preventDefault();            // cancela el envío
      aviso.hidden = false;          // muestra el error
      clave.setAttribute('aria-invalid', 'true');
      clave.focus();                 // lleva al usuario al campo con error
    }
  });
 
  // Corrección en vivo
  clave.addEventListener('input', () => {
    if (clave.value.length >= 8) {
      aviso.hidden = true;
      clave.removeAttribute('aria-invalid');
    }
  });
</script>
```
 
### 4.2. Agrupación de datos
 
Agrupa los controles que están relacionados con `<fieldset>` y titula el grupo con `<legend>`. Los lectores de pantalla anuncian la leyenda al entrar en cada campo del grupo, y visualmente se separan las secciones.
 
```html
<fieldset>
  <legend>Dirección de envío</legend>
  <label for="calle">Calle</label>
  <input id="calle" name="calle" type="text" autocomplete="shipping street-address">
  <label for="cp">Código postal</label>
  <input id="cp" name="cp" type="text" autocomplete="shipping postal-code">
</fieldset>
```
 
### 4.3. Adecuación del tamaño del formulario (división en distintas páginas)
 
Cuando un formulario es muy largo, conviene dividirlo en pasos. Pautas:
 
- Cada paso debe tener un tema coherente (datos personales → envío → pago).
- Muestra **dónde está el usuario** ("Paso 2 de 4") y permite **volver atrás** sin perder los datos.
- Pide únicamente los datos imprescindibles: cuantos más campos, más abandonos.
- Ofrece un resumen final para revisar y confirmar antes de enviar.
```html
<nav aria-label="Progreso">
  <ol class="pasos">
    <li>1. Datos personales</li>
    <li aria-current="step"><strong>2. Dirección</strong></li>
    <li>3. Pago</li>
    <li>4. Confirmación</li>
  </ol>
</nav>
<p>Paso 2 de 4</p>
```
 
### 4.4. Identificación de los campos obligatorios
 
- Marca los campos obligatorios de forma visible **y** programática: no dependas solo del color.
- Explica la convención al principio del formulario ("Los campos marcados con * son obligatorios").
- Usa el atributo `required` (y `aria-required="true"` si validas con JavaScript).
```html
<p>Los campos marcados con <span aria-hidden="true">*</span> son obligatorios.</p>
 
<label for="nombre">Nombre <span aria-hidden="true">*</span></label>
<input type="text" id="nombre" name="nombre" required>
 
<style>
  input:required { border-left: 4px solid #b91c1c; }
</style>
```
 
### 4.5. Ordenación lógica de la petición de datos
 
- Sigue el orden natural que el usuario espera: nombre → apellidos → contacto → dirección.
- El **orden del código** es el orden de tabulación; no lo alteres con `tabindex` positivo.
- Pon primero lo fácil y lo obligatorio; deja los datos opcionales o sensibles para el final.
- Coloca las etiquetas junto a su campo (encima del campo funciona mejor en móvil).
- Agrupa campos relacionados y evita repetir datos que ya se conocen.
### 4.6. Información correcta al usuario
 
- Escribe instrucciones claras **antes** del campo, no solo en un tooltip.
- Indica formatos y restricciones (por ejemplo, "Fecha: dd/mm/aaaa", "8 caracteres como mínimo").
- Muestra los errores junto al campo, con un lenguaje comprensible y la forma de corregirlos.
- Conserva los datos ya escritos si hay un error.
- Asegura un **contraste** suficiente y no uses solo el color para indicar errores.
```html
<label for="fecha">Fecha de nacimiento</label>
<input type="text" id="fecha" name="fecha"
       aria-describedby="ayuda-fecha error-fecha"
       aria-invalid="true">
<small id="ayuda-fecha">Formato: dd/mm/aaaa</small>
<span id="error-fecha" role="alert">⚠ La fecha no es válida. Ejemplo: 25/12/1990.</span>
```
 
### 4.7. Utilización de páginas de error y de confirmación
 
**Página (o mensaje) de error:** informa de qué ha fallado y cómo solucionarlo, sin perder los datos.
 
```html
<div role="alert" class="error">
  <h2>No hemos podido enviar el formulario</h2>
  <p>Revisa los siguientes campos:</p>
  <ul>
    <li><a href="#correo">Correo electrónico: falta el símbolo @</a></li>
    <li><a href="#clave">Contraseña: mínimo 8 caracteres</a></li>
  </ul>
</div>
```
 
**Página de confirmación:** confirma que la operación se ha completado, resume lo enviado y explica los siguientes pasos.
 
```html
<main>
  <h1>¡Gracias, Ana! Hemos recibido tu solicitud</h1>
  <p>Te hemos enviado un correo a <strong>ana@ejemplo.es</strong>.</p>
  <p>Número de referencia: <strong>#20481</strong></p>
  <a href="/">Volver al inicio</a>
</main>
```
 
> Buena práctica en servidor: tras un `POST` correcto, redirige (`303 See Other`) a la página de confirmación. Así, si el usuario recarga la página, no se reenvía el formulario por duplicado (patrón *Post/Redirect/Get*).
 
Ejemplo mínimo de procesado en el servidor (PHP):
 
```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nombre = trim($_POST['nombre'] ?? '');
    $correo = filter_var($_POST['correo'] ?? '', FILTER_VALIDATE_EMAIL);
 
    if ($nombre === '' || !$correo) {
        http_response_code(422);
        echo 'Datos no válidos. Vuelve atrás y revísalos.';
        exit;
    }
    // ... guardar en base de datos con consultas preparadas ...
    header('Location: /gracias.html', true, 303);
    exit;
}
```
 
---
 
## 5. Ejemplo completo
 
Formulario de contacto que integra los criterios vistos: etiquetas, agrupación, obligatorios, ayudas y botón de envío.
 
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contacto</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 560px; margin: 2rem auto; padding: 0 1rem; }
    fieldset { margin-bottom: 1.25rem; border: 1px solid #94a3b8; border-radius: 8px; }
    label { display: block; margin-top: .75rem; font-weight: 600; }
    input[type=text], input[type=email], select, textarea {
      width: 100%; padding: .5rem; box-sizing: border-box; font: inherit;
    }
    .inline label { display: inline; font-weight: 400; margin-right: 1rem; }
    button { padding: .6rem 1.2rem; font: inherit; cursor: pointer; }
    input:focus-visible, select:focus-visible, textarea:focus-visible, button:focus-visible {
      outline: 3px solid #1d4ed8; outline-offset: 2px;
    }
  </style>
</head>
<body>
  <h1>Contacta con nosotros</h1>
  <p>Los campos marcados con <span aria-hidden="true">*</span> son obligatorios.</p>
 
  <form action="/contacto" method="post">
    <fieldset>
      <legend>Tus datos</legend>
 
      <label for="nombre">Nombre <span aria-hidden="true">*</span></label>
      <input type="text" id="nombre" name="nombre" autocomplete="name" required>
 
      <label for="correo">Correo electrónico <span aria-hidden="true">*</span></label>
      <input type="email" id="correo" name="correo" autocomplete="email"
             aria-describedby="ayuda-correo" required>
      <small id="ayuda-correo">Solo lo usaremos para responderte.</small>
    </fieldset>
 
    <fieldset>
      <legend>Tu consulta</legend>
 
      <label for="asunto">Asunto</label>
      <select id="asunto" name="asunto">
        <option value="info">Información general</option>
        <option value="soporte">Soporte técnico</option>
        <option value="otro">Otro</option>
      </select>
 
      <label for="mensaje">Mensaje <span aria-hidden="true">*</span></label>
      <textarea id="mensaje" name="mensaje" rows="5" maxlength="500" required></textarea>
 
      <div class="inline">
        <p>¿Cómo prefieres que te respondamos?</p>
        <label><input type="radio" name="via" value="email" checked> Email</label>
        <label><input type="radio" name="via" value="tel"> Teléfono</label>
      </div>
    </fieldset>
 
    <label><input type="checkbox" name="privacidad" required>
      Acepto la política de privacidad <span aria-hidden="true">*</span></label>
 
    <p><button type="submit">Enviar consulta</button></p>
  </form>
</body>
</html>
```
 
---
 
## 6. Referencias
 
Fuentes en español, comprobadas en noviembre de 2026. Se priorizan las que son documentación de referencia, las de organismos públicos y las que se usan en cursos universitarios.
 
### 6.1. Documentación de referencia (HTML y formularios)
 
1. MDN Web Docs (Mozilla). *Mi primer formulario HTML*. <https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Forms/Your_first_form>
2. MDN Web Docs. *Cómo estructurar un formulario HTML* (`form`, `fieldset`, `legend`, `label`). <https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Forms/How_to_structure_a_web_form>
3. MDN Web Docs. *Controles de formulario nativos básicos*. <https://developer.mozilla.org/es/docs/Learn/Forms/Basic_native_form_controls>
4. MDN Web Docs. *Tipos de input de HTML5*. <https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Forms/HTML5_input_types>
5. MDN Web Docs. *Formularios y botones en HTML*. <https://developer.mozilla.org/es/docs/Learn_web_development/Core/Structuring_content/HTML_forms>
6. MDN Web Docs. *Pilares de los formularios web* (índice del módulo completo). <https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Forms>
7. MDN Web Docs. *Elemento `<form>`* (`action`, `method`, `target`...). <https://developer.mozilla.org/es/docs/Web/HTML/Elemento/form>
8. Lenguaje HTML. *Formularios* (fichas por etiqueta: `input` checkbox/radio, `input` file, `input` submit, `button`...). <https://lenguajehtml.com/html/formularios/etiqueta-html-input-checkbox-radio/>
### 6.2. Diseño, usabilidad y validación
 
9. web.dev (Google). *Learn Forms: conceptos básicos del diseño* (etiquetas, campos obligatorios, tamaño del objetivo táctil). <https://web.dev/learn/forms/design-basics/?hl=es-419>
10. web.dev (Google). *Learn Forms: ayuda a los usuarios a ingresar datos en formularios*. <https://web.dev/learn/forms/form-fields?hl=es>
### 6.3. Accesibilidad
 
11. web.dev (Google). *Learn Accessibility: Formularios* (etiquetas, descripciones, errores, WCAG 2.2). <https://web.dev/learn/accessibility/forms?hl=es>
12. Discapnet (Fundación ONCE). *Guía simplificada sobre la norma UNE 301549:2022 de accesibilidad web* (requisitos 1.9 y 1.10: etiquetas, `fieldset`/`legend`, `optgroup`). <https://discapnet.es/accesibilidad/guia-simplificada-sobre-la-norma-une-3015492022-de-accesibilidad-web>
13. Universidad de Alicante. *CAD:UA, comprobaciones de accesibilidad en formularios* (agrupación a partir de 8 campos). <https://web.ua.es/de/accesibilidad/cadua/formularios.html>
14. Universidad Miguel Hernández. *Accesibilidad en formularios web: técnicas WCAG* (formato de fecha, confirmación antes del envío). <https://accesibilidaddigital.umh.es/files/2021/07/Formularios-accesibles.pdf>
15. Agesic (Uruguay). *Guía para verificar el cumplimiento de la accesibilidad digital: asistencia en la entrada de datos* (criterios WCAG 3.3.1 a 3.3.4 y 3.3.7). <https://www.gub.uy/agencia-gobierno-electronico-sociedad-informacion-conocimiento/comunicacion/publicaciones/guia-para-verificar-cumplimiento-accesibilidad-digital/guia-para-13>
### 6.4. Material docente universitario
 
16. Universidad de Sevilla (Dpto. CCIA). *Formularios HTML*, tema 9b de Bases de Datos, curso 2025-26. <https://www.cs.us.es/cursos/bd-2025/temas/BD-Tema-9b.pdf>
17. Universidad Carlos III de Madrid (OCW). *Introducción a HTML 5*, Aplicaciones Web. <https://ocw.uc3m.es/pluginfile.php/7174/mod_page/content/7/html.pdf>
### 6.5. Fuentes de referencia en inglés (sin versión equivalente en español)
 
18. W3C WAI. *Forms Tutorial*. <https://www.w3.org/WAI/tutorials/forms/>
19. W3C WAI. *Developer Modules, Module 5: Forms*. <https://www.w3.org/WAI/curricula/developer-modules/forms>


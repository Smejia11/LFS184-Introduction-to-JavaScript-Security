# Introduction to JavaScript Security (LFS184)

![Linux Foundation](https://img.shields.io/badge/Linux%20Foundation-LFS184-003778)
![JavaScript](https://img.shields.io/badge/JavaScript-Security-f7df1e?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Security-339933?logo=nodedotjs&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-Web%20Security-000000)

Apuntes personales del curso **Introduction to JavaScript Security (LFS184)** de The Linux Foundation. Este repositorio reúne conceptos, ejemplos y preguntas de repaso a partir del material estudiado y del cuestionario del curso.

> **Nota:** este material es una guía personal de estudio, no documentación oficial ni un answer key oficial del examen. Las respuestas marcadas como confirmadas se basan en la retroalimentación visible del formulario; las demás son respuestas de estudio que conviene contrastar con el contenido del curso.

## Objetivos

- Reconocer riesgos comunes en aplicaciones JavaScript y web.
- Comprender los mecanismos de seguridad del navegador.
- Identificar vulnerabilidades en código del lado del cliente y del servidor.
- Aplicar prácticas de desarrollo seguro en Node.js.
- Entender los riesgos de la cadena de suministro de software.

## Contenido

1. [Temario del curso](#temario-del-curso)
2. [Dependencias maliciosas y exfiltración](#1-dependencias-maliciosas-y-exfiltración)
3. [ReDoS](#2-redos-regular-expression-denial-of-service)
4. [DNS hijacking y DNSSEC](#3-dns-hijacking-y-dnssec)
5. [HTML injection y XSS](#4-html-injection-y-xss)
6. [Seguridad del navegador](#5-seguridad-del-navegador)
7. [Same-Origin Policy y document.domain](#6-same-origin-policy-y-documentdomain)
8. [Procesos externos en Node.js](#7-procesos-externos-en-nodejs)
9. [Repaso del cuestionario](#repaso-del-cuestionario)
10. [Buenas prácticas](#buenas-prácticas)
11. [Referencias](#referencias)

## Temario del curso

El curso organiza los fundamentos de seguridad JavaScript y web en estos módulos:

- Course Introduction
- Introduction to JavaScript Security
- Fundamentals: HTML, URLs, CSS, and JavaScript
- Fundamentals of IP, DNS, and HTTP
- The Same-Origin Policy
- Cookies and Sessions
- Cross-Site Request Forgery (CSRF)
- Cross-Site Scripting (XSS)
- Server-Side Code Injection
- Other Server Risks
- Supply Chain Security

## 1. Dependencias maliciosas y exfiltración

Una dependencia maliciosa es un paquete que contiene código diseñado para comprometer el entorno donde se instala o ejecuta.

### Acciones posibles

| Acción | Descripción |
|---|---|
| Exfiltrar variables de entorno y secretos | Extraer tokens, contraseñas, claves API y credenciales. |
| Inyectar minería de criptomonedas | Usar recursos de CPU para minar criptomonedas. |
| Ocultar su presencia | Eliminar rastros de sí misma y continuar ejecutándose. |
| Instalar malware | Comprometer los equipos locales de desarrolladores. |

Ejemplo de información sensible disponible en un proceso Node.js:

```js
const databaseUrl = process.env.DATABASE_URL;
const jwtSecret = process.env.JWT_SECRET;
const apiKey = process.env.API_KEY;
```

Una dependencia ejecutada dentro del proceso podría leer estos valores. La exfiltración ocurre cuando la información sale del entorno hacia un destino externo sin autorización.

### Mitigaciones

- Revisar dependencias y sus mantenedores antes de incorporarlas.
- Usar lockfiles y revisar cambios en el árbol de dependencias.
- Analizar vulnerabilidades y comportamientos sospechosos.
- Evitar exponer secretos al proceso cuando no sean necesarios.
- Aplicar privilegios mínimos y controles de salida de red.
- Considerar SBOM, OpenSSF Scorecard y Sigstore.

## 2. ReDoS (Regular Expression Denial of Service)

ReDoS aprovecha expresiones regulares cuyo tiempo de ejecución puede crecer excesivamente con determinadas entradas.

Ejemplo ilustrativo de un patrón con cuantificadores anidados:

```js
const regex = /^(a+)+$/;
regex.test('aaaaaaaaaaaaaaaaaaaa!');
```

En motores que utilizan backtracking, ciertas entradas pueden provocar una exploración muy costosa y consumir CPU.

### Mitigaciones

1. Preferir patrones simples y evitar cuantificadores anidados ambiguos.
2. Limitar longitud y formato de las entradas.
3. Usar motores con garantías de tiempo lineal cuando sean compatibles.
4. Incorporar análisis estático, por ejemplo reglas de regex inseguras en el pipeline.
5. Aislar tareas costosas en Worker Threads cuando sea apropiado.

**Importante:** Worker Threads pueden proteger el Event Loop principal, pero no eliminan el riesgo de ReDoS ni evitan que se agoten los workers. El aislamiento debe acompañarse de límites y validaciones.

## 3. DNS hijacking y DNSSEC

DNS hijacking consiste en alterar la resolución DNS para dirigir a un usuario a una dirección o destino no esperado.

**DNSSEC (Domain Name System Security Extensions)** permite validar criptográficamente la autenticidad e integridad de los datos DNS mediante firmas digitales y una cadena de confianza.

| Tecnología | Propósito |
|---|---|
| DNSSEC | Validar la autenticidad e integridad de respuestas DNS. |
| HTTPS | Proteger la comunicación entre cliente y servidor. |
| HSTS | Indicar al navegador que debe usar HTTPS para un sitio. |
| Detección de ARP spoofing | Identificar posibles suplantaciones ARP en una red local. |

DNSSEC no cifra las consultas DNS; su función principal es la autenticación e integridad de los datos DNS.

## 4. HTML injection y XSS

XSS (Cross-Site Scripting) ocurre cuando contenido no confiable consigue ejecutarse como código en el navegador de otra persona.

La defensa depende del **contexto en el que se inserta el dato**. No existe un único escape válido para todos los contextos.

### Contextos de alto riesgo

- Dentro de un elemento `<script>`: no insertar datos no confiables directamente en código JavaScript.
- Dentro de comentarios HTML: un dato puede intentar cerrar el comentario y alterar el documento.
- En el nombre de una etiqueta: nunca construir nombres de elementos con datos no confiables.
- En atributos o URLs: requieren validación y codificación apropiadas para ese contexto.

Ejemplo seguro para texto en React:

```jsx
function UserName({ name }) {
  return <p>{name}</p>;
}
```

React escapa los valores interpolados como texto en JSX. Sin embargo, esto no convierte cualquier uso de HTML dinámico en seguro.

### Cuidado con dangerouslySetInnerHTML

```jsx
<div dangerouslySetInnerHTML={{ __html: untrustedHtml }} />
```

Esta API inserta HTML directamente. Si el contenido no está sanitizado con una estrategia adecuada, puede introducir XSS.

**Regla:** preferir APIs que traten el dato como texto; cuando sea imprescindible aceptar HTML, usar sanitización mantenida y una política estricta.

## 5. Seguridad del navegador

JavaScript en el navegador se ejecuta dentro de un entorno controlado por el navegador y sujeto a políticas de seguridad.

### Capacidades habituales

Modificar el DOM:

```js
document.body.textContent = 'Hello World';
```

Realizar solicitudes HTTP:

```js
fetch('/api/users');
```

Almacenar datos clave-valor:

```js
localStorage.setItem('theme', 'dark');
const theme = localStorage.getItem('theme');
```

### Restricciones

Un navegador estándar no permite abrir directamente sockets TCP arbitrarios desde JavaScript de una página. El acceso a red se realiza mediante APIs controladas por el navegador y está sujeto a políticas como Same-Origin Policy y CORS.

No almacenar secretos de larga duración en `localStorage`: cualquier JavaScript que se ejecute en el mismo origen puede potencialmente leerlos.

## 6. Same-Origin Policy y document.domain

La **Same-Origin Policy (SOP)** restringe cómo un documento o script de un origen puede interactuar con recursos de otro origen. Un origen se define por esquema, host y puerto.

### document.domain

Históricamente, páginas de subdominios relacionados podían asignar el mismo dominio padre mediante `document.domain` para relajar ciertas restricciones de origen y permitir interacciones entre sus documentos.

Ejemplo histórico:

```js
// En app.example.com
document.domain = 'example.com';

// En admin.example.com
document.domain = 'example.com';
```

Este mecanismo es obsoleto y desaconsejado. Relajar el límite entre subdominios puede ampliar la superficie de confianza: un subdominio menos confiable puede afectar a otro que comparte ese mecanismo.

### Alternativa para comunicación entre ventanas

Usar `window.postMessage()` y validar el origen esperado:

```js
const trustedOrigin = 'https://trusted.example.com';

window.addEventListener('message', (event) => {
  if (event.origin !== trustedOrigin) return;

  // Validar también la estructura y el tipo de event.data.
  console.log(event.data);
});
```

No usar `'*'` como `targetOrigin` cuando se conoce el origen de destino.

## 7. Procesos externos en Node.js

El módulo `node:child_process` permite crear procesos externos.

### spawnSync()

`spawnSync()` ejecuta un proceso de forma síncrona: Node.js espera a que termine y el Event Loop queda bloqueado durante ese tiempo.

```js
const { spawnSync } = require('node:child_process');

const result = spawnSync('cat', ['file.txt'], {
  shell: false,
  timeout: 5000,
  encoding: 'utf8'
});

if (result.error) {
  throw result.error;
}

console.log(result.stdout);
```

### ¿Por qué pasar argumentos como array ayuda?

Al ejecutar con `shell: false`, los argumentos se entregan directamente al ejecutable, sin que un shell interprete metacaracteres como `;`, `&&` o `|`. Esto mitiga la inyección de comandos a través del shell.

**No significa que toda entrada sea segura.** Todavía puede haber argument injection, abuso de opciones del ejecutable, rutas manipuladas o ejecución de binarios no confiables.

### spawn() vs. spawnSync()

| Característica | spawn() | spawnSync() |
|---|---|---|
| Ejecución | Asíncrona | Síncrona |
| Bloquea el Event Loop | No espera de forma síncrona | Sí |
| Shell por defecto | No | No |
| Resultado | Objeto ChildProcess | Resultado del proceso |

### Recomendaciones

- Preferir `spawn()` en servidores que atienden solicitudes concurrentes.
- Mantener `shell: false`, salvo que exista una necesidad justificada.
- Usar una allowlist de ejecutables y validar argumentos.
- No concatenar entradas del usuario en comandos.
- Configurar timeout y límites de salida.
- Ejecutar con privilegios mínimos.

## Repaso del cuestionario

Las siguientes preguntas resumen el formulario trabajado durante el estudio. **Solo se marca como confirmada la respuesta que el propio formulario mostró como correcta o incorrecta.** Las demás son respuestas propuestas para repasar, no una clave oficial.

| Tema / pregunta | Respuesta de estudio | Estado |
|---|---|---|
| ¿Qué puede hacer una dependencia maliciosa? | Exfiltrar secretos, minar criptomonedas, ocultarse e instalar malware. | Por validar en el formulario |
| ¿Qué mitiga ReDoS en Node.js? | Motor de tiempo lineal compatible, aislamiento con workers y análisis estático. | Por validar en el formulario |
| ¿Qué mitiga DNS hijacking en el servidor DNS? | DNSSEC para firmar y validar respuestas autoritativas. | Por validar en el formulario |
| ¿Qué contextos HTML no son seguros para datos no confiables? | Dentro de `<script>`, comentarios HTML y nombres de etiquetas. | Por validar en el formulario |
| ¿Qué puede hacer JavaScript en un navegador estándar? | Modificar DOM, usar fetch/XHR y guardar datos en localStorage; no abrir sockets TCP arbitrarios. | Por validar en el formulario |
| ¿Por qué es peligroso `document.domain`? | **B:** un subdominio que establece el dominio padre puede acceder a otros que hacen lo mismo, bajo las condiciones del mecanismo. | Confirmada por retroalimentación del formulario |
| ¿`spawnSync('cat', [filename])` evita riesgos de command injection al pasar argumentos directamente sin shell? | **A — True.** Evita la interpretación del shell; no elimina argument injection ni otros riesgos. | Confirmada por retroalimentación del formulario |

## Buenas prácticas generales

### Aplicaciones web

- Validar entradas y aplicar codificación contextual de salida.
- Evitar insertar HTML no confiable.
- Comprender SOP, CORS, cookies y sesiones.
- Usar HTTPS y configurar políticas de seguridad adecuadas.

### Node.js

- Evitar bloquear el Event Loop.
- No construir comandos concatenando entradas del usuario.
- Validar argumentos y rutas de procesos externos.
- Proteger variables de entorno y secretos.
- Mantener dependencias actualizadas y revisadas.

### DevSecOps y supply chain

- Integrar análisis de dependencias y código en CI/CD.
- Generar y mantener un SBOM.
- Verificar integridad y procedencia de artefactos.
- Aplicar mínimo privilegio.
- Revisar alertas y hallazgos de seguridad.

## Referencias

- [Introduction to JavaScript Security (LFS184) – Linux Foundation](https://training.linuxfoundation.org/)
- [OpenJS Foundation – anuncio del curso LFS184](https://openjsf.org/blog/openjs-free-course-intro-to-javascript-security)
- [Node.js – Child Process](https://nodejs.org/api/child_process.html)
- [React – dangerouslySetInnerHTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html)
- [MDN – Same-Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- [OWASP](https://owasp.org/)
- [OpenSSF](https://openssf.org/)

---

**Autor:** Santiago Mejía  
**Curso:** Introduction to JavaScript Security (LFS184)  
**Propósito:** apuntes personales, ejemplos y repaso de conceptos de seguridad JavaScript.

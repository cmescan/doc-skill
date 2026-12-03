---
name: documentar-produccion
description: Documenta una producción o carpeta de clases ObjectScript (.cls) de InterSystems IRIS y genera un .md con arquitectura, componentes, endpoints y modelo de datos. Si hay una instancia accesible, lo completa en sólo lectura con lo que el fuente no trae (web apps, credenciales, lookups, una traza real, una fila de ejemplo). Úsala al pedir documentar código, clases o una producción.
when_to_use: El usuario pide documentar, describir o inventariar una carpeta de clases .cls, un servicio SOAP/REST o una producción de IRIS Interoperability, aunque no escriba ningún /comando.
---

# Documentar una producción IRIS

Recibe una carpeta con clases `.cls` y escribe un único `.md` que alguien nuevo pueda usar. Esta skill
**lee, no modifica**: no edites ni compiles nada de la carpeta que documentas, y si consultas la instancia
(ver «Lo que el fuente no trae») lo haces **sólo en lectura**.

## Entrada y salida

- **Entrada:** la carpeta que indique el usuario. Si no dice ninguna, pregúntala; no adivines.
- **Salida:** `DOCUMENTACION.md` en la carpeta desde la que se lanza Claude, salvo que el usuario dé otra
  ruta. Si el fichero ya existe, sobrescríbelo (es un artefacto generado).
- Escribe el documento en el idioma del usuario.

## Cómo trabajar

1. Lista todos los `.cls` de la carpeta (recursivo) y **léelos enteros**; no resumas a partir de nombres.
2. De cada clase saca: nombre completo (`Paquete.Clase`), `Extends`, `Parameter`s, propiedades, `XData`,
   métodos públicos y, si los hay, `WebMethod`, rutas de `UrlMap`, `Index`, `SqlProc`.
3. Decide si es una **producción de Interoperability** (hay `Ens.Production`, `Ens.BusinessService`,
   `Ens.BusinessProcess`, `Ens.BusinessOperation`, `Ens.Request`/`Ens.Response`, reglas) o **código IRIS
   sin producción** (tablas, `%CSP.REST`, `%SOAP.WebService`, instaladores). Dilo en la Arquitectura.
4. **Complementa con la instancia en ejecución**, si hay una accesible: web apps, credenciales, tablas de
   lookup, una traza real y una fila de ejemplo (sección siguiente). Sólo lo que el código muestra que
   existe, y sólo en lectura. Si no hay instancia, sáltalo y dilo en «Lo que no cubre».
5. Rellena los 8 apartados, en este orden y con estos títulos. Comprueba al final que **cada clase de la
   carpeta aparece** en el Inventario.

## Lo que el fuente no trae

Cinco cosas no pueden salir de los `.cls`: las crea un instalador o alguien a mano, se configuran en el
Portal, se importan, o sólo existen al ejecutar. Se documentan consultando la instancia:

| Qué añadir | Qué se documenta | Por qué no está en el fuente | Apartado |
|---|---|---|---|
| Aplicaciones web | ruta, autenticación, clase despachadora | las crea un instalador o alguien a mano, no la producción | 3 y 6 |
| Credenciales | qué credencial usa cada componente y dónde está definida; **nunca su valor** | se configuran en el Portal | 5 y 6 |
| Tablas de lookup | nombre y contenido de las que usen las DTL | se importan; el fuente sólo las invoca | 4 y 6 |
| Una traza de mensaje | un recorrido real, con sus saltos | sólo existe en tiempo de ejecución | 7 |
| Un dato de ejemplo | una fila real del destino, con un `SELECT` | está en la base de datos, no en el código | 4 |

### Reglas de esta fase

- **Sólo lectura.** `SELECT`, listados y lecturas. Nunca crear, modificar, compilar, importar, arrancar ni
  parar la producción, y **nunca enviar un mensaje para fabricar una traza**: si no hay sesiones, dilo.
- **Namespace explícito**: el de la producción que documentas, en cada consulta. Si no lo sabes, pregúntalo.
- **Marca el origen.** Cada dato de esta fase lleva «(en ejecución, `<namespace>`, `<fecha>`)»; los del código
  siguen citando su clase. No mezcles los dos sin marcarlos.
- **Si no puedes consultar** (sin herramienta, instancia parada, sin permisos), escribe «no se pudo consultar
  la instancia» en cada apartado afectado y repítelo en «Lo que no cubre». No rellenes con lo que «debería»
  haber.
- **Si la instancia contradice al código o a un comentario** (una web app con otra autenticación, una
  credencial que no existe, un lookup vacío), es una contradicción: señálala con las dos fuentes.
- **El `.md` se versiona.** Ni un secreto ni un dato personal real pueden llegar a él (ver cada punto).

### Cómo sacar cada cosa

Con el MCP `iris-interop-dev` (u otra herramienta de sólo lectura equivalente):

1. **Aplicaciones web.** En `%SYS`: `SELECT Name, DispatchClass, NameSpace, AutheEnabled, Enabled FROM
   Security.Applications`, filtrando por la `DispatchClass` de las clases de la carpeta (`%CSP.REST`,
   `%SOAP.WebService`…) o por el `NameSpace` de la producción. Documenta ruta (`Name`), clase despachadora,
   `Enabled` y la autenticación **traducida** de `AutheEnabled` (misma tabla que en el apartado 3). Si la
   carpeta no tiene clases despachadoras ni servicios HTTP/REST/SOAP: «no aplica».
2. **Credenciales.** Del XML de la producción, cada ajuste que apunta a una credencial (`Credentials`,
   `Credential`…) y a qué componente pertenece. Comprueba que existe en el namespace con el listado de
   credenciales (ID y usuario; p. ej. `iris_credential_list`, que no devuelve contraseñas). Documenta sólo las
   que **usa algún componente de la producción**, no todas las del namespace. Si una no existe: «no existe en
   la instancia».
3. **Tablas de lookup.** Busca `Lookup(`, `..Lookup(` y `Ens.Util.LookupTable` en DTL, reglas y BPL (incluidos
   los bloques `CDATA`). Por cada tabla: nombre, qué clase la usa y su contenido:
   `SELECT KeyName, DataValue FROM Ens_Util.LookupTable WHERE TableName = '<tabla>' ORDER BY KeyName`
   (más de 25 filas: las 25 primeras y el total). Tabla invocada que no existe o está vacía: hallazgo, porque
   el `Lookup` devolverá su valor por defecto **sin error**. Sin ningún `Lookup` en el código: «no aplica».
4. **Una traza de mensaje.** Elige una sesión **terminada con éxito** que haya entrado por un componente de
   entrada que documentas (`iris_interop_query` con `what=messages` y `source=<BS>` para elegirla; después
   `what=trace` con su `session_id`). Preséntala como `Sesión <n> — <fecha>` y una tabla
   `Paso | Origen | Destino | Clase del cuerpo | Estado | Hora`, más una frase («BS → router → BO, 3 saltos»).
   Estado 9 = completado, 8 = error. Contrasta los saltos con el diagrama del apartado 1: si difieren, es una
   contradicción. Si hay una sesión con error reciente, añade una segunda traza corta con el texto del evento
   del Event Log. **No incluyas el cuerpo del mensaje**: sólo cabeceras y eventos.
5. **Un dato de ejemplo.** Una sola fila del destino principal (tabla persistente de la carpeta, o la tabla
   externa en la que escribe un Business Operation), con su `SELECT` y el resultado en una tabla. Elige, si
   puedes, **la fila del mensaje de la traza** para que se vea el recorrido completo. Sólo las columnas que el
   código escribe, `TOP 1`/`LIMIT 1`. En una base externa, consulta **sólo con la conexión y la credencial que
   ya usa el componente**, y sólo `SELECT`: no abras otras conexiones ni uses otras credenciales.

### Qué no puede llegar al documento

- **Contraseñas y secretos:** ni el valor, ni «cómo recrear la credencial» con su valor, ni en un ejemplo, ni
  si lo ves en un resultado. Se escribe el **nombre** de la credencial y **dónde vive**; el usuario puede
  citarse, la contraseña nunca. Si un secreto ya estaba en el código, avísalo como riesgo; borrar la línea no
  basta, hay que rotarlo.
- **Datos personales reales** (pacientes): en el ejemplo, prefiere una fila de prueba con una clave claramente
  sintética. Si sólo hay filas reales, enmascara nombre, documentos de identidad y fecha de nacimiento
  (`***`) y di que está enmascarada. Nunca columnas de contraseña, token o similares.

## Apartados

### 1. Arquitectura
Una frase de contexto y un **diagrama mermaid** (bloque ```` ```mermaid ````, `flowchart LR` o `TD`):
quién llama a qué, qué escribe dónde, qué clases son entrada, proceso y almacenamiento. Pocos nodos
(≤ 10), con nombres reales de clases o aplicaciones web. Indica si es producción o no (paso 3).

### 2. Inventario de componentes
Tabla **agrupada por tipo** (un subtítulo o bloque por tipo): persistentes/tablas, servicios SOAP,
servicios REST, Business Service/Process/Operation, mensajes, utilidades, instaladores/setup, otros.
Columnas: `Clase | Hereda de | Qué hace (una línea)`. Si no hereda de nada, escribe «— (sin superclase)».
Deduce el tipo de la superclase real, no del nombre del paquete.

### 3. Interfaces / endpoints
Una tabla por protocolo, sólo con lo que el código expone de verdad:
`Protocolo | Clase | Ruta | Operación/método | Autenticación`.
- REST: cada `<Route>` del `UrlMap` con su verbo HTTP y su método; la ruta base sale de la aplicación web
  (`DispatchClass`) si algún instalador la define.
- SOAP: cada `[ WebMethod ]`, el `SERVICENAME`, el `NAMESPACE` XML y dónde se publica el WSDL.
- Autenticación: dila **tal como está configurada** en el instalador/aplicación web (`AutheEnabled`,
  `AuthenticationMethods`), traduciendo el valor (p. ej. 32 = password, 64 = no autenticado, 96/97 =
  combinaciones). Si no se puede saber, «no está en el código».
- **Aplicaciones web:** una tabla `Ruta | Clase despachadora | Autenticación | Habilitada`, con lo que dice la
  instancia (punto 1 de «Cómo sacar cada cosa»). Si un instalador de la carpeta o un comentario dicen otra
  cosa, es una contradicción: no elijas una versión en silencio.

### 4. Modelo de datos y mensajes
Por cada clase persistente o mensaje: tabla `Propiedad | Tipo | Obligatorio | Notas` (longitud máxima,
colecciones, valor por defecto, índices). `Obligatorio` = `[ Required ]` **o** validado como obligatorio
en el código de un endpoint; si difieren, anótalo. Añade, por endpoint: campos de entrada, forma de la
respuesta y **códigos/estados de error** que devuelve.

- **Tablas de lookup:** por cada una que usen las DTL, reglas o BPL, su nombre, quién la usa y su contenido
  (punto 3 de «Cómo sacar cada cosa»), o «no aplica».
- **Dato de ejemplo:** un `SELECT` y una fila real del destino (punto 5), marcada «(en ejecución, …)».

### 5. Configuración por entorno
Tabla `Ajuste | dev | pre | prod`. Incluye puertos, rutas de instalación, namespaces, usuarios,
aplicaciones web, URLs. Rellena **sólo lo que el código fija**; lo demás, «no está en el código (está en el
servidor)». No inventes valores de pre/prod. Si el código sólo trae un entorno, ponlo en `dev` y marca el
resto.

**Credenciales:** una tabla `Componente | Ajuste | Credencial | Dónde se define | Existe en la instancia`
(punto 2). Sólo nombres y dónde viven; nunca el valor.

### 6. Despliegue
Orden de carga/ejecución (qué clase se importa primero, en qué namespace, qué método se lanza). Después,
una lista de **lo que hay que crear a mano** y no viene en las clases: conexiones SQL Gateway,
credenciales, aplicaciones web, usuarios/roles, tablas de lookup, bases de datos/namespaces. Añade las
**dependencias externas**: clases o namespaces que el código referencia pero que no están en la carpeta.
De cada cosa que haya que crear a mano (credenciales, aplicaciones web, tablas de lookup), di si **existe ya
en la instancia consultada**.

### 7. Operación
Cómo buscar un mensaje o un registro, cómo reenviarlo, qué alertas hay y a dónde van. En una producción:
Visual Trace, Message Viewer, `Ens.Alert`. Sin producción: consultas SQL sobre las tablas, endpoint de
salud si existe, y «no aplica» para reenvío y alertas si el código no los tiene.

**Una traza real** de un mensaje (punto 4): la sesión, sus saltos en una tabla y la frase que resume el
recorrido. Sin sesiones en la instancia: «no hay trazas», sin enviar ningún mensaje.

### 8. Lo que no cubre
Límites conocidos: qué apartados quedan a medias y por qué, qué hay fuera de la carpeta, inconsistencias
detectadas entre endpoints, **lo que no se pudo consultar en la instancia**, y las **contradicciones** del
paso siguiente.

## Reglas

- **Si un apartado no aplica o no se puede sacar del código, dilo** («no aplica» / «no está en el
  código»). Nunca lo inventes ni lo omitas: los 8 títulos aparecen siempre.
- **Credenciales: di qué credencial se usa y dónde vive, nunca su valor**, aunque aparezca en claro en el
  código o en un comentario. Escribe «contraseña en claro en `Fichero.cls`» y nada más; señálalo además
  como riesgo en «Lo que no cubre».
- **Contradicciones:** si comentarios y configuración real dicen cosas distintas (p. ej. un comentario
  dice autenticación por password y el instalador deja acceso anónimo), **señálalo** en el apartado que
  toque y en «Lo que no cubre», citando ambos sitios (`Clase`). No elijas una versión en silencio.
- Cita siempre el origen de cada dato: la clase del código o «(en ejecución, namespace, fecha)». Nada de
  afirmaciones sin fuente.
- No añadas funcionalidad que el código no tenga ni «recomendaciones» de diseño: documenta lo que hay.

## Antes de dar por terminado

Comprueba y, si falla algo, corrígelo:

- [ ] Los 8 apartados existen, con los títulos de arriba.
- [ ] Todas las clases de la carpeta están en el Inventario, agrupadas por tipo y con su `Extends`.
- [ ] Cada endpoint (REST y SOAP) tiene protocolo, ruta, operación y autenticación.
- [ ] El diagrama mermaid es válido (nodos y flechas bien cerrados).
- [ ] No aparece ningún valor de contraseña ni secreto en el documento (busca con grep el texto exacto
  de cualquier credencial que hayas visto en el código).
- [ ] Las contradicciones y huecos están en «Lo que no cubre».
- [ ] Cada dato sacado de la instancia lleva «(en ejecución, …)»; lo que no se pudo consultar dice «no se
  pudo consultar la instancia» y está en «Lo que no cubre». No se ha escrito nada en la instancia.
- [ ] Aplicaciones web: ruta, clase despachadora y autenticación traducida, o «no aplica».
- [ ] Credenciales: componente, credencial y dónde se define; ni una contraseña (el grep de arriba lo cubre).
- [ ] Lookups: cada tabla invocada con su contenido, o «no aplica» / «no existe en la instancia».
- [ ] Traza: una sesión real con sus saltos y sin cuerpo del mensaje; coincide con el diagrama o la
  discrepancia está señalada.
- [ ] Dato de ejemplo: una sola fila, sin datos personales reales (o enmascarados) ni columnas secretas.

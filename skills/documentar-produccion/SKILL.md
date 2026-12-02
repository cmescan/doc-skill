---
name: documentar-produccion
description: Documenta una producción o carpeta de clases ObjectScript (.cls) de InterSystems IRIS y genera un .md con arquitectura, componentes, endpoints y modelo de datos. Úsala al pedir documentar código, clases o una producción.
when_to_use: El usuario pide documentar, describir o inventariar una carpeta de clases .cls, un servicio SOAP/REST o una producción de IRIS Interoperability, aunque no escriba ningún /comando.
---

# Documentar una producción IRIS

Recibe una carpeta con clases `.cls` y escribe un único `.md` que alguien nuevo pueda usar. Esta skill
**lee código, no lo modifica**: no edites ni compiles nada de la carpeta que documentas.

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
4. Rellena los 8 apartados, en este orden y con estos títulos. Comprueba al final que **cada clase de la
   carpeta aparece** en el Inventario.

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

### 4. Modelo de datos y mensajes
Por cada clase persistente o mensaje: tabla `Propiedad | Tipo | Obligatorio | Notas` (longitud máxima,
colecciones, valor por defecto, índices). `Obligatorio` = `[ Required ]` **o** validado como obligatorio
en el código de un endpoint; si difieren, anótalo. Añade, por endpoint: campos de entrada, forma de la
respuesta y **códigos/estados de error** que devuelve.

### 5. Configuración por entorno
Tabla `Ajuste | dev | pre | prod`. Incluye puertos, rutas de instalación, namespaces, usuarios,
aplicaciones web, URLs. Rellena **sólo lo que el código fija**; lo demás, «no está en el código (está en el
servidor)». No inventes valores de pre/prod. Si el código sólo trae un entorno, ponlo en `dev` y marca el
resto.

### 6. Despliegue
Orden de carga/ejecución (qué clase se importa primero, en qué namespace, qué método se lanza). Después,
una lista de **lo que hay que crear a mano** y no viene en las clases: conexiones SQL Gateway,
credenciales, aplicaciones web, usuarios/roles, tablas de lookup, bases de datos/namespaces. Añade las
**dependencias externas**: clases o namespaces que el código referencia pero que no están en la carpeta.

### 7. Operación
Cómo buscar un mensaje o un registro, cómo reenviarlo, qué alertas hay y a dónde van. En una producción:
Visual Trace, Message Viewer, `Ens.Alert`. Sin producción: consultas SQL sobre las tablas, endpoint de
salud si existe, y «no aplica» para reenvío y alertas si el código no los tiene.

### 8. Lo que no cubre
Límites conocidos: qué apartados quedan a medias y por qué, qué hay fuera de la carpeta, inconsistencias
detectadas entre endpoints, y las **contradicciones** del paso siguiente.

## Reglas

- **Si un apartado no aplica o no se puede sacar del código, dilo** («no aplica» / «no está en el
  código»). Nunca lo inventes ni lo omitas: los 8 títulos aparecen siempre.
- **Credenciales: di qué credencial se usa y dónde vive, nunca su valor**, aunque aparezca en claro en el
  código o en un comentario. Escribe «contraseña en claro en `Fichero.cls`» y nada más; señálalo además
  como riesgo en «Lo que no cubre».
- **Contradicciones:** si comentarios y configuración real dicen cosas distintas (p. ej. un comentario
  dice autenticación por password y el instalador deja acceso anónimo), **señálalo** en el apartado que
  toque y en «Lo que no cubre», citando ambos sitios (`Clase`). No elijas una versión en silencio.
- Cita siempre la clase de origen de cada dato; nada de afirmaciones sin fuente en el código.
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

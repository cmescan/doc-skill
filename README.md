# documentar-produccion

Plugin con una skill que, dada una carpeta de clases `.cls` de InterSystems IRIS, genera un
`DOCUMENTACION.md` con arquitectura, inventario, endpoints, modelo de datos, configuración por entorno,
despliegue, operación y límites. Se activa sola al pedir documentar código o una producción.

## Instalación

```text
/plugin marketplace add cmescan/doc-skill        (o la ruta local a esta carpeta)
/plugin install documentar-produccion@doc-skill
/reload-plugins
```

## Uso

Pídelo en lenguaje natural: «documenta las clases de esta carpeta». La skill lee los `.cls` y no modifica
nada de la carpeta.

**Qué hay en la instancia y no en el código.** Si hay una instancia IRIS accesible (p. ej. con el MCP
`iris-interop-dev`), la skill la consulta **sólo en lectura** y añade lo que el fuente no puede dar:

| Se añade | Apartado |
|---|---|
| Aplicaciones web: ruta, autenticación, clase despachadora | 3 y 6 |
| Credenciales: cuál usa cada componente y dónde se define (**nunca su valor**) | 5 y 6 |
| Tablas de lookup que usan las DTL: nombre y contenido | 4 y 6 |
| Una traza real de mensaje, con sus saltos (sin el cuerpo) | 7 |
| Una fila real del destino, con su `SELECT` (sin datos personales reales) | 4 |

Cada dato de la instancia va marcado «(en ejecución, namespace, fecha)». Si no hay instancia, esos huecos
quedan como «no se pudo consultar la instancia» en «Lo que no cubre». La skill no envía mensajes ni escribe
en la instancia, aunque eso deje sin traza.

Sigue sin ver los miembros heredados de clases que no están en la carpeta.

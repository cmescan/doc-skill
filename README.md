# documentar-produccion

Plugin con una skill que, dada una carpeta de clases `.cls` de InterSystems IRIS, genera un
`DOCUMENTACION.md` con arquitectura, inventario, endpoints, modelo de datos, configuración por entorno,
despliegue, operación y límites. Se activa sola al pedir documentar código o una producción.

## Instalación

```text
/plugin marketplace add <usuario>/<repo>        (o la ruta local a esta carpeta)
/plugin install documentar-produccion@doc-skill
/reload-plugins
```

## Uso

Pídelo en lenguaje natural: «documenta las clases de esta carpeta». La skill sólo lee ficheros: no ve
lo que hay desplegado en el servidor (web apps reales, filas de las tablas, miembros heredados).

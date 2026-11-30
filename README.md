# LlanquihueTourApp

Aplicación de consola en Java para gestionar colaboradores y servicios turísticos en la zona del Lago Llanquihue.

Autor: Fernando Silva

 Cambios de esta semana

Se agregó la jerarquía de servicios turísticos aplicando herencia (`extends`) y sobrescritura de `toString()` (`@Override`), manteniendo el proyecto separado en los paquetes `model`, `data` y `ui`.

 Clases implementadas

- `model.ServicioTuristico`: clase padre con `nombre` y `duracionHoras`.
- `model.RutaGastronomica`: extiende de `ServicioTuristico` y agrega `numeroDeParadas`.
- `model.PaseoLacustre`: extiende de `ServicioTuristico` y agrega `tipoEmbarcacion`.
- `model.ExcursionCultural`: extiende de `ServicioTuristico` y agrega `lugarHistorico`.
- `data.GestorServicios`: crea los 6 servicios de prueba y los imprime por consola.
- `ui.Main`: menú principal actualizado para mostrar los servicios turísticos.

 Cómo ejecutar

1. Abrir el proyecto en NetBeans.
2. Ir a `ui/Main.java` y ejecutarlo (`Shift + F6`).
3. Ingresar la opción 5 en la consola para ver los servicios de prueba.

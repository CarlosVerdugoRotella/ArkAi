# PROTOCOLO DE HILO — un libro de obras por hilo

Un hilo = una obra = un libro. No se mezclan obras en el mismo hilo.

## Antes de empezar
Leer `REGLAS.md`, `FORMATO_LIBRO.md` y `ESTILO.md`.

## Paso 1 — Datos de la obra (usuario)
El usuario entrega, en cualquier formato:
- Nombre del proyecto, dirección, comuna y propietario.
- Número y fecha del permiso de edificación.
- Profesionales intervinientes (se omiten los que no existan).
- Fecha de inicio y de término estimadas, o un estimado general.

La IA confirma los datos en una sola respuesta y pregunta sólo lo indispensable.

## Paso 2 — Relato (usuario)
El usuario relata lo ocurrido, en lenguaje coloquial, con periodos y orden. Puede indicar quién firma cada anotación; si no lo indica, firma Carlos Verdugo R.

## Paso 3 — Tabla de revisión (IA)
La IA entrega una tabla con:

| N° | Fecha y día | Origen de fecha | Anotación técnica | Firmante y rol |
|---|---|---|---|---|

- "Origen de fecha": declarada o estimada.
- Debajo de la tabla: lista corta de dudas reales, si las hay, y avisos de fechas que caigan en domingo o feriado.

## Paso 4 — Correcciones (usuario)
El usuario edita textos, fechas o firmantes, o da instrucciones generales ("cambia a presente", "divide esta entrada"). La IA aplica los cambios y muestra la tabla actualizada.

## Paso 5 — Aprobación
El usuario aprueba expresamente. Sólo entonces se genera el documento.

## Paso 6 — Documento
La IA genera el PDF según `FORMATO_LIBRO.md`. El usuario lo imprime, lo firma y lo incluye en la carpeta de entrega.

## Paso 7 — Aprendizaje
Después de aprobar, el usuario entrega la versión final con sus correcciones. La IA compara contra la propuesta original y propone cambios a `ESTILO.md` (vocabulario, tono, estructuras). El usuario aprueba cada cambio antes de guardarlo.

## Paso 8 — Publicación (fase posterior)
Con el libro aprobado, se publica en línea sin contraseña y se genera el QR antes de imprimir.

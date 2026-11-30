# FORMATO DEL LIBRO DE OBRAS

Referencia de formato: OGUC art. 1.2.7 y guía de Libro de Obras de la DOM de Las Condes. Mantener estas referencias actualizadas. No presentarlas en la carátula como una declaración de conformidad normativa.

## 1. Carátula

- Una página, sin folio. Centrar el título «LIBRO DE OBRAS» y colocar debajo el nombre del proyecto.
- Organizar los datos en dos columnas (rótulo y valor), con líneas horizontales finas entre filas y espacio visible entre secciones.
- **1. Individualización del proyecto:** nombre, dirección, comuna, rol de avalúo si se conoce, tipo, número y fecha del permiso, y propietario.
- **2. Listado de profesionales:** incluir solo a quienes intervienen, con nombre y rol. Omitir los cargos que no correspondan.
- No incluir RUT por defecto ni subtítulos que afirmen conformidad normativa.
- Colocar el bloque de verificación digital debajo de los datos, separado visualmente (véase la sección 6).

## 2. Hojas de anotaciones y firmas

- Ordenar las anotaciones cronológicamente. Cada una lleva número, fecha, texto y su propia estampa de firma.
- Tratar cada anotación como un bloque indivisible: encabezado, texto, espacio para firma manuscrita, línea de firma, nombre y rol o profesión del firmante. Dejar **3 cm libres sobre la línea de firma**.
- Si el bloque no cabe completo, trasladarlo a la hoja siguiente. No reducir la letra ni el espacio de firma para hacerlo caber. No fijar una cantidad de anotaciones por hoja.
- Entre dos anotaciones de una misma hoja, dejar espacio debajo del cargo, trazar una línea horizontal fina y dejar espacio antes del encabezado siguiente. Usar como pauta 4 a 5 mm a cada lado del separador. No poner separador después de la última anotación de la hoja.
- Mostrar «Hoja N de M» una sola vez, al pie y fuera del área de texto. Numerar desde la primera hoja de anotaciones; no contar la carátula. Calcular M con las hojas efectivamente generadas, incluida la del cierre.

Ejemplo de estampa, precedida por el espacio libre para firmar:

```
______________________
Carlos Verdugo R.
Arquitecto/Constructor
```

## 3. Cierre

Integrar el texto estándar una sola vez, inmediatamente después del último comentario de la última anotación. El cierre comparte la fecha y el bloque de firma de esa anotación, con las estampas de los profesionales que correspondan. No agregar título «Nota de cierre», fecha repetida, bloque de firmas duplicado ni página de cierre independiente.

> Con esta nota se cierra el Libro de Obras por haberse terminado esta construcción y se certifica que esta fue ejecutada conforme a los planos y especificaciones técnicas del permiso de edificación otorgado (y sus modificaciones aprobadas, si las hubiere), de acuerdo con la normativa vigente.

Reservar un espacio fijo al pie de esa misma página para el segundo bloque de verificación digital, separado de la firma y del folio. Si no cabe, mover la última anotación completa a la hoja siguiente y poner allí el QR al pie. No dejar el QR solo en una página adicional.

## 4. Elementos que no van

- Publicidad, marcas de plataforma ni metadatos internos visibles.
- Marcas de fecha estimada, comentarios editoriales ni restos de borrador.
- QR decorativos o ilustrativos.

## 5. Presentación

- Tamaño carta, con margen izquierdo de 3 cm para perforar y archivar.
- Tipografía sobria y legible. Mantener la misma composición en todas las obras y dejar que el contenido determine el número de hojas.

## 6. Verificación digital (QR y URL)

- Tras la aprobación de la tabla de anotaciones y antes de imprimir, incorporar automáticamente el bloque de verificación en la carátula y al pie de la hoja que contiene el cierre.
- Asignar un código único por libro con el formato `LOD-AAAA-NNN-xxxxxx`: año, correlativo de tres dígitos y seis caracteres alfanuméricos aleatorios en minúscula. Reservar el correlativo `000` para pruebas. Conservar el mismo código al regenerar el mismo libro.
- Construir la URL `https://libro-de-obras-profesional.vercel.app/l/[CODIGO]`, sustituyendo `[CODIGO]` por el código asignado. El QR apunta al visor, no a la URL directa del archivo en Supabase.
- Ambos bloques muestran el rótulo «Verificación digital del Libro de Obras», el mismo código, la misma URL completa y legible, y un QR de aproximadamente 2,5 × 2,5 cm, generado con una librería de QR. El bloque no sustituye la firma manuscrita.
- Guardar el PDF como `[CODIGO].pdf`, sin espacios y con una sola extensión `.pdf`.

### Firma y publicación

- Imprimir, firmar a mano y escanear. Comprobar que ambos QR sigan siendo legibles en el escaneo.
- Revisar que la copia firmada sea apta para publicación pública antes de subirla a la raíz del bucket público `libros` de Supabase con el mismo nombre `[CODIGO].pdf`. Si se reemplaza una copia, respaldar la versión anterior por separado y conservar el nombre activo para que el QR impreso siga funcionando.
- Mientras no exista el archivo, el visor muestra «Documento en proceso de publicación». El visor no lista el contenido del bucket. Tras publicar, comprobar que la URL del QR abra el escaneo firmado correcto.

## 7. Revisión final del PDF

Hacer una sola pasada sobre el PDF generado antes de entregarlo para impresión:

1. **Contenido:** comprobar que estén todas las anotaciones aprobadas, una vez cada una, y que el cierre aparezca una sola vez. Usar la tabla aprobada con las correcciones incorporadas como fuente limpia; no copiar el texto corrido de un PDF comentado.
2. **Maquetación:** revisar visualmente todas las páginas. Confirmar que cada anotación incluya su firma en la misma hoja, que queden los 3 cm libres para firmar y que el separador no se confunda con la línea de firma. Revisar también que la portada no lleve folio y que cada hoja tenga un único «Hoja N de M», con el total correcto.
3. **QR:** escanear ambos códigos y comprobar que apuntan a la misma URL del visor y que coincide con la URL impresa. No exigir que el escaneo firmado esté publicado antes de imprimir; verificarlo después de la publicación, según la sección 6.

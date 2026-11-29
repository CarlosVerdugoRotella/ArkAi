# FORMATO DEL LIBRO DE OBRAS

Base normativa: OGUC art. 1.2.7 y guía de libro de obras de la DOM de Las Condes. Si cambia la norma, se actualiza este archivo.

## 1. Carátula
Una página con:
- Título: LIBRO DE OBRAS.
- Individualización del proyecto: nombre, dirección, comuna.
- Número y fecha del permiso de edificación.
- Propietario.
- Profesionales intervinientes que existan: arquitecto, calculista, constructor, ITO, supervisor, revisor independiente, revisor de cálculo y proyectistas de especialidades. Los que no existen se omiten.
- Bloque de verificación digital en el PDF final (ver sección 6).

## 2. Hojas de anotaciones
- Cada hoja lleva número correlativo ("Hoja N de M").
- Cada hoja puede contener varias anotaciones, ordenadas cronológicamente.
- Cada anotación incluye:
  - fecha;
  - texto;
  - al final de la nota, la estampa de firma: una línea para firmar, el nombre completo del firmante debajo de la línea y, bajo el nombre, su rol o profesión.
- Ejemplo de estampa (al pie de cada nota):

```
______________________
Carlos Verdugo R.
Arquitecto/Constructor
```

- No se mezclan firmas: cada anotación se firma por separado.

## 3. Nota de cierre
Se integra al final de la última anotación (a continuación del último comentario de término de obra), compartiendo su misma fecha y estampa de firma — nunca como sección o bloque aparte. Lleva este texto estándar:

> Con esta nota se cierra el Libro de Obras por haberse terminado esta construcción y se certifica que esta fue ejecutada conforme a los planos y especificaciones técnicas del permiso de edificación otorgado (y sus modificaciones aprobadas, si las hubiere), de acuerdo con la normativa vigente.

Debajo va la estampa de firma (línea, nombre y bajo el nombre el rol) de los profesionales que correspondan. Al pie de esa misma página se repite el bloque de verificación digital, sin separar la nota de cierre ni interferir con las firmas.

## 4. Elementos que no van
- Publicidad.
- Marcas de fecha estimada.
- Metadatos o marcas internas de la plataforma.
- QR decorativos o ilustrativos.

## 5. Presentación
- Tamaño carta, margen cómodo para perforar y archivar.
- Tipografía sobria y legible; sin decoración.
- Mismo formato en todas las obras.

## 6. Verificación digital (QR y URL)
- Después de que el usuario apruebe la tabla de entradas y antes de imprimir, el script que genera el PDF incorpora automáticamente el bloque de verificación en la carátula y al pie de la página que contiene la nota de cierre.
- Usar un código único por libro, `LOD-AAAA-NNN-xxxxxx`: año, correlativo de tres dígitos y seis caracteres alfanuméricos aleatorios en minúscula. El correlativo `000` se reserva para pruebas. Una vez asignado, conservar el mismo código en todas las versiones del mismo libro.
- Construir la URL `https://libro-de-obras-profesional.vercel.app/l/[CODIGO]`, reemplazando `[CODIGO]` por el código del libro. El QR apunta al visor, no a la URL directa del archivo en Supabase.
- El bloque lleva el rótulo «Verificación digital del Libro de Obras», el código, la URL completa legible y un QR de aprox. 2,5 × 2,5 cm, generado con una librería de QR. El bloque es sobrio, sin publicidad y no sustituye la estampa de firma ni la firma manuscrita.
- Guardar el PDF como `[CODIGO].pdf`, con una sola extensión `.pdf` y sin espacios. Comprobar ambos QR antes de imprimir.

### Firma y publicación
- Imprimir, firmar a mano y escanear. Comprobar que los QR se lean también en la copia escaneada.
- Tras revisar que la copia firmada sea apta para publicación pública, subirla a la raíz del bucket público `libros` de Supabase con el mismo nombre `[CODIGO].pdf`. Si se reemplaza una copia, respaldar la versión anterior por separado y conservar el nombre activo para que el QR impreso no cambie.
- Mientras no exista el archivo, el visor muestra «Documento en proceso de publicación». El visor no lista el contenido del bucket. Tras publicar, comprobar que la URL del QR abra el escaneo firmado correcto.

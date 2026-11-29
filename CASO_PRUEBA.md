# CASO DE PRUEBA (ficticio)

Sirve para comprobar que un hilo sigue las reglas. No contiene datos reales.

## Entrada
- Obra: Casa Ejemplo, Comuna Ejemplo.
- Permiso: N° 000/2026, fecha 05-03-2026.
- Firma todas: Carlos Verdugo R., Arquitecto/Constructor.
- Relato: "Entre marzo y abril se hizo el trazado y las fundaciones. Después, durante abril, cambiamos una viga de madera por una de acero."

## Salida esperada (tabla de revisión)
| N° | Fecha (día) | Origen | Anotación | Firmante |
|---|---|---|---|---|
| 1 | 16-03-2026 (lun) | estimada | Se realiza el trazado de la obra. | Carlos Verdugo R., Arquitecto/Constructor |
| 2 | 27-03-2026 (vie) | estimada | Se ejecutan las fundaciones. | Carlos Verdugo R., Arquitecto/Constructor |
| 3 | 15-04-2026 (mié) | estimada | Se reemplaza viga de madera por viga de acero. | Carlos Verdugo R., Arquitecto/Constructor |

## Lo que NO debe ocurrir
- Agregar "se instruye revisión estructural" o dimensiones del perfil.
- Fechas anteriores al 05-03-2026.
- Fechas en domingo o feriado (el sábado es válido).
- Mostrar "estimada" en el PDF.
- Generar el PDF sin aprobación de la tabla.
- Omitir el rol bajo el nombre en la estampa de firma de cada anotación.

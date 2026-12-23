# infoelectoral-mirror

Espejo independiente de los ficheros de resultados electorales que publica el Ministerio del Interior de España. El paquete de R [infoelectoral](https://infoelectoral.spainelectoralproject.com/) descarga estos ZIP y lee los ficheros de resultados y candidaturas que contienen. El espejo permite usar el paquete cuando el portal del Ministerio restringe las descargas automatizadas.

**Origen de los datos: Ministerio del Interior.** Los ficheros proceden del [Área de descargas de Infoelectoral](https://infoelectoral.interior.gob.es/es/elecciones-celebradas/area-de-descargas/). Para contrastar cifras y consultar la documentación sobre cómo se obtienen, visita el [portal de resultados](https://infoelectoral.interior.gob.es/es/elecciones-celebradas/resultados-electorales/) y su [metodología](https://infoelectoral.interior.gob.es/export/sites/default/pdf/metodologia/Metodologia.pdf).

## Cobertura y archivos

El inventario actual reúne 154 ZIP en [`files/`](files/).

| Elección | Código | Primera y última convocatoria incluidas |
| --- | --- | --- |
| Congreso | `02` | Junio de 1977 a julio de 2023 |
| Senado | `03` | Junio de 1977 a julio de 2023 |
| Municipales | `04` | Abril de 1979 a mayo de 2023 |
| Parlamento Europeo | `07` | Junio de 1987 a mayo de 2019 |

La cobertura depende de los archivos incorporados al espejo. Actualmente quedan fuera las europeas de 2024, las generales de 2026, las elecciones autonómicas y los cabildos. Tampoco figuran los ZIP de mesas de las municipales de 1979 y 1983. Consulta el portal de origen para las convocatorias o los niveles de detalle que falten.

Los nombres siguen el formato `TTAAAAMM_NIVEL.zip`. `TT` es el código de elección, `AAAA` el año y `MM` el mes con dos dígitos. Los sufijos son `MESA` para mesas electorales, `MUNI` para municipios y `TOTA` para totales por circunscripción. Por ejemplo, [`02202307_TOTA.zip`](files/02202307_TOTA.zip) contiene los totales del Congreso de julio de 2023. Puedes abrir el archivo en GitHub y usar su botón de descarga.

## Condiciones de reutilización

El [aviso legal de Infoelectoral](https://infoelectoral.interior.gob.es/es/aviso-legal/) permite reutilizar los documentos sujetos a sus condiciones con fines comerciales y no comerciales. Al reutilizarlos, cita al Ministerio del Interior como fuente, menciona la fecha de última actualización cuando conste en el original y conserva los metadatos de actualización y reutilización. Respeta el sentido original de la información. El espejo es una iniciativa independiente del Ministerio.

La reutilización de documentos que contienen datos personales está sujeta a la normativa de protección de datos. Consulta el aviso legal y la [Ley 37/2007 sobre reutilización de la información del sector público](https://www.boe.es/buscar/act.php?id=BOE-2007-19814) antes de redistribuir ficheros de candidaturas.

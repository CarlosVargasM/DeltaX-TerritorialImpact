# DeltaX-TerritorialImpact
Aplicación de análisis territorial para WFP/PMA. Relaciona el valor agrícola con su distribución entre productores y el alcance en hogares y comunidades. Piloto inicial en El Salvador.

## Aplicación

Desde este directorio ejecuta `python3 -m http.server 8150` y abre `http://localhost:8150`. Selecciona el país y carga un CSV UTF-8 con los encabezados `comunidad,productores,hogares,valor_agricola,valor_productores`. Los archivos se procesan en el navegador.

La ficha JSON de trazabilidad registra país, referencia y fecha de fuente declaradas, conteos y huellas SHA-256 del archivo de entrada y del CSV exportado. La ficha se genera localmente en HTTPS o localhost. Conserva ambos archivos junto con la ficha para verificar el análisis.

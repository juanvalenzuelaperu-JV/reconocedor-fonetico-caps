# CAPS · Reconocedor fonético experimental

Entorno aislado para probar reconocimiento fonético IPA con el micrófono del espectrograma 3D.

## Alcance
- Reutiliza el micrófono original del espectrograma; no solicita una segunda captura.
- Reconocimiento en navegador mediante Transformers.js y WASM.
- Modelo Q4 descargado bajo demanda desde Hugging Face (aprox. 230 MB).
- Sin módulo de envío a CAPS ni integración con Supabase.
- Fonema aislado y lectura continua experimental; la lectura se analiza al detener la grabación.

## Prueba
1. Abre la página publicada mediante HTTPS.
2. Activa el micrófono desde el control original del espectrograma.
3. Pulsa **Reconocer IPA** y **Cargar identificador**.
4. Espera el estado **MODELO LISTO**.
5. Prueba un fonema aislado y luego una frase corta.

La primera descarga puede tardar. La inferencia se ejecuta localmente en el navegador. El prototipo aún requiere validación con voz real y no es una herramienta de evaluación definitiva.

## Privacidad
No contiene credenciales ni claves de Supabase. Se excluyó deliberadamente `caps-capture.js`. El audio no se envía a CAPS ni a Supabase desde este prototipo.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Página estática de una sola pantalla que el paciente completa ~3 días después de la sesión. Arma un reporte de texto y lo manda por WhatsApp al número de la clínica (o lo copia al portapapeles). No hay backend ni base de datos: el reporte viaja solo como texto de WhatsApp.

Publicada con GitHub Pages: `https://mgabrielchaya1.github.io/semaforo-del-dolor/` (desde `main`). Hacer push = publicar a pacientes reales, así que pedir OK antes.

## Estructura

- Todo vive en `index.html`: `<head>` con meta OG, config de Tailwind, `<style>`, el HTML del formulario y un único `<script>` (IIFE) al final.
- Sin build, sin dependencias, sin tests. Tailwind se carga desde el CDN (`cdn.tailwindcss.com`) y se configura inline con la paleta `volver.*`.
- **Las imágenes de los avatares están embebidas en base64** dentro de `index.html` (en `<img src="data:...">` y en `AVATAR_PATHS`). Por eso el archivo pesa ~330 KB aunque tenga ~1000 líneas: no leerlo entero; usar `grep`/`sed` y filtrar las líneas con `data:image`.
- `assets/*.jpg` son las fuentes de esos avatares; el HTML **no** las referencia. Si se cambia un avatar, hay que re-codificarlo a base64 y reemplazarlo en el HTML.
- `og-preview-claro.jpg` (1200×630) es la miniatura que muestra WhatsApp al compartir el link; la referencian las meta `og:image`/`twitter:image` con URL absoluta.

## Cómo probar

Abrir `index.html` en el navegador (doble clic alcanza). Para simular el link que manda el panel, agregar parámetros: `index.html?n=juan perez&z=lumbar&s=2`.

## Flujo de datos y contrato con panel-volver

1. **Entrada:** `panel-volver` genera el link con parámetros URL `n`/`nombre` (paciente), `z`/`zona` (zona tratada), `s`/`sesion` (número de sesión). `initFromURLParams()` los usa para el saludo, los campos y los badges del hero.
2. **Estado:** el objeto `state` (dolor 0–10, evolución, síntomas como `Set`, próximo turno). Las opciones salen de atributos `data-evolution`, `data-symptom`, `data-session`, `data-quick-eva` en el HTML.
3. **Bandas de dolor:** `getPainConfig(level)` define etiqueta, colores y texto por rango (0 / 1–3 / 4–6 / 7–8 / 9–10) y la banda de avatar (`low`/`mid`/`high`).
4. **Salida:** `buildCleanWhatsAppMessage()` arma el texto; se abre `api.whatsapp.com/send` con `CLINIC_PHONE`. "Evolución" es obligatoria (`validateForm()`).

**Importante:** el formato del mensaje lo lee `parseSemaforoText()` en `../panel-volver/index.html` cuando Gabriel pega el reporte. Ese parser busca `N/10` para el dolor, palabras clave para la evolución y síntomas, y `Nota:` para el comentario. Si se cambian textos de `buildCleanWhatsAppMessage()` o los valores `data-evolution`/`data-symptom`, revisar que el parser los siga reconociendo (el parser normaliza a minúsculas sin acentos y busca subcadenas).

## Convenciones

- Textos para el paciente en español rioplatense (voseo).
- Los estados seleccionados se pintan cambiando clases de Tailwind con valores arbitrarios (`bg-[#202833]`, etc.) desde JS; al tocar estilos de selección, mantener sincronizadas las clases que se agregan y las que se quitan.

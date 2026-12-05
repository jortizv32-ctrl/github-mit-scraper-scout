---
name: github-mit-scraper-scout
description: Busca y evalúa repositorios de scraping en GitHub con licencia MIT para una fuente concreta, antes de recomendar o reutilizar su código.
---

# Evaluar scrapers MIT en GitHub

Usa este skill cuando el usuario pida encontrar un scraper reutilizable para un sitio o una fuente de datos. Entrega candidatos verificables y una decisión de adopción; no instales ni copies código por el solo hecho de que un repositorio aparezca en la búsqueda.

## Búsqueda

1. Define el sitio, las páginas o datos buscados, si requieren autenticación y el resultado esperado. Distingue fuentes públicas de vistas de una cuenta.
2. Busca repositorios con `license:mit` y términos del sitio, protocolo o formato. Usa la búsqueda de GitHub o su API; anota URL y fecha de consulta. Si no hay coincidencias, amplía términos técnicos sin quitar el requisito MIT.
3. Para cada candidato prometedor, comprueba el `LICENSE` del commit o versión que se usaría. La etiqueta de licencia de GitHub es un filtro inicial, no verificación suficiente. Revisa avisos en subdirectorios, código copiado, submódulos y dependencias antes de reutilizarlo.
4. Comprueba que el código realmente cubra la fuente y los campos necesarios. Anota última actividad, instrucciones de ejecución, pruebas, dependencias, credenciales requeridas y mantenimiento. No interpretes estrellas como prueba de funcionamiento.
5. Contrasta el método de extracción con las condiciones actuales de la fuente. La licencia del repositorio autoriza el uso del código según sus términos; no concede acceso al sitio, permiso para leer cuentas ni excepción a CAPTCHA, autenticación o límites de tasa.

## Resultado

Presenta una tabla breve con repositorio, licencia verificada, alcance real, mantenimiento, dependencias y decisión (`apto`, `requiere adaptación` o `descartar`). Cita el enlace directo al repositorio, al archivo de licencia y a los archivos que sustentan la evaluación. Declara `no verificado` donde falte evidencia.

Si se adopta código MIT, conserva el aviso de copyright y el texto de licencia exigidos; registra origen, commit, archivos utilizados y cambios realizados. Revisa las licencias de dependencias por separado. Si el proyecto de destino tiene reglas de integración o acceso, aplícalas antes de escribir un conector.

No ejecutes un scraper contra una fuente real durante la evaluación salvo que el usuario lo pida y el acceso, los límites y las reglas del proyecto lo permitan. No publiques un repositorio, cambies su licencia ni atribuyas a MIT código ajeno sin autorización expresa.

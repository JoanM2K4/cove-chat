# Bitácora de IA — Laboratorio Semestral (Tópicos Especiales 2)

Aplicación: agente de IA de COVE Outdoor (mu-plugin `cove-ai-chat`, WordPress + WooCommerce).
Asistente de IA usado: DeepSeek Chat (versión web), plan gratuito.
Regla: nunca se pegó un secreto real; los valores van como `***`.

## Consulta 1 — Eje 1 · Escaneo de secretos

- Prompt: Corrí TruffleHog sobre todo el historial de cove-chat y de LAB3-DevSecOps (171 y 118 bloques): 0 hallazgos. La clave se lee de una constante de WordPress o de una variable de entorno. ¿Por qué hay que preocuparse igual, por qué se rota una credencial aunque se borre del código y qué hace la protección de push?
- Respuesta resumida: Un escaneo limpio no vuelve inmune el repositorio: el riesgo está en el siguiente commit. La credencial se rota siempre porque el commit viejo sigue en el historial y Git agrega, no borra. La protección de push actúa en el momento del envío: analiza el commit y rechaza el push si detecta un patrón de secreto, antes de que entre al repositorio.
- Decisión del grupo: dejar `.gitignore` con `.env` y `.env.example` como regla del proyecto, y activar secret scanning y push protection en el repositorio público.

## Consulta 2 — Eje 2 · Dependencias (SCA)

- Prompt: Dependabot está activo con composer.lock y dio 0 alertas; su job corrió y no abrió PR. Las dependencias son todas de desarrollo (PHPCS, WPCS, PHPStan). ¿Qué es un CVE, qué significa su severidad y por qué un proyecto con dependencias de desarrollo puede quedar en cero?
- Respuesta resumida: Un CVE es un identificador público de una vulnerabilidad conocida y su severidad mide qué tan aprovechable es y qué daño causa. Dependabot solo alerta cuando una de las librerías tiene un aviso publicado; las de desarrollo no se ejecutan en producción y estas no tienen avisos vigentes. La única versión más nueva (php_codesniffer 4.0.4) no se puede instalar porque WPCS y VIPWPCS exigen la 3.x.
- Decisión del grupo: documentar el cero con el reporte y el job de Dependabot, sin forzar actualización; citar como caso real las 7 vulnerabilidades de la imagen PHP que Trivy encontró y se corrigieron en la auditoría anterior.

## Consulta 3 — Eje 3 · Análisis estático (SAST)

- Prompt: Opengrep 2.2.0 con las reglas de PHP reportó 2 hallazgos weak-crypto: md5($session_id) en 10-session.php y md5($ip) en 50-rest-endpoint.php, usados solo para nombrar transients. ¿Es real o falso positivo, qué categoría OWASP es y cómo se corrige?
- Respuesta resumida: Es real (la función es débil de verdad), aunque el riesgo es bajo porque el valor no es un secreto: en un caso es el id de sesión y en el otro la IP, que el atacante ya conoce. Categoría A02:2021 · Fallos criptográficos. Se corrige cambiando md5 por hash(sha256), que además es igual de simple.
- Decisión del grupo: corregir los dos en un Pull Request y re-ejecutar Opengrep: 0 hallazgos.

## Consulta 4 — Eje 4 · Pruebas dinámicas (DAST)

- Prompt: ZAP baseline contra el servicio en local dio 0 FAIL y 3 WARN: X-Powered-By (10037), versión de PHP con vulnerabilidades conocidas (20020) y contenido almacenable en caché (10049). ¿Qué significa cada una y cuál corrijo primero?
- Respuesta resumida: Las dos primeras son la misma raíz: PHP imprime su versión en la cabecera X-Powered-By y eso le dice al atacante qué versión atacar; se resuelven quitando la cabecera y poniendo expose_php=0. La 10049 es una recomendación de caché (rendimiento), no una vulnerabilidad, y conviene dejarla documentada. Orden por riesgo: 20020, luego 10037, luego 10049.
- Decisión del grupo: aplicar las cabeceras de seguridad y expose_php=0 en el servicio, y re-escanear para demostrar que las dos desaparecen.

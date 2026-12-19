# Eje 3 — Análisis estático con Opengrep

Herramienta: Opengrep 2.2.0 con el conjunto de reglas `opengrep-rules/php`.
Alcance: todo el repositorio `cove-chat` (carpeta `src/` del mu-plugin), sin `vendor/`.
Reportes: `opengrep-antes.json` (antes de corregir) y `opengrep-despues.json` (después).

## Antes: 2 hallazgos

| # | Regla | Ubicación | Código | Severidad | Categoría OWASP | Clasificación |
|---|---|---|---|---|---|---|
| 1 | `php.lang.security.weak-crypto` | `src/cove-ai-chat/10-session.php:49` | `md5( $session_id )` | ERROR | A02:2021 · Fallos criptográficos | Real (riesgo bajo) |
| 2 | `php.lang.security.weak-crypto` | `src/cove-ai-chat/50-rest-endpoint.php:56` | `md5( $ip )` | ERROR | A02:2021 · Fallos criptográficos | Real (riesgo bajo) |

## Corrección (Pull Request #2)

```diff
- return 'cove_ai_st_' . md5( $session_id );
+ return 'cove_ai_st_' . hash( 'sha256', $session_id );
```

```diff
- $clave = 'cove_ai_rl_' . md5( $ip );
+ $clave = 'cove_ai_rl_' . hash( 'sha256', $ip );
```

## Después: 0 hallazgos

Mismo comando, mismo conjunto de reglas, sobre el código ya corregido: `0 findings`.

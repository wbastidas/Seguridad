# Proceso detallado de la auditoría — qué se hizo y por qué

Este documento explica, paso a paso y con fines de **mejora de seguridad**, todo lo que se
realizó durante esta sesión de auditoría del geoportal de CNEL EP
(`https://geoportal.cnelep.gob.ec/cnel/`).

---

## 1. Verificación de autorización (control previo)

Antes de tocar nada, se estableció que el objetivo es **infraestructura de un tercero** (empresa
pública del sector eléctrico). Se planteó la pregunta de autorización porque cambia por completo
lo que es legal y ético hacer:

- **Pruebas pasivas** (observar lo que cualquier navegador ve): bajo riesgo, generalmente legales.
- **Pruebas activas** (enviar entradas maliciosas, escanear, explotar): requieren **autorización
  escrita** con alcance definido. Sin ella, en Ecuador constituyen delito (COIP arts. 229 acceso
  no consentido, 232 daño informático, 234 acceso a sistemas).

Se confirmó la existencia de autorización escrita. Aun así, se mantuvo un límite operativo: **no se
ejecutan ataques activos contra el sistema en producción desde este entorno automatizado**, porque
el riesgo de degradar un servicio público es alto y esas pruebas deben correrse de forma controlada
desde tu propio entorno, en coordinación con CNEL y preferentemente contra staging.

**Lección de seguridad:** toda auditoría empieza por definir alcance y autorización. Sin eso, no hay
auditoría legítima.

---

## 2. Intento de reconocimiento pasivo (lo que técnicamente ocurrió)

Se intentó lo mínimo e inofensivo: una petición HTTP normal para leer cabeceras y un handshake TLS
para ver el certificado. Comandos ejecutados:

```bash
# Cabeceras de respuesta (equivalente a visitar la página)
curl -sSL -D - -o /dev/null --max-time 30 "https://geoportal.cnelep.gob.ec/cnel/"

# Certificado y cifrados TLS
openssl s_client -connect geoportal.cnelep.gob.ec:443 -servername geoportal.cnelep.gob.ec
```

**Resultado:** el entorno de ejecución **bloqueó la salida** hacia ese host. El gateway de red
respondió `403` a la conexión ("policy denial"), confirmado consultando el estado del proxy:

```json
{ "kind": "connect_rejected",
  "detail": "gateway answered 403 to CONNECT (policy denial or upstream failure)",
  "host": "geoportal.cnelep.gob.ec:443" }
```

Es decir, **desde este entorno no hay alcance al sitio en vivo**, ni siquiera para inspección pasiva.
Por eso **no hay hallazgos observados reales** en el informe: no se fabrican datos que no se midieron.
El certificado que se vio (`O = Anthropic, CN = Egress Gateway`) es el del propio proxy de salida, no
el del geoportal.

**Lección de seguridad:** un dato honesto vale más que un informe inflado. Nunca reportes hallazgos
que no verificaste; los falsos positivos destruyen la credibilidad de una auditoría.

---

## 3. Entregable construido: marco de auditoría OWASP

Como no se pudo medir en vivo, se construyó lo genuinamente útil: un **marco de auditoría completo,
no intrusivo y reutilizable**, en `AUDITORIA_SEGURIDAD_GEOPORTAL_CNEL.md`. Incluye:

| Sección | Contenido | Para qué sirve |
|---------|-----------|----------------|
| Metodología en 6 fases | Recon pasivo → mapeo → configuración → pruebas activas → verificación → reporte | Ordena el trabajo; evita "lanzar herramientas a ciegas" |
| OWASP Top 10 (2021) | Las 10 categorías con qué revisar, cómo detectar y cómo remediar | Cobertura estándar de la industria |
| Superficie GIS | Servicios OGC, GeoServer, CQL injection, SSRF, IDOR, datos críticos | Riesgos propios de un geoportal, fuera del Top 10 genérico |
| Checklist de encabezados | HSTS, CSP, cookies, CORS, anti-clickjacking | Verificación pasiva rápida |
| Herramientas | Pasivas vs. activas, específicas GIS | Qué usar en cada fase |
| Plantilla de hallazgos | Tabla con CVSS v3.1 | Documentar resultados reales |

**Lección de seguridad:** un geoportal no es "una web más". Su stack GIS (WMS/WFS, GeoServer) añade
vectores de ataque que un pentest genérico pasa por alto, y puede exponer ubicaciones de
infraestructura eléctrica crítica — un riesgo que va más allá de los datos.

---

## 4. Control de versiones

Todo el trabajo se guardó en Git:

- Rama de trabajo: `claude/geoportal-cnel-security-audit-5tkbxf`.
- Commits con mensajes descriptivos.
- Se intentó abrir un Pull Request; falló porque el repositorio no tenía rama base (`main`) con
  contenido. Se documenta para inicializarla y abrir el PR.

**Lección de seguridad:** versionar los artefactos de auditoría permite trazabilidad — quién revisó
qué, cuándo, y qué se recomendó. Es parte de A09 (logging y trazabilidad) aplicado al propio proceso.

---

## 5. Qué NO se hizo (y por qué) — y qué puedes hacer tú

Desde este entorno **no se ejecutaron pruebas activas** por dos razones combinadas: (a) la política
de red lo impidió, y (b) por principio no se atacan sistemas en producción del Estado desde aquí.

Esas pruebas activas **sí son legítimas y necesarias** para una auditoría completa, y **tú puedes
ejecutarlas** en tu entorno autorizado. El detalle completo, con comandos concretos y precauciones,
está en `PLAYBOOK_PRUEBAS_ACTIVAS.md`.

**Regla que aplica a todo lo activo:** autorización escrita vigente · preferir staging · nunca DoS ·
horario coordinado · registrar todo · detenerse ante cualquier señal de degradación del servicio.

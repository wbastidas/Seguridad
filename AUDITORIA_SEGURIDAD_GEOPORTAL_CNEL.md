# Auditoría de Seguridad — Geoportal CNEL EP

**Objetivo:** `https://geoportal.cnelep.gob.ec/cnel/`
**Tipo de activo:** Geoportal web (stack GIS) de una empresa pública del sector eléctrico.
**Fecha del documento:** 2026-07-18
**Marco de referencia:** OWASP Top 10 (2021), OWASP ASVS 4.0, OWASP WSTG 4.2 (Web Security Testing Guide).

---

## 0. Aviso legal y de alcance (leer primero)

Este documento es una **metodología de auditoría y plantilla de hallazgos**. NO contiene resultados de pruebas ejecutadas contra el sistema en producción.

- Las pruebas **activas** (fuzzing, inyección, fuerza bruta, escaneo agresivo, explotación) contra un sistema en producción **solo pueden ejecutarse con autorización escrita**, con alcance y ventana acordados con CNEL EP, preferentemente contra un entorno de staging/pre-producción.
- En Ecuador, el acceso o la interferencia no autorizada a sistemas informáticos está tipificado (COIP, arts. 229, 232, 234). Ejecuta únicamente lo que tu autorización cubra.
- Regla de oro: **prueba pasiva primero, activa después, y siempre con autorización y registro.**

> Nota sobre este entorno: el análisis en vivo no se realizó porque la política de red del entorno de ejecución bloqueó la salida hacia el host objetivo. Los apartados de "Hallazgos" están como plantilla para que los completes con datos reales desde tu entorno autorizado.

---

## 1. Metodología (cómo se hace el proceso)

Un security review serio sigue fases ordenadas. Nunca se empieza "lanzando herramientas".

### Fase 1 — Reconocimiento pasivo (sin tocar agresivamente el objetivo)
Equivale a lo que ve cualquier navegador. Bajo riesgo, generalmente legal incluso sin contrato.
- Resolución DNS, registros (A, AAAA, MX, TXT, CAA), subdominios públicos.
- Cabeceras HTTP de respuesta (seguridad, tecnología, versiones filtradas).
- Configuración TLS (versión de protocolo, cifrados, cadena de certificados, caducidad).
- Flags de cookies (`Secure`, `HttpOnly`, `SameSite`).
- Fingerprinting de tecnologías (servidor web, framework, motor GIS, JS libs).
- Archivos expuestos: `robots.txt`, `sitemap.xml`, `/.well-known/`, `security.txt`.
- Búsqueda OSINT: repositorios públicos, credenciales filtradas, metadatos.

### Fase 2 — Mapeo de la aplicación
- Enumerar endpoints, parámetros, formularios, APIs (REST/GraphQL), servicios OGC (WMS/WFS/WMTS).
- Identificar puntos de autenticación, sesión, subida de archivos, exportación de datos.
- Identificar flujos que tocan datos sensibles (ubicaciones de infraestructura crítica eléctrica).

### Fase 3 — Análisis de configuración e infraestructura
- Encabezados de seguridad, TLS, CORS, métodos HTTP permitidos, exposición de paneles admin.
- Versiones de componentes vs. CVEs conocidos (sin explotar).

### Fase 4 — Pruebas activas (SOLO con autorización)
- Alineadas al OWASP WSTG: autenticación, autorización, sesión, inputs, lógica de negocio.
- Comienza no destructivo; nunca pruebas de denegación de servicio en producción.

### Fase 5 — Verificación y triage
- Confirmar cada hallazgo (eliminar falsos positivos), evaluar impacto real y explotabilidad.
- Puntuar con CVSS v3.1 y priorizar por riesgo (impacto × probabilidad).

### Fase 6 — Reporte y remediación
- Documentar: descripción, evidencia, impacto, reproducción, recomendación, referencia OWASP.
- Acordar plan de remediación y re-test.

---

## 2. Revisión contra OWASP Top 10 (2021)

Para cada categoría: qué revisar, cómo detectarlo (pasivo/activo), y remediación. Marca el **Estado** al completar.

### A01:2021 — Broken Access Control (Control de acceso roto)
**El riesgo #1.** Especialmente crítico en un geoportal que puede exponer capas o datos por rol.
- **Revisar:**
  - IDOR: cambiar identificadores en URLs/API (`?id=`, `/feature/123`) para acceder a datos ajenos.
  - Acceso directo a endpoints admin sin sesión (`/admin`, `/geoserver/web`, `/manager`).
  - Capas WMS/WFS restringidas accesibles sin autenticación (`GetCapabilities` revela capas ocultas).
  - Escalada horizontal/vertical de privilegios; forzado de navegación (forced browsing).
  - Métodos HTTP peligrosos habilitados (`PUT`, `DELETE`, `WFS-T` transaccional).
- **Detección:** mapear roles, comparar respuestas con/sin sesión, revisar `GetCapabilities`.
- **Remediación:** denegar por defecto; autorización server-side por objeto; deshabilitar WFS-T público.
- **Estado:** ⬜ No probado / ⬜ OK / ⬜ Vulnerable — _____

### A02:2021 — Cryptographic Failures (Fallos criptográficos)
- **Revisar (pasivo):**
  - TLS: rechazar TLS 1.0/1.1; exigir TLS 1.2/1.3; cifrados fuertes (sin RC4, 3DES, export).
  - Certificado válido, cadena completa, no caducado, sin wildcard innecesario.
  - HSTS presente (`Strict-Transport-Security` con `max-age` alto + `includeSubDomains`).
  - Sin contenido mixto (recursos HTTP en página HTTPS).
  - Cookies con `Secure`; sin datos sensibles en URL o localStorage.
- **Herramientas:** `testssl.sh`, SSL Labs, `openssl s_client`.
- **Remediación:** TLS 1.2+ mínimo, HSTS, redirección forzada a HTTPS.
- **Estado:** ⬜

### A03:2021 — Injection (Inyección)
- **Revisar (activo, con autorización):**
  - SQL injection en parámetros de consulta y filtros CQL/ECQL de WFS/WMS.
  - **CQL/OGC injection:** filtros `CQL_FILTER` en GeoServer/MapServer son un vector clásico.
  - XSS reflejado/almacenado en buscadores, nombres de capa, popups de features.
  - Command injection, LDAP, XPath según backend.
  - SSTI si hay plantillas del lado servidor.
- **Detección:** entradas controladas, revisión de respuestas, WSTG-INPV.
- **Remediación:** consultas parametrizadas, validación/allowlist, codificación de salida contextual, CSP.
- **Estado:** ⬜

### A04:2021 — Insecure Design (Diseño inseguro)
- **Revisar:** ¿hay límites de tasa? ¿se expone infraestructura eléctrica crítica sin necesidad de negocio? ¿modelo de amenazas documentado? ¿segregación de datos públicos vs. sensibles?
- **Remediación:** threat modeling, principios de mínimo privilegio y defensa en profundidad, no exponer datos de infraestructura crítica innecesariamente.
- **Estado:** ⬜

### A05:2021 — Security Misconfiguration (Configuración incorrecta)
**Muy frecuente en geoportales.**
- **Revisar (pasivo):**
  - Consola de administración de GeoServer/ArcGIS/MapServer expuesta con credenciales por defecto (`admin/geoserver`).
  - Directory listing habilitado; páginas de error verbosas (stack traces, rutas, versiones).
  - Encabezados faltantes: CSP, X-Content-Type-Options, X-Frame-Options/frame-ancestors, Referrer-Policy, Permissions-Policy.
  - `Server`/`X-Powered-By` revelando versiones exactas.
  - CORS permisivo (`Access-Control-Allow-Origin: *` con credenciales).
  - Endpoints de debug, `/actuator`, `/server-status`, `.git/`, backups (`.bak`, `.zip`, `.old`).
- **Remediación:** hardening, cambiar credenciales por defecto, ocultar versiones, encabezados de seguridad, deshabilitar listados.
- **Estado:** ⬜

### A06:2021 — Vulnerable and Outdated Components (Componentes vulnerables)
- **Revisar:** versiones de GeoServer, GDAL, Apache/Nginx, Tomcat, Java, librerías JS (Leaflet/OpenLayers/jQuery), CMS si aplica, contra CVEs públicos.
  - Nota histórica: GeoServer ha tenido CVEs críticos de RCE (p. ej. inyección OGC/Evaluación de expresiones). Verifica versión y parches.
- **Detección:** fingerprint de versiones (pasivo) + cotejo con NVD; `retire.js` para JS.
- **Remediación:** inventario de dependencias, gestión de parches, monitoreo de CVEs.
- **Estado:** ⬜

### A07:2021 — Identification and Authentication Failures
- **Revisar:** política de contraseñas, protección contra fuerza bruta/credential stuffing (rate limiting, lockout, CAPTCHA), MFA en cuentas admin, gestión de sesión (IDs robustos, invalidación al logout, timeout, rotación tras login), recuperación de contraseña segura.
- **Remediación:** MFA para admins, límites de intentos, cookies de sesión seguras, sin IDs de sesión en URL.
- **Estado:** ⬜

### A08:2021 — Software and Data Integrity Failures
- **Revisar:** integridad de scripts de terceros (SRI en `<script>`/`<link>` externos), pipeline CI/CD, deserialización insegura, actualizaciones sin firmar.
- **Remediación:** Subresource Integrity, verificación de firmas, evitar deserialización de datos no confiables.
- **Estado:** ⬜

### A09:2021 — Security Logging and Monitoring Failures
- **Revisar (requiere info interna):** ¿se registran eventos de seguridad? ¿alertas ante fuerza bruta? ¿logs protegidos y con retención? ¿detección de accesos anómalos a capas sensibles?
- **Remediación:** logging centralizado, alertas, monitoreo, plan de respuesta a incidentes.
- **Estado:** ⬜

### A10:2021 — Server-Side Request Forgery (SSRF)
**Relevante en GIS:** funciones que cargan URLs remotas (WMS cascading, proxies de mapas, importadores) son vectores clásicos de SSRF.
- **Revisar (activo, con autorización):** parámetros que aceptan URLs (`?url=`, proxies de teselas, `SLD` remoto en GeoServer), acceso a metadata cloud (`169.254.169.254`), puertos internos.
- **Remediación:** allowlist de destinos, bloqueo de IPs internas/metadata, deshabilitar redirecciones no necesarias.
- **Estado:** ⬜

---

## 3. Controles específicos de un GEOPORTAL (más allá del Top 10)

Un geoportal tiene superficie de ataque propia del stack geoespacial:

| Área | Qué revisar | Riesgo |
|------|-------------|--------|
| **Servicios OGC (WMS/WFS/WMTS/WCS)** | `GetCapabilities` filtra capas ocultas; WFS-T permite escritura; `CQL_FILTER` inyectable | Fuga de datos / modificación |
| **GeoServer / MapServer / ArcGIS Server** | Consola admin expuesta, credenciales por defecto, CVEs de RCE, `OGC filter` eval | Compromiso total |
| **Proxies de mapas** | Endpoints tipo `/proxy?url=` sin allowlist | SSRF |
| **APIs de features** | IDOR sobre `featureId`, exposición masiva de atributos (PII, ubicaciones) | Fuga de datos |
| **Datos sensibles** | Ubicaciones exactas de subestaciones, transformadores, infraestructura crítica | Riesgo físico/nacional |
| **Exportación** | Descarga masiva de capas (shapefile/GeoJSON/CSV) sin límites | Scraping de datos críticos |
| **Tiles/caché** | Rutas predecibles a datos restringidos vía caché de teselas | Bypass de control de acceso |

**Consideración especial:** al tratarse de infraestructura eléctrica crítica, la exposición de ubicaciones precisas de activos puede tener implicaciones de seguridad física y nacional, no solo de datos. Evaluar necesidad de negocio de cada capa pública.

---

## 4. Encabezados de seguridad — checklist de verificación

Verifica presencia y valor correcto (recon pasivo):

- [ ] `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- [ ] `Content-Security-Policy` (restrictiva; `default-src 'self'`, sin `unsafe-inline` donde se pueda)
- [ ] `X-Content-Type-Options: nosniff`
- [ ] `X-Frame-Options: DENY` o CSP `frame-ancestors 'none'` (anti-clickjacking)
- [ ] `Referrer-Policy: strict-origin-when-cross-origin` o más estricta
- [ ] `Permissions-Policy` (restringir geolocalización, cámara, etc.)
- [ ] Ausencia de `Server`/`X-Powered-By` con versiones detalladas
- [ ] `Set-Cookie` con `Secure; HttpOnly; SameSite=Lax|Strict`
- [ ] CORS no permisivo (sin `*` combinado con credenciales)
- [ ] Sin `X-AspNet-Version`, `X-AspNetMvc-Version` u otros reveladores

---

## 5. Herramientas recomendadas (usar según autorización)

**Pasivas / configuración (bajo riesgo):**
- `testssl.sh`, SSL Labs — análisis TLS.
- `nmap -sV --script=ssl-enum-ciphers,http-headers,http-security-headers` — servicios y config.
- `whatweb`, `Wappalyzer` — fingerprint de tecnologías.
- `nikto` — misconfiguraciones (genera tráfico; requiere permiso).
- `securityheaders.com`, Mozilla Observatory — encabezados.
- `retire.js`, `npm audit` — componentes JS vulnerables.

**Activas (SOLO con autorización escrita, preferible en staging):**
- OWASP ZAP / Burp Suite — proxy de interceptación, escaneo, fuzzing controlado.
- `sqlmap` — pruebas de inyección SQL (con extrema cautela, nunca `--os-shell` en prod).
- Pruebas manuales guiadas por OWASP WSTG (siempre preferibles a escaneo ciego).

**Específicas GIS:**
- Peticiones `GetCapabilities` a `/geoserver/wms`, `/wfs`, `/ows` (revelan capas).
- Revisión de `CQL_FILTER` y endpoints de proxy.

---

## 6. Plantilla de hallazgos (llenar con resultados reales)

| ID | Título | Categoría OWASP | Severidad (CVSS) | Estado | Evidencia | Remediación |
|----|--------|-----------------|------------------|--------|-----------|-------------|
| H-01 | | | | | | |
| H-02 | | | | | | |
| H-03 | | | | | | |

**Escala de severidad (CVSS v3.1):** Crítica (9.0–10.0) · Alta (7.0–8.9) · Media (4.0–6.9) · Baja (0.1–3.9) · Informativa.

---

## 7. Cómo ejecutar esto de forma responsable (resumen del proceso)

1. **Obtén autorización escrita** de CNEL EP con alcance, hosts, ventana horaria y contactos de emergencia.
2. **Empieza pasivo:** DNS, TLS, encabezados, fingerprint, `GetCapabilities`, archivos expuestos.
3. **Mapea** la aplicación y los servicios OGC; identifica datos sensibles.
4. **Coteja componentes** contra CVEs (sin explotar).
5. **Pruebas activas mínimas y no destructivas**, preferentemente en staging; nunca DoS en producción.
6. **Verifica** cada hallazgo, elimina falsos positivos, puntúa con CVSS.
7. **Reporta** con evidencia, impacto y remediación; acuerda re-test.
8. **Prioriza** infraestructura crítica: control de acceso, exposición de ubicaciones, RCE en GeoServer.

---

## Referencias
- OWASP Top 10 (2021): https://owasp.org/Top10/
- OWASP Web Security Testing Guide (WSTG): https://owasp.org/www-project-web-security-testing-guide/
- OWASP Application Security Verification Standard (ASVS): https://owasp.org/www-project-application-security-verification-standard/
- CVSS v3.1: https://www.first.org/cvss/
- OGC / GeoServer security: documentación oficial de GeoServer (Security settings, service security).

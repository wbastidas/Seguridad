# Plan de remediación y acción — Geoportal CNEL EP

Qué hacer para mejorar la seguridad, en orden de prioridad. Cada acción indica el riesgo que mitiga,
el marco normativo asociado y cómo verificar que quedó resuelto.

> Este plan cubre los riesgos **probables** según el tipo de activo (geoportal + ArcGIS REST). Al
> ejecutar los comandos de los playbooks confirmarás cuáles aplican realmente y podrás marcar
> cada ítem. Prioriza por lo que confirmes, no asumas.

---

## Cómo usar este plan

1. Ejecuta el recon pasivo (Fase A del playbook) y la enumeración ArcGIS (§2–§4 de `AUDITORIA_ARCGIS_REST.md`).
2. Confirma qué riesgos existen realmente.
3. Atiende primero **P0 (crítico)**, luego P1, P2.
4. Re-verifica cada corrección (columna "Cómo verificar").

---

## P0 — Crítico (atender de inmediato)

### 1. Restringir consolas administrativas de ArcGIS
- **Riesgo:** `/arcgis/admin` y `/arcgis/manager` accesibles desde Internet → compromiso total del servidor GIS.
- **Acción:** bloquear el acceso a estas rutas desde Internet (firewall / reverse proxy / allowlist de IPs / VPN). Solo administración desde red interna.
- **Norma:** ISO 27001 A.8.2/A.8.3 (acceso privilegiado), EGSI (control de acceso), OWASP API5.
- **Verificar:** `curl -o /dev/null -w "%{http_code}" https://.../arcgis/admin` → debe dar 403/404 o timeout desde fuera.

### 2. Eliminar credenciales por defecto y débiles + activar MFA
- **Riesgo:** cuentas admin de ArcGIS/Portal con contraseñas por defecto o sin segundo factor.
- **Acción:** cambiar todas las contraseñas por defecto; imponer política de contraseñas fuertes; **habilitar MFA** en cuentas administrativas.
- **Norma:** OWASP A07/API2, EGSI, ISO 27001 A.5.17.
- **Verificar:** intento de login con credenciales por defecto falla; MFA solicitado.

### 3. Cerrar la extracción masiva de datos sensibles / infraestructura crítica
- **Riesgo:** `query?where=1=1&outFields=*` devuelve todos los registros con coordenadas exactas de activos eléctricos y/o PII.
- **Acción:**
  - Requerir **autenticación (token)** para capas con datos sensibles.
  - Reducir `maxRecordCount`; limitar `outFields` expuestos; ocultar campos con PII.
  - Evaluar si las ubicaciones exactas de infraestructura crítica **deben** ser públicas (necesidad de negocio). Considerar generalización/ofuscación de coordenadas para capas públicas.
- **Norma:** LOPDP (minimización, seguridad), OWASP API1/API3/API6, infraestructura crítica.
- **Verificar:** la consulta masiva sin token es rechazada o devuelve solo datos no sensibles.

### 4. Deshabilitar operaciones de escritura no autenticadas
- **Riesgo:** `Editing`/`applyEdits`/WFS-T habilitado sin autenticación → alteración o borrado de datos.
- **Acción:** deshabilitar edición en servicios públicos o exigir autenticación y autorización por rol.
- **Norma:** OWASP A01/API5, ISO 27001 A.8.3.
- **Verificar:** intento de `applyEdits` sin token falla.

### 5. Parchear componentes vulnerables
- **Riesgo:** versión de ArcGIS Server/Enterprise, GeoServer, Tomcat, Java, Apache/Nginx con CVEs conocidos (incluidos RCE).
- **Acción:** inventariar versiones (`/arcgis/rest/info`, cabeceras); cotejar con Esri Trust Center y NVD; aplicar parches; establecer proceso de gestión de parches.
- **Norma:** OWASP A06, ISO 27001 A.8.8 (gestión de vulnerabilidades técnicas), CIS Control 7.
- **Verificar:** versiones actualizadas; escaneo `nuclei` sin CVEs críticos.

---

## P1 — Alto (siguiente ciclo)

### 6. Deshabilitar el Services Directory navegable en producción
- **Riesgo:** enumeración de todos los servicios, incluidos internos/olvidados.
- **Acción:** deshabilitar el HTML Services Directory (recomendación de Esri) o restringirlo; retirar servicios de prueba/obsoletos.
- **Norma:** OWASP API9 (inventario), A05.
- **Verificar:** el directorio HTML no lista servicios; inventario de servicios revisado.

### 7. Implementar encabezados de seguridad HTTP
- **Riesgo:** clickjacking, sniffing, XSS, degradación a HTTP.
- **Acción:** añadir `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`/`frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`.
- **Norma:** OWASP A05, EGSI.
- **Verificar:** `securityheaders.com` con calificación A; comprobación en respuestas.

### 8. Endurecer TLS
- **Riesgo:** protocolos/cifrados débiles, sin HSTS.
- **Acción:** deshabilitar TLS 1.0/1.1; solo TLS 1.2/1.3; cifrados fuertes; HSTS con `max-age` alto; forzar HTTPS.
- **Norma:** OWASP A02, EGSI (criptografía), ISO 27001 A.8.24.
- **Verificar:** `testssl.sh` / SSL Labs con calificación A/A+.

### 9. Rate limiting y protección contra abuso
- **Riesgo:** fuerza bruta al endpoint de tokens; raspado masivo; abuso de servicios de geometría/geocodificación.
- **Acción:** aplicar rate limiting / WAF; lockout tras intentos fallidos; cuotas por IP en endpoints de consulta.
- **Norma:** OWASP API2/API4, ISO 27001 A.8.6.
- **Verificar:** peticiones excesivas son limitadas (429) sin degradar el servicio legítimo.

### 10. Corregir CORS y JSONP permisivos
- **Riesgo:** `Access-Control-Allow-Origin: *` y `callback=` permiten exfiltración cross-origin.
- **Acción:** restringir CORS a orígenes conocidos; deshabilitar JSONP si no se usa.
- **Norma:** OWASP A05/API8.
- **Verificar:** respuestas no incluyen `*` con datos sensibles.

---

## P2 — Medio (mejora continua)

### 11. Logging, monitoreo y respuesta a incidentes
- **Acción:** registrar eventos de seguridad (accesos admin, fallos de auth, consultas anómalas); centralizar logs; alertas ante fuerza bruta o raspado; plan de respuesta a incidentes y notificación de brechas (LOPDP).
- **Norma:** OWASP A09, NIST CSF (Detect/Respond), ISO 27001 A.8.15/A.8.16, EGSI.

### 12. Ocultar información de versiones y errores
- **Acción:** suprimir `Server`/`X-Powered-By` detallados; páginas de error genéricas sin stack traces ni rutas.
- **Norma:** OWASP A05.

### 13. Gestión de datos personales (LOPDP)
- **Acción:** inventariar qué datos personales se publican; aplicar minimización; base de licitud; designar responsable/DPO si aplica; procedimiento de derechos ARCO.
- **Norma:** LOPDP y su Reglamento.

### 14. Subresource Integrity y dependencias front-end
- **Acción:** SRI en scripts/estilos externos; actualizar Leaflet/OpenLayers/jQuery; `retire.js` en el pipeline.
- **Norma:** OWASP A08/A06.

### 15. Gobierno y cumplimiento continuo
- **Acción:** alinear con **EGSI** (obligatorio sector público), documentar SGSI hacia ISO 27001, threat modeling del geoportal, pentests periódicos autorizados, gestión de inventario de servicios.
- **Norma:** EGSI, ISO 27001, NIST CSF (Govern).

---

## Tabla resumen de priorización

| Prioridad | Acción | Marco principal | Esfuerzo |
|-----------|--------|-----------------|----------|
| P0 | 1 Consolas admin | ISO A.8.2 / API5 | Bajo (config red) |
| P0 | 2 Credenciales + MFA | A07 / API2 | Medio |
| P0 | 3 Extracción masiva de datos | LOPDP / API1,3,6 | Medio-Alto |
| P0 | 4 Escritura no autenticada | A01 / API5 | Bajo-Medio |
| P0 | 5 Parcheo de componentes | A06 / ISO A.8.8 | Medio |
| P1 | 6 Services Directory | API9 | Bajo |
| P1 | 7 Encabezados HTTP | A05 | Bajo |
| P1 | 8 TLS hardening | A02 | Bajo |
| P1 | 9 Rate limiting / WAF | API2,4 | Medio |
| P1 | 10 CORS / JSONP | A05 / API8 | Bajo |
| P2 | 11 Logging y monitoreo | A09 / NIST | Medio-Alto |
| P2 | 12 Ocultar versiones/errores | A05 | Bajo |
| P2 | 13 LOPDP datos personales | LOPDP | Medio |
| P2 | 14 SRI / dependencias | A08 | Bajo |
| P2 | 15 Gobierno / EGSI / ISO | EGSI / ISO | Alto (continuo) |

---

## Flujo de trabajo recomendado

1. **Confirmar** hallazgos reales con los playbooks (recon pasivo + enumeración ArcGIS).
2. **Registrar** cada hallazgo confirmado en las plantillas (con CVSS y evidencia).
3. **Remediar** P0 → P1 → P2.
4. **Re-testear** tras cada corrección.
5. **Documentar** el cumplimiento frente a EGSI/LOPDP/ISO para auditoría formal.
6. **Institucionalizar**: pentests periódicos, gestión de parches, monitoreo continuo.

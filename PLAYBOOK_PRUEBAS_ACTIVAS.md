# Playbook de pruebas activas — para ejecutar en TU entorno autorizado

Este documento contiene las pruebas **activas** que no se ejecutan desde el entorno automatizado,
pero que **tú sí puedes correr** con tu autorización escrita para analizar la seguridad del
geoportal. Está ordenado por fase y por categoría OWASP, con comandos concretos y precauciones.

---

## ⚠️ Reglas obligatorias antes de empezar

1. **Autorización escrita vigente**, con alcance (hosts/IPs), ventana horaria y contactos de emergencia.
2. **Preferir staging/pre-producción.** Si es obligatorio probar producción, hazlo en baja demanda y con tasa reducida.
3. **Nunca pruebas de denegación de servicio (DoS/stress)** contra un servicio público.
4. **Registra todo** (logs de la herramienta, timestamps, IP de origen). Es tu evidencia y tu protección legal.
5. **Detente inmediatamente** ante cualquier señal de degradación, error 5xx masivo o alerta.
6. Usa una **IP de origen conocida y declarada** al equipo de CNEL para que no la bloqueen ni la confundan con un ataque real.

---

## FASE A — Reconocimiento pasivo (empieza aquí, bajo riesgo)

```bash
# Cabeceras HTTP y de seguridad
curl -sSL -D - -o /dev/null https://geoportal.cnelep.gob.ec/cnel/

# Análisis TLS completo (protocolos, cifrados, certificado, HSTS)
testssl.sh https://geoportal.cnelep.gob.ec/cnel/
#  Alternativas web: https://www.ssllabs.com/ssltest/  ·  https://observatory.mozilla.org/

# Encabezados de seguridad puntuados
#  https://securityheaders.com/?q=geoportal.cnelep.gob.ec

# Fingerprint de tecnologías (servidor, framework, librerías JS)
whatweb -a 3 https://geoportal.cnelep.gob.ec/cnel/

# Archivos informativos expuestos
for f in robots.txt sitemap.xml security.txt .well-known/security.txt; do
  echo "== /$f =="; curl -s -o /dev/null -w "%{http_code}\n" "https://geoportal.cnelep.gob.ec/$f"
done

# Librerías JS con vulnerabilidades conocidas (tras cargar la página en el navegador)
#  retire.js (extensión de navegador) o: npx retire --js
```

**Qué buscar:** TLS 1.0/1.1 aún aceptado, ausencia de HSTS/CSP, cookies sin `Secure`/`HttpOnly`,
versiones exactas de software filtradas, contenido mixto.

---

## FASE B — Mapeo y enumeración

```bash
# Descubrimiento de contenido/rutas (usa listas moderadas; controla la tasa con -t)
ffuf -u https://geoportal.cnelep.gob.ec/cnel/FUZZ -w /ruta/wordlist.txt -t 10 -mc 200,301,302,401,403

# Servicios y scripts seguros de nmap (no agresivo)
nmap -Pn -sV --script=http-headers,http-security-headers,ssl-enum-ciphers -p 443 geoportal.cnelep.gob.ec

# Subdominios (OSINT, sin tocar el objetivo)
#  https://crt.sh/?q=%25.cnelep.gob.ec   (certificados)  ·  amass enum -passive -d cnelep.gob.ec
```

---

## FASE C — Servicios GIS / OGC (superficie clave de un geoportal)

Estos endpoints son propios del stack geoespacial y suelen ser el punto débil.

```bash
# GetCapabilities revela TODAS las capas publicadas, incluidas las que la UI oculta
curl -s "https://geoportal.cnelep.gob.ec/geoserver/wms?service=WMS&version=1.3.0&request=GetCapabilities" | less
curl -s "https://geoportal.cnelep.gob.ec/geoserver/wfs?service=WFS&version=2.0.0&request=GetCapabilities" | less
curl -s "https://geoportal.cnelep.gob.ec/geoserver/ows?service=WMTS&request=GetCapabilities" | less

# ¿Consola de administración de GeoServer expuesta? (probar credenciales por defecto admin/geoserver
#  SOLO si tu autorización lo cubre — el acceso con credenciales por defecto ES un hallazgo)
curl -s -o /dev/null -w "%{http_code}\n" "https://geoportal.cnelep.gob.ec/geoserver/web/"

# Descarga masiva de features (evalúa si datos críticos son extraíbles sin límite)
curl -s "https://geoportal.cnelep.gob.ec/geoserver/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=CAPA&count=10&outputFormat=application/json"
```

**CQL/OGC injection (con autorización):** los filtros `CQL_FILTER` en GeoServer históricamente han
permitido inyección y evaluación de expresiones (varios CVE de RCE). Prueba entradas controladas en
`CQL_FILTER` y `filter`, y **verifica la versión de GeoServer contra la NVD** antes de nada.

**WFS-T (transaccional):** si `Transaction` está habilitado sin autenticación, se pueden **modificar
o borrar** datos geográficos. Verifica que las operaciones de escritura requieran autenticación.

---

## FASE D — OWASP Top 10, pruebas activas (con Burp/ZAP como proxy)

Configura **OWASP ZAP** o **Burp Suite** como proxy para interceptar y manipular peticiones.

### A01 — Control de acceso / IDOR
- Cambia identificadores en URLs y APIs (`?id=123` → `124`, `/feature/123`) y observa si accedes a datos ajenos.
- Accede directamente a rutas admin sin sesión; navegación forzada a endpoints no enlazados.
- Repite peticiones autenticadas quitando la cookie de sesión: ¿siguen respondiendo?

### A03 — Inyección
```bash
# SQL injection guiado (usa una petición capturada; extrema cautela, NUNCA --os-shell en prod)
sqlmap -r peticion_capturada.txt --batch --level=2 --risk=1 --threads=2
```
- **XSS:** inyecta payloads en buscadores, nombres de capa y popups de features; observa si se reflejan sin codificar.
- **CQL injection:** ver Fase C.

### A05 — Configuración incorrecta
- Provoca errores (tipos/valores inválidos) y busca stack traces, rutas internas, versiones.
- Prueba métodos HTTP: `curl -X OPTIONS -i URL` — ¿están habilitados `PUT`/`DELETE`/`TRACE`?
- Busca `.git/`, backups (`.bak`, `.old`, `.zip`), `/server-status`, paneles de debug.

### A07 — Autenticación y sesión
- Rate limiting/lockout ante intentos fallidos (prueba **moderada**, sin fuerza bruta masiva).
- ¿MFA en cuentas admin? ¿el ID de sesión se rota tras login? ¿se invalida al logout? ¿timeout?
- ¿IDs de sesión en la URL? ¿cookies sin `Secure`/`HttpOnly`/`SameSite`?

### A10 — SSRF
- Busca parámetros que acepten URLs (proxies de teselas, `?url=`, SLD remoto en GeoServer).
- Prueba apuntarlos a recursos internos y a metadata cloud (`http://169.254.169.254/`) — con autorización.

---

## FASE E — Escaneo automatizado (complemento, no sustituto)

```bash
# Nuclei: plantillas de CVEs y misconfiguraciones (controla la tasa con -rl)
nuclei -u https://geoportal.cnelep.gob.ec/cnel/ -rl 30 -severity medium,high,critical

# Nikto: misconfiguraciones de servidor (genera tráfico; declara tu IP)
nikto -h https://geoportal.cnelep.gob.ec/cnel/

# ZAP en modo escaneo activo — SOLO sobre el alcance autorizado
```

> El escaneo automatizado genera falsos positivos. **Verifica manualmente** cada hallazgo antes de reportarlo.

---

## FASE F — Verificación, puntuación y reporte

1. Confirma cada hallazgo manualmente (elimina falsos positivos).
2. Puntúa con **CVSS v3.1** (https://www.first.org/cvss/calculator/3.1).
3. Documenta: descripción · evidencia (captura/petición) · impacto · pasos de reproducción · remediación · referencia OWASP/WSTG.
4. Prioriza: control de acceso, exposición de infraestructura crítica, RCE en GeoServer, credenciales por defecto.
5. Vuelca los resultados en la **plantilla de hallazgos** de `AUDITORIA_SEGURIDAD_GEOPORTAL_CNEL.md`.

---

## Referencia rápida de herramientas

| Fase | Herramienta | Riesgo | Nota |
|------|-------------|--------|------|
| Pasivo | curl, testssl.sh, whatweb, SSL Labs, securityheaders.com | Bajo | Empieza aquí |
| Mapeo | ffuf, nmap (scripts seguros), amass, crt.sh | Bajo-Medio | Controla la tasa |
| GIS | curl a WMS/WFS GetCapabilities | Bajo-Medio | El vector clave |
| Activo | OWASP ZAP, Burp Suite, sqlmap | Alto | Solo con autorización |
| Escaneo | nuclei, nikto | Medio-Alto | Declara tu IP; verifica FP |

**Recuerda:** las pruebas manuales guiadas por el OWASP WSTG son más precisas y seguras que el
escaneo ciego. La automatización complementa, no reemplaza, el criterio humano.

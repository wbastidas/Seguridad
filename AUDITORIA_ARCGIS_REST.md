# Auditoría de servicios de mapa ArcGIS REST — Geoportal CNEL EP

**Objetivo:** `https://geoportal.cnelep.gob.ec/arcgis/rest/`
**Tipo:** ArcGIS Server / Enterprise (REST Services Directory).
**Marcos aplicados:** OWASP API Security Top 10 (2023), OWASP Top 10 (2021), OWASP WSTG 4.2,
ISO/IEC 27001:2022, NIST CSF 2.0, CIS Controls v8, y normativa ecuatoriana vigente (ver §7).

> **Estado de ejecución:** desde el entorno automatizado no hubo alcance al host (bloqueo de red
> 403). Este documento es el marco de auditoría específico de ArcGIS + los comandos que **tú**
> ejecutas en tu entorno autorizado. Los apartados "Hallazgo" son plantilla para datos reales.

---

## 1. Por qué ArcGIS REST merece auditoría propia

ArcGIS Server publica un **Services Directory** navegable y una **API REST** que, mal configurados,
filtran datos y funciones sin necesidad de "hackear" nada: basta con pedir las URLs correctas. Los
riesgos típicos no son bugs de código sino **exposición por diseño/configuración**:

- El directorio de servicios enumera **todos** los servicios publicados.
- Los endpoints `query` permiten **extraer registros masivamente** (`where=1=1`, `outFields=*`).
- Las consolas `admin`/`manager` pueden quedar expuestas, a veces con credenciales por defecto.
- La versión del servidor se filtra en `/info`, permitiendo cotejar **CVEs** conocidos.

---

## 2. Enumeración del Services Directory (recon, bajo riesgo)

Comandos para ejecutar en tu entorno autorizado. Todo es `GET` de lectura.

```bash
BASE="https://geoportal.cnelep.gob.ec/arcgis"

# Versión, autenticación y configuración del servidor (revela mucho)
curl -s "$BASE/rest/info?f=json" | jq .

# Catálogo raíz: TODAS las carpetas y servicios publicados
curl -s "$BASE/rest/services?f=json" | jq '{folders, services}'

# Iterar carpetas y listar sus servicios
for folder in $(curl -s "$BASE/rest/services?f=json" | jq -r '.folders[]?'); do
  echo "== $folder =="
  curl -s "$BASE/rest/services/$folder?f=json" | jq -r '.services[]? | "\(.name) (\(.type))"'
done
```

**Qué buscar / Hallazgos a documentar:**
- ⬜ ¿El Services Directory está **habilitado y navegable** públicamente? (recomendación de Esri: deshabilitarlo en producción).
- ⬜ ¿Aparecen servicios que **no deberían ser públicos** (nombres tipo "interno", "admin", "pruebas", "backup")?
- ⬜ Versión de ArcGIS Server/Enterprise en `/info` → cotejar con avisos de seguridad de Esri (Trust Center) y NVD.

---

## 3. Análisis por servicio (MapServer / FeatureServer)

```bash
SVC="$BASE/rest/services/<CARPETA>/<SERVICIO>/MapServer"

# Metadatos del servicio: capas, campos, capacidades, maxRecordCount
curl -s "$SVC?f=json" | jq '{name, capabilities, maxRecordCount, layers}'

# Metadatos de una capa (campos, tipos, dominios: revela PII y estructura)
curl -s "$SVC/0?f=json" | jq '{name, fields, geometryType}'
```

### 3.1 Exposición masiva de datos (crítico en infraestructura eléctrica)
```bash
# ¿Se pueden extraer TODOS los registros sin autenticación?
curl -s "$SVC/0/query?where=1%3D1&outFields=*&returnGeometry=true&f=json" | jq '.features | length'

# Conteo total (mide el volumen extraíble)
curl -s "$SVC/0/query?where=1%3D1&returnCountOnly=true&f=json"
```
**Hallazgos a documentar:**
- ⬜ ¿`where=1=1` con `outFields=*` devuelve todos los registros? → **fuga de datos masiva**.
- ⬜ ¿Se exponen **coordenadas exactas** de subestaciones, transformadores, postes, líneas? → riesgo de **seguridad física de infraestructura crítica**.
- ⬜ ¿Hay **PII** en los campos (nombres de clientes, direcciones, medidores, cédulas)? → LOPDP.
- ⬜ ¿`maxRecordCount` es alto o hay paginación (`resultOffset`) que permite raspar todo el dataset?

### 3.2 Operaciones habilitadas
```bash
# Capabilities revela si hay operaciones de escritura o extracción
curl -s "$SVC?f=json" | jq .capabilities   # Query,Data,Map,Editing,Extract...
```
**Hallazgos:**
- ⬜ ¿`Editing` habilitado sin autenticación? → **modificación/borrado** de datos (FeatureServer `applyEdits`, `addFeatures`, `deleteFeatures`).
- ⬜ ¿`Extract` habilitado? → descarga completa de la capa.
- ⬜ ¿Servicios de **Geocodificación** o **Geometría** abiertos y abusables como proxy de cómputo?

---

## 4. Consolas administrativas y autenticación

```bash
# Estas rutas NO deberían ser accesibles públicamente
for p in "arcgis/admin" "arcgis/manager" "arcgis/rest/admin" "arcgis/tokens/generateToken" "arcgis/sharing/rest"; do
  echo -n "/$p -> "; curl -s -o /dev/null -w "%{http_code}\n" "https://geoportal.cnelep.gob.ec/$p"
done
```
**Hallazgos:**
- ⬜ ¿`/arcgis/admin` o `/arcgis/manager` accesibles desde Internet? → deberían estar restringidos por red/VPN/allowlist.
- ⬜ ¿Credenciales por defecto o débiles? (probar SOLO si tu autorización lo cubre; el solo hecho de que la consola sea accesible ya es hallazgo).
- ⬜ ¿El endpoint de tokens permite fuerza bruta (sin rate limiting/lockout)?
- ⬜ ¿MFA en cuentas administrativas de Portal/Server?

---

## 5. Configuración, transporte y encabezados

```bash
# Encabezados de seguridad en las respuestas REST
curl -sSL -D - -o /dev/null "https://geoportal.cnelep.gob.ec/arcgis/rest/services?f=json"
# TLS
testssl.sh https://geoportal.cnelep.gob.ec
```
**Hallazgos:**
- ⬜ TLS: sin TLS 1.0/1.1; HSTS presente; certificado válido y vigente.
- ⬜ Encabezados: CSP, X-Content-Type-Options, X-Frame-Options/frame-ancestors, Referrer-Policy.
- ⬜ **CORS/JSONP**: `?f=pjson&callback=` habilitado con `Access-Control-Allow-Origin: *` → riesgo de exfiltración cross-origin de datos servidos.
- ⬜ ¿La versión del servidor se filtra en cabeceras o en `/info`?
- ⬜ ¿Mensajes de error verbosos revelan rutas internas, versiones o SQL?

---

## 6. OWASP API Security Top 10 (2023) aplicado a ArcGIS REST

| ID | Riesgo API | Cómo se manifiesta en ArcGIS | Estado |
|----|-----------|------------------------------|--------|
| API1 | Broken Object Level Authorization | Acceso a capas/objetos por ID sin control (`/MapServer/N/query`) | ⬜ |
| API2 | Broken Authentication | Token endpoint sin rate limiting; consolas sin MFA | ⬜ |
| API3 | Broken Object Property Level Auth | `outFields=*` expone campos sensibles (PII, ubicaciones) | ⬜ |
| API4 | Unrestricted Resource Consumption | `maxRecordCount` alto, sin límites → raspado/abuso | ⬜ |
| API5 | Broken Function Level Authorization | `Editing`/`Extract`/`admin` accesibles sin rol | ⬜ |
| API6 | Unrestricted Access to Sensitive Business Flows | Descarga masiva de infraestructura crítica | ⬜ |
| API7 | SSRF | Servicios que cargan URLs remotas (geometry/print proxy) | ⬜ |
| API8 | Security Misconfiguration | Services Directory navegable, CORS `*`, errores verbosos | ⬜ |
| API9 | Improper Inventory Management | Servicios de prueba/obsoletos publicados y olvidados | ⬜ |
| API10 | Unsafe Consumption of APIs | Integraciones con terceros sin validación | ⬜ |

---

## 7. Normativa y estándares aplicables (Ecuador + internacionales)

Una auditoría "siguiendo la normativa vigente" debe mapear los hallazgos a estos marcos:

### Ecuador (obligatorio para el sector público)
- **EGSI 2.0 — Esquema Gubernamental de Seguridad de la Información** (Acuerdo Ministerial de la
  Secretaría de Gobierno Digital / MINTEL): de cumplimiento **obligatorio** para entidades públicas.
  Basado en ISO 27002. Cubre control de acceso, gestión de activos, criptografía, gestión de incidentes.
- **LOPDP — Ley Orgánica de Protección de Datos Personales** (2021) y su Reglamento: si el geoportal
  expone datos personales (clientes, medidores, direcciones), aplica principios de licitud,
  minimización, seguridad y notificación de brechas. Sanciones económicas por incumplimiento.
- **COIP — Código Orgánico Integral Penal** (arts. 229, 232, 234): tipifica el acceso/interferencia
  no autorizada. Fundamenta la necesidad de autorización para las pruebas.
- **Ley Orgánica de Ciberseguridad** y directrices de la Agencia/estrategia nacional de ciberseguridad
  (verificar la versión vigente aplicable a infraestructura crítica del sector eléctrico).

### Internacionales (buenas prácticas / certificables)
- **ISO/IEC 27001:2022** — SGSI y Anexo A (controles). Mapear cada hallazgo a un control.
- **NIST Cybersecurity Framework 2.0** — funciones Govern, Identify, Protect, Detect, Respond, Recover.
- **CIS Controls v8** — controles priorizados (inventario, configuración segura, control de acceso).
- **OWASP** — Top 10, API Security Top 10, ASVS, WSTG (base técnica del testing).
- Guías de endurecimiento de **Esri** (ArcGIS Server/Enterprise Security Best Practices, DISA STIG de ArcGIS si aplica).

> **Infraestructura crítica:** al tratarse del sector eléctrico, la exposición de ubicaciones de
> activos puede tener implicaciones de seguridad nacional, no solo de datos. Evaluar bajo el criterio
> de infraestructura crítica del Estado.

---

## 8. Plantilla de hallazgos (ArcGIS) — llenar con datos reales

| ID | Título | OWASP/Norma | Severidad (CVSS) | Servicio/Endpoint | Evidencia | Remediación |
|----|--------|-------------|------------------|-------------------|-----------|-------------|
| AG-01 | | | | | | |
| AG-02 | | | | | | |
| AG-03 | | | | | | |

Escala CVSS v3.1: Crítica 9.0–10 · Alta 7.0–8.9 · Media 4.0–6.9 · Baja 0.1–3.9 · Informativa.

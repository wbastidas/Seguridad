# Tablero de seguridad del geoportal — guía paso a paso (lenguaje sencillo)

Esta es tu lista de tareas para mejorar la seguridad del geoportal, explicada **sin tecnicismos**.
No necesitas ser técnico para usarla: tu papel es **entender qué pedir, a quién, y cómo saber que
quedó bien**. Las tareas técnicas las ejecuta tu equipo de TI o tu proveedor; tú diriges y verificas.

## Cómo funciona este tablero

- Cada tarea tiene: **Qué es** · **Por qué importa** · **Qué pedir a tu equipo** · **Cómo saber que quedó listo**.
- Marca `[x]` cuando esté confirmada como resuelta.
- Empieza por **🔴 URGENTE**, luego **🟠 IMPORTANTE**, luego **🟢 MEJORA CONTINUA**.
- Regla de oro: no marques una tarea como hecha hasta que alguien **verifique** que quedó bien.

**Estados posibles:** ⬜ Pendiente · 🔄 En progreso · ✅ Hecho y verificado

---

## PASO 0 — Antes de empezar (una sola vez)

- [ ] **Reúne a tu equipo de TI o proveedor** y entrégales las carpetas de este proyecto (los 4
      documentos técnicos: auditoría del geoportal, auditoría de ArcGIS, playbook y plan).
- [ ] **Confirma que hay autorización por escrito** para revisar/probar el sistema (tú ya la tienes).
- [ ] **Pide primero un "diagnóstico"**: que tu equipo ejecute las comprobaciones de solo lectura
      (los comandos del playbook) y te diga **qué problemas existen de verdad**. No todo lo de la
      lista aplica necesariamente; hay que confirmarlo.
- [ ] **Anota los resultados** del diagnóstico para saber qué tareas de abajo son realmente necesarias.

---

## 🔴 URGENTE (hacer de inmediato — son las puertas abiertas)

### [ ] 1. Cerrar el "panel de control" del sistema de mapas
- **Qué es:** el geoportal tiene un panel de administración interno (como el "cuarto de máquinas").
- **Por qué importa:** si está abierto a Internet, alguien podría tomar control total del sistema.
- **Qué pedir:** "Bloqueen el acceso a las páginas de administración desde Internet; que solo se
  entre desde la red interna o VPN."
- **Cómo saber que quedó listo:** al abrir esa dirección desde fuera, el sistema **niega el acceso**.

### [ ] 2. Cambiar las contraseñas de fábrica y activar doble verificación
- **Qué es:** muchas veces los sistemas quedan con la contraseña que traen de fábrica (fácil de adivinar).
- **Por qué importa:** una contraseña conocida es como dejar la llave bajo el felpudo.
- **Qué pedir:** "Cambien todas las contraseñas por defecto por unas fuertes y activen la
  verificación en dos pasos (código adicional) para los administradores."
- **Cómo saber que quedó listo:** entrar pide contraseña nueva **y** un segundo código.

### [ ] 3. Proteger los datos sensibles del mapa (ubicaciones y datos personales)
- **Qué es:** el mapa puede estar entregando a cualquiera la ubicación exacta de subestaciones,
  transformadores y postes, o datos de clientes.
- **Por qué importa:** publicar dónde está la infraestructura eléctrica es un riesgo de seguridad
  física; publicar datos de personas incumple la ley de protección de datos (LOPDP).
- **Qué pedir:** "Revisen qué datos entrega el mapa sin pedir permiso. Los datos sensibles deben
  requerir inicio de sesión, y evaluemos si las ubicaciones exactas deben ser públicas."
- **Cómo saber que quedó listo:** un usuario anónimo **ya no puede** descargar masivamente esos datos.

### [ ] 4. Impedir que cualquiera modifique el mapa
- **Qué es:** algunos servicios permiten no solo ver, sino **cambiar o borrar** información del mapa.
- **Por qué importa:** alguien podría alterar o eliminar datos.
- **Qué pedir:** "Desactiven la edición para el público; que solo usuarios autorizados puedan cambiar datos."
- **Cómo saber que quedó listo:** un intento de modificar datos sin permiso **falla**.

### [ ] 5. Actualizar el sistema (poner los parches)
- **Qué es:** el software del geoportal (ArcGIS, etc.) recibe correcciones de seguridad del fabricante.
- **Por qué importa:** versiones viejas tienen fallos ya conocidos y fáciles de explotar.
- **Qué pedir:** "Verifiquen la versión actual, compárenla con las alertas del fabricante y
  apliquen las actualizaciones de seguridad pendientes."
- **Cómo saber que quedó listo:** el equipo confirma que está en la **última versión con parches**.

---

## 🟠 IMPORTANTE (siguiente etapa — reforzar las cerraduras)

### [ ] 6. Ocultar la "lista de todo lo que hay dentro"
- **Qué pedir:** "Desactiven la página que lista todos los servicios del mapa; retiren servicios de
  prueba u olvidados."
- **Listo cuando:** ya no aparece un listado público de todos los servicios internos.

### [ ] 7. Añadir las "protecciones del navegador"
- **Qué pedir:** "Configuren los encabezados de seguridad estándar (HSTS, CSP, anti-clickjacking, etc.)."
- **Listo cuando:** una prueba en `securityheaders.com` da calificación **A**.

### [ ] 8. Reforzar el "candado" de la conexión segura (HTTPS)
- **Qué pedir:** "Desactiven las versiones viejas de cifrado; dejen solo las modernas y fuercen HTTPS."
- **Listo cuando:** una prueba en **SSL Labs** da calificación **A o A+**.

### [ ] 9. Poner límites para evitar abusos
- **Qué pedir:** "Limiten cuántas peticiones puede hacer una misma fuente, para frenar ataques de
  adivinación de contraseñas y descargas masivas (un WAF ayuda)."
- **Listo cuando:** hacer muchísimas peticiones seguidas es frenado automáticamente.

### [ ] 10. Cerrar la puerta de "compartir con cualquier web"
- **Qué pedir:** "Restrinjan CORS y desactiven JSONP si no se usa, para que otras webs no extraigan datos."
- **Listo cuando:** el sistema ya no comparte datos con orígenes desconocidos.

---

## 🟢 MEJORA CONTINUA (mantener la casa segura en el tiempo)

### [ ] 11. Vigilancia y registro de lo que pasa
- **Qué pedir:** "Registren los accesos y actividades sospechosas, con alertas, y tengan un plan por
  si ocurre un incidente (incluida la notificación que exige la ley de datos)."

### [ ] 12. No revelar detalles internos en los errores
- **Qué pedir:** "Que los mensajes de error no muestren versiones ni rutas internas del sistema."

### [ ] 13. Cumplir la ley de protección de datos (LOPDP)
- **Qué pedir:** "Revisen qué datos personales se publican, reduzcan al mínimo, y cumplan la LOPDP
  (base legal, derechos de las personas, responsable de datos)."

### [ ] 14. Mantener actualizadas las piezas de la página
- **Qué pedir:** "Actualicen las librerías del sitio web y verifiquen la integridad de los componentes externos."

### [ ] 15. Gobierno y cumplimiento permanente
- **Qué pedir:** "Alineen todo con el EGSI (obligatorio para el sector público) y avancen hacia la
  norma ISO 27001; hagan revisiones de seguridad (pentests) de forma periódica."

---

## Tablero visual de avance

| # | Tarea | Prioridad | Estado |
|---|-------|-----------|--------|
| 0 | Diagnóstico inicial | Preparación | ⬜ |
| 1 | Cerrar panel de administración | 🔴 Urgente | ⬜ |
| 2 | Contraseñas + doble verificación | 🔴 Urgente | ⬜ |
| 3 | Proteger datos sensibles | 🔴 Urgente | ⬜ |
| 4 | Impedir modificaciones no autorizadas | 🔴 Urgente | ⬜ |
| 5 | Actualizar/parchear el sistema | 🔴 Urgente | ⬜ |
| 6 | Ocultar lista de servicios | 🟠 Importante | ⬜ |
| 7 | Protecciones del navegador | 🟠 Importante | ⬜ |
| 8 | Reforzar HTTPS | 🟠 Importante | ⬜ |
| 9 | Límites contra abusos | 🟠 Importante | ⬜ |
| 10 | Cerrar CORS/JSONP | 🟠 Importante | ⬜ |
| 11 | Vigilancia y registro | 🟢 Continua | ⬜ |
| 12 | Errores sin detalles internos | 🟢 Continua | ⬜ |
| 13 | Cumplir LOPDP | 🟢 Continua | ⬜ |
| 14 | Actualizar componentes web | 🟢 Continua | ⬜ |
| 15 | Gobierno / EGSI / ISO | 🟢 Continua | ⬜ |

---

## Qué decir en una frase a tu equipo de TI

> "Necesito que hagan primero un diagnóstico de solo lectura del geoportal y de los servicios ArcGIS
> con la guía técnica que les entrego, me confirmen qué riesgos existen de verdad, y luego resuelvan
> lo urgente primero: cerrar el panel de administración, cambiar contraseñas y activar doble
> verificación, proteger los datos sensibles del mapa, impedir modificaciones no autorizadas y
> actualizar el sistema. Después seguimos con lo importante y lo continuo. Todo debe cumplir el EGSI
> y la LOPDP."

---

*Los detalles técnicos de cada punto están en `PLAN_DE_REMEDIACION.md`, `AUDITORIA_ARCGIS_REST.md`,
`AUDITORIA_SEGURIDAD_GEOPORTAL_CNEL.md` y `PLAYBOOK_PRUEBAS_ACTIVAS.md`.*

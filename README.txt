MI FINANZAS 2.0
================

FUNCIONES
- Posición neta financiera = recursos disponibles menos deuda total.
- Cuentas de débito y tarjetas de crédito.
- Separación entre deuda total (acervo), pagos realizados (flujo), pago mínimo y pago para no generar intereses.
- Pagos mínimos pendientes, con opción de marcarlos como cubiertos.
- Compromisos adicionales y calendario de 60 días.
- Meta configurable de reducción de deuda (por defecto 20% en 12 meses).
- Seguimiento de deuda inicial, saldo actual, reducción acumulada, trayectoria y hitos.
- Registro de pagos efectivos y resumen mensual de flujos.
- Orden Snowball o Avalanche y simulador simplificado de liquidación.
- Respaldo JSON e importación.
- Cifrado local AES-GCM con clave derivada del PIN mediante PBKDF2.
- PWA instalable y modo offline.

ACTUALIZACIÓN DESDE V1/V1.1
La app conserva la clave localStorage "mi-finanzas-v1" para detectar y migrar los datos existentes. Al primer acceso a 2.0 pedirá crear un PIN y cifrará la información existente. No borres los datos del sitio ni uses "Borrar todos mis datos" antes de migrar. Tras la migración, la copia legible anterior se elimina.

SEGURIDAD Y RESPALDOS
- El contenido de la aplicación se cifra en el dispositivo con AES-GCM (256 bits); la clave se deriva del PIN con PBKDF2-SHA-256.
- Si olvidas el PIN y no tienes un respaldo, no es posible recuperar el contenido cifrado.
- El respaldo exportado es JSON legible y NO está cifrado. Guárdalo en un lugar privado.
- El PIN no se transmite a ningún servidor. No hay conexión bancaria, analítica ni sincronización en nube.
- Para cifrado y PWA, publica el sitio mediante HTTPS.

PUBLICACIÓN
1. Descomprime el ZIP.
2. En GitHub abre el repositorio existente y selecciona Add file > Upload files.
3. Sube/reemplaza los archivos de la carpeta raíz: index.html, app.js, sw.js, manifest.webmanifest, icon.svg y README.txt.
4. Commit changes.
5. Abre la PWA con conexión a internet y espera a que actualice. Si aparece la versión anterior, cierra la app y vuelve a abrirla; el Service Worker usa una caché nueva.

IMPORTANTE SOBRE LOS DATOS
La primera apertura debe realizarse en el mismo navegador/dispositivo donde están los datos de la versión anterior. Si la aplicación anterior estaba instalada como PWA, abre esa misma instalación o el mismo origen HTTPS para que la migración pueda leer su almacenamiento local. No cambies de dominio ni borres los datos del sitio.

LIMITACIONES
- No consulta saldos bancarios automáticamente ni envía notificaciones push.
- Los pagos registrados son un flujo informativo; después del pago debes actualizar manualmente la deuda con el saldo que muestre el banco. Esto evita asumir que el pago reduce la deuda peso por peso cuando hay intereses, comisiones o compras nuevas.
- El simulador supone tasas mensuales constantes, pagos al final de cada mes y ausencia de compras nuevas y comisiones. Es orientativo, no una cotización bancaria.

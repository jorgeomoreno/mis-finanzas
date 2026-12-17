MI FINANZAS - PWA v1.0
======================

Contenido:
- index.html: interfaz de la aplicación
- app.js: lógica y almacenamiento local
- manifest.webmanifest: configuración instalable
- sw.js: funcionamiento offline (service worker)
- icon.svg: icono

FUNCIONES:
- Cuentas de débito y actualización de saldos
- Tarjetas de crédito, deuda actual, corte, pago, mínimo y pago para no generar intereses
- Compromisos adicionales
- Dashboard con liquidez, deuda, posición neta y pagos próximos
- Historial de snapshots al guardar/actualizar saldos
- Exportar e importar respaldo JSON
- Almacenamiento local del navegador

INSTALACIÓN EN ANDROID:
1. Publica el contenido de esta carpeta en un hosting HTTPS estático de tu elección.
   Las PWA requieren HTTPS (o localhost) para que funcione la instalación/offline.
2. Abre la dirección HTTPS en Chrome para Android.
3. Menú ⋮ > "Instalar aplicación" o "Agregar a pantalla principal".
4. Abre Mi Finanzas desde el icono.

IMPORTANTE:
- No incluye servidor, analítica, rastreadores ni conexión bancaria.
- Los datos permanecen en el almacenamiento local de ese navegador/dispositivo.
- No borres los datos del sitio ni desinstales sin exportar antes un respaldo.
- Los respaldos JSON contienen información financiera en texto legible. Guárdalos de forma segura.
- La aplicación no envía notificaciones programadas; los vencimientos se muestran al abrirla.
- Los pagos de tarjeta deben copiarse del estado de cuenta del banco.

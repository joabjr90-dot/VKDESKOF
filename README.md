# VK Desk — Beta conectada a Firebase

## Incluye en esta beta
- Inicio de sesión y registro con correo y contraseña.
- Inicio de sesión con Google (requiere registrar SHA-1 en Firebase).
- Perfil básico de usuario en Firestore.
- Creación y consulta de pedidos sincronizados.
- Centro de Diseño con asignación transaccional para evitar que dos diseñadores tomen el mismo pedido.
- Resumen básico de pedidos y ventas.

## Cómo compilar desde GitHub
1. Sube el contenido de este ZIP a la raíz de tu repositorio `VKDeskApp`, reemplazando los archivos anteriores.
2. GitHub Actions compilará la APK automáticamente. También puedes abrir Actions y ejecutar `Compilar VK Desk APK`.
3. Abre la ejecución terminada y descarga el artefacto `VK-Desk-APK-Beta`.

## Configuración Firebase necesaria
1. Authentication debe tener habilitados Email/Password y Google.
2. En Firestore > Rules, publica el contenido de `firestore.rules`.
3. Confirma que el paquete Android sea `com.example.vk_desk`.
4. La primera compilación muestra el SHA-1 debug en los registros de GitHub Actions. Agrégalo en Firebase > Configuración del proyecto > Tu app Android > Huellas digitales SHA. Después descarga el `google-services.json` actualizado y reemplaza `android-google-services.json` en este repositorio.

## Límites importantes
Esta es una beta funcional inicial, no la versión definitiva para operar el negocio. No incluye todavía notificaciones push, aprobación de empleados, panel administrativo de roles, caja completa, abonos, historial de pagos ni estadísticas anuales por producto. Las reglas incluidas permiten que cualquier cuenta autenticada comparta pedidos y ventas; por eso usa solo cuentas de prueba y no guardes datos reales o sensibles hasta reforzar los permisos por rol.

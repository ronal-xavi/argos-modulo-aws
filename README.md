# AWS para Argos Core

Distribución de paquetes firmados para macOS con Apple Silicon. Requiere Argos Core 0.3.1 o posterior de la serie 0.x.

En **Extensiones**, actualiza el catálogo, busca **AWS** y pulsa **Instalar**. También puedes descargar el archivo .argos de [Releases](https://github.com/ronal-xavi/argos-modulo-aws/releases) e instalarlo desde archivo.

En **Cuentas**, verifica tus perfiles de AWS CLI o renueva una sesión SSO. En **Logs**, elige la cuenta, región y grupos. Pulsa cada evento para abrir o cerrar su contenido. Puedes mantener varios JSON abiertos a la vez.

El módulo usa la red para comunicarse con AWS y ejecuta AWS CLI para iniciar sesión. Las consultas de Insights, las trazas y Live Tail pueden generar cargos. Live Tail se limita a una sesión de hasta cinco minutos. Los mensajes se muestran sin enmascarar.

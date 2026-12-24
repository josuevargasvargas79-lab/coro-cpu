# Coro CPU — Magisk CPU Performance & Battery Saver for Android

**Módulo Magisk de rendimiento y ahorro de batería para dispositivos Android con root.** Coro CPU permite seleccionar perfiles temporales de CPU y restaurar la configuración original. No hace overclock ni deshabilita las protecciones térmicas del fabricante.

[Descargar Coro CPU v1.0.0-beta.1 para Magisk](https://github.com/josuevargasvargas79-lab/coro-cpu/releases/download/v1.0.0-beta.1/CoroCPU-v1.0.0-beta.1.zip) · [Todas las descargas de la beta](https://github.com/josuevargasvargas79-lab/coro-cpu/releases/tag/v1.0.0-beta.1)

> **Beta experimental:** 48 escenarios simulados en dos intérpretes (96 ejecuciones documentadas). La compatibilidad física multidispositivo aún no está confirmada. No se garantiza una mejora de FPS ni de autonomía.

## Funciones principales

- Detección automática de los grupos de CPU, reguladores y límites que expone el kernel.
- **Máximo (Performance):** solicita el regulador performance dentro de los límites configurados, por 5, 30, 60 o 120 minutos.
- **Ahorro (Battery Saver):** solicita powersave o el ahorro nativo de Android cuando corresponde.
- **Normal:** intenta restaurar los cambios de la sesión.
- Panel táctil mediante KsuWebUI, temporizador, notificaciones y supervisión térmica periódica.

## Requisitos y compatibilidad

Android 10 o superior, Magisk 24 o posterior y root ya instalado. El kernel debe exponer controles de CPU compatibles. Para el panel táctil, utiliza KsuWebUI de una fuente confiable. Moto G9 Plus, Moto G7 Power, Redmi Note 8/9, POCO X3 NFC y Galaxy A52 4G son candidatos a pruebas; no una lista de equipos certificados.

## Cómo instalar

1. Haz una copia de seguridad. Si usas la edición anterior para Moto G9 Plus, vuelve a Normal, desactívala y reinicia.
2. Descarga el ZIP **instalable** desde Releases. No lo descomprimas ni uses el ZIP de código fuente.
3. Abre Magisk → Módulos → Instalar desde almacenamiento y selecciona el ZIP. Reinicia.
4. Abre Action o KsuWebUI y comprueba Compatibilidad. Empieza con 5 minutos en un teléfono frío y sin cargador.
5. Si observas calentamiento o inestabilidad, vuelve a Normal y deja que se enfríe. Para desinstalar, vuelve a Normal, elimina el módulo y reinicia.

## Preguntas frecuentes

**¿Aumenta la potencia del procesador?** Puede mejorar la respuesta en tareas limitadas por CPU, pero no cambia su máxima frecuencia física ni promete más FPS.

**¿Funciona sin root?** No. Requiere Magisk y un kernel compatible.

**¿Dónde está el código?** [Descarga el paquete de fuentes y documentación](https://github.com/josuevargasvargas79-lab/coro-cpu/releases/download/v1.0.0-beta.1/CoroCPU-GitHub-v1.0.0-beta.1.zip). No es instalable. [SHA-256 del instalador](https://github.com/josuevargasvargas79-lab/coro-cpu/releases/download/v1.0.0-beta.1/CoroCPU-v1.0.0-beta.1.zip.sha256).

**¿Cómo reportar compatibilidad?** Abre [Issues](https://github.com/josuevargasvargas79-lab/coro-cpu/issues) e indica el modelo, Android, Magisk, kernel, comportamiento y resultado de restauración. No incluyas datos personales ni identificadores privados.

## English — Android CPU manager

Coro CPU is an experimental Magisk module for rooted Android devices, targeting temporary CPU performance and battery-saving profiles. It detects supported kernel CPU policies, offers Performance, Battery Saver and Normal modes, and attempts to restore previous settings. No overclocking or thermal-protection bypass. Requires Android 10+ and Magisk 24+. Physical device compatibility remains unverified; start with short sessions and report results.

[Download the Magisk installer](https://github.com/josuevargasvargas79-lab/coro-cpu/releases/tag/v1.0.0-beta.1) · [Report an issue](https://github.com/josuevargasvargas79-lab/coro-cpu/issues)

## 💜 Apoya el proyecto

Si Coro CPU te ha sido útil y deseas apoyar su desarrollo, puedes realizar una donación voluntaria. El módulo sigue siendo gratuito. ¡Gracias por tu apoyo!

### Yape (Perú)

Escanea este QR desde la aplicación Yape y elige el monto que quieras aportar.

<img src="yape-qr.png" alt="Código QR de Yape para apoyar Coro CPU" width="300">

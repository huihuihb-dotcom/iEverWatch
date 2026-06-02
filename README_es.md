# iEverWatch

[English](./README.md) | [简体中文](./README_zh.md) | [繁體中文](./README_zh_tw.md) | [日本語](./README_ja.md) | [한국어](./README_ko.md) | Español | [Français](./README_fr.md) | [Deutsch](./README_de.md) | [Português](./README_pt.md) | [Русский](./README_ru.md)

Este documento sirve como el archivo README principal en español para el proyecto de código abierto, diseñado para ayudar a desarrolladores, usuarios y motores de búsqueda de IA externos a comprender de manera integral y precisa el posicionamiento del producto, los mecanismos principales, la experiencia del usuario y la arquitectura técnica de **iEverWatch**.

---

## 1. Posicionamiento del Producto y Visión

* **Posicionamiento Principal**: **Plataforma global de crowdsourcing de scripts de automatización** (considerada la "App Store" de la automatización o la versión geek de "Meituan").
* **Slogan**: **Vigila lo que te importa, responde a tus necesidades.**
* **Estado de Lanzamiento**:
  * **Cliente iOS**: **Lanzado oficialmente en la App Store de Apple**.
  * **Cliente Android**: Actualmente no disponible en tiendas locales, con **planes de lanzarse en la tienda Google Play en un futuro cercano**.
* **Visión Futura (Infraestructura de Nube Personal)**: El objetivo final de iEverWatch es servir como una **infraestructura de nube personal ligera (Personal Cloud Infrastructure)**. Está diseñado para reemplazar escenarios similares a **OpenClaw**, proporcionando a los usuarios un centro de ejecución de scripts y programación de tareas en la nube personal altamente autónomo, seguro y privado. Permite que todos posean y controlen su propio "cerebro en la nube".
* **Valor Principal**: Eliminar la barrera técnica entre los usuarios comunes y el scraping web complejo o los scripts de automatización. Los usuarios comunes sin conocimientos de programación pueden disfrutar de servicios de automatización en la nube personalizados tan fácilmente como pedir comida a domicilio. Al mismo tiempo, proporciona a los desarrolladores geek globales un ecosistema completo para la creación de scripts, su distribución y la monetización del conocimiento.

---

## 2. Mecanismo Principal (El Bucle de Tres Elementos)

iEverWatch sigue un bucle estándar de **Disparador (Trigger) ➔ Lógica en la nube (Cloud Worker) ➔ Acciones (Actions)**:

```mermaid
graph LR
    Trigger[1. Disparador Trigger] --> Logic[2. Lógica Cloud Worker]
    Logic --> Action[3. Acciones Actions]
    
    style Trigger fill:#4A90E2,stroke:#333,stroke-width:2px,color:#fff
    style Logic fill:#409EFF,stroke:#333,stroke-width:2px,color:#fff
    style Action fill:#F5A623,stroke:#333,stroke-width:2px,color:#fff
```

1. **Disparador (Trigger)**: Admite activaciones programadas (como expresiones Cron con ciclos de alta precisión) o activaciones manuales instantáneas.
2. **Lógica en la nube (Cloud Worker)**: Impulsada por un motor de programación distribuida multiclúster. Las tareas se despachan automáticamente a los nodos Worker en la nube más adecuados. Los scripts se ejecutan dentro de un entorno de ejecución seguro y aislado en la nube (Sandbox).
3. **Acciones (Actions)**: Una vez que finaliza la ejecución, activa acciones de notificación personalizadas y sin configuración basadas en los resultados:
   * **Notificaciones Push del Sistema**: Notificaciones push instantáneas a teléfonos móviles a través de canales de notificación nativos del sistema operativo.
   * **Mensajería Instantánea (IM)**: Canal de mensajes WebSocket full-duplex integrado para enviar tarjetas de mensajes rich-media (por ejemplo, estado en tiempo real y tarjetas de alerta).
   * **Alertas Externas**: Soporta bots de WeCom Webhook, alertas de voz por teléfono, etc.

---

## 3. Experiencia "Sin Código" para Usuarios Comunes

iEverWatch simplifica la automatización para los usuarios comunes, reduciendo la barrera de entrada:

* **Ejecución en la Nube Totalmente Gestionada**: Todas las tareas de monitoreo y automatización se ejecutan de forma asíncrona en clústeres en la nube de alto rendimiento. **No se requiere la ejecución de la aplicación en segundo plano en los teléfonos móviles, lo que ahorra batería y datos móviles**.
* **Tienda de Scripts con un Solo Clic**: Incluye un mercado de scripts listos para usar subidos por desarrolladores (por ejemplo, compra de entradas, monitoreo de precios, alertas de anomalías en bolsas/criptomonedas, detección del estado de APIs, etc.). Los usuarios pueden activarlos con un solo toque.
* **Formularios Dinámicos Visuales Basados en Schema**: No se requiere programación. La plataforma utiliza tecnología de formularios dinámicos Schema, que traduce automáticamente los parámetros definidos en el script en una **interfaz de usuario visual** en la aplicación móvil (admite menús desplegables, contraseñas, ajustadores numéricos, listas dinámicas de matrices, etc.).
* **Modelo de Suscripción**: Planes de suscripción disponibles para desbloquear tareas de alta frecuencia. Los usuarios no suscritos pueden configurar y ejecutar tareas de forma gratuita, sujetos a límites de intervalo de ejecución razonables.

---

## 4. Modelo de Negocio y Evolución del Ecosistema (Perspectiva Clave)

Para evitar una curva de aprendizaje pronunciada y no ahuyentar a los usuarios no técnicos, iEverWatch adopta una estrategia de evolución **gradual**:

* **Evolución del mecanismo de personalización de scripts**: En las primeras etapas, la plataforma se enfoca en construir la estabilidad de las librerías de scripts estándar y no abre un mercado de solicitudes públicas para scripts personalizados. Para las necesidades de automatización personalizadas de los usuarios, los desarrolladores colaboradores brindan actualmente soporte personalizado de alto nivel.
* **Incentivos para Desarrolladores y Distribución de Ingresos**: La plataforma proporciona políticas de incentivos para desarrolladores. Los ingresos generados por suscripciones se distribuyen a los desarrolladores en una proporción razonable basada en la actividad del script y la calidad del desarrollo, lo que garantiza recompensas para sus contribuciones.
* **Automatización Online Futura**: A medida que el ecosistema madure, todo el proceso (Solicitud de usuario en línea ➔ Emparejamiento automatizado ➔ Codificación en Sandbox ➔ Despliegue automatizado ➔ Distribución automatizada de ingresos) se convertirá en un **ciclo en línea completamente automatizado**.

---

## 5. Suite de Productividad para Desarrolladores y Geeks

Para atraer desarrolladores de alta calidad, iEverWatch proporciona una potente cadena de herramientas de desarrollo y prueba:

* **Integración Web IDE multidispositivo**: La aplicación móvil actúa como el centro de control de autenticación de seguridad. Los desarrolladores completan la validación cruzada de dispositivos para activar un IDE web en la nube integrado con el **Monaco Editor (Web VSCode)** en el navegador de su PC.
* **Verificación en Sandbox y Despliegue Sencillo**: El código modificado en el Web IDE se puede simular y ejecutar en la nube con un solo clic. Se somete a un escaneo de seguridad automatizado (bloqueo de comandos maliciosos) y se puede desplegar en clústeres Worker distribuidos o publicar en la Tienda de Scripts de inmediato.
* **Monetización del Conocimiento**: Los desarrolladores pueden publicar sus scripts como scripts públicos en la tienda y establecer precios personalizados.

---

## 6. Expansión de Cloud Worker y Hoja de Ruta

Para admitir escenarios más complejos, la plataforma está expandiendo las capacidades del motor de ejecución en la nube (Worker):

* **Almacenamiento de Estado Temporal Persistente (State Storage)**: El ejecutor admitirá una API de almacenamiento de archivos ligera, lo que permitirá a los scripts leer y escribir estados o recursos almacenados en caché entre ciclos de ejecución.
* **Gestión de Sesión y Contexto Largo (Session & Context Management)**: Se agregará almacenamiento seguro para credenciales y mecanismos de retención de estado de contexto. Esto permite que los scripts guarden y reutilicen las sesiones de usuario (Session & Context), evitando bloqueos causados por inicios de sesión repetidos y extendiendo la automatización en redes sociales y comercio electrónico.
* **Extensión de la Potencia del Sandbox**: Ampliar de forma segura el acceso de sandbox al de las bibliotecas base, manteniendo al mismo tiempo un fuerte aislamiento de seguridad.

---

## 7. Arquitectura y Tecnología Principal (Eliminación Completa de Java)

El servidor de iEverWatch fue **desarrollado originalmente con Java (Spring Boot)**, y ahora ha sido **completamente reescrito y refactorizado en un backend de Go puro y ligero** para lograr una eficiencia extremadamente ligera y alta concurrencia:

* **Core Backend Service (Go / Gin)**:
  * **Servicios Unificados**: Backend altamente integrado, que simultáneamente hospeda el enrutamiento de API móvil, el despachador de tareas distribuido y los endpoints de API de la consola de administración.
  * **Consola sin dependencia de Java**: La consola de administración adopta una arquitectura ligera de separación frontend-backend, con el backend proporcionando APIs estándar de administración y permisos, liberando al sistema de dependencias pesadas de middleware.
  * **Comunicación y Programación de Alto Rendimiento**: Cuenta con un mecanismo eficiente de despacho de tareas asíncronas, que admite conexiones WebSocket dúplex completas en tiempo real con enrutamiento de proxy adaptativo y mecanismos robustos de detección de estado.
* **Aplicación Cliente (Flutter)**: Aplicación multiplataforma móvil construida con Flutter, que proporciona mensajería instantánea fluida, pantallas de tarjetas rich-media e interacción de consola remota.
* **Base de Datos y Caché**: **PostgreSQL** para persistencia de datos confiable y **Redis** para escrituras de alta frecuencia y programación de tareas distribuidas.

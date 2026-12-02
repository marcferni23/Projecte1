# Documentación de las extensiones del sitio web
 
Plugins de WordPress incluidos en `EXTENSIONES.zip`. Elaborado el 2 de diciembre de 2026.
 
## Índice
 
1. [Resumen](#1-resumen)
2. [Requisitos técnicos](#2-requisitos-técnicos)
3. [Ficha de cada extensión](#3-ficha-de-cada-extensión)
4. [Cómo encajan entre sí y puntos de atención](#4-cómo-encajan-entre-sí-y-puntos-de-atención)
5. [Instalación y mantenimiento](#5-instalación-y-mantenimiento)
---
 
## 1. Resumen
 
El paquete `EXTENSIONES.zip` contiene **12 extensiones (plugins) de WordPress**. Cubren SEO, seguridad, cookies y RGPD, envío de correo, comunicación con los visitantes (WhatsApp y chatbot con IA), foro de comunidad, modo oscuro y personalización mediante código.
 
> [!NOTE]
> Este documento se ha elaborado a partir de la cabecera y el archivo readme de cada paquete. Describe qué hace cada extensión, sus requisitos y cómo encajan entre sí. No recoge la configuración concreta aplicada en el sitio (ajustes, claves, textos), porque no forma parte de los archivos `.zip`.
 
### Inventario
 
| Extensión | Carpeta (slug) | Versión | Categoría | Autor | Licencia |
|---|---|---|---|---|---|
| [Attendant](#38-attendant) | `attendant` | 2.2.1 | Chatbot con IA | Sungraiz Faryad | GPL v2 o posterior |
| [bbPress](#310-bbpress) | `bbpress` | 2.6.20 | Foro | The bbPress Contributors | GPL v2 o posterior |
| [Code Snippets](#311-code-snippets) | `code-snippets` | 4.1.0 | Desarrollo | Code Snippets Pro | GPL-2.0 o posterior |
| [Cookie Bar](#35-cookie-bar) | `cookie-bar` | 2.3 | Cookies | Brontobytes | GPLv2 |
| [Darkify](#312-darkify) | `darkify` | 2.2.0 | Apariencia | ThemeAtelier | GPL-2.0+ |
| [Joinchat](#37-joinchat) | `creame-whatsapp-me` | 6.4.2 | WhatsApp | Creame | GPL-2.0+ |
| [Loginizer](#32-loginizer) | `loginizer` | 2.1.2 | Seguridad | Softaculous | LGPLv2.1 |
| [MaxtDesign Cookie Consent](#36-maxtdesign-cookie-consent-google-consent-mode-v2) | `maxtdesign-cookie-consent` | 1.10.0 | Cookies y RGPD | MaxtDesign | GPL v2 o posterior |
| [Pinny's Simple SMTP](#39-pinnys-simple-smtp) | `pinnys-simple-smtp` | 1.2.0 | Correo (SMTP) | Pinny Fried | GPL v2 o posterior |
| [The SEO Framework](#31-the-seo-framework) | `autodescription` | 5.2.0 | SEO | Sybre Waaijer | GPLv3 |
| [User Role Editor](#34-user-role-editor) | `user-role-editor` | 4.67.1 | Roles y permisos | Vladimir Garagulya | GPL v2 o posterior |
| [WP Armour (Honeypot)](#33-wp-armour-honeypot-anti-spam) | `honeypot` | 2.4.02 | Anti-spam | Dnesscarkey | GPLv2 o posterior |
 
### Agrupación por función
 
- **SEO:** The SEO Framework
- **Seguridad y anti-spam:** Loginizer, WP Armour (Honeypot), User Role Editor
- **Cookies y privacidad:** Cookie Bar, MaxtDesign Cookie Consent
- **Comunicación con visitantes:** Joinchat (WhatsApp), Attendant (chatbot con IA)
- **Comunidad:** bbPress
- **Correo:** Pinny's Simple SMTP
- **Apariencia:** Darkify
- **Desarrollo y personalización:** Code Snippets
## 2. Requisitos técnicos
 
| Extensión | WordPress mínimo | PHP mínimo | Probada hasta WordPress |
|---|---|---|---|
| Attendant | 6.0 | 8.0 | 7.1 |
| bbPress | 6.0 | 7.2 | 7.1 |
| Code Snippets | 5.5 | 7.4 | 7.1 |
| Cookie Bar | 3.8 | No indicado | 7.0.2 |
| Darkify | 5.5 | 7.1 | 7.1.3 |
| Joinchat | 4.9.6 | 7.0 | 7.1 |
| Loginizer | 3.0 | 5.5 | 7.1 |
| MaxtDesign Cookie Consent | 5.8 | 7.4 | 7.1 |
| Pinny's Simple SMTP | 5.0 | 7.0 | 7.1 |
| The SEO Framework | 7.0 | 7.4 | 7.1 |
| User Role Editor | 4.7 | 8.2 | 7.2 |
| WP Armour | 5.0 | No indicado | 7.1 |
 
**Para que las 12 funcionen a la vez**, el sitio necesita como mínimo **WordPress 7.0** (lo exige The SEO Framework) y **PHP 8.2** (lo exige User Role Editor).
 
## 3. Ficha de cada extensión
 
### 3.1 The SEO Framework
 
*Carpeta: `autodescription` · Versión 5.2.0 · Web: <https://theseoframework.com>*
 
**Qué hace.** Solución de SEO automatizada, rápida y sin marca propia en el panel. Genera las metaetiquetas críticas leyendo el entorno de WordPress, sin exigir conocimientos avanzados de SEO.
 
**Funciones principales**
 
- Títulos y descripciones automáticos siguiendo las directrices de Google.
- Sitemap XML optimizado para que los buscadores encuentren los cambios.
- Datos estructurados, incluidas las migas de pan (breadcrumbs) para Google.
- Open Graph, Twitter Cards y protocolos del Fediverso para compartir en redes.
- Indicadores de color en los listados de entradas, términos y usuarios, con sugerencias de mejora.
- Interfaz accesible: navegación por teclado, lectores de pantalla y paleta apta para daltonismo.
### 3.2 Loginizer
 
*Carpeta: `loginizer` · Versión 2.1.2 · Web: <https://www.loginizer.com>*
 
**Qué hace.** Protege el acceso al panel frente a ataques de fuerza bruta: bloquea la IP que supera el máximo de intentos fallidos.
 
**Funciones de la versión gratuita**
 
- Bloqueo de 15 minutos tras 3 intentos fallidos y de 24 horas tras varios bloqueos (valores por defecto, editables en *Loginizer → Brute force*).
- Registro de intentos fallidos.
- Listas negra y blanca de IP, y opción de permitir solo IP de confianza.
- Mensajes de error personalizados y pantalla de bloqueo en lugar del login.
- Comprobación de permisos de archivos y carpetas importantes.
- Aviso por correo en inicios de sesión correctos.
- Inicio de sesión con LinkedIn.
**Versión Pro (de pago).** Autenticación en dos pasos (correo o app), login sin contraseña, reCAPTCHA / Turnstile / hCaptcha, renombrar las URL de login y wp-admin, desactivar XML-RPC, comprobación MD5 de archivos del núcleo y límite de sesiones simultáneas, entre otras.
 
### 3.3 WP Armour (Honeypot Anti Spam)
 
*Nombre completo: WP Armour – Honeypot Anti Spam · Carpeta: `honeypot` · Versión 2.4.02 · Web: <http://wordpress.org/plugins/honeypot/>*
 
**Qué hace.** Bloquea el spam en formularios con la técnica del «honeypot»: un campo invisible que solo rellenan los bots. No usa captcha, llamadas a APIs externas ni cookies, y declara ser conforme con el RGPD.
 
**Formularios protegidos automáticamente (versión gratuita, sin configuración)**
 
- Comentarios y registro de WordPress.
- bbPress.
- Contact Form 7, WPForms, Gravity Forms (formularios sin Ajax y de un solo paso), Formidable Forms, Fluent Forms, Elementor Forms, Caldera Forms, Toolset Forms y formulario de contacto de Divi.
- Theme My Login y WooCommerce Reviews Pro.
**Versión de pago (WP Armour Extended).** Registro de envíos de spam e IP de los bots, bloqueo de IP reincidentes, filtro por palabras clave y soporte para WooCommerce (checkout y registro), Ninja Forms, MailPoet, Mailchimp for WP y otros.
 
### 3.4 User Role Editor
 
*Carpeta: `user-role-editor` · Versión 4.67.1 · Web: <https://www.role-editor.com>*
 
**Qué hace.** Permite cambiar, añadir y eliminar roles de usuario y sus capacidades desde el panel, marcando casillas.
 
**Funciones principales**
 
- Crear roles nuevos desde cero o copiando otro existente.
- Eliminar roles propios que no tengan usuarios asignados.
- Cambiar el rol que reciben por defecto los usuarios nuevos.
- Asignar capacidades por usuario y varios roles a la vez a un mismo usuario.
- Añadir capacidades nuevas y quitar las que dejaron plugins desinstalados.
- Compatible con multisitio.
**Versión Pro (de pago).** Bloqueo de menús, widgets y metaboxes por rol, importación y exportación de roles, shortcode para mostrar contenido solo a ciertos roles, restricciones de visualización de entradas y páginas, entre otras.
 
### 3.5 Cookie Bar
 
*Carpeta: `cookie-bar` · Versión 2.3 · Web: <https://www.brontobytes.com>*
 
**Qué hace.** Muestra una barra discreta en la parte inferior de la web con un mensaje personalizable sobre cookies y un botón de aceptar. Al aceptar, la barra desaparece y la decisión se guarda en una cookie.
 
**Notas**
 
- Es un aviso informativo: no bloquea scripts de seguimiento por sí mismo.
- Algunos bloqueadores de anuncios pueden ocultar la barra; el propio autor recomienda añadir el sitio a la lista de excepciones.
### 3.6 MaxtDesign Cookie Consent (Google Consent Mode v2)
 
*Carpeta: `maxtdesign-cookie-consent` · Versión 1.10.0 · Web: <https://maxtdesign.com/plugins/cookie-consent>*
 
**Qué hace.** Gestor de consentimiento de cookies que, además del aviso, controla de verdad Google Analytics 4 y Google Ads mediante Google Consent Mode v2. Su peso declarado es inferior a 10 KB, sin consultas a base de datos al cargar la página y sin jQuery.
 
**Funciones principales**
 
- Implementa los cuatro tipos de consentimiento de Consent Mode v2: `analytics_storage`, `ad_storage`, `ad_user_data` y `ad_personalization`.
- Tres opciones para el visitante: Aceptar todo, Solo analítica o Rechazar todo.
- Tres estilos (Minimal, Modern, Bold), posición superior, inferior o modal central, animaciones y color principal personalizable.
- El consentimiento se guarda en el navegador (`localStorage`), sin seguimiento en servidor ni llamadas externas.
- Compatible con la API WP Consent, de modo que otros plugins (como WooCommerce) respetan la elección.
- Integración opcional con un popup propio de Elementor.
**Shortcodes**
 
| Shortcode | Resultado |
|---|---|
| `[mdcc_consent_status]` | Muestra el estado actual (Analítica: sí/no, Publicidad: sí/no). |
| `[mdcc_manage_consent title="Tus opciones de privacidad"]` | Gestión completa del consentimiento, por ejemplo en la página de política de cookies. |
 
### 3.7 Joinchat
 
*Carpeta: `creame-whatsapp-me` · Versión 6.4.2 · Web: <https://join.chat>*
 
**Qué hace.** Botón flotante de WhatsApp (click to chat) que convierte visitas en conversaciones. El visitante escribe primero, lo que mantiene el uso alineado con las políticas de WhatsApp.
 
**Funciones de la versión gratuita**
 
- Botón flotante: abre la app en móvil y, en escritorio, WhatsApp Desktop o Web con un código QR.
- Mensajes de llamada a la acción (CTA) y mensajes de inicio dinámicos con contexto (página, producto, precio…).
- Integración con WooCommerce, con botón junto a «Añadir al carrito».
- Analítica: contador de clics en el panel y eventos para Google Analytics 4, Google Tag Manager, Facebook Pixel y Google Ads.
- Ajustes globales o por página, producto, categoría, etc.
**Premium y AI (de pago).** Visibilidad por país, canales adicionales (Telegram, Messenger, teléfono), varios agentes con horarios, embudos de chat y agente de IA entrenado con las FAQ del sitio.
 
### 3.8 Attendant
 
*Nombre completo: Attendant – Free AI Site Search & Chatbot · Carpeta: `attendant` · Versión 2.2.1 · Web: <https://wordpress.org/plugins/attendant/>*
 
**Qué hace.** Chatbot y buscador inteligente en un único widget. Responde a los visitantes en lenguaje natural usando las entradas, páginas y productos del propio sitio, y muestra botones que llevan a la página adecuada. Funciona con la capa gratuita de Google Gemini (sin tarjeta de crédito) y admite también OpenAI.
 
**Funciones principales**
 
- Respuestas inmediatas a cualquier hora y búsquedas detalladas del tipo «apartamentos de 3 habitaciones por menos de 500 000».
- Preguntas y respuestas propias que el chatbot usa con prioridad (política de devoluciones, horarios…).
- Compatible con WooCommerce, campos personalizados (ACF, MetaBox) y cualquier tipo de contenido.
- Captación de leads opcional (desactivada por defecto), con posibilidad de pasarlos a un plugin de newsletter o CRM.
- Traspaso a una persona real mediante Slack (opcional; requiere un sitio accesible desde internet).
- Límites de gasto configurables y asistente de configuración inicial.
- Privacidad: según el autor, las conversaciones permanecen en el navegador del visitante y no se almacenan las direcciones IP.
**Requisitos específicos.** PHP 8.0 o superior y una clave gratuita de Google Gemini (o una de OpenAI).
 
### 3.9 Pinny's Simple SMTP
 
*Carpeta: `pinnys-simple-smtp` · Versión 1.2.0 · Web: <https://pinnyfried.com>*
 
**Qué hace.** Envía los correos de WordPress a través de un servidor SMTP (Gmail, Outlook o cualquier otro) en lugar de la función de correo del servidor, lo que mejora la entrega. Es extremadamente ligero (unos 4 KB) y no guarda registros de correos.
 
**Funciones principales**
 
- Configuración en tres pasos: host y puerto, usuario y contraseña, guardar.
- Compatible con TLS/SSL, puertos personalizados y sustitución del nombre y correo del remitente.
- Botón de correo de prueba.
- Contraseña SMTP cifrada en la base de datos con las claves (*salts*) de WordPress.
- Sin anuncios, widgets ni seguimiento de uso.
**Configuración opcional en `wp-config.php`.** Permite bloquear los ajustes y dejar la pantalla del panel en solo lectura:
 
```php
define('PINNYS_SMTP_FORCE', true);
define('PINNYS_SMTP_ENABLED', true);
define('PINNYS_SMTP_HOST', 'smtp.ejemplo.com');
define('PINNYS_SMTP_PORT', 587);
define('PINNYS_SMTP_ENCRYPTION', 'tls');
define('PINNYS_SMTP_AUTH', true);
define('PINNYS_SMTP_USERNAME', 'correo@ejemplo.com');
define('PINNYS_SMTP_PASSWORD', 'contraseña_de_aplicación');
define('PINNYS_SMTP_FROM_EMAIL', 'correo@ejemplo.com');
define('PINNYS_SMTP_FROM_NAME', 'Nombre del sitio');
```
 
> [!WARNING]
> No subas nunca credenciales reales a un repositorio. Los valores de arriba son solo de ejemplo.
 
### 3.10 bbPress
 
*Carpeta: `bbpress` · Versión 2.6.20 · Web: <https://bbpress.org>*
 
**Qué hace.** Software de foros creado por colaboradores de WordPress. Añade un foro de discusión integrado en el sitio, sencillo de usar y pensado para crecer con la comunidad.
 
**Notas.** WP Armour protege automáticamente los formularios de bbPress contra el spam.
 
### 3.11 Code Snippets
 
*Carpeta: `code-snippets` · Versión 4.1.0 · Web: <https://codesnippets.pro>*
 
**Qué hace.** Permite añadir código PHP y contenido HTML reutilizable desde un panel propio, sin tocar el archivo `functions.php` del tema. Los fragmentos quedan separados de los archivos del tema.
 
**Funciones de la versión gratuita**
 
- Fragmentos PHP con elección de dónde se ejecutan: en todo el sitio, solo administración o solo parte pública; fragmentos de ejecución única.
- Fragmentos de contenido HTML que se insertan con shortcodes.
- Editor integrado con resaltado de sintaxis y comprobación de código.
- Gestión con nombres, descripciones, etiquetas, filtros, acciones en lote, vista de tabla o tarjetas, vista previa y bloqueo de fragmentos importantes.
- Estadísticas, importación y exportación, y exportación de fragmentos PHP como archivo.
- Navegación por Community Cloud (biblioteca de fragmentos compartidos).
- Modo seguro para diagnosticar fallos causados por fragmentos y soporte multisitio.
**Versión Pro (de pago).** Fragmentos CSS y JavaScript, agente de IA para generar código, revisiones, condiciones visuales de visualización y flujos con la nube.
 
> [!WARNING]
> Los fragmentos PHP ejecutan código real en el sitio. Conviene usar solo código de confianza, revisarlo antes de activarlo y tener una copia de seguridad actualizada.
 
### 3.12 Darkify
 
*Carpeta: `darkify` · Versión 2.2.0 · Web: <https://darkifywp.com>*
 
**Qué hace.** Añade modo oscuro y modo nocturno a la web pública y al panel de administración, con un interruptor para el visitante. Aplica reglas de estilo configurables sin modificar los archivos del tema.
 
**Funciones principales**
 
- Modo oscuro en la web, en el panel de administración y, por separado, en el editor de bloques (Gutenberg) y el editor clásico.
- Modo oscuro por defecto, detección del sistema operativo y programación por horario.
- Atajo de teclado (`Ctrl + Alt + D` por defecto, personalizable).
- Cinco diseños de interruptor flotante (16 en Pro), con elección de esquina, márgenes, tamaño, colores, iconos y efecto de atención.
- Interruptor dentro de los menús de navegación.
- Control de imágenes, vídeos, barras de desplazamiento, comportamiento móvil y activación por página o elemento.
- Importación y exportación de ajustes; compatible con Gutenberg, Elementor, WooCommerce y multisitio.
## 4. Cómo encajan entre sí y puntos de atención
 
1. **Dos extensiones de cookies.** Cookie Bar solo muestra un aviso con botón de aceptar. MaxtDesign Cookie Consent, además, controla Google Analytics y Ads mediante Consent Mode v2. Si ambas están activas, el visitante verá dos avisos. Conviene mantener solo una; si el sitio usa Google Analytics o Ads, MaxtDesign es la que realmente gobierna esas etiquetas.
2. **Seguridad por capas.** Loginizer protege el acceso, WP Armour filtra el spam en formularios, comentarios y registro, y User Role Editor controla qué puede hacer cada rol. Se complementan y no se solapan.
3. **Foro protegido.** bbPress cuenta con la protección anti-spam de WP Armour y con el bloqueo de intentos de acceso de Loginizer.
4. **Elementos flotantes.** Joinchat, Attendant y el interruptor de Darkify muestran elementos fijos en pantalla, y Cookie Bar o el aviso de MaxtDesign también ocupan espacio. Conviene comprobar que no se superponen, sobre todo en móvil; Darkify permite elegir la esquina de su interruptor.
5. **Privacidad y chatbot.** Attendant utiliza un proveedor de IA externo (Gemini u OpenAI) para responder. Es recomendable reflejarlo en la política de privacidad del sitio.
6. **Correo.** Con Pinny's Simple SMTP se recomienda usar una contraseña de aplicación y, si es posible, definir las credenciales en `wp-config.php` para que no se puedan modificar desde el panel.
7. **Código personalizado.** Los fragmentos activos en Code Snippets deben estar documentados (qué hacen y por qué), porque son código propio que no aparece en el tema.
8. **Versiones de pago.** Loginizer, WP Armour, User Role Editor, Code Snippets, Darkify y Joinchat tienen versión de pago; las funciones Pro descritas arriba no están disponibles en estos paquetes gratuitos.
## 5. Instalación y mantenimiento
 
**Instalación de una extensión desde su `.zip`**
 
1. Descomprime `EXTENSIONES.zip`: dentro hay un `.zip` por cada extensión.
2. En el panel de WordPress, ve a *Plugins → Añadir nuevo → Subir plugin*.
3. Selecciona el `.zip` de la extensión (no el archivo exterior) y pulsa *Instalar ahora*.
4. Pulsa *Activar* y configura la extensión según su ficha.
**Mantenimiento recomendado**
 
- Hacer una copia de seguridad completa antes de actualizar cualquier extensión.
- Actualizar desde el panel en cuanto haya nuevas versiones, sobre todo las de seguridad (Loginizer, WP Armour, User Role Editor).
- Tras cada actualización importante de WordPress, comprobar la web pública, el login, los formularios y el correo.
- Desactivar y eliminar las extensiones que dejen de usarse.
- Mantener este documento actualizado con las versiones instaladas y los ajustes aplicados en cada una.
 

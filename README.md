# Cellcom Remote Support

Sistema de escritorio remoto desarrollado íntegramente por **Cellcom Technology** para dar soporte técnico rápido y seguro. No depende de servidores de terceros ni de licencias externas.

[![Última versión](https://img.shields.io/github/v/release/Sabalero23/Cellcom-Remote-Support?label=versi%C3%B3n)](https://github.com/Sabalero23/Cellcom-Remote-Support/releases/latest)

---

## Descargas

Descargá la última versión desde **[Releases](https://github.com/Sabalero23/Cellcom-Remote-Support/releases/latest)**:

| Programa | Para quién | Archivo |
|---|---|---|
| **Agent** | PC del cliente (queda junto al reloj de Windows) | `CellcomAgent_Setup_vX.Y.Z.exe` |
| **Técnico** | PC del técnico | `CellcomTecnico_Setup_vX.Y.Z.exe` |
| **Técnico Android** | Celular o tablet del técnico | `CellcomTecnicoAndroid_vX.Y.Z.apk` |

---

## Funciones

### Control remoto
- Pantalla del cliente en vivo, con varios monitores.
- Mouse y teclado completos, incluidos Ctrl+Alt+Supr, la tecla Windows, Alt+Tab, AltGr y el teclado numérico.
- Sincronización de Bloq Mayús, Bloq Num y Bloq Despl.
- Ajuste a la ventana, tamaño real y pantalla completa.
- Portapapeles compartido.

### Comunicación
- **Llamada de voz** entre técnico y cliente, por el micrófono y el parlante de cada equipo. Se activa y se corta cuando se quiere, y el cliente puede silenciarse o cortar.
- Chat de texto.
- Escuchar el sonido de la PC del cliente.

### Archivos
- Enviar archivos al cliente y pedirle archivos.

### Privacidad y permisos
- **Pantalla oculta:** el cliente ve el cartel "El técnico está trabajando en su equipo" y su mouse y teclado quedan bloqueados, mientras el técnico sigue trabajando normalmente. Sirve para escribir contraseñas o entrar a nubes privadas. El cliente puede recuperar el control en cualquier momento con Ctrl+Alt+Supr.
- **UAC automático:** con autorización previa del cliente, los permisos de administrador se aprueban solos durante la sesión, sin que el cliente tenga que estar presente. Al terminar, Windows vuelve solo a su configuración normal.
- El Agent funciona con permisos de administrador, así que también se pueden controlar el Administrador de tareas, los instaladores y otras ventanas "como administrador".

### Mantenimiento
- **Actualizaciones automáticas:** las tres apps buscan versiones nuevas en esta página. El técnico puede además **actualizar el Agent del cliente a distancia**, desde la sesión.
- Contraseña de acceso configurable en cada PC cliente.

---

## Requisitos

| | |
|---|---|
| **Agent y Técnico (Windows)** | Windows 10 u 11 de 64 bits y [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/es-es/download/dotnet/8.0). Si falta, el instalador lo avisa. |
| **Pantalla oculta** | En la PC del cliente: Windows 10 versión 2004 o superior, o Windows 11. |
| **UAC automático** | Que el usuario de Windows del cliente sea administrador. |
| **Llamada de voz** | Micrófono y parlantes (o auriculares) en ambos equipos. En Windows, el micrófono tiene que estar habilitado para aplicaciones de escritorio (Configuración > Privacidad > Micrófono). |
| **Técnico Android** | Android 8.0 o superior. |
| **Conexión** | Internet en ambos equipos. |

---

## Uso rápido

### En la PC del cliente
1. Instalá `CellcomAgent_Setup_vX.Y.Z.exe`.
2. Aparece el ícono de Cellcom junto al reloj, con el **código de equipo**.
3. *(Opcional)* Clic derecho en el ícono:
   - **Configurar contraseña de acceso**.
   - **Permitir que el técnico apruebe permisos de administrador**: habilita el UAC automático.

### En la PC o el celular del técnico
1. Instalá el Técnico (Windows) o la app (Android).
2. Ingresá el código de equipo del cliente y conectate.
3. Usá la barra de herramientas: teclado, archivos, sonido, **Hablar**, **Ocultar pantalla**, **UAC automático**, etc.

---

## Licencia

| Situación | Funcionamiento |
|---|---|
| Primeros 30 días | Prueba completa, sin límites |
| Sin licencia | Cada sesión dura 5 minutos |
| Con licencia | Uso completo |

- Se licencia el **Técnico** (Windows o Android). El **Agent** del cliente es siempre gratuito.
- Para pedir una licencia, enviá el **código de equipo** que aparece en **Licencia**, en la ventana principal del Técnico.

---

## Actualizaciones

| Programa | Cómo se actualiza |
|---|---|
| **Agent** | Clic derecho en el ícono > *Buscar actualizaciones...*, o el técnico desde la sesión con **Actualizar Agent**. |
| **Técnico (Windows)** | Link *Buscar actualizaciones* en la ventana principal. |
| **Técnico Android** | *Versión… — Buscar actualizaciones* en la pantalla principal. La primera vez, Android pide permitir la instalación desde esta app. |

---

## Seguridad

- Toda la comunicación pasa por servidores propios de Cellcom Technology.
- El cliente autoriza cada sesión y puede cortarla cuando quiera.
- Las funciones sensibles (pantalla oculta, UAC automático, llamada) se ven siempre en el equipo del técnico y se desactivan solas al terminar la sesión.
- Los instaladores se verifican con SHA-256 antes de instalarse.

---

## Soporte

**Cellcom Technology** — Reconquista, Santa Fe, Argentina
🌐 [www.cellcomweb.com.ar](https://www.cellcomweb.com.ar)

© Cellcom Technology. Software propietario: este repositorio solo publica los instaladores.

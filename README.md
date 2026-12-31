<p align="center">
  <img src="website/assets/banner.jpg" alt="Frodo – The App Inspector" width="820">
</p>

<h1 align="center">Frodo – The App Inspector</h1>

<p align="center"><b>No es Frida. Es Frodo.</b><br><i>Pequeño, discreto y capaz de llegar al corazón de Mordor sin romper la puerta.</i></p>

<p align="center">
  Mira por dentro una app Android mientras corre —métodos y datos, red, pantalla, heap y memoria nativa— sin modificar ni re-firmar el APK. Y deja que una IA la inspeccione por MCP.
</p>

<p align="center">
  <img alt="Android con root" src="https://img.shields.io/badge/Android-con%20root-1E1B4B?style=flat-square">
  <img alt="MCP: 60 herramientas" src="https://img.shields.io/badge/MCP-60%20herramientas-4F46E5?style=flat-square">
  <a href="https://lordmacu.github.io/frodo-the-app-inspector/"><img alt="Documentación" src="https://img.shields.io/badge/docs-gu%C3%ADas%20y%20recetas-818CF8?style=flat-square"></a>
  <a href="https://lordmacu.github.io/frodo-the-app-inspector/llms-full.txt"><img alt="llms-full.txt" src="https://img.shields.io/badge/llms--full.txt-doc%20completa%20para%20agentes-F5B14C?style=flat-square"></a>
</p>

<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

**Frodo es una herramienta de análisis dinámico de apps Android.** Observa qué hace una app mientras corre (métodos, datos, red, pantalla, heap y memoria nativa) sin modificar ni re-firmar el APK, y no necesitas decompilarla ni conocer su código fuente. Con permiso explícito, también interviene: cambia valores, pone puntos de parada y aplica reglas de red.

Está pensada para desarrolladores que depuran su propia app en producción y para investigadores que documentan protocolos de red. Requiere un dispositivo o emulador **con root**.

**¿Por qué Frodo?** Porque a Mordor no se entra derribando la puerta. Una app en producción es una tierra cerrada: está compilada, muchas veces ofuscada, y cifra lo que habla. Hacía falta alguien pequeño que entrara sin romper nada, mirara desde dentro y volviera para contarlo. Eso es lo que hace el agente de este proyecto.

> **El Anillo pesa.** Root da mucho poder: úsalo solo en apps propias o que tengas permiso para analizar.

> **Sobre el nombre:** el proyecto se llamaba App Inspector. La app del teléfono, el servidor MCP (`app-inspector`), los comandos y las rutas conservan ese nombre, así que todo se instala y se usa igual que antes.

## Cómo funciona

```mermaid
flowchart LR
  subgraph pc["PC"]
    ia["Claude u otro agente IA"]
    term["Terminal"]
    cli["inspector-cli<br/>servidor MCP + CLI"]
  end
  subgraph tel["Teléfono con root"]
    svc["App del teléfono<br/>servicio y sesiones SQLite"]
    dmn["inspectord<br/>daemon root"]
    subgraph obj["App que inspeccionas"]
      ag["Frodo<br/>agente JVMTI (C++)"]
    end
  end
  ia -->|MCP| cli
  term -->|CLI| cli
  cli -->|adb| svc
  svc -->|lanza la app| dmn
  dmn -.->|carga el agente| ag
  ag -->|"traza, red, heap,<br/>memoria nativa"| svc
  classDef marca fill:#1E1B4B,stroke:#818CF8,color:#F4F5FB
  classDef senal fill:#F5B14C,stroke:#F5B14C,color:#1E1B4B
  class ia,term,cli,svc,dmn marca
  class ag senal
  style pc fill:none,stroke:#818CF8,stroke-dasharray:5 4
  style tel fill:none,stroke:#818CF8,stroke-dasharray:5 4
  style obj fill:none,stroke:#F5B14C,stroke-dasharray:5 4
```

El agente vive dentro de la app que inspeccionas y no toca el APK. El teléfono graba cada sesión; desde la PC, tú o una IA consultan e intervienen por adb.

### La Comunidad

Las mismas piezas, contadas como un viaje:

| Pieza | Quién es | Qué hace |
|---|---|---|
| Agente JVMTI (`libinspector.so`) | **Frodo** | Entra en la app y observa desde dentro de su proceso. |
| Daemon root `inspectord` | **Sam** | Lleva a Frodo hasta allí: lanza la app y carga el agente. |
| Claude u otro agente IA, por MCP | **Gandalf** | Hace las preguntas y elige el próximo paso, con 60 herramientas. |
| Root | **El Anillo** | Da el poder para hacer el viaje. Sin él, no se puede. |
| La app que inspeccionas | **Mordor** | El territorio cerrado que quieres entender. |
| `fixture/`, la app de prueba | **La Comarca** | El lugar seguro donde se prueba todo antes de salir. |

## Qué puedes hacer

| Capacidad | Qué te da |
|---|---|
| **Observar** | Traza de métodos con argumentos y retornos; red desde dentro de la app, sin proxy ni CA; pantalla y árbol de vistas; eventos de prefs, SQL, cripto e intents; heap y objetos vivos; qué recibe un objeto al construirse (captura de `Clase.<init>`); estado en vivo de campos, StateFlow/LiveData/Compose y memoria nativa.<br>*El Palantír: ver lo que pasa lejos, en el momento en que pasa.* |
| **Intervenir** | Con permiso por app: llamar métodos y construir objetos, breakpoints que fuerzan un retorno, reglas que falsean respuestas de red, tocar y escribir en la UI. `inspector_undo_all` deshace todo.<br>*«¡No puedes pasar!»: Gandalf en el puente, en versión breakpoint.* |
| **Rescatar código** | Volcar los dex que un packer descifra en memoria, aunque libere el buffer (`inspector_dex_dump`); volcar una clase viva por nombre (`inspector_class_dump`, con un listado legible que funciona en teléfono físico) y decompilar cualquier dex a smali resuelto (`inspector_decompile`, con baksmali dentro del APK: no hay que instalar nada).<br>*Reforjar Narsil: juntar los fragmentos hasta volver a tener la espada.* |
| **Nativo** | Leer y buscar en la memoria de cualquier `.so`, hooks nativos por patrón o dirección, breakpoints de hardware sin `ptrace` y TLS nativo (BoringSSL/Cronet) con `nativeTls` y `memcap`.<br>*Las minas de Moria: lo más profundo, donde pocos bajan.* |
| **Sesiones** | Todo queda grabado en SQLite: busca de dónde salió un valor (`inspector_find_value`), exporta a Postman o míralo en el panel web.<br>*El Libro Rojo: la crónica del viaje, para releerla cuando haga falta.* |
| **Con IA** | 60 herramientas MCP con ayuda integrada (`inspector_help`), recetas paso a paso y toda la documentación en un archivo ([`llms-full.txt`](https://lordmacu.github.io/frodo-the-app-inspector/llms-full.txt)).<br>*El consejo de Gandalf: alguien sabio que sugiere el próximo paso.* |
| **Seguro por defecto** | Las puertas por app vienen apagadas, cada intervención queda registrada, existe el modo `--read-only` y el APK nunca se toca.<br>*Las Puertas de Durin: cerradas hasta que alguien con permiso las abre.* |

## No es Frida: comparado con otras herramientas

El nombre es un guiño, no un parentesco: Frodo no es un fork ni un módulo de Frida.

| | Frodo | Frida / Objection | Xposed / LSPosed | Proxy MITM | jadx (estático) | Depurador de Android Studio |
|---|---|---|---|---|---|---|
| ¿Necesita root? | ✅ Sí | ⚠️ frida-server sí; el gadget no, pero reempaqueta | ✅ Sí | ❌ No (la CA en Android 7+ suele exigir root o modificar la app) | ❌ No | ⚠️ No, si la app es depurable |
| ¿Modifica el APK? | ❌ No | ⚠️ Solo con el gadget | ❌ No | ⚠️ A veces, para confiar en la CA | ❌ No | ❌ No |
| ¿Hay que escribir scripts? | ❌ No | ⚠️ Scripts JS (Objection trae comandos listos) | ⚠️ Un módulo en Java | ❌ No | ❌ No | ❌ No |
| HTTPS sin CA ni pinning | ✅ Claro de la capa TLS de Java (Conscrypt), antes de cifrar | ⚠️ Posible con scripts | ⚠️ Posible con un módulo | ⚠️ Requiere su CA; el pinning lo impide | ❌ | ⚠️ No es su función |
| Heap y objetos vivos | ✅ | ⚠️ Posible con scripts | ⚠️ Solo lo que enganche el módulo | ❌ | ❌ | ✅ En apps depurables |
| ¿Manejado por IA (MCP)? | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Plataformas | Solo Android | Android, iOS y escritorio | Solo Android | Cualquiera que use proxy | Archivos Android/Java | Android |

✅ = sí, ❌ = no: responden a la pregunta de la fila, no son una valoración. Son herramientas complementarias, no excluyentes. Detalle, límites y cuándo usar cada una: [página completa](https://lordmacu.github.io/frodo-the-app-inspector/que-es/) y [documentación](https://lordmacu.github.io/frodo-the-app-inspector/).

## Piezas

- **Agente C++ JVMTI** (`libinspector.so`): se carga en la app objetivo al arrancar (vía `wrap.<pkg>`, o late-attach en teléfonos físicos con Magisk — el agente se adjunta al proceso ya vivo, sin reiniciar la app) y expone un socket abstracto `@inspector.<pid>`.
- **Daemon root `inspectord`**: no es un binario aparte, es la clase `InspectorDaemon` ejecutada con `app_process` desde el APK. Lanza/detiene apps con el agente, mantiene el `wrap` y atiende `launch`, `stop` y `agents`.
- **App Inspector** (Android, Kotlin/Compose): pantalla *Apps* (qué apps inspeccionar y sus permisos), **burbuja** flotante con panel (Traza, Red, Eventos, Pantallas, Interfaz, Filtros, Memoria, Intervenir) y **servicio de accesibilidad** que detecta la app en primer plano y sirve el socket de consultas `@inspector.app`. Guarda las sesiones en SQLite.
- **CLI y servidor MCP en la PC**: `tools/ctl.ps1` (CLI que corre `InspectorCtl` como root en el dispositivo) y `tools/inspector-cli/` (CLI de Node y servidor MCP `app-inspector` para que Claude inspeccione y maneje apps).

## Mapa de módulos

| Ruta | Qué es |
|---|---|
| `app/` | La app Inspector (UI, burbuja, servicio de accesibilidad, almacenamiento SQLite, servidor de consultas) y el daemon Kotlin `inspectord` + `InspectorCtl`. |
| `agent/` | El agente C++ JVMTI (`src/`, `include/`, `test/`, `third_party/`; `CMakeLists.txt`). |
| `fixture/` | App de prueba sobre la que corren los e2e. |
| `magisk/` | Módulo Magisk para teléfonos físicos (se arma con `tools/build-magisk-module.ps1`). |
| `tools/` | Scripts PowerShell: `ctl.ps1`, `device.ps1`, `start-daemon.ps1`, `inspector.ps1`, `e2e-*.ps1`, `demo-*.ps1`, benchmarks, etc. |
| `tools/inspector-cli/` | CLI `inspector` y servidor MCP (Node): `bin/inspector.js`, `bin/mcp.js`, `lib/`, `test/`. |
| `docs/` | Stub: la documentación vive en https://lordmacu.github.io/frodo-the-app-inspector/ (índice abajo). |

## Compilar

```
./gradlew :app:assembleDebug :fixture:assembleRelease
```

El proyecto Gradle (`AppInspector`) incluye los módulos `:app` y `:fixture`. El agente C++ viaja dentro del APK. Las pruebas del CLI de Node: `npm test` dentro de `tools/inspector-cli/` (Node >= 21).

## Desplegar y usar

No se repite aquí; sigue estos documentos:

- Desplegar en un teléfono físico y depurarlo: [`guias/telefono-fisico.md`](https://lordmacu.github.io/frodo-the-app-inspector/guias/telefono-fisico/).
- Usar la burbuja y la pantalla Apps en el dispositivo: [`guias/en-el-telefono.md`](https://lordmacu.github.io/frodo-the-app-inspector/guias/en-el-telefono/).
- Usar el CLI desde la PC: [`cli/index.md`](https://lordmacu.github.io/frodo-the-app-inspector/cli/).
- Capturar TLS nativo (BoringSSL/Cronet) que los ganchos Java no ven: [`recetas/captura-tls-nativo.md`](https://lordmacu.github.io/frodo-the-app-inspector/recetas/captura-tls-nativo/).
- Enganchar cualquier función nativa de un `.so` por patrón de bytes o dirección y volcar registros + memoria: [`mcp/hooks-nativos.md`](https://lordmacu.github.io/frodo-the-app-inspector/mcp/hooks-nativos/).
- Instalar el MCP en Claude (Code/Desktop): [`website/instalar-mcp.md`](website/instalar-mcp.md).
- Usarlo desde Claude (MCP): [`mcp/index.md`](https://lordmacu.github.io/frodo-the-app-inspector/mcp/) y `tools/inspector-cli/README.md`.

En resumen: instala el APK, activa el permiso de superposición y el servicio de accesibilidad «App Inspector», levanta el daemon (`tools\start-daemon.ps1`), habilita la app en *Apps* y lánzala con inspector.

## Datos: esquema SQLite unificado v9

Cada app tiene su propia base SQLite en el almacenamiento privado del Inspector (`databases/<paquete>.db`), con las sesiones, eventos, red, pantallas, memoria, capturas y registro de intervención. El esquema actual es la **versión 9** (`SessionStore.SCHEMA_VERSION`): incluye las tablas de análisis (v7) y las de intervención. Al cerrar una sesión puede exportarse un archivo `.inspector` a `Documents/AppInspector/<paquete>/`.

## Índice de documentación

| Documento | Qué contiene |
|---|---|
| [`recetas/`](https://lordmacu.github.io/frodo-the-app-inspector/recetas/) | Recetas paso a paso: red, dex de memoria, decompilar a smali, clases ofuscadas, cripto, anti-tamper y más. |
| [`recetas/decompilar-dex`](https://lordmacu.github.io/frodo-the-app-inspector/recetas/decompilar-dex/) | De un `.dex` a smali/Java legible con `inspector_decompile`. |
| [`recetas/volcar-clase`](https://lordmacu.github.io/frodo-the-app-inspector/recetas/volcar-clase/) | Volcar una clase viva por nombre: dex (emulador) o listado legible (teléfono físico). |
| [`llms-full.txt`](https://lordmacu.github.io/frodo-the-app-inspector/llms-full.txt) | Toda la documentación en un solo archivo, para que un agente la lea de una (índice: [`llms.txt`](https://lordmacu.github.io/frodo-the-app-inspector/llms.txt)). |
| [`cli/index.md`](https://lordmacu.github.io/frodo-the-app-inspector/cli/) | Referencia completa de todos los comandos y flags de `ctl`. |
| [`guias/en-el-telefono.md`](https://lordmacu.github.io/frodo-the-app-inspector/guias/en-el-telefono/) | Guía de la burbuja, sus pestañas y los interruptores por app. |
| [`website/instalar-mcp.md`](website/instalar-mcp.md) | Cómo instalar el MCP en Claude Code/Desktop y verificarlo. |
| [`mcp/index.md`](https://lordmacu.github.io/frodo-the-app-inspector/mcp/) | Guía del servidor MCP `app-inspector` para agentes. |
| [`recetas/captura-tls-nativo.md`](https://lordmacu.github.io/frodo-the-app-inspector/recetas/captura-tls-nativo/) | Capturar TLS nativo (BoringSSL/Cronet) con el flag `--native-tls`. |
| [`mcp/traza-y-estado.md`](https://lordmacu.github.io/frodo-the-app-inspector/mcp/traza-y-estado/) | Estado en vivo: vigilar campos, contenedores y memoria nativa; valor actual, historial y búsqueda (`state`, `inspector_state`). |
| [`guias/red-nativa.md`](https://lordmacu.github.io/frodo-the-app-inspector/guias/red-nativa/) | Capturar el claro de un cliente nativo que cifra en su propia `.so` (`--memcap`). |
| [`mcp/traza-y-estado.md`](https://lordmacu.github.io/frodo-the-app-inspector/mcp/traza-y-estado/) | Por qué la traza excluye el hilo principal (UI) por defecto y cómo encenderlo (`--main`). |
| [`mcp/memoria-nativa.md`](https://lordmacu.github.io/frodo-the-app-inspector/mcp/memoria-nativa/) | Leer memoria de un `.so` (`modules`, `native-read`). |
| [`mcp/hooks-nativos.md`](https://lordmacu.github.io/frodo-the-app-inspector/mcp/hooks-nativos/) | Enganchar funciones nativas por patrón/dirección y volcar registros + memoria (`native-hook`). |
| [`guias/telefono-fisico.md`](https://lordmacu.github.io/frodo-the-app-inspector/guias/telefono-fisico/) | Runbook para desplegar en un teléfono físico (Redmi, Magisk) y sus trampas. |
| [`guias/protocolo.md`](https://lordmacu.github.io/frodo-the-app-inspector/guias/protocolo/) | Protocolo binario agente ↔ Inspector (v3). |
| [`tools/inspector-cli/README.md`](tools/inspector-cli/README.md) | CLI de Node y servidor MCP: instalación, opciones, tests. |

---

<p align="center"><sub>Homenaje de fans a la obra de J. R. R. Tolkien. Proyecto sin relación con Tolkien Estate, Middle-earth Enterprises ni Frida.</sub></p>

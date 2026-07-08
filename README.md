# Sistema IoT de Monitoreo Ambiental con Actuación Real

Proyecto para la Evaluación Sumativa 3 — DCSH01 (Desarrollo de Software para Hardware).

## 1. Explicación del sistema

El sistema mide temperatura y humedad de un ambiente con un sensor **DHT11**
conectado a un **ESP32 (Nodo A)**. Ese dato viaja por **ESP-NOW** hasta un
segundo **ESP32 (Nodo B)**, que cumple el rol de *gateway* y *actuador*:

- Enciende el **LED RGB integrado** del ESP32-S3 en distintos colores según
  el estado del ambiente (azul=conectando, verde=normal, amarillo=advertencia,
  rojo=crítico).
- Envía cada lectura por **HTTP** a un backend en **Flask**.
- El backend guarda cada evento en **Supabase** con fecha y hora exacta, y
  muestra el estado del sistema en un **monitor estilo terminal**.
- Desde un **panel de control en Flask** (o un script Python equivalente) se
  puede **forzar manualmente** el color del LED, sin importar lo que
  diga el sensor — esto cumple el requisito de "activación desde
  Python/Flask".

```
┌────────────┐   ESP-NOW    ┌──────────────┐   HTTP (POST/GET)   ┌─────────────┐
│  NODO A    │ ───────────► │   NODO B     │ ───────────────────►│   FLASK     │
│  (sensor)  │  temp/hum    │ (gateway +   │   datos / comandos   │  BACKEND    │
│  DHT11     │              │  LED RGB)    │◄─────────────────────│             │
└────────────┘              └──────────────┘                      └──────┬──────┘
                                                                          │
                                                                          ▼
                                                                  ┌───────────────┐
                                                                  │   SUPABASE    │
                                                                  │ (tabla eventos)│
                                                                  └───────────────┘
                                                                          ▲
                                                                          │
                                                          navegador ──────┘
                                                     (monitor terminal / panel control)
```

## 2. Justificación del rol de cada tarjeta

El grupo tiene **2 integrantes y 2 placas distintas** (ESP32 DevKit1 y
ESP32-S3), por lo que cada placa tiene un rol único y claramente separado:

| Placa | Responsable | Rol |
|-------|-------------|-----|
| **ESP32 DevKit1** → Nodo A | Integrante 1 | **Sensado**: lee temperatura y humedad con el DHT11 y transmite por ESP-NOW. No toma decisiones ni actúa. |
| **ESP32-S3** → Nodo B | Integrante 2 | **Gateway + Actuación**: recibe los datos, decide y enciende el LED correspondiente, y es el único punto de contacto entre el hardware y la nube (WiFi/HTTP hacia Flask). |

Esta separación evita que una sola placa concentre todas las funciones y
refleja una arquitectura real de sistemas IoT: nodos sensores de bajo consumo
que no dependen de WiFi, y un nodo gateway que sí mantiene conexión a
Internet.

## 3. Protocolos utilizados

- **ESP-NOW**: comunicación directa Nodo A → Nodo B (rápida, sin necesidad de
  router entre las dos placas).
- **HTTP**: comunicación Nodo B ↔ Backend Flask (envío de datos y consulta de
  comandos manuales).

## 4. Actuación real

> ⚠️ **Importante — decisión de diseño y su riesgo:** la pauta pide "al
> menos 3 LEDs representando diferentes estados". Este proyecto usa el
> **único LED RGB integrado** del ESP32-S3 para representar **4 estados**
> (más de lo mínimo pedido) mediante colores distintos, en vez de 3 LEDs
> físicos separados. Es una decisión válida en términos de electrónica
> (un LED RGB son en realidad 3 LEDs — rojo, verde y azul — dentro de un
> mismo encapsulado, controlados de forma independiente), pero un docente
> estricto con la letra literal de "3 LEDs" podría no darla por cumplida.
> **Recomendación:** muestren esto explícitamente en su README y en la
> presentación (por ejemplo, aclarando que es un LED RGB = 3 diodos en un
> paquete), y si quieren eliminar el riesgo por completo, agreguen 1-2 LEDs
> discretos adicionales en cualquier GPIO libre del ESP32-S3 (ej. GPIO4,
> GPIO5) — es un cambio menor de hardware y una línea de código.

El LED RGB integrado del Nodo B representa el estado del sistema con 4
colores:

- 🔵 Azul: iniciando / sin datos aún del sensor
- 🟢 Verde: temperatura normal (< 25 °C)
- 🟡 Amarillo: advertencia (25 °C – 30 °C)
- 🔴 Rojo: crítico (≥ 30 °C)

El estado puede definirse **automáticamente** (según el sensor) o
**manualmente** desde el panel de control en Flask.

> **Nota sobre el sensor DHT11:** entrega lecturas en números enteros (sin
> decimales) y tiene menor precisión que el DHT22 (±2°C en temperatura,
> ±5% en humedad, rango 0-50°C). Los umbrales definidos (25°C y 30°C) están
> dentro de su rango de medición, así que no es necesario ajustarlos.

## 5. Estructura del repositorio

```
/nodo_A_sensor/nodo_A_sensor.ino     -> código del ESP32 sensor
/nodo_B_gateway/nodo_B_gateway.ino   -> código del ESP32 gateway/actuador
/backend/app.py                      -> backend Flask + Supabase
/backend/requirements.txt            -> dependencias Python
/backend/supabase_schema.sql         -> script para crear la tabla en Supabase
/backend/templates/monitor.html      -> monitor estilo terminal
/backend/templates/control.html      -> panel de control manual
/backend/static/style.css            -> estilos (solo selectores por id)
/backend/control_manual.py           -> script Python de ejemplo (activación manual sin navegador)
/capturas/                           -> capturas de pantalla / video del funcionamiento
```

## 6. Instrucciones para ejecutar el proyecto

### 6.1 Backend (Flask + Supabase)

1. Crear un proyecto en [Supabase](https://supabase.com) y ejecutar el script
   `backend/supabase_schema.sql` en el SQL Editor.
2. Definir variables de entorno con las credenciales de Supabase:
   ```bash
   export SUPABASE_URL="https://TU_PROYECTO.supabase.co"
   export SUPABASE_KEY="TU_CLAVE"
   ```
3. Instalar dependencias y ejecutar el servidor:
   ```bash
   cd backend
   pip install -r requirements.txt
   python app.py
   ```
4. Abrir el monitor en `http://IP_DEL_SERVIDOR:5000/monitor` y el panel de
   control en `http://IP_DEL_SERVIDOR:5000/control`.

### 6.2 Nodo B (gateway/actuador) — ESP32-S3

1. En Arduino IDE, instala el paquete de placas **esp32 by Espressif** (v2.0.9
   o superior) desde el Gestor de Tarjetas.
2. Selecciona la placa **"ESP32S3 Dev Module"** en Herramientas > Placa.
3. En Herramientas, activa **"USB CDC On Boot: Enabled"** (necesario para ver
   el Monitor Serial desde el arranque en placas ESP32-S3).
4. Abrir `nodo_B_gateway/nodo_B_gateway.ino`.
5. Completar `WIFI_SSID`, `WIFI_PASSWORD` y la IP del backend en `URL_DATA` /
   `URL_COMANDO`.
6. Configura tu router WiFi en **canal manual** (no automático) y anota ese
   número de canal.
7. Instala la librería **Adafruit NeoPixel** desde el Gestor de Librerías de
   Arduino IDE (Sketch > Include Library > Manage Libraries...).
8. Subir el código al ESP32-S3 y anotar, desde el Monitor Serial:
   - la **MAC** de esta placa (se necesita para el Nodo A), y
   - el **canal WiFi** en el que quedó conectada (debe coincidir con
     `CANAL_WIFI` que pondrás en el Nodo A).
9. Verifica el pin del LED RGB integrado de tu placa exacta (la mayoría usa
   **GPIO48**, algunas variantes **GPIO38**) y ajusta la constante `PIN_RGB`
   si es necesario. No requiere cableado adicional: es un componente
   soldado en la placa.

### 6.3 Nodo A (sensor) — ESP32 DevKit1

1. Selecciona la placa **"ESP32 Dev Module"** en Herramientas > Placa.
2. Abrir `nodo_A_sensor/nodo_A_sensor.ino`.
3. Reemplazar `direccionNodoB[]` con la MAC obtenida del Nodo B.
4. Ajustar `CANAL_WIFI` para que coincida exactamente con el canal que
   imprimió el Nodo B (ver paso anterior). Si no coinciden, el ESP-NOW
   fallará de forma intermitente.
5. Conectar el sensor DHT11 al pin definido (`DHTPIN`, GPIO4).
6. Subir el código al ESP32 DevKit1.

Con ambas placas encendidas y el backend corriendo, el Nodo A debería
empezar a transmitir datos cada 5 segundos, el Nodo B a encender el LED
correspondiente y a reportarlos por HTTP, y el monitor en `/monitor` a
mostrarlos en tiempo real.

## 7. Notas

- **No se utiliza JavaScript en ninguna parte del frontend.** El monitor se
  renderiza completamente en el servidor con Jinja (plantillas de Flask) y
  se actualiza solo mediante `<meta http-equiv="refresh" content="2">`. El
  panel de control usa formularios HTML (`<form method="post">`) que Flask
  procesa del lado del servidor; no hay `fetch`, `onclick` ni ningún script
  embebido.
- El CSS usa exclusivamente selectores por `id` (y descendientes de un id),
  sin una sola clase.
- Todo el backend está escrito en Python (Flask); no se usa otro lenguaje de
  servidor.
- La base de datos usada es Supabase (relacional, PostgreSQL).

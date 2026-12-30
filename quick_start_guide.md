# 🚀 Guía de Inicio Rápido — Sistema de Alarma Modular (v2.1.7)

Manual práctico de puesta en marcha, vinculación inalámbrica, configuración inicial desde la App **Alarmable** y uso cotidiano del teclado.

---

## 1. Primera Puesta en Marcha y Credenciales de Fábrica

1. **Orden de encendido recomendado:**
   * Enciende primero la **Central** (alimentador 5 V + batería de respaldo 18650).
   * Enciende el **Teclado** (mostrará `NO EMPAREJADO / Pulse PAIR 3 seg`).
   * Mantén los **Sensores** sin pila (o en reposo) hasta que vayas a vincularlos uno a uno.
2. **Credenciales iniciales:**
   * **Usuario inicial:** `Admin` (Slot `#0`, rol *Administrador*).
   * **PIN de fábrica:** **`1234`** *(cámbialo en cuanto conectes la App móvil por primera vez)*.

---

## 2. Vinculación Inalámbrica de Dispositivos (Sin Cables)

Todos los dispositivos se emparejan mediante intercambio cifrado **ECDH** abriendo una ventana de aprendizaje de **20 segundos** en la Central:

### A) Vincular (o sustituir) el Teclado Principal
1. En la **Central**, mantén pulsado el botón físico (`GPIO 32`) durante **3 segundos** hasta que el LED azul parpadee rápido.
2. En el **Teclado**, mantén pulsado el botón trasero/oculto **`PAIR` (`GPIO 20`) durante 3 segundos**:
   * Si el teclado era nuevo (`NO EMPAREJADO`), pasará directamente a `EMPAREJANDO...`.
   * Si el teclado ya estaba vinculado antes, mostrará `RE-EMPAREJAR? / *=No #=Si`; pulsa **`#`** para confirmar.
3. En menos de 2 segundos el teclado se enlazará, mostrará **`DESARMADO`** y el LED de la Central dejará de parpadear.
   > **Nota:** Si algún día sustituyes el teclado por otro nuevo, basta con repetir estos 2 pasos; la Central reemplaza automáticamente al teclado anterior.

### B) Vincular los Sensores (hasta 10)
1. En la **Central**, mantén pulsado el botón físico (`GPIO 32`) durante **3 segundos** (LED parpadeando rápido).
2. Inserta la pila 18650 en el **Sensor** (o abre/cierra su pulsador de *tamper* interno).
3. El sensor se vinculará en el primer slot libre (`#0` a `#9`) y el LED de la Central volverá a su estado fijo.
4. Repite el proceso para cada sensor adicional.

---

## 3. Configuración Inicial desde la App Android (`Alarmable`)

### Paso 1: Conectar por Bluetooth (BLE)
1. Activa el Bluetooth en la Central mediante cualquiera de estas dos vías:
   * **Desde la Central:** Pulsa brevemente (`< 1 s`) el botón físico `GPIO 32` (el LED azul quedará encendido fijo).
   * **Desde el Teclado:** Mantén pulsada la tecla **`D` durante 2 segundos**, introduce tu PIN (`1234`) y lee en el LCD el **PIN dinámico de 6 dígitos** (`BLUETOOTH ON / PIN: XXXXXX`).
2. Abre la App **Alarmable** en tu móvil y pulsa **Conectar**.
3. Si es la primera vez que conectas ese teléfono, Android te pedirá el **Passkey de 6 dígitos** que parpadea en el LCD del teclado (o en el monitor serie de la Central).
4. Introduce tu **PIN de Administrador de 4 dígitos** (`1234`) para entrar. Al conectar, la App sincroniza automáticamente la fecha y hora de la Central.

### Paso 2: Ajustes Mínimos Recomendados (Pestaña *Instalación*)
1. **Parámetros Generales:**
   * Revisa los **retardos de entrada** (defecto `15 s`) y **salida** (defecto `45 s`).
   * Si estás haciendo pruebas en casa y no quieres que suene la sirena exterior, activa temporalmente **`Silenciar sirena física (Modo Pruebas)`**.
   * Activa **`Aviso acústico puerta (Chime)`** si quieres que el teclado emita un doble pitido suave al abrir puertas estando desarmada.
2. **Zonas (`0` a `9`):**
   * Pon nombre a las zonas que vayas a usar (ej. `Z0: Entrada`, `Z1: Salón`, `Z2: Dormitorios`).
   * Marca **`Proteger en Modo Noche (Tecla B)`** en las zonas perimetrales o de planta baja que quieras vigilar mientras duermes.
3. **Sensores (`#0` a `#9`):**
   * Abre cada sensor vinculado, asígnale un **nombre claro** (máx. 12 letras, ej. `Puerta Calle`), su **Zona (`0..9`)** y su **Tipo**:
     * *Instantáneo:* Dispara al instante si la zona está armada (ideal para ventanas y PIR interiores).
     * *Retardado:* Inicia la cuenta atrás de entrada al abrirse (obligatorio para la puerta por donde entras a desarmar).
     * *Silencioso (Inst./Ret.):* Manda alerta crítica a Telegram/App sin encender la sirena.

### Paso 3: Cambiar el PIN de Administrador (Pestaña *Usuarios*)
1. Pulsa sobre **`#0 · Admin`**, toca **`Cambiar PIN`**, escribe tu nuevo código personal de 4 dígitos y pulsa **`Aplicar`**.
2. Pulsa el botón inferior **`Guardar`** (te pedirá el PIN actual `1234` una última vez para autorizar el cambio).

### Paso 4: *(Opcional)* Alertas Remotas por Wi-Fi y Telegram
1. En **Parámetros Generales**, pulsa **`Notificaciones Wi-Fi / Telegram`**.
2. Introduce el nombre de tu red Wi-Fi (2,4 GHz), contraseña, **Bot Token** y **Chat ID** de Telegram (y opcionalmente tu URL de *Healthchecks.io* para supervisión de latido cada 25 min).
3. Marca **`Enviar mensaje de prueba al guardar`** y pulsa **`Guardar`**.

---

## 4. Chuleta de Uso Diario en el Teclado

| Acción que deseas hacer | Qué pulsar en el Teclado | Qué ocurre |
| :--- | :--- | :--- |
| **Armar tus zonas** (en `DESARMADO`) | Teclea tu **PIN (4 dígitos)** | Inicia cuenta atrás de salida (`SALIENDO`) de tus zonas asignadas. |
| **Desarmar** (en `ARMADO`, retardos o alarma) | Teclea tu **PIN (4 dígitos)** | Apaga sirena y desarma tus zonas asignadas (`DESARMADO`). |
| **Armado Total rápido** (sin PIN) | Mantén **`A` durante 2 segundos** | Arma inmediatamente todas las zonas que tengan sensores activos. |
| **Armado Noche silencioso** (sin PIN) | Mantén **`B` durante 2 segundos** | Arma solo las zonas marcadas como *Modo Noche* sin emitir pitidos de salida. |
| **Armar zonas concretas** | Mantén **`C` 2 s** → pulsa **`1`** → elige zonas (`0..9`) → **`#`** + **PIN** | Arma únicamente las zonas que hayas marcado en pantalla. |
| **Anular sensores (Bypass)** | Mantén **`C` 2 s** → pulsa **`2`** → elige sensores (`0..9`) → **`#`** + **PIN** | Excluye temporalmente los sensores elegidos hasta el próximo desarmado. |
| **Bypass rápido ante ventana abierta** | Si al armar sale `ABR:<Sensor>`, pulsa **`#`** antes de 6 s | Anula automáticamente ese sensor abierto y completa el armado. |
| **Encender / apagar Bluetooth** | Mantén **`D` 2 s** + **PIN** | Activa el BLE durante 3 min (mostrando el Passkey de 6 dígitos) o lo apaga. |
| **Borrar dígitos a medias / Salir de menú** | Pulsa **`*`** | Cancela la entrada de PIN actual o cierra el submenú sin cambios. |

---

## 5. Significado de los Avisos en la Esquina Superior Derecha del LCD

Cuando el teclado está en **`DESARMADO`** o **`SALIENDO`**, la esquina superior derecha rota cada `1,2 s` mostrando códigos de 2 letras si hay alguna incidencia activa:

| Código | Significado | Cómo se resuelve |
| :--- | :--- | :--- |
| **`S0`..`S9`** | Sensor abierto ahora mismo (ej. puerta o ventana abierta). | Cierra la puerta/ventana o hazle *Bypass* si quieres armar. |
| **`T0`..`T9`** | Tapa antisabotaje (*Tamper*) abierta en ese sensor. | Cierra correctamente la carcasa del sensor indicado. |
| **`F0`..`F9`** | Sensor sin comunicación (*Offline*, > 1 h sin latido). | Revisa la pila 18650 del sensor o acércalo a la Central. |
| **`TT`** | Tapa antisabotaje (*Tamper*) abierta en el **Teclado**. | Encaja bien la tapa del teclado (bloquea el armado mientras esté abierto). |
| **`TC`** | Tapa antisabotaje (*Tamper*) abierta en la **Central**. | Encaja bien la tapa de la Central (bloquea el armado mientras esté abierto). |
| **`AC`** | Corte de corriente eléctrica de 230 V en la Central. | La Central sigue funcionando con su batería 18650 UPS; revisa el enchufe/automático. |
| **`BC`** | Batería de respaldo baja (`<= 15%`) en la **Central**. | Restablece la alimentación de 5 V para recargar la celda 18650. |
| **`BT`** | Batería baja (`<= 15%`) en el **Teclado**. | Recarga o sustituye las baterías 18650 del teclado. |

# 🏠 Guía de Inicio Rápido — Tu Sistema de Alarma

¡Bienvenido a tu sistema de alarma! Esta guía te acompañará paso a paso para ponerlo en marcha por primera vez, conectar tus dispositivos y controlar la seguridad de tu casa de forma sencilla desde el teclado y desde tu teléfono móvil.

---

## 1. ¿Cómo funciona tu alarma? Los 3 pilares del sistema

Antes de tocar ningún botón, conviene entender cómo está organizado el equipo. Tu alarma es un **sistema modular totalmente inalámbrico** dividido en **tres grupos de componentes** que trabajan en equipo sin necesidad de tirar cables por las paredes:

1. **La Central (el cerebro del sistema):** Es la unidad principal que coordina toda la seguridad, decide cuándo hacer sonar la sirena, guarda el registro de todo lo que ocurre y se comunica tanto con tu teléfono móvil por Bluetooth como con Internet (si quieres recibir avisos en Telegram).
2. **El Teclado (tu panel de control diario):** Es la consola con pantalla y botones que colocarás cerca de la puerta de entrada. Desde aquí podrás activar o desactivar la alarma al entrar y salir de casa, ver de un vistazo si te has dejado alguna ventana abierta y consultar el estado del sistema.
3. **Los Sensores (los ojos y oídos de tu casa):** Son los pequeños detectores de apertura (para puertas y ventanas) o de movimiento que vigilan cada estancia. Funcionan con batería y avisan al instante a la Central si detectan cualquier intrusión o manipulación.

### ¿Por qué hay que "vincularlos" al principio?
Al comunicarse por radio sin cables, la Central necesita saber exactamente qué teclado y qué sensores son los tuyos para hacerles caso únicamente a ellos e ignorar cualquier otra señal externa. Este proceso se llama **vinculación (o emparejamiento)** y crea un enlace privado y cifrado entre cada dispositivo y la Central. Solo tendrás que hacerlo una vez durante la puesta en marcha, tal y como te explicamos un poco más abajo.

---

## 2. Antes de empezar: Primer encendido y clave inicial

* **Enciende primero la Central:** Conéctala a la corriente con su alimentador y asegúrate de que su batería de respaldo esté puesta para que siga protegiéndote aunque se vaya la luz.
* **Tu clave de fábrica:** El sistema viene configurado de serie con un usuario Administrador y el código **PIN `1234`**. Por tu seguridad, te recomendamos cambiarlo por uno personal nada más configurar la App en tu móvil.

---

## 3. Conectar el Teclado y los Sensores (Vinculación sin cables)

Para que la Central reconozca tus dispositivos de forma segura, solo tienes que seguir estos sencillos pasos:

### 🔗 Paso 1: Vincular el Teclado
1. En la **Central**, mantén pulsado el botón lateral durante **3 segundos** hasta que veas que la luz azul parpadea rápido (eso indica que está lista para conocer dispositivos nuevos).
2. En el **Teclado**, mantén pulsado el botón trasero **`PAIR`** durante **3 segundos**:
   * Si es la primera vez que lo enciendes, empezará a buscar la Central automáticamente.
   * Si ya estuvo conectado antes, te preguntará en pantalla si quieres volver a emparejarlo; pulsa la tecla **`#`** para confirmar.
3. ¡Listo! En un par de segundos la pantalla pondrá **`DESARMADO`** y la luz de la Central dejará de parpadear.
   > *Consejo:* Si en el futuro cambias el teclado por uno nuevo, repite estos mismos pasos; el nuevo sustituirá al anterior automáticamente.

### 🔗 Paso 2: Vincular tus Sensores (puertas, ventanas, movimiento)
1. En la **Central**, vuelve a mantener pulsado el botón lateral **3 segundos** (luz azul parpadeando).
2. Ponle la pila al **Sensor** (o abre y cierra su tapa).
3. Verás que la luz de la Central se queda fija: el sensor ya está guardado y vinculado.
4. Repite lo mismo con cada sensor que quieras añadir (puedes instalar hasta 10).

---

## 4. Configurar la alarma desde tu móvil (App *Alarma BLE*)

### 📱 Conectar por primera vez
1. **Enciende el Bluetooth de la Central:** Puedes hacerlo dando un **toque corto** al botón lateral de la Central, o manteniendo pulsada la tecla **`D` durante 2 segundos** en el teclado e introduciendo tu PIN (`1234`).
2. Abre la App **Alarma BLE** en tu teléfono y pulsa **Conectar**.
3. **Código de emparejamiento (solo la primera vez):** Tu móvil te pedirá una clave de 6 números. Mira la pantalla del teclado: ahí te aparecerá ese código durante unos segundos (`PIN: XXXXXX`). Escríbelo en el móvil.
4. Por último, introduce tu **PIN de Administrador (`1234`)** para entrar. Al conectarte, la App pondrá en hora la Central automáticamente.

### ⚙️ Ajustes recomendados nada más entrar
En la pestaña **Instalación** podrás dejarlo todo a tu gusto:
* **Tiempos y sonidos (*Parámetros Generales*):**
  * **Tiempo de salida (`45 s`):** Los segundos que tienes para salir de casa y cerrar la puerta tras activar la alarma.
  * **Tiempo de entrada (`15 s`):** Los segundos que tienes para llegar al teclado y poner tu PIN cuando entras en casa.
  * **Modo Pruebas:** Si estás probando los sensores y no quieres despertar a los vecinos, activa *Silenciar sirena física*. ¡No olvides desactivarlo cuando termines!
  * **Aviso de puerta (*Chime*):** Si lo activas, el teclado hará un suave "bip-bip" cada vez que alguien abra una puerta estando la alarma apagada.
* **Pon nombre a tus Zonas:** Divide tu casa como prefieras (por ejemplo: *Zona 0: Entrada*, *Zona 1: Salón*, *Zona 2: Dormitorios*). Además, puedes marcar qué zonas quieres **Proteger en Modo Noche** para activarlas cuando te vayas a dormir.
* **Configura cada Sensor:** Ponles un nombre fácil de reconocer (ej. *Puerta Calle*, *Ventana Salón*), elige en qué zona están y selecciona cómo deben actuar:
  * **Instantáneo:** Salta en cuanto se abre (ideal para ventanas y habitaciones).
  * **Retardado:** Te da tiempo a entrar y desarmar sin que suene la sirena (ponlo en la puerta principal por la que entras a casa).
  * **Silencioso:** Te avisa al móvil sin hacer sonar la sirena.

### 🔑 Cambia tu PIN personal
Ve a la pestaña **Usuarios**, toca sobre **Admin**, pulsa **Cambiar PIN**, escribe tu nueva clave de 4 números y dale a **Aplicar**. Cuando termines todos tus ajustes, pulsa el botón **Guardar** de abajo del todo (te pedirá tu PIN antiguo `1234` para confirmar).

### 📲 *(Opcional)* Recibir avisos en Telegram cuando no estés en casa
Si quieres que la alarma te escriba a Telegram si salta o si se va la luz:
1. Entra en **Parámetros Generales → Notificaciones Wi-Fi / Telegram**.
2. Escribe el nombre de tu Wi-Fi de casa (red 2,4 GHz), su contraseña, el *Bot Token* y tu *Chat ID* de Telegram.
3. Activa **Enviar mensaje de prueba al guardar** y pulsa **Guardar**. En unos segundos recibirás un mensaje de confirmación en tu móvil.

---

## 5. El día a día: Cómo usar el Teclado

| ¿Qué quieres hacer? | Qué pulsar en el Teclado | Qué hará la alarma |
| :--- | :--- | :--- |
| **Activar la alarma al salir** | Escribe tu **PIN de 4 números** | Empieza la cuenta atrás (`SALIENDO`) para que salgas de casa. |
| **Apagar la alarma al entrar** | Escribe tu **PIN de 4 números** | Desactiva la vigilancia (`DESARMADO`) y apaga la sirena si sonaba. |
| **Activar TODO rápido** (sin PIN) | Mantén **`A` durante 2 segundos** | Activa todas las zonas de la casa al instante. |
| **Modo Noche** (sin PIN ni pitidos) | Mantén **`B` durante 2 segundos** | Protege solo las zonas de noche sin hacer ruido para no despertar a nadie. |
| **Elegir qué zonas activar** | Mantén **`C` 2 s** → pulsa **`1`** → marca zonas → **`#`** + **PIN** | Protege únicamente las habitaciones o plantas que elijas. |
| **Dejar una ventana abierta (Bypass)** | Mantén **`C` 2 s** → pulsa **`2`** → elige sensor → **`#`** + **PIN** | Anula ese sensor temporalmente para poder activar el resto de la casa. |
| **Activar con una ventana abierta** | Si en pantalla sale `ABR:<Sensor>`, pulsa **`#`** rápido | Ignora esa ventana abierta y activa el resto de la alarma al momento. |
| **Conectar la App del móvil** | Mantén **`D` 2 s** + tu **PIN** | Enciende el Bluetooth durante 3 minutos y te muestra el código en pantalla. |
| **Me he equivocado al teclear** | Pulsa **`*`** | Borra los números que llevabas escritos o sale del menú. |

---

## 6. ¿Qué significan las letras de la esquina superior derecha?

Si ves dos letras parpadeando arriba a la derecha en la pantalla del teclado, te están avisando de algo importante:

* **`S0` a `S9`:** Hay una puerta o ventana abierta en ese momento (el número indica qué sensor es).
* **`T0` a `T9`:** La tapa de ese sensor está mal cerrada o alguien la ha abierto.
* **`F0` a `F9`:** Llevamos más de 1 hora sin recibir señal de ese sensor (revisa si se le ha agotado la pila).
* **`TT` / `TC`:** La tapa del **Teclado** (`TT`) o de la **Central** (`TC`) está abierta. Por seguridad, no podrás activar la alarma hasta cerrarla bien.
* **`AC`:** Se ha ido la luz en casa (la Central sigue funcionando gracias a su batería interna).
* **`BC` / `BT`:** La batería de respaldo de la **Central** (`BC`) o del **Teclado** (`BT`) está baja y necesita recargarse.

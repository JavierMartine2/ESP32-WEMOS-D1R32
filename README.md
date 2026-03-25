# CNC Shield V3 + Wemos D1 R32 + TMC2209 - Código de Prueba

Código completo para probar una máquina CNC con placa Wemos D1 R32, escudo CNC V3 y drivers TMC2209 con motores NEMA 11.

## 📋 Requisitos

### Hardware
- **Microcontrolador**: Wemos D1 R32 (ESP32)
- **Escudo CNC**: CNC Shield V3 compatible con Arduino
- **Drivers motores**: 4x TMC2209 UART
- **Motores**: 4x NEMA 11 (X, Y, Z, A)
- **Fuente de alimentación**: 24V 5A mínimo
- **Regulador**: Step-down 24V → 5V 3A

### Software
- Visual Studio Code con extensión PlatformIO
- CH340G driver (para Wemos D1 R32) - Si está en Windows/Mac

## 🚀 Instalación

### 1. Clonar o Descargar el Repositorio

```bash
git clone <repo_url>
cd cnc-shield-test
```

### 2. Instalar PlatformIO

Si no tienes PlatformIO, instálalo desde VS Code:
1. Abre VS Code
2. Extensions → Busca "PlatformIO"
3. Instala el plugin oficial

### 3. Abrir Proyecto en PlatformIO

```bash
code .
```

O directamente desde VS Code: File → Open Folder → Selecciona la carpeta del proyecto

### 4. Configurar Puerto Serial

En `platformio.ini`, descomenta y ajusta según tu sistema:

**Windows:**
```ini
upload_port = COM3
monitor_port = COM3
```

**Linux:**
```ini
upload_port = /dev/ttyUSB0
monitor_port = /dev/ttyUSB0
```

**macOS:**
```ini
upload_port = /dev/cu.SLAB_USBtoUART
monitor_port = /dev/cu.SLAB_USBtoUART
```

Para encontrar el puerto en Linux:
```bash
ls /dev/tty*
```

### 5. Compilar y Subir

Opción A - Con botones de PlatformIO (VS Code):
- Click en "Build" (palomita ✓)
- Click en "Upload" (flecha →)

Opción B - Desde terminal:
```bash
pio run -t upload
```

## 📌 Conexiones Rápidas

Ver archivo `CONEXIONES.txt` para diagrama completo.

**Pines principales:**
```
X STEP → D8   |  Y STEP → D6   |  Z STEP → D4   |  A STEP → D2
X DIR  → D7   |  Y DIR  → D5   |  Z DIR  → D3   |  A DIR  → D1

TMC2209 (todos):
  RX → D0 (GPIO32)
  TX → RX0 (GPIO3)
  GND → GND
  5V → 5V
```

## 🎮 Uso del Programa

### 1. Abre Monitor Serial

En PlatformIO:
- Click en el ícono "Serial Monitor" (enchufe)
- Velocidad: **115200 baud**

### 2. Comandos Disponibles

```
1  → Prueba Motor X (200 pasos adelante + atrás)
2  → Prueba Motor Y
3  → Prueba Motor Z
4  → Prueba Motor A
a  → Prueba TODOS los motores secuencialmente
s  → Lee ESTADO de drivers (detecta errores)
i  → INFO detallada de drivers (registros)
```

### 3. Ejemplo de Uso

```
Serial Monitor Output:
========== CNC SHIELD V3 TEST ==========
Wemos D1 R32 + TMC2209 + NEMA 11
========================================

✓ Sistema listo para pruebas
Ingresa comandos:
  1-4: Prueba motor X/Y/Z/A
  a: Prueba todos los motores
  s: Estado de drivers
  i: Info detallada

[Usuario ingresa: 1]
>>> Probando Motor X...
Motor: Motor X
Pin STEP: D8, Pin DIR: D7
Girando 200 pasos CW (sentido derecha)...
  50/200 pasos
  100/200 pasos
  150/200 pasos
  200/200 pasos
Girando 200 pasos CCW (sentido izquierda)...
  50/200 pasos
...
✓ Prueba completada
```

## ⚙️ Configuración del Código

Abre `cnc_test.cpp` y modifica según necesites:

### Corriente de los Motores (mA)
```cpp
#define RMS_CURRENT     500    // Para NEMA 11: 400-600mA
```

### Micropasos
```cpp
#define MICROSTEPS      16     // Opciones: 1, 2, 4, 8, 16, 32, 64, 128, 256
```

### Velocidad de Prueba
En función `move_steps()`, modifica `delay_ms`:
```cpp
move_steps(motor_index, 200, 2);  // 2ms entre pasos = más rápido
// Prueba: 1ms muy rápido, 5ms más lento
```

### Velocidad UART
```cpp
#define TMC_BAUDRATE   115200  // Generalmente 115200 o 250000
```

## 🔧 Troubleshooting

### ❌ "No se pudo conectar con TMC2209"

**Causas comunes:**
1. Pins RX/TX no conectados a D0/RX0
2. Jumpers ADD0/ADD1 no configurados correctamente
3. GND no conectado
4. TMC2209 sin alimentación 5V

**Soluciones:**
- Verifica cables con continuidad
- Revisa que 5V llegue a todos los TMC2209
- Comprueba direcciones de drivers (0, 1, 2, 3)
- Intenta baudrate 250000 en lugar de 115200

### ❌ Motor No Gira

1. Verifica conexión del motor (4 cables)
2. Aumenta RMS_CURRENT gradualmente
3. Usa comando `s` para ver estado del driver
4. Verifica que DIR esté correctamente seteado

### ❌ Motor Gira en Dirección Invertida

Simplemente invierte el pin DIR en el código:
```cpp
digitalWrite(m->dir_pin, HIGH);   // En lugar de LOW
```

O invierte los cables rojo/negro del motor.

### ❌ Sobrecalentamiento

- Reduce RMS_CURRENT a 400mA
- Aumenta `delay_ms` en move_steps() para ir más lento
- Añade disipador térmico al TMC2209
- Reduce MICROSTEPS a 8

## 📊 Significado de los Registros

Cuando usas comando `i`, verás algo como:

```
CHOPCONF: 0x10000053  (configuración del stepping)
IHOLD/IRUN: 0x00130D  (corrientes)
PWMCONF: 0xC00D0E24   (PWM automático)
```

Estos valores indican:
- ✓ StealthChop ON/OFF
- ✓ Micropasos configurados
- ✓ Corriente de sostenimiento vs movimiento
- ✓ Autoscale PWM habilitado

## 📚 Referencias

- [Datasheet TMC2209](https://www.trinamic.com/fileadmin/assets/Support/Loesungen/tmc2209_datasheet_rev110.pdf)
- [Librería TMCStepper](https://github.com/teemuatlut/TMCStepper)
- [CNC Shield V3 Info](https://github.com/grbl/grbl/wiki/CNC-Shield-V3)
- [ESP32 Pinout](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/)

## 💡 Próximos Pasos

Una vez que las pruebas funcionen:

1. Calibrar velocidades de cada eje
2. Configurar límites (endstops) si los tienes
3. Implementar algoritmo de movimiento (G-code parser)
4. Añadir retroalimentación de sensores
5. Optimizar torque vs ruido según aplicación

## 📝 Notas

- Este código es experimental y de prueba
- Siempre verifica conexiones antes de alimentar
- NEMA 11 tiene menos torque que NEMA 17 - ten en cuenta cargas
- Los TMC2209 se calientan con uso prolongado - monitorea temperatura
- Guarda valores de corriente y microsteps para cada máquina específica

## 🤝 Soporte

Si tienes problemas:
1. Verifica archivo `CONEXIONES.txt` línea por línea
2. Abre Monitor Serial y usa comando `s` para ver errores
3. Comprueba que todos los jumpers estén bien colocados
4. Verifica continuidad de cables con multímetro

---

**Última actualización**: Marzo 2026
**Versión**: 1.0 - Código de prueba inicial

TEST SIMPLE ///////////////////////////////

#include <Arduino.h>
#include <TMCStepper.h>

// PINES - CNC Shield V3 to Wemos D1 R32
#define X_STEP   D8   // GPIO20
#define X_DIR    D7   // GPIO13
#define Y_STEP   D6   // GPIO12
#define Y_DIR    D5   // GPIO14
#define Z_STEP   D4   // GPIO27
#define Z_DIR    D3   // GPIO26
#define A_STEP   D2   // GPIO25
#define A_DIR    D1   // GPIO33

// TMC2209 UART
#define RX_PIN   D0   // GPIO32
#define TX_PIN   RX0  // GPIO3

// CONFIGURACIÓN
#define MICROSTEPS    16
#define RMS_CURRENT   500     // mA
#define BAUD_RATE     115200

// Drivers TMC2209 (dirección UART: 0, 1, 2, 3)
TMC2209Stepper drvX(RX_PIN, TX_PIN, RMS_CURRENT, 0);
TMC2209Stepper drvY(RX_PIN, TX_PIN, RMS_CURRENT, 1);
TMC2209Stepper drvZ(RX_PIN, TX_PIN, RMS_CURRENT, 2);
TMC2209Stepper drvA(RX_PIN, TX_PIN, RMS_CURRENT, 3);

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  Serial.println("\n\n=== CNC Shield V3 - Prueba Simplificada ===\n");
  
  // Configurar pines
  pinMode(X_STEP, OUTPUT); pinMode(X_DIR, OUTPUT);
  pinMode(Y_STEP, OUTPUT); pinMode(Y_DIR, OUTPUT);
  pinMode(Z_STEP, OUTPUT); pinMode(Z_DIR, OUTPUT);
  pinMode(A_STEP, OUTPUT); pinMode(A_DIR, OUTPUT);
  
  digitalWrite(X_STEP, LOW); digitalWrite(X_DIR, LOW);
  digitalWrite(Y_STEP, LOW); digitalWrite(Y_DIR, LOW);
  digitalWrite(Z_STEP, LOW); digitalWrite(Z_DIR, LOW);
  digitalWrite(A_STEP, LOW); digitalWrite(A_DIR, LOW);
  
  // Inicializar UART
  Serial2.begin(BAUD_RATE, SERIAL_8N1, RX_PIN, TX_PIN);
  delay(100);
  
  // Configurar drivers
  drvX.begin(); drvX.mstep(MICROSTEPS); drvX.rms_current(RMS_CURRENT);
  drvY.begin(); drvY.mstep(MICROSTEPS); drvY.rms_current(RMS_CURRENT);
  drvZ.begin(); drvZ.mstep(MICROSTEPS); drvZ.rms_current(RMS_CURRENT);
  drvA.begin(); drvA.mstep(MICROSTEPS); drvA.rms_current(RMS_CURRENT);
  
  Serial.println("✓ Drivers configurados\n");
  Serial.println("Comandos:");
  Serial.println("  x, y, z, a = Girar motor");
  Serial.println("  v = Test velocidad variable");
  Serial.println("  s = Status\n");
}

void loop() {
  if (Serial.available()) {
    char cmd = Serial.read();
    
    switch(cmd) {
      case 'x':
        Serial.println("Girando X...");
        girar(X_STEP, X_DIR, 200);
        break;
      case 'y':
        Serial.println("Girando Y...");
        girar(Y_STEP, Y_DIR, 200);
        break;
      case 'z':
        Serial.println("Girando Z...");
        girar(Z_STEP, Z_DIR, 200);
        break;
      case 'a':
        Serial.println("Girando A...");
        girar(A_STEP, A_DIR, 200);
        break;
      case 'v':
        Serial.println("Test velocidad...");
        testVelocidad();
        break;
      case 's':
        Serial.println("Status:");
        Serial.printf("  X: 0x%04X\n", drvX.GSTAT());
        Serial.printf("  Y: 0x%04X\n", drvY.GSTAT());
        Serial.printf("  Z: 0x%04X\n", drvZ.GSTAT());
        Serial.printf("  A: 0x%04X\n", drvA.GSTAT());
        break;
    }
  }
}

// Girar motor N pasos adelante y atrás
void girar(int step_pin, int dir_pin, int pasos) {
  // Adelante
  digitalWrite(dir_pin, LOW);
  delay(10);
  for(int i = 0; i < pasos; i++) {
    digitalWrite(step_pin, HIGH);
    delayMicroseconds(500);
    digitalWrite(step_pin, LOW);
    delayMicroseconds(500);
    delay(2);
  }
  
  delay(200);
  
  // Atrás
  digitalWrite(dir_pin, HIGH);
  delay(10);
  for(int i = 0; i < pasos; i++) {
    digitalWrite(step_pin, HIGH);
    delayMicroseconds(500);
    digitalWrite(step_pin, LOW);
    delayMicroseconds(500);
    delay(2);
  }
  
  Serial.println("✓ Hecho\n");
}

// Test de velocidades
void testVelocidad() {
  int velocidades[] = {1, 2, 5, 10, 20};
  
  for(int v : velocidades) {
    Serial.printf("Velocidad %dms: ", v);
    digitalWrite(X_DIR, LOW);
    for(int i = 0; i < 100; i++) {
      digitalWrite(X_STEP, HIGH);
      delayMicroseconds(1);
      digitalWrite(X_STEP, LOW);
      delayMicroseconds(1);
      delay(v);
    }
    Serial.println("✓");
  }
  Serial.println("Test completado\n");
}

DIAGRAMA /////////////7
╔════════════════════════════════════════════════════════════════════════════╗
║        CNC SHIELD V3 + WEMOS D1 R32 + TMC2209 - GUÍA DE CONEXIONES       ║
╚════════════════════════════════════════════════════════════════════════════╝

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. MAPEO DE PINES - CNC SHIELD V3 a WEMOS D1 R32
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CNC SHIELD V3          WEMOS D1 R32       GPIO ESP32
─────────────────────────────────────────────────────
X STEP (A4)     →      D8            =    GPIO20
X DIR  (A5)     →      D7            =    GPIO13
Y STEP (D2)     →      D6            =    GPIO12
Y DIR  (D5)     →      D5            =    GPIO14
Z STEP (D8)     →      D4            =    GPIO27
Z DIR  (D12)    →      D3            =    GPIO26
A STEP (D3)     →      D2            =    GPIO25
A DIR  (D11)    →      D1            =    GPIO33

GND (CNC)       →      GND           (Referencia común)
5V (opcional)   →      5V (si es necesario)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2. TMC2209 - CONEXIÓN UART (SoftSerial)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TMC2209 #1 (X)                TMC2209 #2 (Y)
┌──────────────────┐          ┌──────────────────┐
│ Pin 1 (GND)  → GND          │ Pin 1 (GND)  → GND
│ Pin 2 (VCC)  → 5V           │ Pin 2 (VCC)  → 5V
│ Pin 4 (RX)   → D0 (GPIO32)  │ Pin 4 (RX)   → D0 (GPIO32)
│ Pin 5 (TX)   → RX0 (GPIO3)  │ Pin 5 (TX)   → RX0 (GPIO3)
│ Pin 6 (CLK)  → GND (opcional)
│ Pin 3 (EN)   → GND          │ Pin 3 (EN)   → GND
│               │          │
│ Jumper ADD0:   → GND      │ Jumper ADD0:   → 5V
│ Jumper ADD1:   → GND      │ Jumper ADD1:   → GND
└──────────────────┘          └──────────────────┘

TMC2209 #3 (Z)                TMC2209 #4 (A)
┌──────────────────┐          ┌──────────────────┐
│ Pin 1 (GND)  → GND          │ Pin 1 (GND)  → GND
│ Pin 2 (VCC)  → 5V           │ Pin 2 (VCC)  → 5V
│ Pin 4 (RX)   → D0 (GPIO32)  │ Pin 4 (RX)   → D0 (GPIO32)
│ Pin 5 (TX)   → RX0 (GPIO3)  │ Pin 5 (TX)   → RX0 (GPIO3)
│ Pin 6 (CLK)  → GND (opcional)
│ Pin 3 (EN)   → GND          │ Pin 3 (EN)   → GND
│               │          │
│ Jumper ADD0:   → GND      │ Jumper ADD0:   → 5V
│ Jumper ADD1:   → 5V       │ Jumper ADD1:   → 5V
└──────────────────┘          └──────────────────┘

DIRECCIONES DE DRIVERS (mediante jumpers):
  Dirección 0: ADD0=GND, ADD1=GND  (X)
  Dirección 1: ADD0=5V,  ADD1=GND  (Y)
  Dirección 2: ADD0=GND, ADD1=5V   (Z)
  Dirección 3: ADD0=5V,  ADD1=5V   (A)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3. CONEXIÓN DE MOTORES NEMA 11
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Cada motor NEMA 11 tiene 4 conexiones (bobinas A y B):

   ┌─────────────────┐
   │   NEMA 11       │
   ├─────────────────┤
   │ 1: Bobina A+    ├─→ TMC2209 M1A (o OUT1)
   │ 2: Bobina A-    ├─→ TMC2209 M2A (o OUT2)
   │ 3: Bobina B+    ├─→ TMC2209 M1B (o OUT3)
   │ 4: Bobina B-    ├─→ TMC2209 M2B (o OUT4)
   └─────────────────┘

Cable motor: Generalmente 2 cables que se dividen en 4 con conector JST

Conexión típica:
  Motor Rojo/Naranja    → M1A + M1B
  Motor Negro/Marrón    → M2A + M2B

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
4. ALIMENTACIÓN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Wemos D1 R32:
  - Micro USB para programación y 5V débil
  - Entrada 5V-15V externa si necesitas más potencia
  - GND común con CNC Shield

CNC Shield V3:
  - Entrada de poder: GND + 12-24V
  - Distribuye a:
    • Lógica (5V para TMC2209)
    • Motores (paso, dirección)

TMC2209:
  - Requiere: GND + 5V
  - Corriente típica motor NEMA 11: 400-600mA
  - Total aprox. 2-3A con 4 motores

RECOMENDACIÓN: Usa fuente de 24V/5A + regulador 5V 3A para drivers

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
5. DIAGRAMA GENERAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

           ┌─────────────────────────────────────┐
           │      FUENTE 24V/5A                  │
           └─────────┬───────────────────────┬───┘
                    GND                     24V
                     │                       │
        ┌────────────┴────────────┐          │
        │                         │          │
      ┌─┴──────────────────────┐  │        ┌─┴──────────────────┐
      │  CNC SHIELD V3         │  │        │  Regulador 5V      │
      ├────────────────────────┤  │        │  (Stepdown 24→5V)  │
      │ • Motores (X,Y,Z,A)   │  │        └────┬───────────────┘
      │ • TMC2209 x4          │  │             5V │
      │ • GND común           │◄─┘              │
      └────────────┬──────────┘                │
                   │ UART (rx/tx)             │
                   │                          │
        ┌──────────┴──────────────────────────┼──────┐
        │                                     │      │
      ┌─┴───────────────────┐                 │   ┌──┴──────────────┐
      │  WEMOS D1 R32       │                 │   │ Mux/Switch 5V   │
      ├─────────────────────┤                 │   │ (opcional)      │
      │ • D0 → TMC RX       │◄────────────────┘   └─────────────────┘
      │ • RX0 → TMC TX      │
      │ • GPIO20-33 → Steps │
      │ • USB programación  │
      └─────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
6. CONFIGURACIÓN DE JUMPERS EN CNC SHIELD V3
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Para usar TMC2209 debes:

1. QUITAR el jumper de "Enable" en cada eje (si existe)
   → Los pins EN de TMC2209 van a GND
   
2. Configurar jumpers MS0, MS1, MS2 para micropasos
   (Aunque TMC2209 controla esto vía UART, dejar en configuración compatible)
   
   Micropasos 16 (predeterminado):
   MS0: GND
   MS1: 5V
   MS2: GND

3. Configurar jumpers ADD0, ADD1 de CADA TMC2209
   (Ver sección 2 arriba)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7. COMANDOS DE PRUEBA EN SERIAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Abre Monitor Serial a 115200 baud y prueba:

  1    → Prueba Motor X (200 pasos CW + 200 pasos CCW)
  2    → Prueba Motor Y
  3    → Prueba Motor Z
  4    → Prueba Motor A
  a    → Prueba todos los motores secuencialmente
  s    → Lee estado de drivers (errores, alertas)
  i    → Información detallada de cada driver

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
8. TROUBLESHOOTING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ "No se pudo conectar con TMC2209"
   → Verifica conexiones RX/TX (D0/RX0)
   → Comprueba que GND esté conectado
   → Revisa jumpers ADD0/ADD1 estén bien colocados
   → Intenta con baud rate 115200 (es el estándar)

❌ Motor no gira
   → Verifica que el pin DIR esté correctamente conectado
   → Usa comando 's' para ver estado del driver
   → Aumenta RMS_CURRENT en el código (lentamente)
   → Verifica conexiones del motor NEMA 11

❌ Motor gira pero hace ruido fuerte
   → Reduce RMS_CURRENT (menos calor pero más ruido)
   → Cambia MICROSTEPS (prueba 8 en lugar de 16)
   → Verifica que no haya resonancia mecánica

❌ Sobrecalentamiento
   → Aumenta delay en move_steps()
   → Reduce RMS_CURRENT
   → Añade disipador al TMC2209

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
9. NOTAS IMPORTANTES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

• RMS_CURRENT: NEMA 11 típicamente 400-500mA. No exceder 600mA.
• MICROSTEPS: 16 es buen balance entre precisión y velocidad.
• StealthChop: Habilitado = menos ruido, pero menos torque. Prueba ambos.
• Verifica que los motores giren en la dirección esperada.
• Calibra los límites (endstops) después de las pruebas.
• Guarda la corriente del driver adecuadamente para cada eje.

╚════════════════════════════════════════════════════════════════════════════╝
This directory is intended for PlatformIO Test Runner and project tests.
S
Unit Testing is a software testing method by which individual units of
source code, sets of one or more MCU program modules together with associated
control data, usage procedures, and operating procedures, are tested to
determine whether they are fit for use. Unit testing finds problems early
in the development cycle.

More information about PlatformIO Unit Testing:
- https://docs.platformio.org/en/latest/advanced/unit-testing/index.html

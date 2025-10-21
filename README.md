#  Exploración del PLC Siemens SIMATIC S7-1200 con HMI KTP700 Basic

**Universidad Santo Tomás**  
**Programa:** Ingeniería Electrónica  
**Laboratorio:** Automatización Industrial  
**Autor:** Santiago Hernández Ávila  

---

##  Descripción general

Este proyecto tiene como objetivo **explorar, identificar y documentar las características, partes y protocolos de comunicación** del **PLC Siemens SIMATIC S7-1200** disponible en el laboratorio de la Universidad Santo Tomás, junto con su **interfaz HMI KTP700 Basic**.

El sistema mostrado en las imágenes corresponde a un **entrenador didáctico de automatización** empleado para prácticas de control, instrumentación y comunicación industrial.

---

##  Componentes principales del sistema

###  1. Controlador Lógico Programable (PLC)
- **Modelo:** Siemens SIMATIC **S7-1200**
- **CPU:** **1214C DC/DC/DC**
- **Referencia:** `6ES7 214-1BG40-0XB0`
- **Tipo de entradas/salidas:**
  - 14 entradas digitales (24 V DC)
  - 10 salidas digitales (transistor, 24 V DC)
  - 2 entradas analógicas (0–10 V)
- **Fuente de alimentación:** 24 V DC
- **Memoria de programa:** 100 KB
- **Comunicación integrada:** PROFINET (Ethernet Industrial)
- **Software de programación:** TIA Portal (STEP 7 Basic / Professional)
- **Modo de operación:** RUN / STOP / MAINT

####  Módulos acoplados
| Módulo | Referencia | Función |
|---------|-------------|---------|
| **CM 1241 RS422/485** | 6ES7 241-1CH30-1XB0 | Comunicación serial (Modbus RTU / ASCII) |
| **SB 1222 AO** | 6ES7 222-1HF32-0XB0 | Salidas analógicas (0–10 V o 0–20 mA) |

---

###  2. Interfaz Hombre-Máquina (HMI)
- **Modelo:** Siemens **KTP700 Basic**
- **Referencia:** `6AV2 123-2GB03-0AX0`
- **Pantalla:** 7 pulgadas, táctil resistiva
- **Resolución:** 800×480 píxeles
- **Interfaz de comunicación:** PROFINET / Ethernet
- **Software de configuración:** WinCC (integrado en TIA Portal)
- **Funciones:**
  - Visualización de variables de proceso
  - Control manual de salidas
  - Alarmas, indicadores y botones de emergencia virtuales

---

###  3. Panel de conexiones y alimentación
- **Entradas digitales:** DIN 0 – DIN 13 (24 V DC)
- **Entradas analógicas:** conectores de 0–10 V
- **Salidas digitales:** DOUT 0 – DOUT 7 (24 V DC)
- **Salidas analógicas:** AO 0, AO 1 (0–10 V o 0–20 mA)
- **Alimentación general:** 24 V DC regulada

---

##  Protocolos de comunicación

El PLC Siemens S7-1200 y la HMI KTP700 Basic admiten diferentes **protocolos industriales de comunicación**, fundamentales para la integración de redes de automatización.

| Protocolo | Tipo | Descripción | Aplicación |
|------------|------|-------------|-------------|
| **PROFINET** | Ethernet Industrial | Comunicación entre PLC, HMI y otros dispositivos Siemens. | Transmisión rápida y cíclica de datos en red local. |
| **Modbus RTU** | Serie (RS485) | Comunicación maestro-esclavo estándar industrial. | Comunicación con variadores, sensores o dispositivos externos. |
| **Modbus TCP/IP** | Ethernet | Variante del protocolo Modbus sobre TCP/IP. | Integración con sistemas SCADA o controladores no Siemens. |
| **USS / ASCII** | Serie | Comunicación simple con variadores y periféricos. | Monitoreo y control básico vía texto. |
| **Ethernet TCP/IP estándar** | Red | Comunicación con PC o sistemas externos para supervisión. | Interconexión con bases de datos o interfaces personalizadas. |

---

##  Arquitectura del sistema

```text
+-----------------------------------------------------------+
|                  HMI Siemens KTP700 Basic                 |
|             (Visualización y control del proceso)         |
+--------------------------┬--------------------------------+
                           │ PROFINET (Ethernet)
+--------------------------┴--------------------------------+
|           PLC Siemens SIMATIC S7-1200 CPU 1214C           |
| +-------------------------------------------------------+ |
| | Entradas / Salidas digitales y analógicas             | |
| | Módulo CM1241 RS485 – Módulo SB1222 AO                | |
| +-------------------------------------------------------+ |
|         Comunicación con periféricos y sensores          |
+-----------------------------------------------------------+

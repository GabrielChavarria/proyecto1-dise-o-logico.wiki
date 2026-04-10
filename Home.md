# Proyecto corto I – Diseño digital combinacional en dispositivos programables

## Escuela de Ingeniería Electrónica
**Curso:** EL-3307 Diseño Lógico  
**Semestre:** I Semestre 2026  
**Profesor:** Oscar Caravaca\
**Fecha:** Marzo 2026

--- 
## Integrantes
- Gabriel Alonso Chavarría Rodriguez
- Mariana Guerrero Morales
---

# 1. Introducción
El presente proyecto tiene como objetivo el diseño e implementación de un sistema digital basado en el código Hamming (7,4), utilizando una FPGA como plataforma de desarrollo. El sistema completo se divide en dos grandes bloques: transmisor y receptor. El transmisor se encarga de tomar una palabra de 4 bits, codificarla en una palabra de 7 bits e introducir un error controlado si así se desea. El receptor, por su parte, recibe la palabra de 7 bits, detecta si existe error, determina la posición del bit erróneo y recupera la palabra original de 4 bits.

Hasta esta etapa del desarrollo, se ha trabajado principalmente en el **subsistema receptor**, incluyendo su organización modular, la integración de sus componentes, la simulación funcional mediante testbench y la verificación del comportamiento temporal de las señales. Además, se reorganizó la estructura general del proyecto para mantener una mejor separación entre documentación, diseño, simulación y archivos de compilación.

El trabajo realizado hasta el momento constituye una base importante para continuar con las siguientes etapas del proyecto, como la visualización en LEDs, el despliegue en 7 segmentos, la integración con el transmisor y la implementación final sobre hardware.

# 2. Estructura actual del proyecto
```text
Proyecto_1
├── docs
│   ├── imagenes
│   └── informe
├── src
│   ├── build
│   │   ├── Makefile
│   │   ├── receptor_test.o
│   │   └── receptor_top_tb.vcd
│   ├── constr
│   │   ├── constr_Plantilla.txt
│   │   └── receptor.cst
│   ├── design
│   │   ├── receptor
│   │   │   ├── detector_error.sv
│   │   │   ├── corrector_error.sv
│   │   │   ├── receptor_top.sv
│   │   │   └── README.md
│   │   └── transmisor
│   └── sim
│       └── receptor_top_tb.sv
├── .gitignore
└── README.md
```
La estructura del proyecto se compone de carpetas principales como:

- `docs`, para documentación e imágenes,
- `src/build`, para compilación y archivos generados,
- `src/constr`, para constraints,
- `src/design`, para módulos del transmisor y receptor,
- `src/sim`, para archivos de simulación.
Esta organización permite mantener un flujo de trabajo más ordenado, facilita la localización de archivos y mejora la comprensión general del proyecto.
---
# 3. Descripción del subsistema receptor

El receptor desarrollado está compuesto por tres módulos principales:

- `detector_error`
- `corrector_error`
- `receptor_top`

La función general del receptor es tomar una palabra codificada de 7 bits y recuperar la información original de 4 bits, incluso si durante la transmisión ocurrió un error de un solo bit.

En el código Hamming (7,4), la palabra transmitida está compuesta por:

- 4 bits de información real,
- 3 bits de paridad.

Por esta razón, aunque la entrada del receptor es de 7 bits, la salida final útil corresponde a 4 bits, ya que esos representan el mensaje original recuperado.

### Explicación de los módulos implementados
* [[7.1. Módulo decodificador de paridad sobre la palabra recibida]]
* [[7.2. Módulo de corrección de error sobre la palabra recibida]]
* [[7.3 Módulo de despliegue de palabra corregida en formato binario en luces LED]]
* [[7.4 Módulo de despliegue de palabra corregida en display de 7 segmentos]]
* [[7.5 Selector]]
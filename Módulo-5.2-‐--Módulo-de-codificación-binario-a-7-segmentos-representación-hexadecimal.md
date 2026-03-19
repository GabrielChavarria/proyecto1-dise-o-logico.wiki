## Objetivo:
> Generar un código HVL para la FPGA Nano Tang 9k que codifique un número binario de 4 bits para que un 7 segmentos pueda mostrar en formato hexadecimal estos números.

## Diagrama de bloques:
<img src="https://github.com/GabrielChavarria/proyecto1-dise-o-logico/blob/2be405659124470d08aeed41ba5f932c14d7e176/imagenes/DiagramaBloqueMod5_2_7SEG%20(2).png" width="700">

## Tabla 1. Tabla de verdad para codificador Binario a 7segmentos en hexadecimal "CátodoComún"

| Hex | Ain | Bin | Cin | Din | A0 | B0 | C0 | D0 | E0 | F0 | G0 | Visualización |
|-----|-----|-----|-----|-----|----|----|----|----|----|----|----|---------------|
| 0   | 0   | 0   | 0   | 0   | 1  | 1  | 1  | 1  | 1  | 1  | 0  | 0             |
| 1   | 0   | 0   | 0   | 1   | 0  | 1  | 1  | 0  | 0  | 0  | 0  | 1             |
| 2   | 0   | 0   | 1   | 0   | 1  | 1  | 0  | 1  | 1  | 0  | 1  | 2             |
| 3   | 0   | 0   | 1   | 1   | 1  | 1  | 1  | 1  | 0  | 0  | 1  | 3             |
| 4   | 0   | 1   | 0   | 0   | 0  | 1  | 1  | 0  | 0  | 1  | 1  | 4             |
| 5   | 0   | 1   | 0   | 1   | 1  | 0  | 1  | 1  | 0  | 1  | 1  | 5             |
| 6   | 0   | 1   | 1   | 0   | 1  | 0  | 1  | 1  | 1  | 1  | 1  | 6             |
| 7   | 0   | 1   | 1   | 1   | 1  | 1  | 1  | 0  | 0  | 0  | 0  | 7             |
| 8   | 1   | 0   | 0   | 0   | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 8             |
| 9   | 1   | 0   | 0   | 1   | 1  | 1  | 1  | 0  | 0  | 1  | 1  | 9             |
| A   | 1   | 0   | 1   | 0   | 1  | 1  | 1  | 0  | 1  | 1  | 1  | A             |
| B   | 1   | 0   | 1   | 1   | 0  | 0  | 1  | 1  | 1  | 1  | 1  | b             |
| C   | 1   | 1   | 0   | 0   | 1  | 0  | 0  | 1  | 1  | 1  | 0  | C             |
| D   | 1   | 1   | 0   | 1   | 0  | 1  | 1  | 1  | 1  | 0  | 1  | d             |
| E   | 1   | 1   | 1   | 0   | 1  | 0  | 0  | 1  | 1  | 1  | 1  | E             |
| F   | 1   | 1   | 1   | 1   | 1  | 0  | 0  | 0  | 1  | 1  | 1  | F             |


## Tabla de Minitérmino de cada segmento:

## Simplificación – Mapas de Karnaugh:
> ### SEGMENTO
> ### SEGMENTO
> ### SEGMENTO

## Simplificación – Propiedades del álgebra Booleana:
## Circuito lógico del codificador binario a 7 segmentos:
## Programación VHVL del codificador:
## Generación y pruebas Testbench:
## Encapsulamiento:


> Uso del ejemplo SevenSeg del repositorio: https://github.com/FZumb4do/open_source_fpga_environment/.git




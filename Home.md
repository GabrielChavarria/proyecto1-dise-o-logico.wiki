# 1. Descripción del subsistema receptor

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
* [[7.6 Modulo Top]]
* [[7.7 Diagrama de Bloques]]
* [[7.8 Problemas encontrados y soluciones aplicadas]]

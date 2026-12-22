# Vatímetro digital registrador

> **Estado:** ✅ Finalizado · Proyecto final de Técnicas Digitales II, UTN-FRM (2022)

Instrumento basado en un STM32F103 (Blue Pill) para medir una línea monofásica y registrar los datos en una tarjeta SD.

## Mediciones

- Potencia activa, reactiva y aparente
- Factor de potencia

## Contenido

| Ruta | Descripción |
|---|---|
| `Code_DWattmeter/` | Firmware en C (STM32CubeMX, HAL y FatFs), con pantalla LCD por I2C |
| `DataViewerApp/` | Aplicación en Qt para ver los registros |
| `Proteus/` | Esquemáticos de tensión, corriente y equipo completo |
| `scaner_i2c/` | Utilidad para detectar direcciones I2C |

Más detalles en el [informe del proyecto](<Informe de proyecto Vatimetro Digital Registrador.pdf>).

> ⚠️ El equipo se conecta a la red eléctrica. Trabajar con aislación y protecciones adecuadas.

**Autores:** Guerrero, Magni, Villarroel y Viñolo

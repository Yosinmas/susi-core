# Componentes y referencias

## LibreHardwareMonitor 0.9.6

Se usan las bibliotecas de la distribución para .NET Framework 4.7.2. El archivo comprimido empleado en la compilación de prueba tiene la huella SHA-256 `086D9F1B5A99E643EDC2CFAAAC16051685B551E4C5AC0B32A57C58C0E529C001`. El proceso de compilación comprueba por separado la huella de cada biblioteca.

- [Distribución de la versión 0.9.6](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases/tag/v0.9.6)
- [Código fuente de la versión utilizada](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/tree/v0.9.6)
- [Mozilla Public License 2.0](Licencia-LibreHardwareMonitor.txt)
- [Avisos de las bibliotecas incluidas](THIRD-PARTY-NOTICES.txt)

## PawnIO 2.2.0

El paquete de instalación incluye el instalador normal de PawnIO sin modificaciones. Se ofrece durante la instalación si falta el controlador. Se conserva al retirar Community porque puede ser compartido con otras aplicaciones.

- [Código y licencia del controlador PawnIO](https://github.com/namazso/PawnIO)
- [Proyecto PawnIO](https://pawnio.eu/)
- [Instalador normal y notas de la versión 2.2.0](https://github.com/namazso/PawnIO.Setup/releases/tag/2.2.0)
- SHA-256 de `PawnIO_setup.exe` · `1F519A22E47187F70A1379A48CA604981C4FCF694F4E65B734AAA74A9FBA3032`

## Protocolo de pantalla

La referencia de interoperabilidad es [turing-smart-screen-python de Mathoudebine, revisión A](https://github.com/mathoudebine/turing-smart-screen-python/blob/main/library/lcd/lcd_comm_rev_a.py). Susi Core utiliza un motor de comunicación en C#.

Los componentes externos conservan sus propios avisos y licencias.

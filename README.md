# Susi Core Community

**El estado de tu PC en una pantalla USB de 3,5 pulgadas.** Vigila la carga y la temperatura de la CPU y la GPU, la memoria, el disco y la red mientras trabajas o juegas a pantalla completa.

[Descargas para Windows](https://github.com/Yosinmas/susi-core/releases) · [Novedades de la RC4](NOVEDADES.md) · [Guía de uso](LEEME.txt) · [Informar de un problema](https://github.com/Yosinmas/susi-core/issues/new/choose)

![Susi Core en horizontal con nueve fondos animados](panel.gif)

*Demostración de 45 segundos con datos de ejemplo. La pantalla funciona en horizontal a 480 × 320 píxeles.*

**[💙 Yosinmas Labs en Ko-fi](https://ko-fi.com/yosinmaslabs)** · Susi Core Community es gratis. Las aportaciones son voluntarias y ayudan a probar más pantallas USB.

## Comprueba tu pantalla

| Requisito | Compatibilidad prevista |
| --- | --- |
| Pantalla | USB35INCHIPSV2 con puerto COM y cable USB de datos |
| Identificadores | VID 1A86 y PID 5722 |
| Sistema | Windows 10 u 11 de 64 bits con .NET Framework 4.8 |
| Permisos | Cuenta que pueda autorizar la instalación en Windows |

Abre el **Administrador de dispositivos → Puertos (COM y LPT)**. En las propiedades del puerto, busca **Detalles → Id. de hardware** y comprueba los identificadores. Hay pantallas del mismo tamaño que usan protocolos diferentes.

## Instala la versión de prueba

1. Abre **[Releases](https://github.com/Yosinmas/susi-core/releases)** y elige el ZIP de Susi Core Community en **Assets**. Los archivos automáticos *Source code* solo contienen la documentación del repositorio.
2. Descomprime la carpeta y conserva todos sus archivos. Si otro programa controla la pantalla, ciérralo con **Salir** desde el icono junto al reloj.
3. Haz doble clic en **Instalar-SusiCore.exe**. El instalador de prueba carece de firma propia. Windows solicitará autorización para instalar el panel y configurar el lector de temperaturas.
4. Si falta PawnIO, elige **Instalar todo** para añadir el controlador o **Solo Susi Core** para omitirlo. Algunos sensores pueden quedar sin lectura.
5. Haz doble clic en el icono junto al reloj para elegir el fondo, el brillo y la orientación. **Minimizar** mantiene el panel activo.

## Personaliza el panel

Elige entre **nueve fondos** o activa **Fondo → Modo carrusel**. El cambio automático admite intervalos de 30 segundos, 1, 5 o 10 minutos.

- **Chispa** corre por un planeta que gira bajo sus pies o se balancea en un columpio.
- **Susi IA** se abanica cuando la CPU o la GPU alcanza los 70 °C. **Cyber Fan** acelera con la carga de CPU. Ambos efectos son visuales.
- **Átomo de neón**, **Agujero negro**, **Retro Arcade**, **Calavera 3D** y **España · Brisa** completan la colección.

En la fila central, **▲ verde** indica subida y **▼ rojo** indica descarga. Los tres guiones separan las velocidades. Una raya larga en lugar de una cifra indica que falta la lectura.

## Ayuda

Si la imagen se queda fija, prueba **Redibujar**. Si persiste el problema, comprueba el cable y cierra otros programas que usen el puerto. Para pedir ayuda, indica el modelo de pantalla y la versión de Windows. Oculta nombres de usuario, números de serie y rutas personales en las capturas.

La descarga de Susi Core Community es gratuita. El código de la aplicación se mantiene privado. Consulta los [componentes y avisos de terceros](THIRD_PARTY.md) para conocer las bibliotecas y los controladores utilizados.

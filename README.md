<p align="center">
  <a href="README.md">Español</a> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="susi-core.jpg" width="600" alt="Susi Core Community · Yosinmas Labs · 3.5″ USB · 480 × 320 · Windows">
</p>

<p align="center">
  <strong>Vigila la temperatura de la CPU y la GPU sin salir del juego.</strong><br>
  Consulta la carga, la RAM, el disco y la red en tu pantalla USB de 3,5 pulgadas.
</p>

<p align="center">
  <a href="https://github.com/Yosinmas/susi-core/releases/download/v1.0.0-rc.4/SusiCore-Community-1.0-RC4.zip"><img src="download.svg" width="344" alt="Descargar el instalador gratuito para Windows (ZIP)"></a><br>
  <strong>Windows 10 / 11 x64</strong> &nbsp;·&nbsp; <a href="https://github.com/Yosinmas/susi-core/releases/tag/v1.0.0-rc.4">1.0 RC4</a> &nbsp;·&nbsp; Versión de prueba gratuita<br>
  <a href="README.en.md">English guide &amp; compatibility</a> &nbsp;·&nbsp; <a href="https://github.com/Yosinmas/susi-core/releases/download/v1.0.0-rc.4/SusiCore-Community-1.0-RC4.zip">Descarga directa del ZIP</a>
</p>

<p align="center">
  <img src="panel.gif" width="480" alt="Indicadores de CPU, GPU y RAM de Susi Core con nueve fondos animados"><br>
  <em>Demo de 45 segundos con datos de ejemplo · 480 × 320 en horizontal</em>
</p>

**[💙 Yosinmas Labs en Ko-fi](https://ko-fi.com/yosinmaslabs)** · Susi Core Community es gratis. Las aportaciones son voluntarias y ayudan a probar más pantallas USB.

## Comprueba tu pantalla

Busca el modelo **USB35INCHIPSV2**. Algunas pantallas de 3,5 pulgadas vendidas como **Turing Smart Screen** o **TURZX** usan otro protocolo aunque parezcan idénticas.

| Requisito | Compatibilidad prevista |
| --- | --- |
| Pantalla | USB35INCHIPSV2 · revisión A · puerto COM · cable USB de datos |
| Identificadores | `VID_1A86` y `PID_5722` |
| Sistema | Windows 10 u 11 de 64 bits con .NET Framework 4.8 |
| Permisos | Cuenta de Windows con permisos de administrador para instalar |

En el **Administrador de dispositivos → Puertos (COM y LPT)**, abre las propiedades del puerto de la pantalla. En **Detalles → Id. de hardware**, comprueba los dos identificadores.

## Instala la versión de prueba

1. **[Descarga el ZIP de la RC4](https://github.com/Yosinmas/susi-core/releases/download/v1.0.0-rc.4/SusiCore-Community-1.0-RC4.zip)** y extrae todos los archivos en una misma carpeta. Si entras por [Releases](https://github.com/Yosinmas/susi-core/releases), elige `SusiCore-Community-1.0-RC4.zip` en **Assets**. Los archivos *Source code* solo contienen la documentación y los recursos de esta página.
2. Cierra el programa que esté usando la pantalla con **Salir** desde su icono junto al reloj. **Minimizar** mantiene el puerto ocupado.
3. Haz doble clic en `Instalar-SusiCore.exe`. Esta versión de prueba carece de firma propia. Windows solicitará permiso para instalar los componentes y crear la tarea de temperaturas.
4. Si falta PawnIO, elige **Instalar todo** para añadir el controlador o **Solo Susi Core** para omitirlo. Sin él pueden faltar lecturas como la temperatura de la CPU.
5. Haz doble clic en el icono junto al reloj para elegir el fondo, ajustar el brillo o girar la imagen.

<details>
<summary>Verificar la descarga con SHA-256</summary>

En PowerShell, abre la carpeta de la descarga y ejecuta `Get-FileHash .\SusiCore-Community-1.0-RC4.zip`. La huella del ZIP publicado es

```text
330acd73cfde7b68e5c809839d7a5d006315bfdfb474a00dce92d7a4bab8da42
```

</details>

## Personaliza el panel

Elige uno de los **nueve fondos animados** o activa **Fondo → Modo carrusel**. El intervalo se guarda y puedes elegir 30 segundos, 1, 5 o 10 minutos.

- **Chispa** corre por un planeta que gira bajo sus pies o se balancea en un columpio.
- **Susi IA** se abanica cuando la CPU o la GPU alcanza los 70 °C. **Cyber Fan** acelera con la carga de CPU. Ambos efectos son visuales y no controlan los ventiladores del equipo.
- **Átomo de neón**, **Agujero negro**, **Retro Arcade**, **Calavera 3D** y **España · Brisa** completan la colección.

En la fila central, **▲ verde** indica subida y **▼ rojo** indica descarga. Tres guiones separan las velocidades. Una raya larga en lugar de una cifra indica que falta la lectura.

## Ayuda

Si la imagen se queda fija, pulsa **Redibujar**. Si persiste el problema, comprueba el cable y cierra otros programas que usen el puerto. La disponibilidad de cada sensor depende del equipo. En gráficas integradas puedes ver el motor activo y la memoria compartida.

Para [informar de un problema](https://github.com/Yosinmas/susi-core/issues/new), indica el modelo de pantalla, la versión de Windows y qué ocurrió. Oculta nombres de usuario, números de serie y rutas personales en las capturas.

[Guía de uso y desinstalación](LEEME.txt) · [Novedades de la RC4](NOVEDADES.md) · [Componentes y avisos de terceros](THIRD_PARTY.md)

La descarga es gratuita. El código de la aplicación se mantiene privado.

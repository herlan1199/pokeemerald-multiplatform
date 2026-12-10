# pokeemerald-multiplatform

Basado en el trabajo existente del port de pokeemerald para PC/SDL de Kurausukun, NT_x86, Normmatt, camthesaxman y otros colaboradores. Este fork se centra en el soporte multiplataforma, Android, la importación de ROM hacks y un renderizado 2.5D experimental.

El proyecto ejecuta directamente el código decompilado del juego. No es un emulador de GBA integrado y no incluye ninguna ROM comercial.

## Estado de las plataformas

| Plataforma | Estado | Salida |
| --- | --- | --- |
| Windows | Funciona mediante el backend SDL2 | `pokeemerald.exe` |
| Linux | Compilación nativa de 32 bits con SDL2 funcionando | `pokeemerald` |
| Android | Compilación experimental ARMv7 con SDL2 funcionando | `android/app/build/outputs/apk/debug/app-debug.apk` |
| ROM de GBA | Objetivo del proyecto original (upstream) | `pokeemerald.gba` |

## Cambios del port

- Se reparó la compilación del reproductor de música MP2K/M4A portable y del mezclador de sonido.
- Se añadió salida de audio SDL2 en coma flotante a 42060 Hz.
- Se sanearon de forma independiente las muestras de coma flotante inválidas en las rutas de audio M4A y CGB, eliminando el zumbido fuerte sin descartar audio válido.
- Se añadió margen de salida (headroom) y protección contra recorte (clipping).
- Se corrigieron conversiones de estructuras y punteros que requiere el motor de audio portable.
- Se corrigieron errores de compilación relacionados con BIOS, DMA, guardado en flash, tarjeta de entrenador y sonido en la versión portable.
- Se añadió acceso funcional al guardado mediante `pokeemerald.sav`.
- Se añadió un lanzador con Wine para la compilación de Windows.
- Se añadió compilación nativa de 32 bits en Linux y enlazado con SDL2.
- Se añadió renderizado 3:2 que conserva la relación de aspecto, con ilustraciones de fondo escaladas de forma independiente y un marco transparente.
- Se añadieron ajustes de pantalla persistentes con soporte automático para imágenes de fondo numeradas adicionales.
- Se añadió un proyecto experimental de Android con SDL2/Gradle y una cadena de compilación cruzada para ARMv7.
- Se añadieron renderizado, control de fotogramas (frame pacing), salida de audio, almacenamiento de guardado con escritura y manejo del ciclo de vida en Android.
- Se añadió una superposición multitáctil con etiquetas nativa de Android y entrada con mando mediante SDL game controller.
- Se añadieron iconos de lanzador en Android y un icono multirresolución incrustado en Windows.
- Se añadió un motor de renderizado voxel 2.5D experimental para los mapas de Pokémon (`--voxel`).

## Controles

| Control de GBA | Teclado |
| --- | --- |
| A | `Z` |
| B | `X` |
| Start | `Enter` |
| Select | `Backslash` (barra invertida) |
| L | `A` |
| R | `S` |
| Cruceta | Teclas de flecha |
| Avance rápido | `Space` (barra espaciadora) |
| Pausa | `Ctrl+P` |
| Reinicio suave | `Ctrl+R` |

Los mandos XInput de Windows son compatibles con el backend SDL2. Android admite mandos compatibles con SDL, incluido el movimiento con la cruceta y el stick analógico izquierdo. Linux nativo usa por ahora únicamente el teclado.

## Compilación para Windows

El objetivo de Windows usa la cadena de herramientas MinGW de 32 bits, SDL2 e ImageMagick. ImageMagick convierte los recursos PNG del marco a archivos BMP con canal alfa, compatibles con la versión de SDL2 para Windows:

```sh
make -f Makefile_pc -j4
```

Coloca `SDL2.dll` junto a `pokeemerald.exe`. En Linux, la compilación de Windows se puede ejecutar con Wine mediante:

```sh
./launch.sh
```

## Compilación para Linux

Los datos del juego contienen punteros de 32 bits, por lo que el objetivo nativo de Linux debe compilarse, por ahora, como un ejecutable de 32 bits. Instala una cadena de herramientas de C con multilib más los paquetes de desarrollo de SDL2 y SDL2_image de 32 bits, y luego ejecuta:

```sh
make -f Makefile_pc linux -j4
./pokeemerald
```

Los objetos de Linux se guardan por separado en `build/linux`, así que no interfieren con la compilación de Windows.

El ejecutable resultante es `pokeemerald`, en la raíz del repositorio.

## Ajustes de pantalla

El menú de Opciones del juego incluye una página `DISPLAY`. Los ajustes se aplican de inmediato y se guardan en `pokeemerald.cfg`; Android guarda la misma configuración en el almacenamiento privado de la app.

Las compilaciones de escritorio admiten pantalla completa, tamaño de ventana, escalado entero, VSync, visibilidad del marco, selección de fondo y volumen. Android admite visibilidad del marco, selección de fondo y volumen.

## Arte del marco

Windows, Linux y Android usan los mismos recursos de marco desde la raíz del repositorio:

- `Border.png` es el marco transparente que rodea la zona de juego 3:2 centrada.
- `BG.png` es el fondo predeterminado y se escala de forma independiente para llenar toda la salida.
- `BG1.png`, `BG2.png` y los siguientes archivos numerados de forma secuencial añaden fondos seleccionables después de la entrada `BG` predeterminada.

El orden del selector de fondos es `BG`, `BG 1`, `BG 2`, y así sucesivamente, seguido de `OFF` para un fondo negro liso. Los archivos numerados deben ser contiguos; por ejemplo, `BG2.png` solo se detecta si `BG1.png` también está presente.

Los fondos y el marco deben usar un lienzo de 1280x720. Mantén la abertura del marco centrada en la misma posición y con las mismas dimensiones que `Border.png` para que quede alineada con distintas relaciones de aspecto de salida.

## Guardado

Los datos de guardado se leen y se escriben en:

```text
pokeemerald.sav
```

Conserva este archivo si limpias o mueves la compilación.

## Motor voxel (experimental)

Este repositorio incluye un renderizador voxel 2.5D experimental. En lugar de dibujar mapas de tiles 2D planos, el motor extrapola la colisión y los metadatos de los mapas de Pokémon a un entorno 3D con conexiones fluidas entre mapas, agrupación de estructuras y cortes dinámicos de cámara.

Para ejecutar el juego en modo voxel en Linux, pasa la opción `--voxel`:

```sh
./pokeemerald --voxel
```

Para activar una cámara 3D libre en primera persona en lugar de la cámara isométrica fija que sigue al jugador, pulsa `F7` en el juego mientras estés en modo voxel. Usa `W`/`A`/`S`/`D` para moverte y `Space`/`Shift` para subir/bajar.

## Compilación para Android

El proyecto de Android apunta a la API 36 y a `armeabi-v7a`. La ABI de 32 bits es necesaria por la disposición actual de punteros del juego. Se requieren Android SDK 36, NDK `26.3.11579264`, CMake 3.22.1 y un JDK compatible.

Inicializa SDL2 y aplica el parche del ciclo de vida de Android una sola vez después de clonar:

```sh
git submodule update --init --recursive
git -C android/SDL2 apply ../patches/sdl2-android-lifecycle.patch
```

Configura `JAVA_HOME` y `ANDROID_HOME`, y luego compila con el wrapper de Gradle de SDL2:

```sh
android/SDL2/android-project/gradlew -p android :app:assembleDebug
```

Instala el APK de depuración en un dispositivo conectado con:

```sh
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

Los guardados de Android se almacenan en el almacenamiento privado con escritura de la app. Windows y Linux siguen usando `pokeemerald.sav` en el directorio de trabajo.

Android incluye una superposición multitáctil con etiquetas para la cruceta, A, B, Start, Select, L y R.

## Proyecto original (upstream)

Este repositorio se basa en la decompilación de Pokémon Emerald. El proyecto original compila la siguiente ROM:

- `pokeemerald.gba`
- SHA-1: `f3ae088181bf583e55daf962a92bb46f4f1d07b7`

Consulta [INSTALL.md](INSTALL.md) para la configuración original de la decompilación y [pret.github.io](https://pret.github.io/) para otros proyectos de pret.

## Aviso legal

Pokémon y Pokémon Emerald son marcas registradas de Nintendo, Creatures Inc. y GAME FREAK inc. Este es un proyecto no oficial hecho por fans y no está afiliado ni respaldado por esas empresas.

La licencia acotada en [LICENSE](LICENSE) se aplica únicamente a las modificaciones originales del port multiplataforma aportadas a través de este fork. No relicencia el código original (upstream), los componentes de terceros ni los recursos del juego protegidos por derechos de autor.

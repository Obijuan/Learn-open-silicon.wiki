>[!NOTE]
> Toda la información se ha recopilado en este [Tutorial de Magic](https://obijuan.github.io/Tutorial-Magic/)  

# Introducción

Notas y pruebas en sucio sobre las herramientas para diseño de chips (asic)

# Jueves, 13 Agosto de 2026

Quiero aprender a utilizar la herramienta magic, para el diseño de ASICs. Este es el repositorio de magic: https://github.com/RTimothyEdwards/magic

Se instala fácilmente utilizando la appimage de la última release. La que descargo es esta: [Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage](https://github.com/RTimothyEdwards/magic/releases/download/8.3.681/Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage)  

La copio al directorio `Bin` y la ejecuto

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-13_01-magic.png)  

Aparece esto:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-13_02-magic.png)  

Son dos ventanas independientes, que las he puesto una encima de otra en el pantallazo

Escribo estos comandos:

```
box 0 0 20 10
paint ndiff
```

El primer comando se lo traga, pero con el segundo optengo este mensaje de error: `Unrecognized layer: ndiff ...`
Parece que el problema está que hay que arrancar magico de esta forma, indicando que se quiere usar la tecnología sky130A:

```
./Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage -T sky130A test.mag
```

El mensaje de error que se obtiene ahora es:

```
Could not find file 'sky130A.tech' in any of these directories: [...]
```

OK.. tengo que instalar algo más... Parece que hay que instalar el open-pdk: https://github.com/fossi-foundation/open-pdks

Para instalarlo hay que compilar cosas... Estoy leyendo la información de su web: https://opencircuitdesign.com/open_pdks/
Mencionan que hay un gestor de paquetes, ciel para hacer más fácil su instalación. Este es su repositorio: https://github.com/fossi-foundation/ciel

Para instalar las herramientas necesarias voy a crear el entorno virtual de python **asic**:

```bash
obijuan@JANEL:~$ python -m venv $HOME/venv/asic
```

Entramos en el entorno virtual:

```bash
obijuan@JANEL:~$ . $HOME/venv/asic/bin/activate
(asic) obijuan@JANEL:~$
```

Instalamos ciel siguiendo las instrucciones:

```bash
(asic) obijuan@JANEL:~$ python3 -m pip install ciel
```

Se instala correctamente. Lo comprobamos:

```bash
(asic) obijuan@JANEL:~$ ciel --version
Ciel v2.6.1 ©2022-2025 Efabless Corporation and Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this program except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
(asic) obijuan@JANEL:~$
```

Vamos a comprobar todos los pdks precompilados listos para instalar:

```bash
(asic) obijuan@JANEL:~$ ciel ls-remote --pdk-family sky130
Pre-built sky130 PDK versions
├── 026824c7969ce6f4fc9678e6ca04b0a06a596c4b (2026.08.04)
├── f6eeac7dad085ffcc829ccfd721f7b4ce39edcf7 (2026.07.14)
├── d658698bd8bcf4e05fc7b5991a701247ba0d744c (2026.07.04)
[...]
```

Comprobamos los que están instalados:

```bash
(asic) obijuan@JANEL:~$ ciel ls --pdk-family sky130
No PDKs installed.
(asic) obijuan@JANEL:~$
```

Ninguno. Vamos a instalar el último (2026.08.04). Hay que utilizar su hash:

```bash
(asic) obijuan@JANEL:~$ ciel enable --pdk-family sky130 026824c7969ce6f4fc9678e6ca04b0a06a596c4b
Version 026824c7969ce6f4fc9678e6ca04b0a06a596c4b not found locally, attempting 
to download…
Downloading common.tar.zst… ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
Downloading sky130_fd_io.tar.zst… ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
Downloading sky130_fd_pr.tar.zst… ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
Downloading sky130_fd_sc_hd.tar.zst… ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
Downloading sky130_fd_sc_hvl.tar.zst… ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
Downloading sky130_ml_xx_hd.tar.zst… ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
Downloading sky130_sram_macros.tar.zst… ━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
Version 026824c7969ce6f4fc9678e6ca04b0a06a596c4b enabled for the sky130 PDK.
(asic) obijuan@JANEL:~$
```
Ahora ya sí que aparece que tengo uno instalado:

```bash
(asic) obijuan@JANEL:~$ ciel ls --pdk-family sky130
In /home/obijuan/.ciel/ciel/sky130/versions:
└── 026824c7969ce6f4fc9678e6ca04b0a06a596c4b (2026.08.04) (enabled)
(asic) obijuan@JANEL:~$
```

Ahora ya sí que está el fichero `sky130A.tech` en el directorio `~/.ciel/sky130A/libs.tech/magic`

```bash
obijuan@JANEL:~/.ciel/sky130A/libs.tech/magic$ ls
bump_bond_generator  generate_fill.py     sky130A-BindKeys  sky130A.tcl
check_antenna.py     run_standard_drc.py  sky130A-GDS.tech  sky130A.tech
check_density.py     seal_ring_generator  sky130A.magicrc
obijuan@JANEL:~/.ciel/sky130A/libs.tech/magic$
```
# Sábado, 15-Agosto-2026

Voy a reproducir lo anterior, desde 0, con las herramientas ya instaladas. Partimos del directorio de este log

```bash
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$
```

Entramos en el entorno virtual: `. $HOME/venv/asic/bin/activate`

```bash
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ . $HOME/venv/asic/bin/activate
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$
```

Comprobamos que ciel sigue accesible:

```bash
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ ciel --version
Ciel v2.6.1 ©2022-2025 Efabless Corporation and Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this program except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$
```

Comprobamos que tenemos seleccionado e instalado sky130

```bash
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ ciel ls --pdk-family sky130
In /home/obijuan/.ciel/ciel/sky130/versions:
└── 026824c7969ce6f4fc9678e6ca04b0a06a596c4b (2026.08.04) (enabled)
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$
```

Lanzamos magic:

```bash
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ $HOME/Bin/Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage -T sky130A test.mag
-- # Starting Magic
```

En la consola de magic sigue apareciendo este error:

```bash
loading history file ... 3 events added
Use openwrapper to create a new GUI-based layout window
Use closewrapper to remove a new GUI-based layout window

Magic 8.3 revision 681 - Compiled on Sat Aug  8 07:04:03 UTC 2026.
Starting magic under Tcl interpreter
Using Tk console window
Using TrueColor, VisualID 0x21 depth 24
Could not find file 'sky130A.tech' in any of these directories:
         . $CAD_ROOT/magic/sys $CAD_ROOT/magic/sys/current
Failed to load technology "sky130A"
[...]
Main console display active (Tcl9.0.4 / Tk9.0.4)
% 
```

Ejecuto este comando, pasándole como argumento el fichero `sky130A.magicrc`

```bash
$HOME/Bin/Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage -rc ~/.ciel/sky130A/libs.tech/magic/sky130A.magicrc
-- # Starting Magic
```
Se lanza magic pero acaba muy rápidamente, y no me da tiempo a ver qué ha ocurrido

OK. Ya consigo lanzar magic con este comando. Hay que exportar la variable `PDK_ROOT`:

```bash
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ export PDK_ROOT=$HOME/.ciel
$HOME/Bin/Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage -rc ~/.ciel/sky130A/libs.tech/magic/sky130A.magicrc test.mag
-- # Starting Magic
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$
```

Esto es lo que sale ahora:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_01-magic.png)  

Ahora ya podemos ver en la parte de la derecha todas las capas disponibles en sky130. Este es el log que sale en la consola de tcl, para tenerlo como referencia. No aparece ningún mensaje de error y termina con el prompt:

```bash
loading history file ... 3 events added
Use openwrapper to create a new GUI-based layout window
Use closewrapper to remove a new GUI-based layout window

Magic 8.3 revision 681 - Compiled on Sat Aug  8 07:04:03 UTC 2026.
Starting magic under Tcl interpreter
Using Tk console window
Using TrueColor, VisualID 0x21 depth 24
Processing system .magicrc file
Switching to WIRING tool.
Switching to NETLIST tool.
Switching to PICK tool.
Switching to BOX tool.
Sourcing design .magicrc for technology sky130A ...
2 Magic internal units = 1 Lambda
Input style sky130(): scaleFactor=2, multiplier=2
The following types are not handled by extraction and will be treated as non-electrical types:
    ubm 
Scaled tech values by 2 / 1 to match internal grid scaling
Loading sky130A Device Generator Menu ...
New windows will not have a title caption.
New windows will not have scroll bars.
New windows will not have a border.
Repainting console in magic layout window colors
Using technology "sky130A", version 1.0.588-56-g026824c
Root cell box:
           width x height  (   llx,  lly  ), (   urx,  ury  )  area (units^2)

microns:   0.010 x 0.010   ( 0.000,  0.000), ( 0.010,  0.010)  0.000     
lambda:     1.00 x 1.00    (  0.00,  0.00 ), (  1.00,  1.00 )  1.00      
internal:      2 x 2       (     0,  0    ), (     2,  2    )  4         
Main console display active (Tcl9.0.4 / Tk9.0.4)
% 
```

Ahora es el momento de pintar una capa de difusión n. Ejecutamos estos comandos en la consola:

```
box 0 0 20 10
paint ndiff
```

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_02-magic-ndiff.png)  

En la consola de magic vemos esto:

```
% box 0 0 20 10
Root cell box:
           width x height  (   llx,  lly  ), (   urx,  ury  )  area (units^2)

microns:   0.200 x 0.100   ( 0.000,  0.000), ( 0.200,  0.100)  0.020     
lambda:    20.00 x 10.00   (  0.00,  0.00 ), ( 20.00,  10.00)  200.00    
internal:     40 x 20      (     0,  0    ), (    40,  20   )  800       
% paint ndiff
Loading DRC CIF style
%
```

Ahora metemos la capa de polisilicio para hacer el mosfet n:

```
box 8 -5 12 15
paint poly
```

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_03-magic-gate.png)  

Con esto se supone que ya tenemos un mosfet n hecho (a falta de los contactos). Vemos que hay 6 errores de DRC...

Voy a empezar otra vez desde 0... a ver si consigo ir diseñando sin errores de DRC

```bash
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ $HOME/Bin/Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage -rc ~/.ciel/sky130A/libs.tech/magic/sky130A.magicrc test1.mag
-- # Starting Magic
```

ok... tras trastear con magic ya parece que empiezo a entender un poco el funcionamiento. Voy a hacer un minitutorial, para ir aprendiendo

## Mini-tutorial magic

Arrancamos magic desde cero:

```bash
(asic) obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ $HOME/Bin/Magic-8.3.681.20260807.4432d7ec-x86_64-EL10.AppImage -rc ~/.ciel/sky130A/libs.tech/magic/sky130A.magicrc
-- # Starting Magic
```

Se nos abre esta pantalla gráfica, donde destacamos algunos elementos:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_04-magic-tutorial-ini.png)  

* **DRC**: Reglas de diseño. Inicialmente no hay diseño, y por eso no se están violando ninguna de las reglas de diseño
* **Nombre del diseño** actualmente cargado. Por defecto es **UNLOADED**
* **Tecnología**: Sky130A
* **Bloque cursor**: Zona del chip con la zona **activa**, donde afectarán los diferentes comandos que se usen

Una cosa muy importante es que los elementos de diseño dentro del chip siempre son **zonas rectangulares**. Por eso el cursor es un bloque, que puede tener las dimensiones que le demos, pero siempre es **un rectángulo**. No es posible crear otras geometrías diferentes a rectángulos

El bloque cursor lo vamos a nombre como **la caja**

Las unidades por defecto que vamos a utilizar son **micrómetros** (µm), que en magic se usa el **prefijo um**. Las dimensiones de la caja por defecto, la que aparece al inicio son de **0.010um x 0.010um**

### Haciendo zoom

Para hacer zoom pulsamos en la tecla `z`. Vemos como la caja se ve más grande

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_05-magic-tutorial-zoom-in.png)  

Para alejar el zoom (zoom out) pulsamos `shift-z`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_06-magic-tutorial-zoom-out.png)  

Podemos **centrar** la caja con la tecla `ctrl-z`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_07-magic-tutorial-center.png)  

Todas estas opciones están disponibles también desde el menú **windows**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_08-magic-tutorial-window.png)  

### Configurando el grid

Antes de empezar a diseñar vamos configurar el grid. Pinchamos en **windows** y luego **Set grid 0.05um**. Con esto establecemos la resolución de la cuadrícula en 0.05µm (50nm)

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_09-magic-tutorial-set-grid.png)  

Se activa automáticamente, y veremos la cuadrícula:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_10-magic-tutorial-grid.png)  

Si echamos el zoom hacia atrás vemos más cuadrículas

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-15_11-magic-tutorial-origen.png)  

Hay un punto negro en la esquina inferior izquierda de la caja. Indica donde se encuentra el origen de coordenadas (0, 0)  
Ahora pinchamos en la opción **windows/Snap-to-grid-on** para que la caja esté siempre sobre el grid

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_11-magic-tutorial-snap.png)  

### Midiendo el tamaño de la caja

Si pinchamos en la opción **Windows/Measure box** o apretamos la tecla `b`, nos aparecerán las dimensiones de la **caja actual** en la ventana de texto:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_12-magic-tutorial-measure.png)  

Comprobamos que son de 0.05umx0.05um (una celda del grid)

Otra forma de obtener el tamaño de la **caja** es escribiendo el comando `box`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_13-magic-tutorial-measure2.png)  

### Guardando el diseño en un fichero

Este diseño lo vamos a guardar en el fichero `mosfet-n.mag`. Para ello pinchamos en **cell/save as**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_14-magic-tutorial-save-as.png)  

Se nos abre una ventana de diálogo donde escribimos el nombre del diseño. Como vamos a construir un **mosfet N** lo llamaremos `mosfet-n`. Una vez escrito pinchamos en **ok**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_15-magic-tutorial-save-as2.png)  

Vemos en la parte superior cómo ha cambiado el nombre a **mosfet-n**. 

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_16-magic-tutorial-save-as3.png)   

También se nos ha generado el fichero `mosfet-n.mag` en el directorio de trabajo

```bash
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$ ls
images  mosfet-n.mag
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log$
```
El diseño es un fichero de texto, que podemos ver y editar:

```
magic
tech sky130A
timestamp 0
<< end >>
```

### Nuestro primer MOSFET-N

Vamos a crear nuestro primero MOSFET-N. Se hace dibujando 2 rectángulos: uno para marcar las **zonas N**, y otro para el **polisilicio** de la **puerta**. A partir de estos dos rectángulos, magic calcula los parámetros necesarios para la fabricación del mosfet

#### Dibujando una zona N mínima

La zona N mínima que podemos dibujar está determinada por el tamaño del grid, que lo hemos fichado en 0.050um x 0.050um (50nm x 50nm). Este es el tamaño que tiene la **caja** actual. Pulsamos `ctrl-z` para verlo centrado y a su mayor tamaño

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_17-magic-tutorial-zona-n-min.png)  

Nos fijamos que se cumples las reglas DRC (básicamente porque NO hay diseñado nada todavía)

Para dibujar una **zona N** en la caja actual, ejecutamos este comando: `paint ndiffusion`. Esto es lo que nos aparece en la consola de magic:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_18-magic-tutorial-zona-n-min2.png)  

En la ventana del diseño vemos que la caja se pone de color verde, y en los cuadrados del grid superior y derecho aparece un patrón de puntitulos

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_18-magic-tutorial-zona-n-min3.png)  

También observamos que el **DRC FALLA**: Hay 2 errores. Esto es debido a que NO se puede construir una zona N tan pequeña, sino que hay unas dimensiones mínima. Pero vamos a investigar sobre esto

Para ver el diseño completo, pinchamos en **windows/full view** o bien apretamos la tecla `v`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_19-magic-tutorial-zona-n-errors.png)  

Ahora se ven todas las cuadrículas nuevas. Por la parte superior hay 2 que indican que hay errores, y por la parte derecha hay otras 2 también de errores. Los patrones de relleno de estas capas se pueden ver en la parte derecha. Ahí vemos las capas `ndifussion` y `errors`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_20-magic-tutorial-zona-n-layers.png)  
 
#### Viendo los errores drc

Para ver los errores pinchamos en **Options/DRC Manager**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_21-magic-tutorial-zona-n-drc-manager.png)  

Se nos abre una ventana nueva, donde nos indica la regla que se está violando: `Diffusion width < 0.15um (diff/tap.1)`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_22-magic-tutorial-zona-n-drc-manager2.png)  

Lo que significa es que la zona de difusión N tiene unas dimensiones menores que las mínimas permitidas. Las mínimas son de 0.15um. Esto es lo que nos indican las cuadrículas de la capa de error: Al menos, tanto la anchura como la altura de la zona n tiene que ocupar 3 cuadrículas

#### Ampliando la anchura de la zona N

Vamos a solucionar primero el problema de la anchura. La anchura actual es de 0.050um, pero debe ser al menos de 0.150um. Situamos el puntero del ratón cerca de la zona donde queremos que se sitúe la **esquina superior derecha** de la **nueva caja** y pulsamos el **botón derecho del ratón**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_23-magic-tutorial-zona-n-resize.png)  

Se dibuja una **nueva caja** que mantiene la izquina inferior izquierda en el mismo sitio que antes, pero sitúa la esquina superior derecha en el nuevo punto (alineado con la cuadrícula)

Ahora pintamos la nueva zona, ejecutando el comando `paint ndiffusion`, igual que antes

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_23-magic-tutorial-zona-n-resize2.png)  

Ahora sólo queda **1 error de DRC**. Se muestra en la capa errors las cuadrículas que deberían ser zonas de difusión n, es decir, hay que ampliar la altura para que sea de al menos 0.150um

#### Ampliando la altura de la Zona N

Repetimos el proceso. Con el **botón derecho** seleccionamos el punto de la cuadrícula donde queremos que se sitúe **la esquina superior derecha** de la caja

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_24-magic-tutorial-zona-n-resize3.png)  

Y la convertimos en zona de difusión n. Ahora ya sín se cumplen las reglas DRC, y **no hay errores**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_25-magic-tutorial-zona-n-resize4.png)  

Hemos dibujado la **zona N mínima**

#### Zona N definitiva

Cuando creamos un mosfet N, la zona N tiene que ser más grande, para cumplir con todas las reglas de diseño. Su tamaño tiene que ser al menos de 0.650um x 0.450um. Así que la vamos a crear desde 0

Partimos del estado anterior, donde la caja rodea toda la zona N. Ejecutamos el comando `erase` y la zona desaparece, pero la caja sigue estando

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_26-magic-tutorial-zona-n-erase.png)  

Ahora vamos a poner una zona N de 0.65 x 0.45 (um) en el origien. Utilizamos el comando `box 0 0 0.65 0.45` seguido de `paint ndiffusion`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_27-magic-tutorial-zona-n.png)  

#### Polisilicio

Ahora hay que poner la zona de polisilicio que atraviesa la zona N, para generar las 2 zonas N, una a la izquierda y otra a la derecha, y la conexión con la puerta. Para no violar las reglas DRC, el polisilicio debe sobresalir 0.15um por arriba y por abajo

Primero marcamos la casilla donde va a estar la **esquina inferior izquierda** del polisilicio. Esto lo hacemos apretando el **botón izquierdo** del ratón

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_28-magic-tutorial-zona-n2.png)  

Se sitúa la caja actual con su esquina inferior izquierda en la cuadrícula indicada, ajustada al grid. Ahora posicionamos el ratón en la esquina superior derecha de la zona donde queremos que esté el polisicio

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_29-magic-tutorial-zona-n3.png)  

Apretamos el **botón derecho** y aparece la nueva caja

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_29-magic-tutorial-poly.png)  

Escribimos `paint polysilicon` para convertirla en la zona de polisilicio

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_30-magic-tutorial-poly2.png)  

En la pantalla gráfica vemos el polisilicio. Observamos que NO HAY ERRORES DE DRC. ¡Nuestro primer MOSFET!

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_31-magic-tutorial-poly3.png)  

En el MOSFET N hay 3 capas:

* **ndifussion**: Las 2 zonas N, que aparecen delimitadas por el polisilicio. Se dibuja una única zona N y magic calcula las dos a partir de la intersección con el polisilicio
* **polysilicon**: La capa de polisilicio que hemos dibujado. Magic calcula su intersección con la zona N y divide esta capa en dos zonas. Una de polisilio puro, que sobresale por la zona N y la zona de intersección que conforma la siguiente capa (ntransistor)
* **ntransistor**: Es la capa de intersección entre la zona N y el polisilicio. En la fabricación del chip esta zona se dopa para que haya muchos electrones libres y la puerta del transistor conduzca

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_32-magic-tutorial-mosfet-n.png)  

#### Mostrando/ocultando capas

Todas las capas definidas en la tecnología Sky130A se encuentran en el panel de la derecha, como ya hemos visto. Es posible ocultar las capas visibles, así como volver a mostrarlas. Para **ocultar** hay que pinchar en la capa correspondiente usando **el botón derecho del ratón**

En esta imagen vemos cómo se ha ocultado la capa `ntransistor`. Podemos ver que efectivamente ahora la zona N se ha dividido en 2 zonas N

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-16_33-magic-tutorial-mosfet-n-layer-off.png)  

Para volver a **visualizar** cualquier capa basta con pinchar en la capa y usar **el botón izquierdo**

# Martes, 18 de Agosto de 2026

## Mini-tutorial Magic

### Nuestro primer MOSFET-N

#### Conectando la fuente

Vamos a aprender a realizar conexiones a la fuente y el drenador, que son iguales. Ambos parten de la capa `ndiffusion`

El punto de partida es una zona N cruzada por el polisilicio, como en el apartado anterior, pero con la geometría ligeramente cambiada: más espacio en las zonas N para que quepan los contactos nuevos que vamos a añadir

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_01-magic-tutorial-mosfet-n-source0.png)  

El objetivo es **conectar la zona N de la fuente** con un **contacto metálico**, que es el que sale fuera del chip. Las conexiones están en **capas independientes** a mayor altura que el substrato. Estas capas de conexión están separadas, y son independientes. Por eso hay que añadir **contactos** entre ellas, que reciben el nombre de **vías**

La cantidad de capas de interconexión y de vías a diferentes niveles depende de la tecnología usada. Para el caso de **sky130**, que es el que estamos utilizando, la información se encuentra en una figura en este enlace de Tinytapeout: [Skywater’s 130 nm](https://tinytapeout.com/siliwiz/resistors/). Reproduzco aquí la figura para tenerla más a mano:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18-magic-tutorial-mosfet-n-sky130-map.png)  

En esta figura se definen todos los parámetros de esta tecnología, así como las diferentes capas. Como hemos visto en magic, la cosa es más compleja, y existen muchas más capas, pero en este tutorial iremos resumiento la información necesaria, para simplificarlo todo

Este es el **modelo 3D** con las capas que tenemos de partida

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_02-magic-tutorial-mosfet-n-source0-3D.svg)  

Las capas de conexionado están a diferentes niveles. Para pasar de una a otra hay que utilizar las vías. La primera capa que hay se denomina `li` en la documentación (local interconection). Su uso es para realizar conexiones locales dentro del diseño actual. Se definen conexiones locales como aquellas que NO salen al exterior. Típicamente son conexiones cortas. A nivel de fabricación se usa un material especial (Nitruro de titanio) que soporta altas temperaturas

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_03-magic-tutorial-mosfet-n-li-3D.svg)  

La capa `li` recibe el nombre de `locali` en magic. Para acceder a ella hay que colocar una **vía**. Las vías de conexión a li dependen del material que hay en la capa 0. En nuestro caso el material es tipo N y la vía tiene que ser capaz de conectarse bien a ese material. Por ello a nivel genérico estas vías, las que van del sustrato al bus `li` reciben el nombre genérico de `licon` (Conexiones a li). Pero en la práctica hay que usar tipos diferentes según el material del sustrato

Como la fuente es tipo n, tenemos que usar en magic la capa `ndcontact`, que define un **contacto** entre el sustrato y li. Magic además genera las capas intermedias necesarias para realizar este contacto, pero no necesitamos entrar en tantos detalles

Así que vamos a colocar el contacto `ndcontact`. Colocamos la caja como se indica en esta figura. El tamaño mínimo del contacto es de 4x4 cuadros del grid

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_04-magic-tutorial-mosfet-n-ndcontact1.png)  

Pinchamos con **el botón central del ratón** en la capa `ndcontact`. Nos aparece el contacto. En magic todos los contactos tiene una cruz. 

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_05-magic-tutorial-mosfet-n-ndcontact2.png)  

Además observamos que aparecen **errores de DRC**. Son debidos a que todavía NO hemos metido la capa **locali**. Nos indican que esta capa no tiene el área mínima requerida (claro, al no estar, tiene área 0), y que tampoco hay un solape entre el contacto y esta área

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_06-magic-tutorial-mosfet-n-ndcontact3.png)  

Colocamos la caja como se indica en la figura para crear la **capa locali**. Tiene que tener un tamaño lo suficientemente grande como para contener el `ndcontact` y también la vía que pondremos después para conectar con la capa metal1

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_07-magic-tutorial-mosfet-n-li1.png)  

Nos aparece la **capa locali**. Ahora ya NO hay errores de DRC

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-18_08-magic-tutorial-mosfet-n-li2.png)  

# Miércoles, 19-Agosto-2026

## Mini-tutorial Magic

### Nuestro primer MOSFET-N

#### Conectando la fuente

Ya tenemos conectada la capa `locali` con la capa `ndifussion` de nuestra fuente, a través de la vía `ndcontact`. Vamos a verificar que magic detecta que ambas capas están conectadas. Situamos el cursor dentro de la capa `locali`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_01-magic-tutorial-mosfet-n-li3.png)  

Pulsamos la tecla `s`. Se nos selecciona la parte de `locali` que llega hasta el comienzo de `ndcontact`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_02-magic-tutorial-mosfet-n-li4.png)  

Si volvemos a pulsar `s`, se seleccion la capa completa `locali` y la vía `ndcontact`. Es así porque ambas están conectadas

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_03-magic-tutorial-mosfet-n-li5.png)  

Si apretamos `s` una vez más, se selecciona también la zona N de la fuente

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_04-magic-tutorial-mosfet-n-li6.png)  

Se han selecciona todas las zonas que están conectas. Si no hubiésemos conectado la vía `ndcontact` sería capas independiente. Es una forma sencilla de comprobar que nuestro diseño está bien hecho

El siguiente paso es conectar la fuente del transistor a la **capa metálica**, porque la queremos llevar a las patas del chip para realizar pruebas. La siguiente capa de condución es `metal1` y para llegar a ella hay que colocar una **vía** en la capa `locali` que se llama `viali` (en la documentación de skywater la denomina **mcon**). NO ES POSIBLE conectar la fuente directamente a `metal1`, sino que hay que pasar obligatoriamente por `locali`

En este dibujo 3D se muestran las dos nuevas capas que necesitamos, `viali` y `metal1`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_05-magic-tutorial-mosfet-n-metal1-3D.svg)  

Vamos a crear ambas capas en magic. Antes hemos empezado colocando primero la vía, y hemos visto cómo aparecián errores de DRC porque una vía debe conectar dos capas. Ahora, para probar, vamos a colocar primero la capa `metal1`. Lo primero es dibujar la caja. Tiene que superposerse con `locali` (para que la vía que coloquemos luego entre en contacto con ambas capas) y extenderse hacia la izquierda

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_07-magic-tutorial-mosfet-n-metal1-1.png)  

Ahora pinchamos con **el botón central** sobre la capa `metal1`, para crearla

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_08-magic-tutorial-mosfet-n-metal1-2.png)  

Comprobamos que NO HAY ERRORES DRC. Si ponemos el cursor en la parte saliente de `metal1` (donde NO hay interseccion con `locali`) y apretamos la tecla `s`, veremos que NO SE SELECCIONA ningún rectangulo adicional. Esto significa que `metal1` está AISLADA. Es una capa SIN CONECTAR

Para conectar ambas capas usamos `viali`. Hacemos como siempre. Primero situamos la caja. Le damos unas dimensiones igual que la otra vía, de 4x4 con este grid

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_09-magic-tutorial-mosfet-n-metal1-3.png)  

Con el **botón central** pinchamos en `viali` para colocar la vía

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_10-magic-tutorial-mosfet-n-metal1-4.png)  

Ahora todas las capas están unidas, desde `metal1` (superior) hasta `ndiffusion` (inferior), pasando por la intermedia `locali`

Para comprobarlo situamos el cursor en la parte saliente de `metal1`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_11-magic-tutorial-mosfet-n-metal1-5.png)  

Al apretar `s` la primera vez se selecciona la parte metálica hasta llegar a `viali`. Si se aprieta una segunda vez, se selecciona toda la capa `metal1` y `viali`, y si pulsamos una tercera vez se seleccionan todas las capas: `metal1`, `locali`, `viali`, `ndcontact` y `ndiffusion`. Son todas las capas relacionadas con **la fuente** del MOSFET N

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_12-magic-tutorial-mosfet-n-metal1-6.png)  

El último paso para finalizar la conexión es **nombrar** el contacto metálico. Lo vamos a denotar como **SOURCE**. Para ello situamos el cursor en el punto de la capa metálica donde queremos colocar el nombre y pulsamos el botón izquierdo y derecho del ratón para obtener **un punto** (es un rectángulo degenerado en un punto)

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_13-magic-tutorial-mosfet-n-contact1.png)  

En la **consola** de magic escribimos el comando `label SOURCE`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_14-magic-tutorial-mosfet-n-contact2.png)  

En el diseño vemos que aparece la etiqueta SOURCE en el punto que teníamos seleccionado

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_15-magic-tutorial-mosfet-n-contact3.png)  

Si usamos la tecla `s` para seleccionar todo el nodo completo, también veremos el nombre de ese nodo: SOURCE

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_16-magic-tutorial-mosfet-n-contact4.png)  

El último paso es convertir la etiqueta en un **puerto**. Ejecutamos el comando `port make`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_17-magic-tutorial-mosfet-n-port.png)  

La etiqueta cambia a color azul para indicar que es un puerto

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_17-magic-tutorial-mosfet-n-port2.png)  

Ya está la **FUENTE** terminada

#### Conectando la puerta

Para conectar la puerta primero temos que agrandar la parte del polysilicio para que rodee por completo la vía que pondremos más adelante

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_18-magic-tutorial-mosfet-n-gate1.png)  

Lo siguiente es colocar el contacto, que se denomina `pcontact`. Lo situamos en el interior del polisilicio

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_19-magic-tutorial-mosfet-n-gate2.png)  

Y pulsamos **el botón central** del ratón

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_20-magic-tutorial-mosfet-n-gate3.png)  

Aparece la vía, pero salen errores de DRC porque todavía NO hemos colocado la capa `locali`. La añadimos a continuación, como ya sabemos

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_21-magic-tutorial-mosfet-n-gate4.png)  

Desaparecen los errores de DRC. Ahora añadimos la vía `viali` para la conexión con la capa de metal. Salen también errores de DRC porque todavía no tenemos la capa `metal1`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_22-magic-tutorial-mosfet-n-gate5.png)  

Colocamos la capa `metal1` y desaparecen los errores de DRC

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_23-magic-tutorial-mosfet-n-gate6.png)  

Por útimo ponemos la etiqueta `GATE` y la convertimos a un **puerto** ejecutando los comandos

```
label GATE
port make
```

Utilizamos la tecla `s` para seleccionar toda la puerta, y comprobar que las conexiones son correctas

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_24-magic-tutorial-mosfet-n-gate7.png)  

Así es como queda en 3D lo que llevamos construido

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_25-magic-tutorial-mosfet-n-gate-3D.svg)  

#### Conexión con el sustrato

El sustrato-p hay que sacarlo también al exterior, para conectarlo a `gnd`. Para su conexión primero hay que crear una zona con extra de portadores p que se denomina `psubstratepdiff`. Primero dibujamos la caja y luego apretamos con el **botón central del ratón** en la capa `psubstratepdiff`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_26-magic-tutorial-mosfet-n-subs-1.png)  

Aparece la capa sin ningún error de DRC

Colocamos la capa `locali`, con un tamaño igual a las aneriores. No aparecen errores de DRC

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_26-magic-tutorial-mosfet-n-subs-2.png)  

Para conectar el sustrato-p con `locali` hay que utilizar un contacto de tipo `psusbstratepcontact`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_27-magic-tutorial-mosfet-n-subs-3.png)  

Colocamos la capa `metal1` y la vía `viali`, igual que con la fuente y la puerta

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_28-magic-tutorial-mosfet-n-subs-4.png)  

Por último creamos la etiqueta `VSUBS` y la convertimos en un puerto con los comandos:

```
label VSUBS
make port
```

Comprobamos con la tecla `s` que hay conexión entre todas las capas

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_29-magic-tutorial-mosfet-n-subs-5.png)  

El sustrato P ya lo tenemos accesible desde un contacto metálico

Este es el modelo 3D de lo que llevamos hasta ahora

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_30-magic-tutorial-mosfet-n-subs-3D.svg)  

#### Conexión con el drenador

Es la misma que con la fuente. Hay que colocar una vía `ndcontact`, la capa `locali`, la vía `viali` y la capa `metal1`
Con la tecla `s` comprobamos que todas las capas del drenador están conectadas

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_31-magic-tutorial-mosfet-n-drain-1.png)  

Así es como queda el diseño final del mosfet, con la rejilla activada:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_32-magic-tutorial-mosfet-n-drain-2.png)  

Y este es el diseño final sin la rejilla

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_33-magic-tutorial-mosfet-n-drain-3.png)  

Y este es el modelo 3D final

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-19_34-magic-tutorial-mosfet-n.svg)  

# Jueves, 20-Agosto-2026

## Mini-tutorial Magic

### Nuestro primer MOSFET-N

#### Simulando el MOSFET-N

Una vez que tenemos diseñado el MOSFET-N, el siguiente paso es simularlo en **spice**. He instalado **ngspic** utilizando el comando:

```bash
sudo apt install ngspice
```

La versión instalada es:

```bash
obijuan@JANEL:~$ ngspice --version
******
** ngspice-42 : Circuit level simulation program
** Compiled with KLU Direct Linear Solver
** The U. C. Berkeley CAD Group
** Copyright 1985-1994, Regents of the University of California.
** Copyright 2001-2023, The ngspice team.
** Please get your ngspice manual from https://ngspice.sourceforge.io/docs.html
** Please file your bug-reports at http://ngspice.sourceforge.net/bugrep.html
** Creation Date: Sun Mar 31 20:15:14 UTC 2024
******
obijuan@JANEL:~$
```

Para realizar la simulación ejecutamos primero el comando `extract all`. Esto es lo que sale:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_01-magic-tutorial-mosfet-n-sim1.png)  

Este comando extrae todos los parámetros del diseño y genera el fichero `mosfet_n.ext`, que es un formato utilizado por magic. Este es su contenido, que se incluye aquí por curiosidad

```
timestamp 1787215117
version 8.3
tech sky130A
style ngspice()
scale 1000 1 500000
resistclasses 4400000 2200000 950000 3050000 120000 197000 114000 191000 120000 197000 114000 191000 48200 319800 2000000 48200 48200 12800 125 125 47 47 29 5
parameters sky130_fd_pr__nfet_01v8 l=l w=w a1=as p1=ps a2=ad p2=pd
port "DRAIN" 4 350 60 350 60 m1
port "SOURCE" 1 -110 60 -110 60 m1
port "GATE" 2 -110 180 -110 180 m1
port "VSUBS" 3 -110 -110 -110 -110 m1
node "DRAIN" 170 157.292 350 60 m1 0 0 0 0 0 0 0 0 12000 440 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 12800 480 11200 440 0 0 0 0 0 0 0 0 0 0
node "SOURCE" 170 108.157 -110 60 m1 0 0 0 0 0 0 0 0 12000 440 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 12800 480 11200 440 0 0 0 0 0 0 0 0 0 0
node "GATE" 330 310.998 -110 180 m1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 12800 660 0 0 12000 460 17600 600 0 0 0 0 0 0 0 0 0 0
substrate "VSUBS" 223 0 -110 -110 m1 0 0 0 0 0 0 0 0 0 0 10000 400 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 12800 480 11200 440 0 0 0 0 0 0 0 0 0 0
cap "DRAIN" "GATE" 9.38015
cap "GATE" "SOURCE" 71.4165
cap "DRAIN" "SOURCE" 24.8075
device msubckt sky130_fd_pr__nfet_01v8 100 0 101 1 l=40 w=120 "VSUBS" "GATE" 80 0 "SOURCE" 120 12000,440 "DRAIN" 120 12000,440
```
El siguiente paso es ejecutar estos comandos para convertir el fichero anterior al formato de spice. 

```bash
ext2spice lvs
ext2spice
``` 

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_02-magic-tutorial-mosfet-n-sim2.png)  

Se genera el fichero `mosfet_n.spice`, cuyo contenido es el siguiente:

```spice
* NGSPICE file created from mosfet_n.ext - technology: sky130A

.subckt mosfet_n SOURCE GATE VSUBS DRAIN
X0 DRAIN GATE SOURCE VSUBS sky130_fd_pr__nfet_01v8 ad=0.3 pd=2.2 as=0.3 ps=2.2 w=0.6 l=0.2
.ends
```
Se ha creado un subcircuito de spice que tiene como parámetros los 4 puertos que se han definido: `SOURCE`, `DRAIN`, `GATE` y `VSUBS`

Para comprobar el MOSFET N hay que hacer **bancos de pruebas** en spice que sitúen las tensiones correspondientes y saquen las gráficas. Vamos a realizar 2 pruebas, una para medir la corriente que atraviesa el mosfet, y la otra para sacar las familias de curvas características. En ambos circuito hay que indicar **la ruta** de la **libreria spice** (sky130.lib.spice) para la tecnología **sky130**. En mi caso está instalada en el directorio `/.ciel/sky130A/libs.tech/ngspice`

* **test_mosfet_n.spice**: Comprobación de la corriente que atraviesa el transistor

```spice
* Testbench para simular el transistor NMOS
.include "mosfet_n.spice"

* Ruta al modelo del PDK Sky130
.lib "/home/obijuan/.ciel/sky130A/libs.tech/ngspice/sky130.lib.spice" tt

* ----------------------------------------------------------
* -- Instanciar el MOSFET N
* -- El orden de los parametros debe ser el mismo indicado
* -- en el fichero mosfet_n.spice
* -----------------------------------------------------------
X1  SOURCE  GATE  VSUBS DRAIN  mosfet_n

* Tensiones aplicadas al transistor
Vss SOURCE 0 DC 0V
Vds DRAIN  0 DC 1.8V
Vgs GATE   0 DC 0V
Vsub VSUBS 0 DC 0V

* Variar Vgs desde 0V hasta 1.8V en pasos de 10mV
.dc Vgs 0 1.8 0.01

.control
run
* Mostrar la gráfica de la corriente que circula por el 
* transistor en funcion de la tension que llega por la puerta
plot -i(Vds)
.endc

.end
```

Hay que ejecutar el comando `ngspice test_mosfet_n.spice`

```bash
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log/examples/mosfet_n$ ngspice test_mosfet_n.spice 
******
** ngspice-42 : Circuit level simulation program
** Compiled with KLU Direct Linear Solver
** The U. C. Berkeley CAD Group
** Copyright 1985-1994, Regents of the University of California.
** Copyright 2001-2023, The ngspice team.
** Please get your ngspice manual from https://ngspice.sourceforge.io/docs.html
** Please file your bug-reports at http://ngspice.sourceforge.net/bugrep.html
** Creation Date: Sun Mar 31 20:15:14 UTC 2024
******

Note: No compatibility mode selected!


Circuit: * testbench para simular el transistor nmos

Doing analysis at TEMP = 27.000000 and TNOM = 27.000000

Using SPARSE 1.3 as Direct Linear Solver
 Reference value :  0.00000e+00
No. of Data Rows : 181
ngspice 1 ->
```

Esta es la gráfica que aparece:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_03-magic-tutorial-mosfet-n-sim3.png)  

* **test_mosfet_n2.spice**: Familia de curvas I-V 

```spice
* Testbench para obtener la familia de curvas I-V (Id vs Vds) para varios Vgs
.include "mosfet_n.spice"

* Ruta al PDK de Sky130
.lib "/home/obijuan/.ciel/sky130A/libs.tech/ngspice/sky130.lib.spice" tt

* ----------------------------------------------------------
* -- Instanciar el MOSFET N
* -- El orden de los parametros debe ser el mismo indicado
* -- en el fichero mosfet_n.spice
* -----------------------------------------------------------
X1  SOURCE  GATE  VSUBS DRAIN  mosfet_n

* Tensiones aplicadas al transistor
Vss  SOURCE 0 DC 0V
Vds  DRAIN  0 DC 0V
Vgs  GATE   0 DC 0V
Vsub VSUBS 0 DC 0V

* Barrido anidado DC:
* 1. Barrido principal: Variar Vds de 0V a 1.8V (pasos de 10mV)
* 2. Barrido secundario: Variar Vgs de 0.6V a 1.8V en pasos de 0.3V
.dc Vds 0 1.8 0.01 Vgs 0.6 1.8 0.3

.control
run
* Dibujar la corriente de drenador para cada curva de Vgs
plot -i(Vds) xlabel "Vds [V]" ylabel "Id [A]" title "Familia de Curvas Id vs Vds (Parametrizado por Vgs)"
.endc

.end
```
Hay que ejecutar el comando `ngspice test_mosfet_n2.spice`

```bash
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log/examples/mosfet_n$ ngspice test_mosfet_n2.spice 
******
** ngspice-42 : Circuit level simulation program
** Compiled with KLU Direct Linear Solver
** The U. C. Berkeley CAD Group
** Copyright 1985-1994, Regents of the University of California.
** Copyright 2001-2023, The ngspice team.
** Please get your ngspice manual from https://ngspice.sourceforge.io/docs.html
** Please file your bug-reports at http://ngspice.sourceforge.net/bugrep.html
** Creation Date: Sun Mar 31 20:15:14 UTC 2024
******

Note: No compatibility mode selected!


Circuit: * testbench para obtener la familia de curvas i-v (id vs vds) para varios vgs

Doing analysis at TEMP = 27.000000 and TNOM = 27.000000

Using SPARSE 1.3 as Direct Linear Solver
 Reference value :  0.00000e+00
No. of Data Rows : 905
ngspice 1 -> 
```

Esta es la gráfica que aparece:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_04-magic-tutorial-mosfet-n-sim4.png)  

El transistor está FUNCIONANDO!!!

### Formato de fabricacion GDS

Para la fabricación de los chips se necesita generar un archivo que contiene la información sobre todas las máscaras que hay que generar para la construcción de las diferentes capas del chip. Uno de los formatos utilizado es el GDS

Desde Magic podemos generar el archivo de fabricación muy fácilmente con el comando `gds write`

Como ejemplo vamos a exportar el mosfet_n. Una vez cargado en Magic, ejecutamos `gds write mosfet_n.gds`

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_05-magic-tutorial-mosfet-n-gds.png)  

Se nos genera el fichero `mosfet_n.gds`. ¡Listos para fabricar!

## Herramienta klayout

🚧 TODO 🚧  

Para visualizar los archivos GDS podemos utilizar la herramienta [Klayout](https://www.klayout.de/). Para instalarlo en Ubuntu hay que descargar el fichero `.deb` desde aquí: https://www.klayout.de/build.html

Yo he bajado la versión 0.30.10. Se instala con `sudo apt install klayout_0.30.10-1_amd64.deb`. Luego hay que ejecutar `sudo apt --fix-broken install` para que se instalen todas las dependencias

Esto es lo que aparece una vez arrancado:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_06-klayout1.png)  

Vamos a visualizar el fichero `mosfet_n.gds` generado anteriormente. Pinchamos en **File/Open** y seleccionamos el fichero

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_07-klayout2.png)  

Lo interesante de esta herramienta es que **también puede abrir los ficheros de Magic**. Abrimos el fichero `mosfet_n.mag` para comprobarlo:

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_08-klayout3.png)  

### Visualizacion en 3D

Desde Klayout también se puede visualizar el archivo .gds en 3D. Para ello hay que seguir los siguientes pasos

* Instalar el paquete **Efabless_sky130** de KLayout

Entrar en el menú en **Tools/Manage packages**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_09-klayout4.png)  

Buscar `sky130`. De los paquetes que aparecen, seleccionar **Efabless sky130** y pinchar en **Apply**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_10-klayout5.png)  

Pulsamos en **OK** 

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_11-klayout6.png)  

Se empiezan a instalar los paquetes

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_12-klayout7.png)  

Cuando se termina, pinchamos en **Close**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_13-klayout8.png)  

En el siguiente diálogo que aparece pinchamos en **YES**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_14-klayout9.png)  

Ahora vamos a la opción **Tools/2.5d View/New 2.5d script**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_15-klayout10.png)  

Desplegamos donde pone **Technology sky130**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_16-klayout11.png)  

Hacemos **doble click** en **Sky130 - D25 View**. Se nos abre un script en la pestaña **sky130**. Pinchamos en **Run script from the current tab**

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_17-klayout12.png)  

Y se nos abre la venta 3D!!. Con el ratón y los deslizanste superiores ajustamos la vista a lo que nos interese

![](https://github.com/Obijuan/Learn-open-silicon/blob/main/wiki/Log/images/2026-08-20_18-klayout13.png)  

# Lunes, 31 de Agosto de 2026

Voy a estudiar más sobre la tecnología sky130 y las celdas estándares: https://www.zerotoasiccourse.com/terminology/standardcell/

# Martes, 1 de Septiembre de 2026

Seguimos con las celdas estándares. Este es el enlace donde está toda la documentación: https://skywater-pdk.readthedocs.io/en/main/index.html

En esta url se describe la manera de nombrar las librerías de celdas: https://skywater-pdk.readthedocs.io/en/main/contents/libraries.html#library-naming

Hay muchas, de bajo consumo, alta densidad... Para el estudio nos vamos a centrar en la de alta densidad, cuyo nombre es: **sky130_fd_sc_hd**. Las letas `sc` significan `standard cell`. Las letras `hd` significan `high density`

Voy a ir buscando algunas de las celdas típicas. 

* Biestable D: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/dfxtp/README.html

El resto no las cuentro en la web, porque los enlaces están rotos (desde el curso zero2asic)

Las fuentes de la biblioteca **sky130_fd_sc_hd** están en esta URL: https://github.com/google/skywater-pdk-libs-sky130_fd_sc_hd

Parece que todas las celdas están aquí: https://github.com/google/skywater-pdk-libs-sky130_fd_sc_hd/tree/main/cells  
Cada carpeta es una celda diferente. Voy a localizar las más importantes, porque hay muchísimas!

Siiii! ya las he encontrado!

* Puerta NOT. Inversor: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/inv/README.html
  * Fuentes: https://github.com/google/skywater-pdk-libs-sky130_fd_sc_hd/tree/main/cells/inv

En el directorio de fuentes está toda la información. Ficheros verilog para las simulaciones, ficheros gds, ficheros svg con los dibujos...

El número que aparece al final indica la cantidad de puertas no en paralelo, es decir, **el fan-out** o la fueraza!

* **PUERTA AND**:
  * 2 entradas: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/and2/README.html
  * 3 entradas: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/and3/README.html
  * 4 entradas: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/and4/README.html
* **Buffer**: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/buf/README.html
* **Half adder**: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/ha/README.html
* **Majority**: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/maj3/README.html
* **Multiplexor**
  * Mux2: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/mux2/README.html
  * Mux4: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/mux4/README.html
* **Puerta NAND**:
  * Nand2: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/nand2/README.html
  * Nand3: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/nand3/README.html
  * Nand4: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/nand4/README.html
* **Puerta NOR**:
  * Nor2: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/nor2/README.html
  * Nor3: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/nor3/README.html
  * Nor4: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/nor4/README.html
* **Puerta OR**:
  * Or2: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/or2/README.html
  * Or3: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/or3/README.html
  * Or4: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/or4/README.html
* **Scan delay flop**: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/sdfxtp/README.html
* **Puerta XNOR**:
  * xnor2: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/xnor2/README.html
  * xnor3: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/xnor3/README.html
* **Puerta XOR**:
  * xor2: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/xor2/README.html
  * xor3: https://skywater-pdk.readthedocs.io/en/main/contents/libraries/sky130_fd_sc_hd/cells/xor3/README.html

# Miércoles, 2 de Septiembre de 2026

Voy a aprender más sobre LibreLane... Esta es la información que hay en la página del curso from zero to asic:

https://www.zerotoasiccourse.com/terminology/librelane/

Esta es la página en github:

https://github.com/librelane/librelane

Todos los ficheros que se generan con Librelane están explicados en este artículo:

https://www.zerotoasiccourse.com/post/librelane_output_files/

Esta es la herramienta para mostrar archivos gds en 3D:

https://github.com/trilomix/GDS3D

No tiene releases...

He encontrado el binario en sourceforge:

https://sourceforge.net/projects/gds3d/

Lo he copiado en $HOME/.local/bin

```bash
obijuan@JANEL:~$ GDS3D 

==============================================================================
GDS3D v1.8, Copyright (C) 2013 IC-Design Group, University of Twente
Created by Jasper Velner and Michiel Soer, http://icd.el.utwente.nl
Based on the gds2pov project by Roger Light, http://atchoo.org/gds2pov/
Copyright (C) 2004-2008 by Roger Light
This program comes with ABSOLUTELY NO WARRANTY. You may distribute it freely
as described in the readme.txt distributed with this file.
==============================================================================

Error: No input arguments given.

GDS3D is a program for viewing a GDSII file in 3D.
Usage: GDS3D -p process.txt -i input.gds [-t topcell] [-f] [-u] [-h] [-v]

Options
 -p		Specify process file
 -i		Input GDSII file
 -t		Specify top cell name
 -f		Fullscreen mode
 -u		Don't check GDS for update
 -h		Display this help
 -v		Verbose output

obijuan@JANEL:~$ 
```

Con este fichero de tecnología, generado con chatgpt, consigo que funcione:

* Fichero: `sky130.txt`
```
# SKY130A process definition for GDS3D v1.8
# GDS3D process-definition syntax:
# LayerStart / Layer / Datatype / Height / Thickness / RGB / Filter / Metal / Shortkey / Show / LayerEnd
#
# SKY130A GDS drawing layers used here:
#   64  nwell
#   65  diff/active
#   66  poly
#   67  li1
#   68  met1
#   69  via1
#   70  met2
#   71  via2
#   72  met3
#   73  via3
#   74  met4
#   75  via4
#   76  met5
#
# Contact layers are also included:
#   66/44 licon1
#   67/44 mcon
#
# Heights and thicknesses are approximate visualization values in nm,
# intended to give a useful 3D view rather than a sign-off-accurate
# process stack. The GDS layer/datatype mapping is the important part.

LayerStart: Substrate
Layer: 255
Datatype: 0
Height: -10000
Thickness: 10000
Red: 0.18
Green: 0.18
Blue: 0.20
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

LayerStart: Nwell
Layer: 64
Datatype: 20
Height: 0
Thickness: 500
Red: 0.45
Green: 0.20
Blue: 0.70
Filter: 0.0
Metal: 0
Shortkey: 1
Show: 1
LayerEnd

LayerStart: Diffusion
Layer: 65
Datatype: 20
Height: 500
Thickness: 180
Red: 0.20
Green: 0.75
Blue: 0.25
Filter: 0.0
Metal: 0
Shortkey: 2
Show: 1
LayerEnd

LayerStart: Poly
Layer: 66
Datatype: 20
Height: 680
Thickness: 180
Red: 0.90
Green: 0.15
Blue: 0.15
Filter: 0.0
Metal: 0
Shortkey: 3
Show: 1
LayerEnd

LayerStart: Licon1
Layer: 66
Datatype: 44
Height: 860
Thickness: 100
Red: 0.95
Green: 0.55
Blue: 0.10
Filter: 0.0
Metal: 0
Shortkey: 4
Show: 1
LayerEnd

LayerStart: Li1
Layer: 67
Datatype: 20
Height: 960
Thickness: 100
Red: 0.10
Green: 0.70
Blue: 0.75
Filter: 0.0
Metal: 1
Shortkey: 5
Show: 1
LayerEnd

LayerStart: Mcon
Layer: 67
Datatype: 44
Height: 1060
Thickness: 100
Red: 0.95
Green: 0.75
Blue: 0.10
Filter: 0.0
Metal: 0
Shortkey: 6
Show: 1
LayerEnd

LayerStart: Metal1
Layer: 68
Datatype: 20
Height: 1160
Thickness: 300
Red: 0.10
Green: 0.45
Blue: 0.95
Filter: 0.0
Metal: 1
Shortkey: 7
Show: 1
LayerEnd

LayerStart: Via1
Layer: 69
Datatype: 20
Height: 1460
Thickness: 100
Red: 0.95
Green: 0.55
Blue: 0.10
Filter: 0.0
Metal: 0
Shortkey: 8
Show: 1
LayerEnd

LayerStart: Metal2
Layer: 70
Datatype: 20
Height: 1560
Thickness: 300
Red: 0.95
Green: 0.75
Blue: 0.10
Filter: 0.0
Metal: 1
Shortkey: 9
Show: 1
LayerEnd

LayerStart: Via2
Layer: 71
Datatype: 20
Height: 1860
Thickness: 100
Red: 0.75
Green: 0.20
Blue: 0.75
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

LayerStart: Metal3
Layer: 72
Datatype: 20
Height: 1960
Thickness: 300
Red: 0.65
Green: 0.35
Blue: 0.85
Filter: 0.0
Metal: 1
Show: 1
LayerEnd

LayerStart: Via3
Layer: 73
Datatype: 20
Height: 2260
Thickness: 100
Red: 0.20
Green: 0.80
Blue: 0.80
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

LayerStart: Metal4
Layer: 74
Datatype: 20
Height: 2360
Thickness: 300
Red: 0.95
Green: 0.35
Blue: 0.45
Filter: 0.0
Metal: 1
Show: 1
LayerEnd

LayerStart: Via4
Layer: 75
Datatype: 20
Height: 2660
Thickness: 100
Red: 0.85
Green: 0.55
Blue: 0.20
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

LayerStart: Metal5
Layer: 76
Datatype: 20
Height: 2760
Thickness: 400
Red: 0.25
Green: 0.85
Blue: 0.35
Filter: 0.0
Metal: 1
Show: 1
LayerEnd

# Common implant / threshold layers. They are shown thin and close to the
# active region because they are mask layers, not physical metal layers.

LayerStart: LVTN
Layer: 93
Datatype: 44
Height: 500
Thickness: 20
Red: 0.20
Green: 0.50
Blue: 1.00
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

LayerStart: HVTP
Layer: 78
Datatype: 44
Height: 500
Thickness: 20
Red: 1.00
Green: 0.30
Blue: 0.70
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

LayerStart: NSDM
Layer: 93
Datatype: 20
Height: 520
Thickness: 20
Red: 0.15
Green: 0.55
Blue: 1.00
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

LayerStart: PSDM
Layer: 94
Datatype: 20
Height: 540
Thickness: 20
Red: 1.00
Green: 0.25
Blue: 0.35
Filter: 0.0
Metal: 0
Show: 1
LayerEnd

# End of SKY130A GDS3D v1.8 process definition.
```

Se puede ver con este comando:

```bash
GDS3D -p sky130.txt -i sky130_fd_sc_hd__inv_1.gds
```
## LibreLane

LibreLane utiliza Nix... pffff... No he probado todavía la version de nix. He bajado la appimage que ya lo contiene todo. Para que funcione hay que ejecutar esto:

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

Ahora ya arranca el entorno:

```bash
obijuan@JANEL:~/Downloads$ ./librelane-devshell-x86_64.AppImage 

[nix-shell:~/Downloads]$
```

Siguiendo la documentación, ejecuto este comando:

```bash
[nix-shell:~/Downloads]$ librelane --smoke-test
[...]
```

Empieza a hacer un huevo de pruebas, y a descargarse cosas... Al final pasa el test:

```bash
[07:55:47] INFO     Smoke test passed.                           __main__.py:297
[nix-shell:~/Downloads]$
```

Las documentacion de librelane están aquí:

https://librelane.readthedocs.io/en/latest/installation/index.html

Voy a leer la información que está aquí:

https://librelane.readthedocs.io/en/latest/getting_started/newcomers/index.html

El tutorial tiene muy buena pinta....

## LibreLane: hola mundo

Voy a hacer un hola mundo de libreLane desde 0. Voy a probar a usar nix

Sigo las instrucciones de aquí:  https://librelane.readthedocs.io/en/latest/getting_started/newcomers/index.html

Nix lo tengo instalado. Lo compruebo desde una terminal:

```bash
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log/examples$ nix --version
nix (Nix) 2.34.7
obijuan@JANEL:~/Develop/Learn-open-silicon/wiki/Log/examples$
```

Sigo las instrucciones:

1. Clonamos el repositorio de LibreLane

```bash
obijuan@JANEL:~/Develop$ git clone https://github.com/librelane/librelane/
Cloning into 'librelane'...
remote: Enumerating objects: 10975, done.
remote: Counting objects: 100% (77/77), done.
remote: Compressing objects: 100% (50/50), done.
remote: Total 10975 (delta 48), reused 46 (delta 27), pack-reused 10898 (from 1)
Receiving objects: 100% (10975/10975), 33.46 MiB | 9.07 MiB/s, done.
Resolving deltas: 100% (8323/8323), done.
obijuan@JANEL:~/Develop$
```

2. Arrancamos Nix. Eso hace que se bajen/compilen todos los paquetes necesarios. Lleva su tiempo...

```bash
obijuan@JANEL:~/Develop$ nix-shell librelane/shell.nix
unpacking 'https://api.flakehub.com/f/pinned/edolstra/flake-compat/1.1.0/01948eb7-9cba-704f-bbf3-3fa956735b52/source.tar.gz' into the Git cache...
unpacking 'github:fossi-foundation/nix-eda/8f990fb77529c09e540e453cd836af9930ec58db?narHash=sha256-nSKBMGP8/ZC7qB3Lzd%2BFwM8REqOxlh8wpYDf2hlK6Gg%3D' into the Git cache...
[...]
```

* Empieza: a las 11h:36
* Termina: a las 14h:00

Madre mía... ha tardado **2h y media** más o menos!!! qué barbaridad...

```bash
[...]
building '/nix/store/2k46nal5yjciwfapq13vyznqb5h64c7z-python3-3.13.9-env.drv'...
created 514 symlinks in user environment
building '/nix/store/lxspavp5araz97npg0rn89ngg9pvyw47-devshell-env.bash.drv'...
building '/nix/store/kris1sdkaxsnq09vk0j93s777m0g9qrx-devshell-dir.drv'...
created 862 symlinks in user environment

[nix-shell:~/Develop]$
```

Las siguientes veces que lo ejecutamos ya entra directo, faltaría más:

```bash
obijuan@JANEL:~/Develop$ nix-shell librelane/shell.nix

[nix-shell:~/Develop]$
```
El tutorial indica que hay que hacer un "smoke test": `librelane --log-level ERROR --condensed --show-progress-bar --smoke-test`

```bash
[nix-shell:~/Develop]$ librelane --log-level ERROR --condensed --show-progress-bar --smoke-test
Classic - Stage 80 - Report Manufacturability ━━━━━━━━━━━━━━━━━━━━ 80/80 0:01:03
[nix-shell:~/Develop]$
```

OK. Se pasa sin problemas

# Jueves, 3 de Septiembre de 2026

## LibreLane: hola mundo

Para probar Librelane vamos a hacer el ejemplo más sencillo posible: una puerta nota. Esta es la estructura de directorio que creamos:

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples]$ tree puerta_not/
puerta_not/
├── config.json
└── inv.v

1 directory, 2 files
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples]$
```

Por un lado tenemos el diseño en verilog. Lo metemos en el fichero **inv.v**:

```verilog
module inv (
    input  wire a,
    output wire y
);

    assign y = ~a;

endmodule
```

El nombre del **top design** es `inv`

Además necesitamos un fichero de configuración en formato `json`. El que usamos inicialmente es este:

* **config.json**
```json
{
    "DESIGN_NAME": "inv",
    "VERILOG_FILES": [
        "dir::inv.v"
    ],
    "CLOCK_PORT": null,
    "PDK": "sky130A",
    "STD_CELL_LIBRARY": "sky130_fd_sc_hd"
}
```

El campo `DESIGN_NAME` se refiere a la **top entity** del verilog. Si se pone un nombre difeente a `inv` se producirá un error.  
En este fichero de configuración se indica el PDK (sky130), la librería de células estándares a usar, el nombre del fichero verilog y que NO se está usando el reloj

Para generar el fichero **GDS** a partir de este diseño se utiliza el comando: `librelane config.json`

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ librelane config.json 
[06:54:41] INFO     Starting a new run of the 'Classic' flow with the tag                         flow.py:654
                    'RUN_2026-09-03_06-54-41'.                                                               
[06:54:41] INFO     Starting…                                                               sequential.py:339
────────────────────────────────────────────── Verilator Lint ───────────────────────────────────────────────
[06:54:41] VERBOSE  Running 'Verilator.Lint' at                                                  step.py:1138
                    'runs/RUN_2026-09-03_06-54-41/01-verilator-lint'…
[...]
```

A partir de la **etapa 20** se producen errores. Así es como acaba:


```bash
─────────────────────────────────── Power Distribution Network Generation ───────────────────────────────────
[06:54:46] VERBOSE  Running 'OpenROAD.GeneratePDN' at                                            step.py:1138
                    'runs/RUN_2026-09-03_06-54-41/21-openroad-generatepdn'…                                  
[06:54:46] INFO     'PDN_CFG' not explicitly set, setting it to                              openroad.py:1481
                    /nix/store/lcvld6fc4m68z364dyg91rkipah5cj6n-python3-3.13.9-env/lib/pytho                 
                    n3.13/site-packages/librelane/scripts/openroad/common/pdn_cfg.tcl…                       
[06:54:46] VERBOSE  Logging subprocess to                                                        step.py:1338
                    'runs/RUN_2026-09-03_06-54-41/21-openroad-generatepdn/openroad-generatepdn.l             
                    og'…                                                                                     
Reading timing models for corner nom_tt_025C_1v80…                                                           
Reading timing library for the 'nom_tt_025C_1v80' corner at                                                  
'/home/obijuan/.ciel/ciel/sky130/versions/8afc8346a57fe1ab7934ba5a6056ea8b43078e71/sky130A/libs.ref/sky130_fd
_sc_hd/lib/sky130_fd_sc_hd__tt_025C_1v80.lib'…                                                               
Reading OpenROAD database at                                                                                 
'/home/obijuan/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not/runs/RUN_2026-09-03_06-54-41/19-openro
ad-tapendcapinsertion/inv.odb'…                                                                              
Reading design constraints file at                                                                           
'/nix/store/lcvld6fc4m68z364dyg91rkipah5cj6n-python3-3.13.9-env/lib/python3.13/site-packages/librelane/script
s/base.sdc'…                                                                                                 
[06:54:46] WARNING  [STA-0366] port '__VIRTUAL_CLK__' not found.                              openroad.py:314
[INFO] Using clock __VIRTUAL_CLK__…                                                                          
[INFO] Setting output delay to: 2.0                                                                          
[INFO] Setting input delay to: 2.0                                                                           
[06:54:46] WARNING  [STA-0366] port '__VIRTUAL_CLK__' not found.                              openroad.py:314
[INFO] Setting load to: 0.033442                                                                             
[INFO] Setting clock uncertainty to: 0.25                                                                    
[INFO] Setting clock transition to: 0.1499999999999999944488848768742172978818416595458984375                
[06:54:46] WARNING  [STA-0419] transition time can not be specified for virtual clocks.       openroad.py:314
[INFO] Setting timing derate to: 5.0%                                                                        
[06:54:46] WARNING  [STA-0450] virtual clock __VIRTUAL_CLK__ can not be propagated.           openroad.py:314
[INFO] Setting global connections...                                                                         
[INFO ODB-0403] 0 connections made, 0 conflicts skipped.                                                     
[06:54:46] ERROR    [PDN-0185] Insufficient width (2.30 um) to add straps on layer met4 in    openroad.py:312
                    grid "stdcell_grid" with total strap width 4.9 um and offset 16.3 um.                    
PDN-0185                                                                                                     
Classic - Stage 21 - Generate PDN ━━━━━━━━━━╺━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 20/80 0:00:05
[06:54:46] WARNING  The following warnings were generated by the flow:                            flow.py:699
[06:54:46] WARNING  [OpenROAD.CheckSDCFiles] 'PNR_SDC_FILE' is not defined. Using generic         flow.py:701
                    fallback SDC for OpenROAD PnR steps.                                                     
[06:54:46] WARNING  [OpenROAD.CheckSDCFiles] 'SIGNOFF_SDC_FILE' is not defined. Using generic     flow.py:701
                    fallback SDC for OpenROAD PnR steps.                                                     
[06:54:46] WARNING  [OpenROAD.Floorplan] [STA-0366] port '__VIRTUAL_CLK__' not found. (and 7      flow.py:701
                    similar warnings)                                                                        
[06:54:46] WARNING  [OpenROAD.Floorplan] [STA-0419] transition time can not be specified for      flow.py:701
                    virtual clocks. (and 3 similar warnings)                                                 
[06:54:46] WARNING  [OpenROAD.Floorplan] [STA-0450] virtual clock __VIRTUAL_CLK__ can not be      flow.py:701
                    propagated. (and 3 similar warnings)                                                     
[06:54:46] ERROR    The following error was encountered while running the flow:               __main__.py:189
                    OpenROAD.GeneratePDN failed with the following errors:                                   
                    [PDN-0185] Insufficient width (2.30 um) to add straps on layer met4 in                   
                    grid "stdcell_grid" with total strap width 4.9 um and offset 16.3 um.                    
[06:54:46] ERROR    LibreLane will now quit.                                                  __main__.py:190
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ 
```

Cuando termina de ejecutarse librelane, con o sin errores, se genera el directorio `runs`:

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ ls
config.json  inv.v  runs
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$
```

y dentro se encuentra otro directorio con TODOS los detalles de la ejecución, fase a fases:

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ ls runs
RUN_2026-09-03_06-54-41
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$
```

Echamos un vistazo a ese directorio:

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ ls runs/RUN_2026-09-03_06-54-41/
01-verilator-lint                   10-openroad-checksdcfiles           19-openroad-tapendcapinsertion
02-checker-linttimingconstructs     11-openroad-checkmacroinstances     20-odb-addpdnobstructions
03-checker-linterrors               12-openroad-staprepnr               21-openroad-generatepdn
04-checker-lintwarnings             13-openroad-floorplan               error.log
05-yosys-jsonheader                 14-openroad-dumprcvalues            flow.log
06-yosys-synthesis                  15-odb-checkmacroantennaproperties  resolved.json
07-checker-yosysunmappedcells       16-odb-setpowerconnections          tmp
08-checker-yosyssynthchecks         17-odb-manualmacroplacement         warning.log
09-checker-netlistassignstatements  18-openroad-cutrows
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$
```

El error concreto se encuentra en el fichero `error.log`

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ cat runs/RUN_2026-09-03_06-54-41/error.log 
[PDN-0185] Insufficient width (2.30 um) to add straps on layer met4 in grid "stdcell_grid" with total strap width 4.9 um and offset 16.3 um.
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$
```
### Solucionando errores

El error es debido a que una única puerta not tiene unas dimensiones muy pequeñas. Hay que utilizar un fichero de configuración un poco más complejo:

* **config.json**

```json
{
    "DESIGN_NAME": "inv",
    "VERILOG_FILES": [
        "dir::inv.v"
    ],
    "CLOCK_PORT": null,
    "DESIGN_IS_CORE": true,
    "FP_SIZING": "absolute",
    "DIE_AREA": "0 0 60 60",
    "CORE_AREA": "10 10 50 50",
    "PDK": "sky130A",
    "STD_CELL_LIBRARY": "sky130_fd_sc_hd"
}
```

Repetimos el proceso pero con el **nuevo fichero de configuración**

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ librelane config.json 
[07:15:17] INFO     Loading the design configuration file has generated the following warnings: config.py:740
[...]
─────────────────────────────── Report Manufacturability (DRC, LVS, Antenna) ────────────────────────────────
[07:15:55] VERBOSE  Running 'Misc.ReportManufacturability' at                                    step.py:1138
                    'runs/RUN_2026-09-03_07-15-17/76-misc-reportmanufacturability'…                          
* Antenna
Passed ✅

* LVS
Passed ✅

* DRC
Passed ✅

[07:15:55] INFO     Saving views to                                                              state.py:209
                    '/home/obijuan/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not/runs/             
                    RUN_2026-09-03_07-15-17/final'…                                                          
[07:15:55] INFO     Flow complete.
```

En esta parte final vemos que pasa todas las últimas comprobaciones para su fabricación, y que se ha generado el directorio `final` con toda la información

El log finaliza mostrando algunos warnings:

```bash
Classic - Stage 80 - Report Manufacturability ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 80/80 0:00:38
[07:15:55] WARNING  The following warnings were generated by the flow:                            flow.py:699
[07:15:55] WARNING  [OpenROAD.CheckSDCFiles] 'PNR_SDC_FILE' is not defined. Using generic         flow.py:701
                    fallback SDC for OpenROAD PnR steps.                                                     
[07:15:55] WARNING  [OpenROAD.CheckSDCFiles] 'SIGNOFF_SDC_FILE' is not defined. Using generic     flow.py:701
                    fallback SDC for OpenROAD PnR steps.                                                     
[07:15:55] WARNING  [OpenROAD.Floorplan] [STA-0366] port '__VIRTUAL_CLK__' not found. (and 43     flow.py:701
                    similar warnings)                                                                        
[07:15:55] WARNING  [OpenROAD.Floorplan] [STA-0419] transition time can not be specified for      flow.py:701
                    virtual clocks. (and 21 similar warnings)                                                
[07:15:55] WARNING  [OpenROAD.Floorplan] [STA-0450] virtual clock __VIRTUAL_CLK__ can not be      flow.py:701
                    propagated. (and 23 similar warnings)                                                    
[07:15:55] WARNING  [OpenROAD.Floorplan] [IFP-0028] Core area lower left (10.000, 10.000) snapped flow.py:701
                    to (10.120, 10.880).                                                                     
[07:15:55] WARNING  [OpenROAD.RepairDesignPostGPL] [STA-1140]                                     flow.py:701
                    /home/obijuan/.ciel/ciel/sky130/versions/8afc8346a57fe1ab7934ba5a6056ea8b4307            
                    8e71/sky130A/libs.ref/sky130_fd_sc_hd/lib/sky130_fd_sc_hd__tt_025C_1v80.lib              
                    line 1, library sky130_fd_sc_hd__tt_025C_1v80 already exists. (and 11 similar            
                    warnings)                                                                                
[07:15:55] WARNING  [OpenROAD.RepairDesignPostGPL] [RSZ-0020] found 2 floating nets.              flow.py:701
[07:15:55] WARNING  [OpenROAD.CTS] No CLOCK_NET (or CLOCK_PORT) specified. CTS cannot be          flow.py:701
                    performed. Returning state unaltered…                                                    
[07:15:55] WARNING  [OpenROAD.DetailedRouting] [DRT-0349] LEF58_ENCLOSURE with no CUTCLASS is not flow.py:701
                    supported. Skipping for layer mcon (and 9 similar warnings)                              
[07:15:55] WARNING  [Checker.WireLength] Threshold for Threshold-surpassing long wires is not     flow.py:701
                    set. The checker will be skipped.                                                        
[07:15:55] WARNING  [OpenROAD.IRDropReport] 'VSRC_LOC_FILES' was not given a value, which may     flow.py:701
                    make the results of IR drop analysis inaccurate. If you are not integrating a            
                    top-level chip for manufacture, you may ignore this warning, otherwise, see              
                    the documentation for 'VSRC_LOC_FILES'.                                                  
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$
```

Ahora dentro del directorio `runs/RUN_2026-09-03_07-15-17/` aparecen 76 subdirectorios, uno por cada etapa, y lo más importante, el directorio `final`

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ ls runs/RUN_2026-09-03_07-15-17/
01-verilator-lint                   29-odb-writeverilogheader         57-magic-streamout
02-checker-linttimingconstructs     30-checker-powergridviolations    58-klayout-streamout
03-checker-linterrors               31-openroad-stamidpnr             59-klayout-render
04-checker-lintwarnings             32-openroad-repairdesignpostgpl   60-magic-writelef
05-yosys-jsonheader                 33-odb-manualglobalplacement      61-odb-checkdesignantennaproperties
06-yosys-synthesis                  34-openroad-detailedplacement     62-klayout-xor
07-checker-yosysunmappedcells       35-openroad-cts                   63-checker-xor
08-checker-yosyssynthchecks         36-openroad-stamidpnr-1           64-magic-drc
09-checker-netlistassignstatements  37-openroad-resizertimingpostcts  65-klayout-drc
10-openroad-checksdcfiles           38-openroad-stamidpnr-2           66-checker-magicdrc
11-openroad-checkmacroinstances     39-openroad-globalrouting         67-checker-klayoutdrc
12-openroad-staprepnr               40-openroad-checkantennas         68-magic-spiceextraction
13-openroad-floorplan               41-odb-diodesonports              69-checker-illegaloverlap
14-openroad-dumprcvalues            42-openroad-repairantennas        70-netgen-lvs
15-odb-checkmacroantennaproperties  43-openroad-stamidpnr-3           71-checker-lvs
16-odb-setpowerconnections          44-openroad-detailedrouting       72-checker-setupviolations
17-odb-manualmacroplacement         45-odb-removeroutingobstructions  73-checker-holdviolations
18-openroad-cutrows                 46-openroad-checkantennas-1       74-checker-maxslewviolations
19-openroad-tapendcapinsertion      47-checker-trdrc                  75-checker-maxcapviolations
20-odb-addpdnobstructions           48-odb-reportdisconnectedpins     76-misc-reportmanufacturability
21-openroad-generatepdn             49-checker-disconnectedpins       error.log
22-odb-removepdnobstructions        50-odb-reportwirelength           final
23-odb-addroutingobstructions       51-checker-wirelength             flow.log
24-openroad-globalplacementskipio   52-openroad-fillinsertion         resolved.json
25-openroad-ioplacement             53-odb-cellfrequencytables        tmp
26-odb-customioplacement            54-openroad-rcx                   warning.log
27-odb-applydeftemplate             55-openroad-stapostpnr
28-openroad-globalplacement         56-openroad-irdropreport
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$
```

Echamos un vistazo al directorio `final`:

```bash
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$ ls runs/RUN_2026-09-03_07-15-17/final/
def  json_h       lef  mag      metrics.csv   nl   pnl     sdc  spef   vh
gds  klayout_gds  lib  mag_gds  metrics.json  odb  render  sdf  spice
[nix-shell:~/Develop/Learn-open-silicon/wiki/Log/examples/puerta_not]$
```

Ahí se encuentran TODOS los detalles de la fabricación y la información


🚧 TODO 🚧 
* https://www.zerotoasiccourse.com/post/3drendering/
* Interactive GDS viewer: https://gds-viewer.tinytapeout.com/
* https://github.com/TinyTapeout/tinytapeout_gds_viewer
* Conversion de gds a stl: https://github.com/mbalestrini/gdsiistl





# Cave Story 3D - Spanish Fan Translation

Traducción al español hecha por fans para **Cave Story 3D** (**Nintendo 3DS**, versión **USA v1.0**, Title ID `000400000004A100`), diseñada para cargarse mediante **LayeredFS** tanto en el emulador **Azahar** como en consolas **Nintendo 3DS** modificadas con **Luma3DS**.

> **Aviso legal:** Este repositorio **no** contiene la ROM del juego (`.cci`, `.3ds`, `.cia`, `.cxi`) ni archivos originales sin modificar protegidos por derechos de autor. Necesitas tu propia copia legal del juego para usar y probar la traducción.

---

## Compatibilidad

| Dato | Detalle |
| :--- | :--- |
| **Juego / Región** | *Cave Story 3D* — **USA v1.0** (`000400000004A100`) |
| **Formatos de ROM base** | `.cci`, `.3ds`, `.cia`, `.cxi` (cualquier formato de la versión USA) |
| **Plataformas de prueba / uso** | **Azahar** (PC / Android) y **Nintendo 3DS** (con Luma3DS) |
| **Método de carga** | **LayeredFS** (solo archivos de script `.sjs` traducidos) |
| **Licencia del proyecto** | **CC BY-NC-SA 4.0** |

---

## Instalación

### En el emulador Azahar
1. Descarga o clona este repositorio y localiza la carpeta `000400000004A100`.
2. En **Azahar**, haz clic derecho sobre **Cave Story 3D** y selecciona **Abrir ubicación de mods** (*Open Mods Location*).
3. Copia la carpeta `romfs` de `000400000004A100` dentro de la carpeta de mods del juego (`...\mods\000400000004A100\romfs\...`).
4. Inicia el juego en **Azahar** para comprobar los diálogos traducidos.

### En consola Nintendo 3DS (Luma3DS)
1. Asegúrate de tener **Enable game patching** activado en la configuración de **Luma3DS** (manteniendo `Select` al encender la consola).
2. Copia la carpeta `000400000004A100` dentro de `sd:/luma/titles/` en la tarjeta SD de tu consola.
3. Inicia el juego en la 3DS.

---

## Guía rápida para colaboradores y edición de `.sjs`

Los archivos `.sjs` contienen los scripts y diálogos en texto plano de **Cave Story 3D** (USA v1.0). Al dumpearlos aparecen en **UTF-8 sin BOM**, pero el motor del juego los lee internamente como **ANSI**.

### Flujo de trabajo
1. **Haz una copia de seguridad** del `.sjs` original antes de modificarlo.
2. **Abre el `.sjs` en un editor de texto con control de codificación** (como Notepad++ o VS Code) y traduce únicamente los textos visibles sin alterar comandos ni etiquetas del script.
3. **Respeta los límites de la caja de diálogo** (ver tabla abajo) para evitar cortes o desplazamientos incómodos.
4. **Limpia caracteres residuales:** Si al convertir o editar notas símbolos extraños o caracteres ocultos (como un `Â` colado junto a `¿` o signos mal convertidos), bórralos de inmediato antes de guardar.
5. **Guarda o exporta el archivo en ANSI:** Cambia la codificación a **ANSI** al finalizar la edición para que el motor lea los bytes tal como espera.
6. **Prueba en el juego:** Coloca el archivo dentro de `000400000004A100/romfs/...` en **Azahar** o **Luma3DS** y revisa el resultado en pantalla.

### Límites de la caja de texto
El cuadro de diálogo no ajusta los saltos de línea automáticamente (`word wrap`), por lo que debes dividir las líneas manualmente respetando estas medidas:

| Tipo de diálogo / eje | Límite recomendado | Comportamiento en pantalla |
| :--- | :--- | :--- |
| **Horizontal (sin retrato/cara)** | Máximo **34 caracteres** por línea | Si pasas de 34, el texto se corta por el borde derecho. |
| **Horizontal (con retrato/cara)** | Máximo **27 caracteres** por línea | El retrato ocupa espacio a la izquierda; si pasas de 27, el texto se corta. |
| **Vertical (líneas por caja)** | **3 líneas** visibles sin scroll | Al llegar a **4 líneas** la caja hace scroll automático (1 scroll es aceptable, pero **2 o más scrolls seguidos** dificultan la lectura; mejor divide el diálogo en dos cajas). |

### Notas técnicas adicionales
* **Fuentes / tipografías (`.tga`):** El juego ya cuenta con soporte y glifos para español, por lo que no hace falta modificar mapas de fuente `.tga`.

---

## ¿Quieres ayudar?

¡Toda ayuda es bienvenida! Puedes colaborar:
* Traduciendo y revisando archivos `.sjs`.
* Probando diálogos en **Azahar** o en **3DS** y reportando líneas cortadas, faltas de ortografía o fallos visuales.
* Documentando hallazgos de scripts, eventos o límites de texto.

Abre un *Issue* o envía un *Pull Request* con tus cambios.

---

## Licencia

Este trabajo se distribuye bajo **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.


# <p align="center"> Cave Story 3D (Nintendo 3DS) - Traducción al Español

<p align="center">
  <img width="256" height="256" alt="cs3dsptlogo" src="https://github.com/edwarly999plus/Cave-Story-3D-Spanish-Fan-Translation/blob/main/publish/Translation%20Logo.png" />
</p>


<!-- Insignias -->
<p align="center">
  
  <!-- Estado de traducción -->
  <img src="https://img.shields.io/badge/Estado%20de%20traducción-En%20progreso-brightgreen?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Traducción en progreso">
  
  <!-- Licencia CC BY-NC-SA 4.0 (insignia personalizada) -->
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es">
    <img src="https://img.shields.io/badge/Licencia-CC%20BY--NC--SA%204.0-lightgrey?style=for-the-badge&logo=creativecommons&logoColor=white" alt="Licencia CC BY-NC-SA 4.0">
  </a>
</p>

<p align="center">
  <a href="https://github.com/edwarly999plus/Cave-Story-3D-Spanish-Fan-Translation/releases/latest">
    <img src="https://img.shields.io/badge/DESCARGAR_PARCHE_AQUÍ-¡ÚLTIMA_VERSIÓN!-green?style=for-the-badge&logo=github" alt="Descargar Parche">
  </a>
  <br>
  <em>(Haz clic arriba para ir a la sección de descargas / Click above to go to the download section)</em>
</p>

## 🔨 Sobre El Proyecto

¡Bienvenido al repositorio del parche de traducción al español hecho por fans para **Cave Story 3D** en **Nintendo 3DS** (versión **USA v1.0**, Title ID `000400000004A100`)!

Este proyecto busca llevar la versión tridimensional del clásico a nuestro idioma mediante carga limpia con **LayeredFS**, evitando tocar archivos protegidos del juego original y facilitando la colaboración abierta en GitHub.

---

## 📥 Cómo Instalar el Parche

### **Opción A: En el emulador Azahar**
1. Descarga o clona este repositorio y localiza la carpeta `000400000004A100`.
2. En **Azahar**, haz clic derecho sobre **Cave Story 3D** y selecciona **Abrir ubicación de mods** (*Open Mods Location*).
3. Copia la carpeta `romfs` de `000400000004A100` dentro de la carpeta de mods del juego (`000400000004A100/romfs/`).
4. Inicia el juego para probar los textos traducidos.

### **Opción B: En consola Nintendo 3DS (Luma3DS)**
1. Activa **Enable game patching** en la configuración de **Luma3DS** (manteniendo `Select` al encender la consola).
2. Copia la carpeta `000400000004A100` dentro de `sd:/luma/titles/` en la tarjeta SD de tu consola.
3. Inicia **Cave Story 3D** y comprueba los cambios en pantalla.

---
  
## 🛠️ Estado del Proyecto
* **Traducción:** En progreso activo.
* **Compatibilidad:** Probado en **Azahar** y **Nintendo 3DS** (**Luma3DS**) con **LayeredFS**.
* **Título objetivo:** *Cave Story 3D* — **USA v1.0** (`000400000004A100`).

## 💻 Información Técnica
* **Scripts de diálogo:** Archivos de texto plano **`.sjs`** cargados vía **LayeredFS**.
* **Codificación:** Los archivos volcados vienen en **UTF-8 sin BOM**, pero el motor del juego los lee internamente como **ANSI**. Al terminar de editar un `.sjs`, debes exportarlo/guardarlo en **ANSI** y limpiar cualquier carácter residual.
* **Fuentes (`.tga`):** El juego ya soporta caracteres del español, por lo que no es necesario editar fuentes `.tga`.
* **Filtrado de Archivos:** Solo se incluyen archivos `.sjs` editados necesarios para la traducción.

## ⚠️ Notas de Localización
El cuadro de diálogo no ajusta el texto automáticamente (`word wrap`), por lo que debes controlar el largo y la cantidad de líneas manualmente:

* **Límite horizontal sin retrato/cara:** Máximo **34 caracteres** por línea.
* **Límite horizontal con retrato/cara:** Máximo **27 caracteres** por línea.
* **Límite vertical:** **3 líneas** visibles sin scroll. Si llegas a **4 o más líneas**, la pantalla hace scroll sola (1 scroll es tolerable, pero **2 o más scrolls** dificultan la lectura).
* **Codificación ANSI:** Limpia cualquier símbolo extraño (como un `Â` residual) antes de guardar el `.sjs` en **ANSI**.

---

## 📂 Estructura del Repositorio
Este repositorio **solo contiene archivos editados por fans**. No se distribuye ninguna parte protegida del código original:
* `/000400000004A100/romfs/**/*.sjs`: Scripts y diálogos traducidos en formato de texto plano.
* `/sjs_base`: Archivos de referencia originales sin modificar (**NO TOCAR**).
* Está **ESTRICTAMENTE PROHIBIDO** subir ROMs completas (`.cci`, `.3ds`, `.cia`, `.cxi`) ni binarios protegidos del juego.

---

### 🛠️ Reglas de Contribución y Seguridad (CODEOWNERS)

Para mantener la estabilidad del proyecto y evitar errores en el juego:

#### 1. 🛡️ Protección de Integridad (Archivos `.sjs`)
* **Comandos y estructura intactos:** No alteres, borres ni rompas comandos, etiquetas o estructura de los scripts `.sjs`.
* **Solo Traducción y Formato:** Limita tus cambios a los textos traducidos, su codificación **ANSI** y el respeto a los límites de caracteres y líneas.

#### 2. 🗂️ Estructura de Carpetas
* **`000400000004A100/romfs/` (Principal):** Carpeta donde van los archivos `.sjs` traducidos para **LayeredFS**.
* **`sjs_base/` (Backup):** Referencia original del juego. **NO SE DEBE EDITAR**.

#### 3. 🔐 Flujo de Revisión (Code Owners)
* **Revisión Obligatoria:** El usuario **@edwarly999plus** actúa como **Code Owner** del repositorio.
* **Aprobación Manual:** Todo *Pull Request* será revisado manualmente antes de integrarse a la rama principal.

#### 4. 📝 Formato de Texto
* Máximo **34 caracteres** por línea sin cara y **27 caracteres** por línea con cara.
* Máximo **3 líneas** antes del scroll automático (evita 2 o más scrolls seguidos).
* Guarda siempre el `.sjs` en **ANSI** tras limpiar caracteres residuales.

---

## ⚖️ Licencia y Legalidad   

<p align="left">
  <!-- Botón oficial de Creative Commons -->
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es">
    <img src="https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png" alt="Botón CC BY-NC-SA">
  </a>
</p>

Este proyecto se distribuye bajo la licencia **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.
* **Uso libre:** Puedes compartir y adaptar el material.
* **No Comercial:** No se permite la venta ni lucro derivado de esta traducción.
* **Créditos:** Se debe dar crédito al autor original de la traducción.
* **Compartir Igual:** Las obras derivadas deben usar esta misma licencia.

**Aviso Legal:** Este es un proyecto de fans sin fines de lucro. No estoy afiliado a Studio Pixel ni a Nicalis. Este repositorio **NO contiene la ROM completa** ni archivos protegidos por derechos de autor. Se requiere una copia legal del juego para utilizar estos archivos.

---

## 🤝 Créditos
* **Desarrollador Original:** [Studio Pixel](https://www.studiopixel.jp/) (Daisuke Amaya).
* **Editor/Port:** [Nicalis, Inc.](https://www.nicalis.com/)
* **Traducción y Edición:** [EdwarlyGamer999+](https://www.youtube.com/@EdwarlyGamer999plusxd).

---

## 👥 Créditos de Colaboradores

Este proyecto es un esfuerzo comunitario abierto a colaboradores:

* 👑 **EdwarlyGamer999+ (Admin)** - Traducción al español, pruebas en Azahar/3DS y gestión del repositorio.

> **Nota para colaboradores:** Si deseas ayudar traduciendo o revisando scripts `.sjs`, abre un *Issue* o envía un *Pull Request*.

<div align="center">
  
## **¡GRACIAS COLABORADORES!** 

<p align="center">
  <img width="64" height="64" alt="EdwarlyGamer999plus" src="https://github.com/user-attachments/assets/d8ec7815-4705-471a-954e-8ca856d51fa4" />
</p>

</div>

---

## 💬 Colaboración
Si quieres ayudar a traducir diálogos o revisar líneas y límites en **Azahar**, ¡siéntete libre de hacer un *Fork* o enviar un *Pull Request*!

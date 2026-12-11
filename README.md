<p align="center"><img src="imagenes/logo.png" width="160" alt="Logo de HE Biblio"></p>

<h1 align="center">HE Biblio — Manual de uso</h1>

<p align="center">Catálogo de tu biblioteca personal de libros y artículos · Windows · versión 0.1</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/hebiblio/raw/main/descargas/HE-Biblio-0.1.zip"><b>⬇ Descargar HE Biblio 0.1 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

---

HE Biblio arma el **catálogo de tu biblioteca digital** (PDF, EPUB, DOCX y más): lee los títulos, autores y portadas, **busca dentro del texto de los libros**, los **clasifica por temas**, encuentra los **repetidos**, **ordena los archivos en carpetas** y genera **citas APA 7**, BibTeX, RIS y **notas para Obsidian**. Es una alternativa libre a programas como Calibre (catálogo) y Zotero (citas).

> 🔒 **Regla de oro: HE Biblio nunca borra un libro.** Solo mueve archivos cuando tú lo confirmas, te muestra antes la lista de cambios y **todo movimiento se puede deshacer**. Los repetidos no se borran: se apartan en la carpeta `_REPETIDOS` para que tú decidas.

![Interfaz de HE Biblio](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [Primeros pasos: agregar tu carpeta de libros](#2-primeros-pasos-agregar-tu-carpeta-de-libros)
3. [La pantalla de trabajo](#3-la-pantalla-de-trabajo)
4. [Buscar](#4-buscar)
5. [La ficha del libro](#5-la-ficha-del-libro)
6. [Temas y sugerencias automáticas](#6-temas-y-sugerencias-automáticas)
7. [Ordenar los archivos en carpetas](#7-ordenar-los-archivos-en-carpetas)
8. [Libros repetidos](#8-libros-repetidos)
9. [Completar datos desde internet](#9-completar-datos-desde-internet)
10. [Citas y exportación](#10-citas-y-exportación)
11. [Obsidian](#11-obsidian)
12. [Atajos de teclado](#12-atajos-de-teclado)
13. [Solución de problemas](#13-solución-de-problemas)
14. [Historial de versiones](#14-historial-de-versiones)

---

## 1. Instalación

Estos pasos sirven para cualquier persona que quiera instalar HE Biblio en su propio computador.

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- Conexión a internet durante la instalación.

**Pasos**
1. **Descarga** el archivo [HE-Biblio-0.1.zip](https://github.com/hectorescamillamath/hebiblio/raw/main/descargas/HE-Biblio-0.1.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*.
3. **Descomprímelo** en una carpeta fija, por ejemplo `C:\Programas` (no lo dejes dentro del .zip). Queda la carpeta **`HEBiblio`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Instala lo que necesita el programa y crea el acceso directo **HE Biblio** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Actualizar a una versión nueva:** descarga el .zip nuevo, descomprímelo **encima** de la carpeta anterior reemplazando los archivos y vuelve a ejecutar `instalar.bat`. Tus datos no se pierden.

> Si borras el acceso directo, vuelve a crearlo con `crear_acceso_directo.bat`. Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.


## 2. Primeros pasos: agregar tu carpeta de libros

1. La primera vez, HE Biblio pregunta si quieres agregar tu carpeta de libros. También puedes hacerlo con **📁 Carpetas de la biblioteca → ➕ Agregar carpeta…** (por ejemplo `E:\BIBLIOTECA`). Puedes agregar varias carpetas.
2. HE Biblio recorre la carpeta y sus subcarpetas y lee cada libro: título, autores, número de páginas, portada, ISBN o DOI, y las primeras páginas de texto (para poder buscar dentro). Con miles de libros, la primera lectura puede tardar varios minutos; puedes cancelarla y continuar después.
3. Cuando agregues libros nuevos a la carpeta, pulsa **⟳ Actualizar catálogo** (F5): solo se leen los nuevos o los modificados.

**Formatos que reconoce:** PDF, EPUB, DJVU, MOBI, AZW3, DOCX, DOC, ODT, PPTX, TXT, MD, RTF, CHM, CBZ, CBR, PS, TEX. De los PDF y EPUB extrae portada y texto; de los demás formatos guarda la ficha con el nombre del archivo.

> **Quitar una carpeta del catálogo** solo borra las fichas de HE Biblio; los archivos siguen en tu disco.

## 3. La pantalla de trabajo

- **Izquierda, filtros:** *Todos los libros*, cada **Tema**, *Sin tema*, estado de **Lectura** (*Por leer*, *Leyendo*, *Leído*, *Consulta*), **Formato**, y *⚠ No encontrados* (libros cuyo archivo ya no está donde estaba).
- **Centro, la lista:** título, autores, año, tema, estado, valoración, formato y páginas. Clic en un encabezado para ordenar. Doble clic para **abrir el libro**. Puedes seleccionar varios con *Ctrl* o *Shift*.
- **Derecha, la ficha** del libro seleccionado.

## 4. Buscar

Escribe en la barra superior (Ctrl+F). HE Biblio busca a la vez en **título, autores, tema, etiquetas, notas y dentro del texto** de los libros. Los resultados salen ordenados por relevancia y, en la ficha, un recuadro muestra **el fragmento donde aparece la palabra**, resaltada.

- No importan las tildes ni las mayúsculas: *estadistica* encuentra *Estadística*.
- Busca palabras incompletas: *deriv* encuentra *derivada*, *derivadas*, *derivación*.
- Varias palabras buscan libros que tengan **todas**.

## 5. La ficha del libro

En la ficha corriges o completas: **título, autores** (formato `Apellido, Nombre; Apellido, Nombre`), **año, editorial, ISBN, DOI, tema, etiquetas** (separadas por comas), **estado de lectura, valoración** (★ a ★★★★★) y **notas** (para qué clase sirve, capítulos útiles…). Pulsa **💾 Guardar cambios** (también se guarda solo al pasar a otro libro). Lo que corriges a mano no se pierde al actualizar el catálogo.

Botones: **📖 Abrir**, **📂 Carpeta** (lo muestra en el Explorador), **📋 Cita APA** (la copia al portapapeles) y **🌐 Completar** (datos desde internet).

**Con varios libros seleccionados,** usa el **clic derecho** para cambiarlos todos a la vez: asignar tema, agregar etiqueta, cambiar estado, copiar citas, ordenar sus archivos o exportarlos.

## 6. Temas y sugerencias automáticas

- **Asignar a mano:** en la ficha (campo *Tema*) o con clic derecho → *Asignar tema*.
- **🏷 Sugerir temas:** HE Biblio busca palabras clave en el título y en el texto de cada libro **sin tema** y te propone uno. Verás una lista para **revisar**: desmarca lo que no quieras o cambia el tema propuesto, y pulsa *Asignar los marcados*. Para un grupo concreto: selecciónalos → clic derecho → *Sugerir tema*.
- **Organizar → Editar temas y palabras clave:** crea tus propios temas y define sus palabras. Ya vienen temas de matemáticas (Cálculo, Álgebra, Geometría, Trigonometría, Estadística y probabilidad, Ecuaciones diferenciales, Educación matemática…), educación, investigación, física, programación, literatura e historia.
- Clic derecho sobre un tema en el panel izquierdo → *Cambiar el nombre del tema*.

## 7. Ordenar los archivos en carpetas

**🗂 Ordenar archivos** reorganiza tu carpeta física:

1. Elige la **carpeta principal** (por ejemplo `E:\BIBLIOTECA`).
2. Marca **Crear una subcarpeta por tema**: cada libro va a `E:\BIBLIOTECA\<Tema>\`. Los libros sin tema se quedan donde están.
3. Elige cómo **nombrar los archivos**: `Autor - Año - Título`, `Título - Autor (Año)`, `Autor - Título`, o **no cambiar el nombre**.
4. Elige **cuáles**: los seleccionados, todos los que tienen tema o toda la biblioteca.
5. Pulsa **Ver los cambios…**: verás la lista *«Ahora está en» → «Quedará en»*. Solo si estás de acuerdo pulsa **Mover**.

Si algo no te gusta: **↶ Deshacer movimiento** (Ctrl+Z) devuelve los archivos a donde estaban y elimina las carpetas que quedaron vacías. Nunca se sobrescribe un archivo: si el nombre ya existe se agrega «(2)».

## 8. Libros repetidos

**👯 Repetidos** compara el **contenido completo** de los archivos (no solo el nombre), así que encuentra copias aunque tengan nombres distintos. Para cada libro repetido eliges **cuál copia conservar** en su sitio; las demás se **mueven** a la carpeta `_REPETIDOS` de tu biblioteca, conservando la subcarpeta de donde venían. Allí puedes revisarlas y decidir tú qué hacer con ellas. También se puede deshacer.

## 9. Completar datos desde internet

Con un libro seleccionado pulsa **🌐 Completar datos** (Ctrl+I):

- Si el libro tiene **DOI** (artículos), consulta **Crossref**.
- Si tiene **ISBN** (libros), consulta **Open Library**.
- Si no tiene ninguno, busca por **título y autor** en Open Library y te muestra varias opciones.

Eliges la opción correcta y decides si llenar **todo** o **solo los campos vacíos**. HE Biblio detecta solo el ISBN o el DOI cuando aparecen en las primeras páginas; si no, puedes escribirlo en la ficha y volver a intentar. Se necesita conexión a internet; ningún libro sale de tu computador, solo se envía el ISBN, el DOI o el título.

## 10. Citas y exportación

Menú **📤 Exportar** (los libros que se ven en la lista, o solo los seleccionados):

| Formato | Para qué |
|---|---|
| **Referencias APA 7 (.txt)** | Lista ordenada alfabéticamente para pegar en un trabajo o en tu tesis. |
| **BibTeX (.bib)** | Para LaTeX/Beamer. |
| **RIS (.ris)** | Para importar en Zotero, Mendeley o EndNote. |
| **Hoja de cálculo (.csv)** | Se abre en Excel con todos los datos del catálogo. |
| **Obsidian** | Una nota por libro (ver abajo). |

Para una sola cita: **📋 Cita APA** en la ficha.

## 11. Obsidian

**📤 Exportar → Obsidian** te pide la carpeta de tu bóveda (*vault*) y crea dentro la carpeta `Biblioteca` con:

- `Catálogo.md`: la lista de temas y una tabla con todos los libros.
- `Temas/`: una nota por tema que enlaza sus libros.
- `Libros/`: **una nota por libro** con propiedades (autores, año, tema, etiquetas, estado, valoración, ISBN, DOI y archivo), la portada, la cita APA, un enlace **📖 Abrir el libro** y tus notas del catálogo.
- `portadas/`: las imágenes de las portadas.

Cada nota de libro termina con la sección **Mis notas**. **Lo que escribas debajo de esa sección en Obsidian se conserva** cuando vuelvas a exportar; el resto de la nota se actualiza con los datos del catálogo.

## 12. Atajos de teclado

| Tecla | Acción |
|---|---|
| Ctrl+F | Ir a la búsqueda |
| F5 | Actualizar catálogo |
| Ctrl+I | Completar datos desde internet |
| Ctrl+Z | Deshacer el último movimiento de archivos |
| Doble clic | Abrir el libro |
| F1 | Este manual |

## 13. Solución de problemas

- **Un libro sale en rojo / en «No encontrados»:** el archivo se movió o se borró fuera de HE Biblio. Si lo moviste dentro de la biblioteca, **⟳ Actualizar catálogo** lo reconoce solo y conserva su ficha. Si está en otro lugar: clic derecho → *Buscar el archivo…*.
- **El título salió raro (por ejemplo «Documento1»):** algunos PDF no traen título; corrígelo en la ficha o usa *🌐 Completar datos*.
- **La búsqueda no encuentra texto de un PDF:** el PDF es escaneado (imágenes, sin texto). HE Biblio lee el texto que trae el PDF; los escaneados solo se encuentran por título, autor y notas.
- **No se pudo mover un archivo:** probablemente está abierto en otro programa; ciérralo y repite.
- **«No se pudo consultar internet»:** revisa la conexión.
- El catálogo se guarda en `biblioteca.db` dentro de la carpeta del programa. Para hacer una copia de seguridad, copia ese archivo con HE Biblio cerrado.

## 14. Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 11/12/2026 | Primera versión: catálogo de PDF, EPUB, DOCX y otros con portadas; búsqueda dentro del texto sin importar tildes; ficha editable con estado, valoración, etiquetas y notas; temas con sugerencias automáticas; ordenar archivos por tema y nombre con vista previa y deshacer; repetidos comparando el contenido, apartados en `_REPETIDOS`; datos desde Crossref y Open Library; citas APA 7, BibTeX, RIS y CSV; exportación a Obsidian que conserva tus notas. |

---

Parte de la familia de herramientas HE: [HE Video](https://github.com/hectorescamillamath/hevideo) · [HE Imagen](https://github.com/hectorescamillamath/heimagen) · [HE Animate](https://github.com/hectorescamillamath/heanimate) · [HE Rec](https://github.com/hectorescamillamath/herec) · [HE Transcribe](https://github.com/hectorescamillamath/hetranscribe) · [HE Convertir](https://github.com/hectorescamillamath/heconvertir) · [HE Biblio](https://github.com/hectorescamillamath/hebiblio)

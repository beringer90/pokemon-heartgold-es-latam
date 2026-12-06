# Pokémon Edición Oro HeartGold — Adaptación al Español Latinoamericano (NDS)

Proyecto comunitario sin fines de lucro que adapta los textos de **Pokémon Edición Oro Heart Gold (Spain)** al **español latinoamericano**, eliminando modismos de España, unificando nombres con el doblaje clásico de Hispanoamérica y cuidando el formato de pantalla para consola real.

> **Filosofía del proyecto:** Este parche es **únicamente una traducción/adaptación de texto**. **No** incluye modificaciones en el *gameplay*, balanceo, dificultad, eventos, gráficos ni correcciones de *bugs* de la versión original. Está pensado para revivir la aventura nostálgica de la forma más fiel y tradicional posible, pero con el español con el que crecimos en Hispanoamérica.

---

## Resumen de cambios

- **Movimientos y descripciones:** Adaptación de nombres de ataques al español latinoamericano y al doblaje clásico, sincronizados entre menús y combates dentro del límite de caracteres de Nintendo DS, junto con la depuración de descripciones y corrección de duplicados.
- **Objetos y descripciones:** Separación natural de nombres, eliminación de modismos peninsulares, sincronización de plurales y revisión de descripciones (concordancia de género, corrección de textos erróneos y unificación de tipos de movimientos.
- **Personajes principales y entrenadores:** Unificación de los personajes principales a sus nombres usados en Hispanoamérica a lo largo de toda la aventura.
- **Lugares y coherencia en diálogos:** Eliminación de palabras fusionadas y nombres peninsulares en el mapa, sincronizando también todas sus menciones en diálogos de NPC y descripciones.
- **Diálogos de NPC, estilo narrativo y formato en pantalla:** Pulido narrativo para evitar tonos excesivamente formales, modismos de España, calcos de hiperbatón del inglés y pasivas literales. Se adaptó el estilo de escritura a un español latinoamericano neutro, acercándose más a la obra original japonesa. Además de la reparación de saltos de línea y reajuste de diálogos largos para evitar cortes de texto en la pantalla de Nintendo DS.

---

## ROM base requerida

Este parche está diseñado exclusivamente para aplicarse sobre una copia limpia verificada por **No-Intro** de:

- **Título:** `Pokemon - Edicion Oro HeartGold (Spain).nds` (ID: `IPKS`)
- **CRC32:** `0E3670CD`
- **MD5:** `B101936AD60A33E3C06B72C6EA15A99A`
- **SHA-1:** `237CC2E34E51DC291EB61238B8E75F9E78BA1285`
- **SHA-256:** `C1C6ECFBB602CC7676B277E1C533A1EF0D80AF238FCA237E6D34AD83D230660A`

*(En Windows PowerShell puedes comprobar tu copia con `Get-FileHash "ruta\a\tu_rom.nds" -Algorithm SHA1`.)*

---

## Cómo aplicar el parche

### Opción 1: Desde el navegador (PC, Android, iOS — sin instalar programas)
1. Descarga el archivo .zip `.xdelta` más reciente desde la sección **Releases**.
2. Abre [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
3. En **ROM file**, selecciona tu copia limpia de `Pokemon - Edicion Oro HeartGold (Spain).nds` (verifica que muestre CRC32 `0E3670CD`).
4. En **Patch file**, selecciona el archivo `.xdelta` descargado.
5. Haz clic en **Apply patch** y guarda el archivo resultante.

### Opción 2: En PC con Delta Patcher (Windows / Linux / macOS)
1. Descarga [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases).
2. En **Original file**, selecciona tu copia limpia de España.
3. En **XDelta patch**, selecciona el archivo `.xdelta`.
4. Haz clic en **Apply patch**.

---

## Aviso legal / Disclaimer

- Este es un **proyecto de traducción hecho por fans, completamente gratuito y sin fines de lucro**, creado con fines educativos, culturales y de accesibilidad lingüística para jugadores de Hispanoamérica.
- **No fomentamos ni promovemos la piratería.** Este repositorio **NO contiene, aloja ni enlaza** a ROMs, archivos `.nds`, BIOS, emuladores ni ningún contenido protegido por derechos de autor.
- El archivo `.xdelta` distribuido en este proyecto contiene únicamente las diferencias binarias de los textos traducidos y **no funciona por sí solo**; requiere que el usuario disponga de un volcado (*dump*) legal obtenido de su propio cartucho original.
- **Pokémon**, **Pokémon HeartGold**, **Nintendo DS** y todos los nombres, personajes y marcas relacionadas son propiedad registrada de **Nintendo**, **Game Freak**, **Creatures Inc.** y **The Pokémon Company**. Este proyecto no está afiliado, patrocinado ni respaldado por ninguna de dichas compañías.
- Si eres titular de derechos de autor y consideras que algún material de este repositorio vulnera tus derechos, por favor abre un *issue* o contáctame para atender y retirar el contenido de inmediato.

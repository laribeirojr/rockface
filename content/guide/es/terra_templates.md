# RockFace Terra: plantillas y salida a escala (PDF, DXF, Word, DWG)

## Para qué sirve

Definir una vez lo que la empresa usa en cada obra, e imprimir a una escala exacta.

**Plantillas**:

* los datos de entrada de sondeos y ensayos nuevos;
* la salida (el diseño, la escala y el formato del perfil);
* las correspondencias de columnas de las tablas que importa;
* las columnas que exporta.

Se reúnen en **conjuntos de plantillas**. Solo el **administrador** cambia un conjunto bloqueado.

**Salida a escala**: los perfiles y las hojas de ensayo a 1:50, 1:100 o 1:200 exactos. Además de PDF y DXF, salen en
**Word** y en **DWG**.

## Antes de empezar

Nada para las plantillas. El DWG necesita el ODA File Converter, gratuito, de la Open Design Alliance, instalado por
usted.

## Paso a paso

1. En **SPT y perfil**, elija **Metros por hoja**: 20 m, 18 m o una escala exacta 1:50, 1:100 o 1:200.
2. **Perfil en PDF…**, **Perfil en DXF…**, **Perfil en Word…** y **Perfil en DWG…** escriben el perfil. La hoja de un
   ensayo de campo tiene las mismas opciones.
3. **Plantillas…** abre los conjuntos de plantillas:
   * **RockFace** es el conjunto incorporado, solo de lectura. Trae los diseños de la ABGE, las escalas, los valores
     por defecto de cono, DPT, DMT, presiómetro y veleta, y dos correspondencias de importación.
   * **Nuevo conjunto (copia)…** copia el conjunto mostrado con otro nombre.
   * Elija el **Tipo**. Seleccione una plantilla para verla como texto, edite el texto y pulse **Guardar
     plantilla…**.
   * **Administrador y bloqueo…** define el administrador y bloquea o desbloquea el conjunto.
   * **Exportar conjunto…** e **Importar conjunto…** llevan un conjunto a otros proyectos y colegas como archivo JSON.
   * **Usar**, con una plantilla de salida seleccionada, pone sus opciones en el formulario del perfil.

## Opciones

| Tipo de plantilla | Valores |
|---|---|
| Datos de entrada | `hole`: campos de un sondeo nuevo (method, diameter_mm, casing_m…); `cpt`, `dpt`, `dmt`, `pmt`, `vt`: los parámetros del ensayo |
| Salida | `scale` o `metres_per_sheet`, `curves` (abge o nspt), `n_max`, `lang`, `criterion`, `title`, `notes`, `format` (pdf, dxf, docx, dwg) |
| Correspondencia de importación | `kind` (cpt, dpt, dmt, pmt, vt, layers), `mapping` {campo: columna}, `units` {campo: unidad} |
| Exportación | `columns` de la tabla de puntos |

## Cómo funciona

* **Escala**: el eje de profundidad de una hoja mide 182 mm, así que 1:escala contiene 0,182 × escala metros (18,2 m a
  1:100). Un metro mide exactamente 1000/escala mm en el papel.
* **Word**: una página por hoja, al tamaño de la propia hoja, cada hoja una imagen de 200 dpi.
* **DWG**: el formato es cerrado, y las bibliotecas libres que lo escriben son GPL. Por eso RockFace escribe el DXF, y
  el ODA File Converter, ejecutado como programa aparte, lo convierte en DWG. RockFace busca el conversor en la
  variable `ROCKFACE_ODA`, en el PATH y en sus carpetas habituales.
* **Páginas del PDF** con el tamaño de cada hoja: perfiles A4 vertical, y el mapa A4 o A3 horizontal de la 1.8.0.
* **Conjuntos bloqueados**: solo el administrador, por el nombre de usuario del proyecto, cambia o desbloquea el
  conjunto. El conjunto propio de RockFace nunca cambia.

## Desde un script

```python
s.write_log("SP-14", "SP-14.docx", scale=100)
s.write_log("SP-14", "SP-14.dwg", scale=100)                # con el ODA File Converter
prj.new_terra_template_set("ILLUSTRATIVE firma", admin="ana", copy_of="RockFace")
prj.put_terra_template("ILLUSTRATIVE firma", "output", "Nuestro", {"scale": 100, "format": "docx"})
prj.lock_terra_templates("ILLUSTRATIVE firma", "ana", user="ana")
prj.export_terra_templates("ILLUSTRATIVE firma", "plantillas.json")
```

## Límites y problemas comunes

* "El DWG necesita el ODA File Converter…": instálelo o indique su ruta en `ROCKFACE_ODA`. El DXF funciona sin él.
* Un conjunto bloqueado rechaza cambios de quien no sea su administrador: pídaselo o haga una copia.

## Cobertura

COVERAGE GL1 (plantillas de entrada, salida, importación y exportación, conjuntos con administrador), GL4 (salida a
escala: PDF, DXF, Word; DWG por el ODA File Converter del usuario) — RockFace Terra 1.9.0.

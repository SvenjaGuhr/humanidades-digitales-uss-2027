# Humanidades digitales · Universidad San Sebastián 2027

Materiales de las dos charlas de **Dr. Svenja Guhr** (School of Information, UC Berkeley) en la *Semana de Innovación en Humanidades* de la Universidad San Sebastián, Santiago de Chile, enero de 2027.

## Las charlas

1. **Humanidades Digitales: descubrir, operacionalizar, automatizar, comunicar**
   Si pudieran leer diez mil textos a la vez, ¿qué pregunta harían? La charla presenta las humanidades digitales en cuatro pasos, con ejemplos de proyectos sobre distintas lenguas, épocas y géneros.
   Carpeta: [`charla1_humanidades_digitales/`](charla1_humanidades_digitales/)

2. **El pluralismo teórico en las humanidades numéricas**
   Anotación, teorías literarias en competencia y modelos de lenguaje.
   Carpeta: [`charla2_pluralismo_teorico/`](charla2_pluralismo_teorico/)

## Contenido del repositorio

| Carpeta | Contenido |
|---|---|
| `charla1_humanidades_digitales/` | Láminas (PDF) y figuras de la primera charla |
| `charla2_pluralismo_teorico/` | Láminas (PDF) de la segunda charla |
| `notebooks/` | Notebooks de Jupyter: oferta de cursos de humanidades digitales, y suspenso y espacio en *El terremoto de Chile* |
| `datos/` | Exportación del DH Course Registry usada en el notebook |
| `referencias.md` | Referencias citadas en las charlas |

## Explorar la oferta de cursos

El notebook [`notebooks/DHCR_humanidades_digitales.ipynb`](notebooks/DHCR_humanidades_digitales.ipynb) analiza los cursos inscritos en el [DH Course Registry](https://dhcr.clarin-dariah.eu) de CLARIN ERIC y DARIAH-EU: cursos por país, comparación entre países (por ejemplo, Alemania y España), técnicas que se enseñan, un mapa simple y una tabla de búsqueda (por ejemplo, ofertas en español o en línea).

```bash
pip install -r notebooks/requirements.txt
jupyter notebook notebooks/DHCR_humanidades_digitales.ipynb
```

En la primera celda de código se pueden cambiar los países destacados, los países comparados y el idioma de las etiquetas (`"es"` o `"en"`).

**Nota sobre los datos:** el registro incluye los cursos que las propias instituciones inscriben. Los números son un límite inferior, no un censo completo. ¿Su institución ofrece cursos de humanidades digitales? Se pueden inscribir en el registro.

## Suspenso y espacio en *El terremoto de Chile*

El notebook [`notebooks/kleist_suspenso_espacio.ipynb`](notebooks/kleist_suspenso_espacio.ipynb) reproduce el gráfico de la charla: el nivel de suspenso de cada oración de la novela corta de Heinrich von Kleist, anotado automáticamente con [SuspenseLens](https://github.com/SvenjaGuhr/Suspense_in_Shorts) y un modelo de lenguaje abierto (Qwen3.8 27B), según dos conceptos de suspenso: T1 (teoría de la incertidumbre) y T4 (concepto cotidiano). Cada valor es el promedio de tres ejecuciones. Las franjas de fondo muestran los espacios del relato (ciudad, huida, valle, iglesia, casa), igual que en el gráfico sobre el espacio doméstico.

El notebook permite además:
- cambiar las teorías, el nivel (lector o personaje), los espacios y el suavizado;
- calcular la estabilidad entre ejecuciones y el suspenso medio por espacio;
- ver las oraciones con más suspenso y el elemento que señala el modelo;
- comprobar si algún fragmento del texto quedó sin anotar.

**Datos:** las anotaciones contienen el texto completo de la traducción de Pablo Oyarzún, por lo que no se incluyen en este repositorio. Para ejecutar el notebook se necesitan los resultados de SuspenseLens (`results_kleist_es/run1`–`run3`) y el texto (`texts_es/`), con las rutas indicadas en la primera celda de código.

## Proyectos relacionados

- Suspenso en cuentos breves, anotación con varias teorías y modelos de lenguaje: [SvenjaGuhr/Suspense_in_Shorts](https://github.com/SvenjaGuhr/Suspense_in_Shorts)
- Alineación de traducciones literarias de *Forever Amber*: [SvenjaGuhr/Forever_Ambar_translation-alignment](https://github.com/SvenjaGuhr/Forever_Ambar_translation-alignment)

## Licencia

- Láminas, figuras y textos: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)
- Código y notebooks: MIT (ver [`LICENSE`](LICENSE))
- Datos del DH Course Registry: CC BY 4.0, © CLARIN ERIC & DARIAH-EU (ver [`datos/README.md`](datos/README.md))

Las imágenes de terceros que aparecen en las láminas conservan sus propias licencias, indicadas en cada lámina.

---

## English summary

Materials for two Spanish-language talks by Dr. Svenja Guhr (UC Berkeley) at Universidad San Sebastián, Santiago de Chile, January 2027: slides, figures, references, and two Jupyter notebooks. The first explores digital humanities courses listed in the CLARIN/DARIAH DH Course Registry (courses by country, country comparisons, TaDiRAH techniques, a simple map, and a search table); set `LANG = "en"` for English labels. The second reproduces a chart of automatically annotated suspense (two suspense concepts, three runs of an open-weight language model) across the settings of Heinrich von Kleist's *The Earthquake in Chile*; the annotation data are not included because they contain the full text of a copyrighted translation.

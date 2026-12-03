[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# gsc-cannibalization-finder

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`gsc-cannibalization-finder` es una herramienta de línea de comandos
gratuita y de código abierto que lee una exportación de Google Search
Console con las dimensiones de consulta y página juntas y lista las
consultas en las que dos o más URL del mismo sitio se reparten las
impresiones. Para cada una muestra cómo se dividen las impresiones y los
clics, la posición media de cada URL y una etiqueta de gravedad, y además
clasifica los pares de páginas que comparten más consultas. Funciona sin
conexión en su equipo y no envía ningún dato a ningún servidor.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

La herramienta imprime el informe en portugués de Brasil.

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos que encuentra canibalización en Google Search Console |
| Para quién es | Profesionales de SEO y propietarios de sitios que analizan datos de Google Search Console |
| Problema que resuelve | Dos o más URL del mismo sitio pueden dividir las impresiones de una consulta, y la exportación estándar de Search Console no lo muestra |
| Qué verifica | Consultas con 2+ URL, reparto de impresiones y clics, posición media por URL, nivel de gravedad, pares de URL que comparten consultas, exclusión de marca |
| Entrada | Exportación CSV de Search Console con consulta y página juntas (API, Looker Studio o exportación masiva a BigQuery) |
| Salida | Informe en la terminal, CSV, JSON, código de salida 1 con --strict cuando hay una consulta de gravedad alta |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Sin conexión en tu equipo, sin enviar datos a ningún servidor |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Google Search Console, Looker Studio, BigQuery |
| Limitaciones | No lee las páginas, así que no puede saber si dos URL responden a la misma intención |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Cuando la página de inicio, una página de servicio y una página de ubicación
aparecen para la misma consulta, el sitio puede estar compitiendo consigo
mismo: las impresiones se dividen, cada URL queda un poco más abajo de lo
que quedaría una sola URL fuerte y la página que usted quiere posicionar no
siempre es la que Google elige. La interfaz de Search Console no lo muestra
directamente, porque su exportación por defecto pone consultas y páginas en
pestañas separadas. Con las dimensiones de consulta y página juntas (API de
Search Console, Looker Studio o la exportación masiva a BigQuery), la
superposición se hace visible.

Dividir una consulta no siempre es un problema. Dos URL del mismo dominio en
la misma página de resultados pueden ser un buen resultado. Esta herramienta
señala candidatos para revisión humana; no decide qué fusionar, redirigir o
reescribir.

## Qué verifica

1. **Consultas con 2 o más URL.** Cada URL necesita al menos
   `--min-impressions` impresiones (10 por defecto) para que la consulta
   cuente, así las impresiones aisladas no generan ruido.
2. **División de impresiones y clics.** La participación (%) de cada URL
   dentro de la consulta, más la posición media de cada una, ponderada por
   impresiones cuando la misma consulta y URL aparecen en varias filas (por
   fecha o dispositivo).
3. **Gravedad.**
   - **ALTA** (alta): la segunda URL tiene al menos `--share` de las
     impresiones (20% por defecto) y las dos primeras URL están a menos de
     10 posiciones de distancia.
   - **MÉDIA** (media): solo se cumple una de esas dos condiciones.
   - **BAIXA** (baja): no se cumple ninguna.
   Estos umbrales son valores por defecto ajustables elegidos para la
   revisión, no un número oficial de Google.
4. **Pares de URL.** Qué pares de páginas comparten más consultas, cuántas
   de ellas son de gravedad alta y las impresiones involucradas.
5. **Exclusión de marca.** `--brand "term1,term2"` descarta las consultas
   que contienen esos términos, ya que las consultas de marca suelen
   mostrar varias URL a propósito.

Los nombres de columna se reconocen en inglés y en portugués ("Consultas
principais", "Página", "Cliques", "Impressões", "CTR", "Posição"), con `,`
o `;` como separador y coma o punto como separador decimal. En la
exportación masiva a BigQuery (columnas `url` y `sum_top_position`), la
posición se calcula como `sum_top_position / impressions + 1`. La columna
CTR se ignora y se recalcula a partir de clics e impresiones.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/gsc-cannibalization-finder.git
cd gsc-cannibalization-finder
```

## Uso

**1. Exporte consulta y página juntas** desde la API de Search Console,
Looker Studio o BigQuery, en CSV. El archivo necesita una columna de
consulta, una de página, impresiones y posición (los clics son opcionales).

**2. Ejecute la herramienta.**

```bash
python gsc_cannibalization_finder.py examples/gsc-export-example.csv --brand "example"
```

**3. Lea el informe.** Salida real del archivo de ejemplo de `examples/`,
que usa `example.com` y números inventados (datos ficticios). La
herramienta imprime el informe en portugués de Brasil.

```
=== gsc-cannibalization-finder: examples/gsc-export-example.csv ===
13 linha(s) lida(s), 5 consulta(s) distinta(s), 2 linha(s) de marca excluída(s)
Critério: 2+ URLs com >= 10 impressões cada | ALTA = 2ª URL >= 20% das impressões e diferença de posição < 10
4 consulta(s) dividida(s) | ALTA 2 | MÉDIA 1 | BAIXA 1 | 5 par(es) de URLs

  ALTA   "criação de sites"  3 URLs, 2.618 impr., 2ª URL com 42,8%, dif. posição 2,2
            56,5% impr.  27,9% cliques  pos.   9,4  https://example.com/
            42,8% impr.  72,1% cliques  pos.   7,2  https://example.com/servicos/criacao-de-sites/
             0,7% impr.   0,0% cliques  pos.  38,5  https://example.com/blog/quanto-custa-um-site/
  ALTA   "agência de seo em curitiba"  2 URLs, 790 impr., 2ª URL com 48,1%, dif. posição 1,6
            51,9% impr.  56,2% cliques  pos.   8,3  https://example.com/
            48,1% impr.  43,8% cliques  pos.   9,9  https://example.com/regioes/curitiba/
  MÉDIA  "consultoria de seo"  2 URLs, 1.040 impr., 2ª URL com 13,5%, dif. posição 5,9
            86,5% impr.  88,0% cliques  pos.   6,1  https://example.com/servicos/consultoria-de-seo/
            13,5% impr.  12,0% cliques  pos.  12,0  https://example.com/
  BAIXA  "quanto custa um site"  2 URLs, 2.145 impr., 2ª URL com 4,4%, dif. posição 11,4
            95,6% impr.  95,2% cliques  pos.   4,2  https://example.com/blog/quanto-custa-um-site/
             4,4% impr.   4,8% cliques  pos.  15,6  https://example.com/servicos/criacao-de-sites/

-- PARES DE URLs QUE MAIS DIVIDEM CONSULTAS --
  2 consulta(s), 1 ALTA, 3.283 impr.
      https://example.com/blog/quanto-custa-um-site/
      https://example.com/servicos/criacao-de-sites/
      ex.: criação de sites; quanto custa um site
  1 consulta(s), 1 ALTA, 2.600 impr.
      https://example.com/
      https://example.com/servicos/criacao-de-sites/
      ex.: criação de sites
  ...

(Consulta dividida nem sempre é problema: duas URLs do mesmo site na SERP podem ser bom sinal. Revisão humana decide.)
```

Los números se muestran en formato brasileño (punto para los miles, coma
para los decimales).

**4. Ajuste los umbrales** al tamaño de su sitio.

```bash
python gsc_cannibalization_finder.py export.csv --min-impressions 50 --share 30 --top 50
```

**5. Guarde el resultado** para una hoja de cálculo u otro script. `--csv`
escribe una fila por consulta y URL; `--json` escribe consultas y pares. Use
`-` para imprimir en pantalla.

```bash
python gsc_cannibalization_finder.py export.csv --csv queries.csv --json report.json
```

**6. Úsela en CI o en una tarea programada.** Con `--strict`, el código de
salida es 1 cuando hay al menos una consulta de gravedad alta.

```bash
python gsc_cannibalization_finder.py export.csv --strict
```

## Preguntas frecuentes

**¿Puedo usar la exportación por defecto de la interfaz de Search Console?**
No por sí sola. La exportación de la interfaz pone consultas y páginas en
pestañas separadas, sin el emparejamiento de consulta y página. Use la API
de Search Console, Looker Studio o la exportación masiva a BigQuery, que
pueden devolver ambas dimensiones en la misma fila.

**¿Una consulta de gravedad alta significa que debo fusionar o redirigir páginas?**
No. Significa que la consulta merece una revisión. Dos URL en la misma
página de resultados pueden ser un buen resultado, y una página de servicio
y un post del blog pueden atender intenciones distintas detrás de las mismas
palabras. La decisión queda en manos de una persona que conozca el sitio.

**¿Por qué los umbrales son 10 impresiones, 20% y 10 posiciones?**
Son valores por defecto para la revisión, no reglas de Google. Diez
impresiones filtran las apariciones aisladas, 20% significa que la segunda
URL se lleva una parte visible y 10 posiciones es más o menos una página de
resultados. Cámbielos con `--min-impressions` y `--share` para ajustarlos a
sus datos.

**¿La herramienta es gratuita y necesita conexión a internet?**
Es gratuita y de código abierto bajo la licencia MIT. Solo lee el archivo
local que usted le pasa; ningún dato sale de su equipo.

## Limitaciones

Search Console omite las consultas anonimizadas y redondea algunas cifras,
así que el resultado hereda esos vacíos. La posición media es un agregado y
oculta la variación por dispositivo, país y fecha. La herramienta no lee las
páginas, así que no puede saber si dos URL responden a la misma intención.
La exclusión de marca es una simple coincidencia de subcadena.

## Metodología

La herramienta nace de la regla de canibalización usada en
[lucasferrazseo.com](https://lucasferrazseo.com) para evitar que la página
de inicio, las páginas de servicio y las páginas de ubicación compitan por
la misma consulta, donde cada página tiene su propio término objetivo y la
superposición se verifica en los datos de Search Console. Aquí está
generalizada para uso público, sin reglas específicas del sitio.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é Google Search Console?](https://lucasferrazseo.com/glossario/google-search-console/) (entrada del glosario de Lucas Ferraz SEO): qué muestra el panel gratuito de Google (búsquedas, clics, indexación) y cómo verificar el sitio y leer cada informe.
- [Posição média do Search Console x posição vista](https://lucasferraz.com/blog/posicao-media-do-search-console/) (artículo en lucasferraz.com): por qué la posición media de Search Console difiere de la posición vista en Google: la mezcla de consultas de la página.
- [O que é palavra-chave?](https://lucasferrazseo.com/glossario/palavra-chave/) (entrada del glosario de Lucas Ferraz SEO): qué es una palabra clave, sus tipos y cómo elegir la de cada página del sitio.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [serp-overlap](https://github.com/LucasFerrazSEO/serp-overlap): CLI que compara el top 10 de dos o más búsquedas para indicar si una sola página puede atenderlas.
- [serp-dominant-type](https://github.com/LucasFerrazSEO/serp-dominant-type): CLI que propone el tipo de página dominante en el top 10 de una búsqueda.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidad de palabras clave y n-gramas más frecuentes, ajustada al portugués de Brasil.
- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Crawler respetuoso de enlaces internos: páginas huérfanas, profundidad, anclas genéricas, nofollow y redirecciones.
- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Lista verificada de herramientas de SEO gratuitas y de código abierto por tarea, con licencia y límites.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos en [GitHub Issues](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Vea [LICENSE](LICENSE).

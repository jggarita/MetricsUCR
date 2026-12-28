# MetricsUCR

Sitio web del curso **Tópicos Avanzados de Econometría**, Universidad de Costa Rica: <https://jggarita.github.io/MetricsUCR/>

| Para cambiar... | Edite |
| --- | --- |
| Página de inicio (horario, evaluación, avisos) | `index.Rmd` |
| Materiales | `Journal.Rmd` |
| Referencias | `Links.Rmd` |
| Menú y nombre del sitio | `_site.yml` |
| PDF y datos | Agregue los archivos en `materials` |

## Cómo actualizar el sitio

1. Abra `MetricsUCR.Rproj` en RStudio y edite los archivos `.Rmd`.
2. En la pestaña **Build**, haga clic en **Build Website**.
3. Haga commit y push de todos los cambios, incluida la carpeta `docs`.

No edite ni guarde nada en `docs`: esa carpeta se borra y se genera de nuevo cada vez que se construye el sitio. Los archivos de `materials` se copian ahí automáticamente.

Para enlazar un PDF: `[Notas](materials/archivo.pdf)`

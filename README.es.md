# ArqBoom Extensions

[English](README.md) · [Português](README.pt-BR.md) · **Español**

## Trabaje en su modelo BIM como piensa un arquitecto

Complementos gratuitos y de código abierto para [Blender](https://www.blender.org/) con [Bonsai](https://bonsaibim.org/). Abra cualquier piso o ambiente con un clic y trabaje con cinta de botones, navegador de proyectos y plantas limpias, siempre en el mismo archivo IFC.

![Blender 5.1+](https://img.shields.io/badge/Blender-5.1%2B-E87D0D?logo=blender&logoColor=white) ![Bonsai 0.9](https://img.shields.io/badge/Bonsai-0.9-2E9E6B) ![GPL-3.0-or-later](https://img.shields.io/badge/licencia-GPL--3.0--or--later-4772B3)

**[Instale en 3 pasos](#instalar)**

![Un piso amueblado en 3D en el Modo Rev, con la cinta arriba y el navegador de proyectos a la izquierda](images/rev-mode-3d.png)

## Cada piso en su pestaña

No más ocultar cielos rasos y losas a mano. **3D Floor Viewer** crea una pestaña 3D por piso, ya sin el cielo raso ni los pisos de arriba.

![Las pestañas de la casa entera, del piso superior y de la planta baja, y después la sala aislada](images/floor-viewer.gif)

- **Un clic por piso**, más una pestaña con el proyecto entero.
- **Aísle cualquier ambiente** desde un menú y vuelva al piso con un botón.
- **Vea todo lo que atraviesa el piso**, como chimeneas y bajantes, y oculte cualquier pieza o categoría solo en esa vista.
- **Vista isométrica del ambiente** con un clic, con los cortes en gris oscuro, como en una lámina.
- **Un solo modelo:** lo que cambia en una pestaña cambia en todas.
- **Su IFC queda intacto:** el complemento no escribe nada en el archivo.

![La sala en vista isométrica, con los cortes en gris oscuro](images/isometric-view.png)

[Más sobre 3D Floor Viewer (en inglés)](https://github.com/danielcarli/ArqBoom-Bonsai-3D-Floor-Viewer)

## Un espacio de trabajo familiar

¿Viene de otros programas BIM? **Rev Mode** añade una pestaña con la organización que ya conoce, y Bonsai hace el trabajo por debajo.

![La planta de la casa amueblada en el Modo Rev, con los muros cortados en gris oscuro](images/rev-mode-plan.png)

- **Cinta de botones** con muros, puertas, ventanas, escaleras, ambientes y más.
- **Navegador de proyectos** con plantas, vistas 3D, alzados y ambientes.
- **Plantas limpias**, en fondo blanco, con los muros cortados en gris oscuro.
- **Cantidades confiables:** el botón se pone rojo cuando el modelo cambió después del último cálculo. Guárdelas en una planilla.
- **En español, inglés y portugués.**

[Más sobre Rev Mode](https://github.com/danielcarli/ArqBoom-Bonsai-Rev-Mode/blob/main/README.es.md)

## Instalar

Necesita Blender 5.1 o posterior, con Bonsai instalado.

1. En Blender, abra **Edit > Preferences > Get Extensions**. En **Repositories**, haga clic en **+ > Add Remote Repository**.
2. Pegue esta dirección y marque **Check for Updates on Startup**:

   ```
   https://raw.githubusercontent.com/danielcarli/ArqBoom-Extensions/main/index.json
   ```

3. Busque **ArqBoom** y haga clic en **Install** en los complementos que quiera.

Desde entonces, Blender avisa cuando hay una versión nueva, y usted la actualiza ahí mismo. Para buscarla en el momento, abra el menú **v**, arriba a la derecha de **Get Extensions**, y elija **Refresh Remote**. El botón de actualizar dentro de **Repositories** solo consulta el repositorio seleccionado en la lista.

¿Ya instaló alguno desde un zip? Desinstale esa copia antes, porque dos copias entran en conflicto.

## Bueno saber

- **Privado:** ninguno de los dos usa la red. Solo el propio Blender la usa, para buscar versiones nuevas.
- **Probado:** cada versión pasa por pruebas de seguridad y de rendimiento, también con proyectos dañados, en Blender 5.3.1 con Bonsai 0.9.0, en Linux. Los límites están en la página de cada complemento.
- **Proyecto nuevo:** guarde su trabajo antes de probar y [cuéntenos](https://github.com/danielcarli/ArqBoom-Extensions/issues) qué no funcionó bien.

Software libre bajo [GPL-3.0-or-later](LICENSE), la misma licencia de Bonsai. Proyecto independiente, sin relación con Bonsai, IfcOpenShell ni la Blender Foundation. La casa de las imágenes es inventada.

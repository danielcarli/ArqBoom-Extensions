# ArqBoom Extensions

**English** · [Português](README.pt-BR.md) · [Español](README.es.md)

## Work on your BIM model the way architects think

Free, open source add-ons for [Blender](https://www.blender.org/) with [Bonsai](https://bonsaibim.org/). Open any storey or room in one click, and work with a ribbon, a project browser and clean floor plans, always on the same IFC file.

![Blender 5.1+](https://img.shields.io/badge/Blender-5.1%2B-E87D0D?logo=blender&logoColor=white) ![Bonsai 0.9](https://img.shields.io/badge/Bonsai-0.9-2E9E6B) ![GPL-3.0-or-later](https://img.shields.io/badge/licence-GPL--3.0--or--later-4772B3)

**[Install in 3 steps](#install)**

![A furnished floor in 3D in Rev Mode, with the ribbon on top and the project browser on the left](images/rev-mode-3d.png)

## Every storey in its own tab

Stop hiding ceilings and slabs by hand. **3D Floor Viewer** creates one 3D tab per storey, already without the ceiling and the storeys above.

![The tabs of the whole house, the upper floor and the ground floor, and then the living room on its own](images/floor-viewer.gif)

- **One click per storey**, plus a tab with the whole project.
- **Isolate any room** from a menu, and go back to the floor with one button.
- **See everything that passes through a floor**, such as chimneys and risers, and hide any piece or category in one view only.
- **Isometric view of a room** in one click, with the cuts filled in dark grey, as on a drawing sheet.
- **A single model:** what you change in one tab changes in all of them.
- **Your IFC stays untouched:** the add-on writes nothing to the file.

![The living room in isometric view, with the cuts filled in dark grey](images/isometric-view.png)

[More about 3D Floor Viewer](https://github.com/danielcarli/ArqBoom-Bonsai-3D-Floor-Viewer)

## A workspace that feels familiar

Coming from other BIM programs? **Rev Mode** adds a tab laid out the way you already know, with Bonsai doing the work underneath.

![The floor plan of the furnished house in Rev Mode, with the cut walls in dark grey](images/rev-mode-plan.png)

- **Ribbon** with walls, doors, windows, stairs, rooms and more.
- **Project browser** with floor plans, 3D views, elevations and rooms.
- **Clean floor plans** on white, with the cut walls in dark grey.
- **Quantities you can trust:** the button turns red when the model changed after the last calculation. Save them as a spreadsheet.
- **In English, Portuguese and Spanish.**

[More about Rev Mode](https://github.com/danielcarli/ArqBoom-Bonsai-Rev-Mode)

## Install

You need Blender 5.1 or later, with Bonsai installed.

1. In Blender, open **Edit > Preferences > Get Extensions**. Under **Repositories**, click **+ > Add Remote Repository**.
2. Paste this address and tick **Check for Updates on Startup**:

   ```
   https://raw.githubusercontent.com/danielcarli/ArqBoom-Extensions/main/index.json
   ```

3. Search for **ArqBoom** and click **Install** on the add-ons you want.

From then on, Blender tells you when there is a new version, and you update it right there. To look for one right away, open the **v** menu at the top right of **Get Extensions** and choose **Refresh Remote**. The refresh button inside **Repositories** only checks the repository selected in the list.

Did you install one of them from a zip before? Uninstall that copy first, because two copies of an add-on clash.

## Good to know

- **Private:** neither add-on uses the network. Only Blender itself does, to look for new versions.
- **Tested:** each version goes through safety and speed tests, including damaged projects, on Blender 5.3.1 with Bonsai 0.9.0 on Linux. Limits are listed on the page of each add-on.
- **Young project:** save your work before trying a new add-on, and [tell us](https://github.com/danielcarli/ArqBoom-Extensions/issues) what did not go well.

Free software under [GPL-3.0-or-later](LICENSE), the same licence as Bonsai. Independent project, not affiliated with Bonsai, IfcOpenShell or the Blender Foundation. The house in the images is made up.

##  Living in a 3d world and annotating in 2d

At the archaeological site we and the monuments live in the 3-dimentional space.
Nevertheless for the purpose of documentation we define the areas of visual documentation as surfaces which can be parallel or perpendicular to the ground.

Such surfaces are defined on the base of point clouds (derived from digital photogrammetry) and are equivalent to the projection plane of extracted orthoimages. The projection plane is registered with its 3-dimentional spatial context in the _PostgreSQL/PostGIS_ database.<br>
This surface in the 3-dimentional space points to an equivalent surface in the 2-dimentional space on which annotation through the _QGIS_ front-end can be executed.<br>
Further on the surface in the 2-dimentional space is connected within the database to objects representing `Wall` --> `Sector` --> `Monument`. Those objects populate the general map represented through the _QGIS_ application.

During the annotation process the operator is guided by developing menus representing hierarchical structure of the database. This functionality has been coded into the _QGIS_ project file [pilot.qgs](https://github.com/opengisch/avenches/blob/master/pilot.qgs).

Achieve ready thematic maps are exported from single surfaces through _QGIS_'s map composer ([examples](https://github.com/opengisch/avenches/wiki/5-Export-examples)).
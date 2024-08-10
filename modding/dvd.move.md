# General

`MOVE` section contains two type of information :
* accessible areas and obstacles definition (as polygons)
* pathfinders data (as graphs)


# Data Structure

## `MOVE`
``` python
section_version         int32;
nb_layer                uint16;
layer_list              Layer[nb_layer];
pathfinders             Pathfinders;
```
* `section_version` is 1 for the current steam release
* `layer_list` is a list of `Layer` object
* `pathfinders` is a `Pathfinders` object (which is not simply a list of pathfinder)

## `Layer`
``` python
total_polygon           uint16;
nb_main_area            uint16;
main_area_list          MainArea[nb_main_area]
```
Each `Layer` generally represents a different level of elevation.
It's not certain that the engine really uses these elevation levels
(as there are other objects in `SGHT` defined with a z coordinate).
Perhaps these layers are simply editing layers for the original level editor.
Nevertheless, first `Layer` is generally the first floor (ground), and the following `Layer` are the next floors in order.
The last `Layer` is always the one representing movement areas for stairs, ladders or walls exclusively.
If there is no lift in the mission (e.g. level_02.dvd), the last layer is empty, but does exist
(i.e. `total_polygon=0` and `nb_main_area=0`).

* `total_polygon` is the sum of all polygon defined in the layer (i.e. movable polygon and all obstacle polygon for each `MainArea` in the `Layer`)
* `main_area_list` is a list of `MainArea` object


## `MainArea`
``` python
main_poly               Polygon;
nb_segment              uint16;
segment_list            Segment[nb_segment];
nb_obstacle             uint16;
obstacle_poly_list      Polygon[nb_obstacle]
```
A `MainArea` is a connex movement area. A `Layer` can contain several `MainAreas` at the same elevation,
which can be connected to each other by special doors defined in `BUIL` (e.g. in the Sanchez Fortress level_10,
the inner ground and the outer ground of the fortress are two different `MainArea`, both defined in the first `Layer`).

* `main_poly` is the largest polygon that defines the entire accessible area
* `segment_list` is a list of segments that are always defined over obstacles, it's probably a way to optimize path finding but the mission works very well with no segments (maybe we don't notice the difference with our modern computers)
* `obstacle_poly_list` is a list of polygon that defines inaccessible area, these polygons are subtracted from the `main_poly` to construct the area that is truly walkable.

_Notes:_
* Main polygons and obstacle polygons are always defined clockwise. This may not be necessary for the engine, but it's an important detail for the `Pathfinders` generation algorithm.
* Obstacle polygons can be defined completely or in part outside the main polygon, and/or overlap each other, without causing any issues (e.g. the north-centered water bucket of level_01 and level_07 is defined twice by two very similar polygons.

## `Pathfinders`
The `Pathfinders` object is a huge and rather complex part of `MOVE` that represents several superimposed movement graphs adapted to different elements.

``` python
nb_pathfinder                               uint16;
avoidance_list                              (float, float)[nb_pathfinder];
nb_layer                                    uint16;
for i in range(nb_layer):
    nb_main_area                            uint16;
    for j in range(nb_main_area):
        nb_poly                             uint16;
        for k in range(nb_poly):
            nb_docking_point                uint16;
            docking_point_list[i][j][k]     DockingPoint[nb_docking_point];
nb_path_link                                uint16;
path_link_list                              PathLink[nb_path_link];
nb_viability                                uint16;
viability_list                              Viability[nb_viability];
```
* `nb_pathfinder` is the number of defined graph. Each original mission defines between 2 and 4 graphs, depending on the elements present in the mission:
  * standing human (always defined)
  * crawling human (always defined)
  * monkey, if Mr.Leone is present.
  * horses, if there are any. It seems that other animals never requests the pathfinder, they always move in a straight line, segment by segment.
* `avoidance_list` is a list of pair (x,y) of floats that defines the avoidance distance of `DockingPoint` when going around an obstacle. The original value for each element are :
  * standing human (6.0, 3.0)
  * crawling human (11.0, 6.0)
  * horses (19.0, 11.0)
  * monkey (3.0, 2.0)
* `docking_point_list` is a 4d list of `DockingPoint` object. `nb_layer`, `nb_main_area` and `nb_poly` are respectively the same values as in the first part of the `MOVE` section, that are `nb_layer` in `MOVE`, `nb_main_area` in corresponding `Layer` and `nb_obstacle+1` in corresponding `MainArea` (`+1` is for the main polygon).
* `path_link_list` is a list of `PathLink` object.
* `viability_list` is a list of `Viability` object.


## `DockingPoint`
`DockingPoint` are nodes of graphs. They are defined exactly at polygon points (`main_poly` or `obstacle_poly`) if the angle (inaccessible area side) at this point is less than 180° (i.e. the inaccessible area can actually be avoided by going around this particular point). 
``` python
nb_pathfinder                       uint16;
access_list                         byte[nb_pathfinder];
point                               Point;
vector_to_next                      Point;
vector_from_previous                Point;
nb_path_link                        uint16;
path_link_index_list                uint16[nb_path_link;
```

## `PathLink`
``` python
indexes_end                         uint16[4];
indexes_start                       uint16[4];
length                              float;
nb_pathfinder                       uint16;
viability_index_list                uint16[nb_pathfinder];
```

## `Viability`
``` python
reduce_end                          byte;
if reduce_end != 0xff
    reduce_start                    byte;
    nb_access_end                   uint16;
    access_end                      byte[nb_access_end;
    nb_access_start                 uint16;
    access_start                    byte[nb_access_start;
```
# Class shape

You can drag and drop a class shape from the gallery to the drawing panel. After that, you can edit the text inside the shape to represent the properties and methods of your class.

The Static View gallery provides various class shapes, including:

* Classes with attributes and methods
* Classes with only attributes or only methods
* Classes without attributes or methods
* Classes with generic types
* Interfaces
* Object shapes
* Comments

![image](https://github.com/user-attachments/assets/5e839e26-84c6-43f7-9455-15f421787737)

Choosing the right shape from the gallery is essential because you cannot change the type of a shape after selecting it. If you choose the wrong shape, you'll need to recreate it and re-enter the content in a new shape.

## About the behavior of the class shape

The class shape results from grouping three rectangles, but you can use it as a group without the necessity of entering into the group. You can reshape this shape horizontally and vertically, but when you resize it vertically the properties area is the only one that change. So:

* Respect the name of the class, **the upper rectangle is configured to grow vertically when you write text** into it. The vertical size of this rectangle does not change when you change the size of the group.
* Respect the method zone, **the lower rectangle also is configured to grow vertically when you write text** into it. The vertical size of this rectangle does not change when you change the size of the group.
* Respect to the properties area, the middle rectangle does not grow when you write text into it. So, **you have to resize the whole shape to adjust the size of the property area**. The size of the properties rectangle is the only one that change when you resize the shape.

The paragraphs corresponding to properties and methods has a tab, defined to 0.5 cm, to allow the alignment of the identifiers after the visibility adornment (public, private...).

As can be view in the image, to allow the connection of UML edges in a not overlapping way, the class shape has several additional **glue points**.

![image](https://user-images.githubusercontent.com/655188/202663978-daf1f3b1-8dc9-4201-a0d0-6e69d6d6898d.png)

# Connectors

UML-Elements includes several shapes for links between different elements, such as objects, classes, components, and artifacts. These links typically use LibreOffice connectors, which are a special type of line that maintains the connection between shapes even when you move them.

The Static View gallery provides various links shapes, including:

* association with different decorations: aggregation, composition, navigation, not navigation and property.
* class extension and interface implementation
* dependency

![image](https://github.com/user-attachments/assets/122c5368-be8c-4d8e-8d3e-06ea7df6f136)

As always, you can drag and drop a link shape from the gallery to the drawing panel. After that, you can connect the link to the shapes that it join using their glue-points.

![image](https://github.com/user-attachments/assets/696069ed-d13e-4d53-aa9d-e0fc0bfbd8ae)

Connectors allow you to reorganize the positions of diagram shapes without having to manually adjust the connecting lines. For each UML diagram type, UML-Elements sets a default connector type (line, straight, curved, etc.).

However, you can always change the connector type by right-clicking the connector, selecting Connector, and choosing a different type from the contextual menu.

![image](https://github.com/user-attachments/assets/75ec2be9-c459-4d71-aa97-c3ae37ba6ea1)

Finally, to set the multiplicity of an association you can use the multiplicity label contained in the gallery.
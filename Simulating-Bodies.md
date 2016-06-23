To simulate a falling body, you need two things: (1) ground, and (2) something that will fall.

To create a ground simply create a huge rectangular prism group, leveled on the ground, and set its shape to <b>Static Mesh</b>. This can be done by selecting the ground group and clicking on <b>(Context Menu) → MSPhysics → Shape → Static Mesh</b>.

The other thing you need is something to drop. This can be a simple brick. You can do that by creating a small box over the ground and setting its shape to <b>Convex Hull</b>, <b>Box</b>, or any other desired shape except <b>Static Mesh</b> as <b>Static Mesh</b> is reserved for a groups that are to be non-movable.

Now you can press play and inspect the results.

You may enable collision wireframe to see the actual shapes of various bodies. This can be done by opening MSPhysics UI, activating the <b>Simulation</b> tab, and checking the <b>Collision Wirefame</b> checkbox option.

Notes:
- The collision geometry of a static mesh body resembles the actual geometry of the associated group. There is one rule to keep in mind though. In <b>Static Mesh</b> bodies, collision intersections are calculated with the front faces only. To make sure that all faces within a <b>Static Mesh</b> group are oriented properly, set style to Monochrome mode and see that all front or 'white' faces are oriented as desired. In a typical <b>Static Mesh</b> group all front faces (light) face the outside and all back faces (dark) face the inside.
- See this link for description on each collision shape: [Collision Shapes](http://www.rubydoc.info/github/AntonSynytsia/MSPhysics/file/Overview.md#Shapes)
- If you have many moving bodies, for performance reasons, it is a good practice to change solver model to <b>Iterative 4 Passes</b>. This can be done by opening MSPhysics UI, activating <b>Simulation</b> tab, and selecting a desired solver model from the solver models drop-down list.
  ![Toggling UI](https://github.com/AntonSynytsia/MSPhysics/blob/master/Wiki-Images/toggle_ui.png)

  ![Changing Solver Model](https://github.com/AntonSynytsia/MSPhysics/blob/master/Wiki-Images/changing_solver_model.png)

- If you have bodies that fall from reasonable heights or move at high speeds, enabling continuous collision will prevent them from passing through each other. Continuous collision can be enabled by opening MSPhysics UI, activating the simulation tab, and checking the <b>Continous Collision</b> checkbox option.
- When dealing with tiny objects (reasonably measured in millimeters), increasing world scale, for example to 10, might improve the quality of simulation. World scale can be changed by opening MSPhysics UI, activating the "Simulation" tab, and changing the "World Scale" parameter.

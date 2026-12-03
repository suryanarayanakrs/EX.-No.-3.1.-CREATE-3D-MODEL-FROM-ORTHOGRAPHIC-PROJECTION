# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:25.10.2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Start a new design in Fusion 360. Open Autodesk Fusion 360 and log in. Go to File > New
Design (or click the + tab) to get an empty workspace. In the SOLID tab, pick Create Sketch (dotted
square with a green plus) to begin a 2D sketch

<img width="517" height="452" alt="img-000" src="https://github.com/user-attachments/assets/1e7ef980-acc2-4fab-a0ae-b95a04e680f5" />

2. Choose the working plane. Fusion 360 asks you to pick a plane or planar face once Create
Sketch is active. Select the origin plane that suits the view you are about to draw: XZ for the front
view, XY for the top view and YZ for the right view. The view turns to face you and the grid is shown

<img width="238" height="378" alt="img-001" src="https://github.com/user-attachments/assets/300ab28c-3bfa-4be0-8e70-a88a5c86e85c" />

3. Draw the outline with the sketch tools. From the CREATE drop-down of the Sketch tab, use the
tool that matches each feature of the input drawing:
• Line (L) – straight outer edges. Click the start and end points, then press Esc.
• Rectangle (2-Point or Center) – the body block and the shank.
• Circle – the pin hole and the circular end of the shank. Click the centre and type the size.
• Arc (3-Point or Center-Point) – the rounded R16 end of the fork.
• Polygon / Slot / Ellipse – only if the profile contains such shapes.
• Sketch Dimension (D) – enter the exact values from the drawing; the sketch lines change from
blue to black once it is fully defined

<img width="518" height="273" alt="img-002" src="https://github.com/user-attachments/assets/f9274115-feed-44b7-a88e-731217fc6f56" />


4. Refine the sketch with the modify tools. Use the MODIFY drop-down to tidy the profile:
• Trim (T) – deletes the extra line segments between intersections so the profile is closed.
• Fillet / Chamfer – rounds or bevels corners to the required size.
• Extend / Break – stretches a line up to the next edge or splits a line at a point.
• Offset (O) – makes a parallel copy of a profile at a fixed distance, handy for wall thickness.
• Move/Copy (M) and Mirror – shift geometry or copy it symmetrically about a centre line.
• Sketch Scale and Change Parameters – resize the sketch or edit the named dimensions.
5. Verify the sketch using Measure. Open the INSPECT drop-down and select Measure (I). Pick
two points, edges or faces to read the distance, angle or radius. Compare each reading with the input
drawing and correct any difference before going further.
6. Finish the sketch. Make sure every profile is closed and fully dimensioned, then click the green
tick FINISH SKETCH at the right end of the toolbar. Fusion 360 leaves sketch mode and returns to
the 3D workspace, where the closed profiles are ready for solid operations.
7. Extrude the sketch into a solid. In the SOLID tab open CREATE and choose Extrude (E):
• Click the closed profile(s) to be extruded; select the inner profiles when a hole has to be cut.
• Type the distance (thickness or depth) read from the orthographic views.
• Set the direction (one side, two sides or symmetric) and the operation: New Body, Join or Cut.
• Press OK. Repeat the extrusion for every feature (body, shank, holes) until the model agrees with
all three views


<img width="515" height="397" alt="img-003" src="https://github.com/user-attachments/assets/1c708a28-18e1-4a72-89cc-3d7535937a20" />

8. Generate the ISO drawing sheet. Click the workspace drop-down (DESIGN) and select
DRAWING > From Design. Set the Standard to ISO, choose the sheet size and scale, and press
OK. Place the Front view as the base view, then add the Top and Right projected views along with
the isometric view. Finally add centre lines and dimensions so the drawing matches the given
orthographic projection

## INPUT:


![image](https://user-images.githubusercontent.com/113594316/198551872-276f8b80-bea8-4d4a-b2e8-bfdcd1e9d3cc.png)


## OUTPUT:

<img width="1083" height="742" alt="img-005" src="https://github.com/user-attachments/assets/45ce1caa-85f7-4f39-9fbe-04fdca8e1742" />


## RESULT:
Thus, 3D model is created from orthographic projection.

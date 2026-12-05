# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:26-10-26

## Aim
To create a 3D solid model of a Goblet (Wine Glass) using the Revolved Boss/Base feature in SolidWorks and generate its detailed 2D orthographic and isometric drawing views with dimensions.

## System Requirements
- Operating System: Windows 10 / 11 (64-bit)
- Processor: Intel Core i5 / AMD Ryzen 5 or higher
- RAM: 8 GB minimum (16 GB recommended)
- Graphics: Dedicated GPU with OpenGL support (2 GB VRAM or higher)
- Software: Dassault Systèmes SolidWorks


## PROCEDURE:
## Step1: Workspace & Sketch Setup
- Select Part from the template dialog box and click OK.
- Set the document units to MMGS (millimeter, gram, second) in the bottom-right status bar.
- Select the F Launch SolidWorks and click File > New from the top menu bar.
- front Plane from the FeatureManager design tree.
- Click the Sketch icon on the CommandManager to open the 2D sketching environment.
 draw the given sketch
<img width="660" height="522" alt="Screenshot 2026-10-11 172836" src="https://github.com/user-attachments/assets/5e6c3ce7-25b6-422b-a47a-9eee7a18d91d" />

## Step2:Base & Stem Profile Creation
- Select the Centerline tool and draw a vertical construction line passing through the origin.
- Use the Line tool to draw a horizontal line to the right of the origin for the flat bottom of the base.
- Draw a short vertical edge and a tapered curve inward to form the foot profile of the goblet.
- Draw a vertical line upward to create the outer wall of the cylindrical stem.
- Apply Smart Dimension to set the stem radius to 61.5 mm (diameter 123 mm) and base-to-neck height to 1564.43 mm.
<img width="452" height="487" alt="Screenshot 2026-10-11 173044" src="https://github.com/user-attachments/assets/f84261a2-98cb-439c-99d1-90d016621598" />

## Step3: Bowl Profile & Dimensioning
- Select the 3-Point Arc tool and draw the outer curve of the bowl starting from the top of the stem. 
- Draw a short horizontal line inward at the top edge to define the rim thickness of 147.34 mm.
- Draw the inner curve of the bowl using a second 3-Point Arc down to the vertical centerline to close the loop.
- Use Smart Dimension to set the outer bowl radius to R2261 and the inner bowl radius to R2113.
- Constrain the bowl height to 1977.36 mm and verify the total height is 3541.79 mm until the sketch turns black (fully defined).
<img width="552" height="617" alt="Screenshot 2026-10-11 173106" src="https://github.com/user-attachments/assets/bc1e7c24-284e-49c9-9edd-9fb3441529b6" />

## Step4: 3D Revolve Modeling
-  Exit the 2D sketch and switch to the Features tab on the CommandManager.
-  Click the Revolved Boss/Base tool.
-  Select the vertical Centerline as the Axis of Revolution.
-  Set the revolution angle to 360° under the Direction 1 parameters.
-  Click the green checkmark (OK) to generate the 3D solid goblet and save the part file.

## Step5: 2D Drawing Sheet & Detailing
Click File > Make Drawing from Part/Assembly and select an A3 Landscape standard sheet format.
Drag the Front View onto the right side and the Isometric View onto the left side from the View Palette.
Select the Front View and set its display style to Hidden Lines Visible to display the internal bowl cavity.
Use Smart Dimension to place all required heights, radii, and thickness dimensions on the Front View.
Double-click the title block to enter exp 4.2 sketch and save the final drawing sheet.

## OUTPUT:
<img width="1008" height="727" alt="Screenshot 2026-12-05 234626" src="https://github.com/user-attachments/assets/9b453d8d-8284-4caf-9493-38b75ba441ca" />

ROSHINII MADHUBALA S

26007010
## RESULT:
Thus, the 3D model and 2D dimensioned engineering drawing of the Goblet were successfully created using SolidWorks.





# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
## PROCEDURE:
1. Start Autodesk Fusion 360, create a new design and set the document units to mm.
2. Click **Create Sketch** and choose the **XY plane** (front view) to draw the profile of the base plate.
3. Choose **Create → Circle → Center Diameter Circle** and draw three circles: one central circle of Ø50 mm with its centre at the origin, and two end circles of Ø30 mm (R15 mm) placed on either side of it. The centres of the two end circles must be 70 mm apart and all three centres must lie on one straight line.

    <img width="660" height="322" alt="Screenshot 2026-12-04 144204" src="https://github.com/user-attachments/assets/254402d9-675b-42cf-95bb-c6b873aaf217" />
4. Use **Line** with the tangent option to draw the connecting lines between the central circle and each end circle, forming the outer boundary of the base plate. Then use the **Trim** tool to remove the unwanted inner portions of the circles so that one closed profile remains.

    <img width="498" height="275" alt="Screenshot 2026-12-04 144209" src="https://github.com/user-attachments/assets/5a02adff-1b1c-4bac-9347-2598ac54ff2f" />
    <img width="282" height="343" alt="Screenshot 2026-12-04 144212" src="https://github.com/user-attachments/assets/d08fef7c-260c-4190-af10-a4ba374217e5" />
5. Draw two Ø12 mm circles with **Center Diameter Circle** at the two rounded ends of the base plate. Their centres must be 35 mm from the central axis on either side, and must coincide with the centres of the Ø30 mm circles.
6. Click **Finish Sketch** and choose **Create → Extrude**. Select the completed base plate profile, leaving out the two new Ø12 mm circles, and extrude it upward by 10 mm. Click **OK** to form the base plate.

    <img width="336" height="292" alt="Screenshot 2026-12-04 144216" src="https://github.com/user-attachments/assets/a8889292-6190-475a-9b08-7dcb0e3af2e4" />
    <img width="555" height="316" alt="Screenshot 2026-12-04 144219" src="https://github.com/user-attachments/assets/04670170-f67c-4871-ab6e-f7836f36ec65" />
7. Select the top face of the central circular portion and click **Create Sketch**. Choose **Center Diameter Circle** and draw a Ø50 mm circle at the centre of the base plate.
8. Click **Finish Sketch**, choose **Create → Extrude**, select the circular profile and extrude it upward by 28 mm. Set the operation to **Join** and click **OK** to form the raised central boss.

    <img width="610" height="472" alt="Screenshot 2026-12-04 144223" src="https://github.com/user-attachments/assets/d4274c44-ced8-41ff-baca-0cd2b1b3f305" />
9. Select the top face of the central boss and click **Create Sketch**. Choose **Center Diameter Circle** and draw a Ø30 mm circle at the centre of the boss.
10. Click **Finish Sketch**, choose **Create → Extrude**, select the circular profile, set the operation to **Join** and extrude it upward by 22 mm.

    <img width="595" height="417" alt="Screenshot 2026-12-04 144228" src="https://github.com/user-attachments/assets/181ff4de-e5d5-4e6c-96a3-00835a3a4802" />
11. Select the top face of the central boss and click **Create Sketch**. Choose **Center Diameter Circle** and draw a Ø20 mm circle at the centre of the boss.
12. Click **Finish Sketch**, choose **Create → Extrude**, select the circular profile and set the operation to **Cut**. Choose **Through All** and click **OK** to make the central Ø20 mm hole.

    <img width="602" height="516" alt="Screenshot 2026-12-04 144232" src="https://github.com/user-attachments/assets/cac24fb0-11aa-4923-b5d8-50c058b62043" />
13. Click **Left** on the view cube at the top right corner, select the side face of the central boss and click **Create Sketch**. Choose **Center Diameter Circle** and draw a Ø6 mm circle at a height of 26 mm from the origin along the vertical axis.
14. Click **Finish Sketch**, choose **Create → Extrude**, select the Ø6 mm profile and set the operation to **Cut**. Extend the cut through the left side of the profile and click **OK** to make the side hole.

    <img width="585" height="422" alt="Screenshot 2026-12-04 144238" src="https://github.com/user-attachments/assets/a3f55513-0529-4e06-89ca-76d0b20555cd" />
15. Save the completed 3D model using **File → Save** and give it a suitable file name.
16. Go to **Design → Drawing → From Design** to generate the engineering drawing of the completed model.
17. Select the required drawing standard, sheet size and orientation. Place the base view of the component on the sheet.
18. Choose **Projected View**, click on the base view and place the front, top and side views in their proper positions.
19. Select the base view (top view), choose **Create → Section View** and pick the edge along which the section is to be taken.
20. Place an isometric view in a free area of the sheet to show the completed 3D model.
21. Use the **Dimension** tool to add all the required dimensions and annotations, including Ø50 mm, Ø40 mm, Ø30 mm, Ø20 mm, Ø12 mm, Ø6 mm, R15 mm, 70 mm, 35 mm, 28 mm, 12 mm, 10 mm and the 6 mm counterbore depth.
22. Save the finished drawing.

## OUTPUT:
<img width="608" height="527" alt="Screenshot 2026-12-04 144246" src="https://github.com/user-attachments/assets/88ef1023-8d51-4e65-aa9d-d2c579faa651" />
<img width="913" height="700" alt="Screenshot 2026-12-04 144301" src="https://github.com/user-attachments/assets/212fc10a-edb8-4801-9e57-73520a783640" />

## RESULT:
Thus, the cut section for the solid model is created.

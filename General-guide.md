This page walks through how to decide on the parts to print. Note that the [Modular Paint Stack core components page on Maker World](https://makerworld.com/en/models/2722863-modular-paint-stack-core-components) has many sizes already prepared, but all components can be customized.

# Determining starting sizes

## Width

Set your paints side-by-side to determine how many units of width you need. The interior of the shelves are based on Gridfinity units (42mm). That means 3 units is 126mm (3x42) and 5 units is 210mm (5x42). The shelves also include 3mm brackets on the each end, which means a 5 unit shelf is 216mm. With a default width of 8mm per side, the width of the entire stack with 5 unit shelves would be 232mm.

## Height 

Once you've determined the width, you should decide on the height of the first sides. Typically, this would be based on your smallest paints. If you have paints that can hang from their cap, then you want the height to be at least the distance from the bottom to the underside of the cap, adding a few millimeters for extra clearance. The prebuilt sizes are available in 30mm, 50mm, 80mm, 100mm, 120mm, 140mm, 160mm, 180mm, and 200mm, but you can use the customizer to create anything from 30mm to whatever your printer can manage.

# Preparing to print

The Modular Paint Stack is assembled from front to rear. You can print it all at once or print and measure as you go.

## Front

Aesthetically, having the front the same height as the sides is usually best, but the minimum height of 30mm works too for minimizing filament use. The front can be blank or have a cutout (angled rectangle, oval, or standard rectangle). I recommend having a cutout in the front if you're using hanging paints and no cutout if you're using standing paints.

<img width="960" height="540" alt="Four different shapes for the front pieces" src="https://github.com/user-attachments/assets/271ee21d-a435-4910-a7a4-41737d6f81b5" />

## Sides

You can add as many rows of sides as needed.

<img width="960" height="540" alt="Three pairs of sides shown at an angle" src="https://github.com/user-attachments/assets/a5ce4dff-ceed-42f4-9e7c-4fc35e2a0051" />

### Sides for hanging paints

For hanging paints, use sides with brackets at the top. This will make each shelf flush with the top of the sides for a clean look. 

Having the sides get taller toward the back is important for accessing the paints. I recommend **at least** 20mm difference for small tubes of paint (<25ml) and 40mm for medium tubes of paint (~50ml). Large tubes will need more depending on the brand. The front, back, and sides are all held together by 30mm dovetails, which means taller sides intentionally have just a little flex to them. If in doubt, you can prepare your first sides/row and print the shelf for the second row and see how much higher you need to hold it to access the paints. You can also consider how much visibility you need for the labels. For particularly large paints, you can also consider having sides with no brackets or shelf and then sides with the brackets you need to effectively create 42mm of space in front.

### Sides for standing paints

For standing paints, it's up to you. You can use brackets all the way at the bottom, offset from the bottom, or even at the top. I personally find that offsetting the bottom brackets to make the shelves flush with the top of the sides looks the best. The standing paint shelves are essentially blank shelves with "cups" added on top, which means the thickness depends on the cylinder height set for the paints. If you want the shelves to be flush, you can try a test print with a 1 unit wide shelf. Starting with a test piece where the difference between the height of the side and the offset is 12.6mm more than the cylinder height should get you close and you can tweak from there. For example, Liquitex Heavy Body Acrylic 59ml tubes work well with a 14.8mm high cutout for the caps. 14.8mm + 12.6mm = 27.4mm. Since the minimum height is 30mm, the first sides should be 30mm with the bottom brackets offset 2.6mm (30 - 27.4 = 2.6).

For each subsequent row, paints of the same size should be higher to give more visibility. Using an example of the first row with a 30mm high side and a 2.6mm offset for the bottom bracket, making the second row 30mm higher just means printing at 60mm with a 32.6mm offset (just add 30mm to both values).

## Shelves

### General shelves

Blank shelves are just flat all the way across. These are handy for setting down things that don't make sense to have custom shapes for. 

<img width="960" height="540" alt="Example plain shelves" src="https://github.com/user-attachments/assets/6d5deb51-608e-4490-9a36-e319f1c51efe" />

Gridfinity "skeleton" shelves are basically a Gridfinity base with brackets, so you can put arbitrary Gridfinity bins and such on them. Gridfinity "solid" shelves are blank shelves with a Gridfinity base on top. These are more sturdy than the skeleton shelves at the cost of more filament.

<img width="960" height="540" alt="Example shelves with Gridfinity bases" src="https://github.com/user-attachments/assets/921bec8a-6baf-4027-ac82-b421c484e969" />

### Hanging paint shelves

Hanging paint shelves are for paints that have a "neck" between the cap and the tube. The height is the bottom of the cap to the top of the tube before it flares outward. See the following image for details:

<img width="1338" height="497" alt="Measurement of the tube neck showing lines for the neck height and diameter" src="https://github.com/user-attachments/assets/c3919c37-e869-406e-863e-aea31297d6c2" />

<img width="960" height="540" alt="Example shelves with cutouts for hanging paints" src="https://github.com/user-attachments/assets/83e9e00a-fa69-43e8-9fea-1fcc8a7c249a" />

### Standing paint shelves

Same paints cannot be hung because the cap is flush with the body. In particular, Liquitex brand tubes are like this. To hold these, each shelf has a series of "cups" cut into it that the tubes or bottles sit on.

<img width="960" height="267" alt="standing paint shelves" src="https://github.com/user-attachments/assets/ea18414f-9bc6-450b-a17c-934e45bdd079" />

### Paint brush shelves

Paint brushes prove to be a challenge because there are such a wide variety of sizes, handle tapers, etc. I recommend printing out the [Custom paint brush shelves for modular paint stack](https://makerworld.com/en/models/2722776-custom-paint-brush-shelves-for-modular-paint-stack) because it includes an STL with holes to test the sizes of paint brushes. There are two different OpenSCAD files:

* **shelf_brushes** (Simple shelf for brushes) - This lets you pick up to four rows where each contains the specified number of holes at a given size. This can make nice geometric patterns and works well if your brushes all have the same size handles. To make working with the Maker World SCAD customizer easy, there is a pair of values for each row: hole_diameter and hole_count. Set the hole diameter to the size that worked for you with the test piece and set the count to the number of holes of that size in that row. If you want less than four rows, set the hole_count to 0 to skip that row.
* **shelf_brushes_custom** (Fully custom shelf for brushes) - This lets you fully customize the holes and rows. You specify the size and count as pairs and group them by row. Spacing is calculated automatically. Note that the Maker World SCAD customizer doesn't have great UI for this. You must manually edit the hole_rows_diameter_and_count values. A value like `[6.0, 7]` indicates 6.0mm holes and seven of them. Brackets (`[` and `]`) go around the pairs and also around sets of pairs to create rows. For example `[[5.0, 3], [5.5, 2]]` indicates a row of 5.0mm (3 count) and 5.5mm (2 count) holes. The extra spaces and line returns are to make the code more readable and don't impact the output.

<img width="960" height="494" alt="paint brush shelves" src="https://github.com/user-attachments/assets/57a158b1-a2d5-44c0-9465-35c5ad79a299" />

## Back

The back is similar to the front in that it can be anything from 30mm on up. Having it the same height as the final sides looks nice but isn't required. The back can also have cutouts, though blank looks nicest to me.

# Assembly

The MPS is assembled from front to rear. This allows you to start with the shortest sides and add height to each subsequent row in case you want to print one pair of sides at a time. This also means that if you pick it up, you should pick it up from the front and just support the back (basically push it toward the front) with your other hand. You can always glue pieces if you want, but then it becomes a lot less modular!

Slide the first sides onto the front piece with their brackets facing inward. Once they're in place, the stack can be set on a flat surface. Shelves slide down onto the brackets. Subsequent sides slide onto each of the previous slides. The back is the last piece to add and it slides down onto the last sides.

<img width="960" height="540" alt="Exploded version of the stack showing individual pieces" src="https://github.com/user-attachments/assets/e40c704f-4d0e-42c2-9973-0d7df23a204d" />

Note that all parts are designed to be printed in their natural orientation. That means most parts include a brim and the layer lines will help with the dovetails in case your printer is not well calibrated. Fronts, sides, and back use a 30mm tall dovetail to connect. That naturally allows the pieces to flex away from each other slightly. This helps access hanging paints that might otherwise not be easy to take out or put in; however, you can also add a dab of CA glue if it bothers you.


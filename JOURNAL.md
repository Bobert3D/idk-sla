
Made by: @bobert3d
Repository link: https://github.com/bobert3d/idk-printer

- [x] I have a 3D printer or will be getting one before March 21st!

First started the CAD in Fusion(360) by Autodesk and got the 2020 extrusions out for frame along with params and the first few linear rails! YAY! ![img01](image01.png)

Oki so today I just finished the rough frame and gantry of the idk printer and it looks AMAZING!! ![image02](image02.png) So then I did a lil colors and now i'm adding the Nema 17 steppers and Z-axis screws! YAY! I also just added the first 2020 extrusion and it looks good!!! YAY! Already moving fast! ![image03](image03.png)

## December 25th: Started the SLA frame

So....I forgot to journal lol so here ya go... I changed from a FDM core-xy to an SLS and now finally an sla! soooo yeah 

1. CAD
   - So I started on a new project design in fusion and started with the base and vat/LCD area! (img here). Then I made a non crazy angled slit for the LCD cable to go through! As the cable can leak light through the corners I had to do this weird thing and make a dual or tri angle slope to keep light from leaking inside! (img here of light thingi!) So that's that and then I started on the vat cover, which holds the resin vat lol and is the main cover and source of light leakage! (img here too!)
   - Once that was done I moved on to the cover area/Z-pole. (img here too.) I started with this rectangle shape and then extruded it a lil bit, and started a new sketch on the new surface. I make 2 or 3 rectangles on the new surface for the resin vat brim/spill lip and the 2 inlays for the LCD screen and resin vat. (img here lol.)
   - Then I started yet **ANOTHER** sketch with a largish square-ish shape (img lol.) and extruded it up around 250mm. After that another sketch, I made spaced drill holes for the structural beam extrusion and cut those out.

2. Electronics
- Okay switching over to the other side of **CAD** lol (**ECAD**!) I started with a new ***[Kicad](kicad.org)***  sketch and placed the norm capacitors, resistors, an inductor, along with some specialty parts like the Ti voltage regulator/LDO and a StepStick symbol. Then I decided to use the ***Kicad*** Raspberry Pi Uhat template and just copied that inside of it, now that all my parts are placed the wiring started with the terminal block for the PSU power in (img here.). Then I moved over to the 5V LDO I read the datasheet for the necessary values for inductors and capacitors among other parts; and then wired the all the parts, then I finally was done with all the things. (img again lol.)

**Time spent: 9h in 3 sessions over the day**

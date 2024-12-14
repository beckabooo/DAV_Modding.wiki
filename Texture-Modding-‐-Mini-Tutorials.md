# Editing Textures on a 3D Model in Procreate
**By Occuria**
* Import your mesh files using .OBJ format. You can export them from FBX > OBJ within Blender (I then just send them through my email and download/import from there, but there are other methods too, this one just works for me)
* Select the mesh piece you wish to apply your texture to
* Select the little wrench icon on the top left
* Select the "3D" cube tab if not already selected
* Turn on "Show 2D Texture", the page will turn blank
* Select the "+Add" tab
* Select "Insert a Photo"
* Choose your texture, let it import
* It is now applied! 
* Turn off "Show 2D Texture" to view it on the model.

# Editing Textures with Alphas
**By Beckaboo**
* Gimp: Colors > Decompose > Decompose to RGBA
* Gimp: Colors > Compose to RGB
* Gimp: Export composed image
* Photoshop: Open composed image, make edits
* Photoshop: Export edited image
* Gimp: Open edited image, decompose to RGBA (Colors > Decompose > Decompose to RBGA)
* Gimp: Copy alpha layer from original decompose
* Gimp: Paste into the decomposed RGB at the bottom as a new layer
* Gimp: Recompose the image (Colors > Compose > Compose to RGBA)
* Gimp: Export as .tga OR export as .png, checking the box to "Save values from transparent pixels"

# AMMS Masks

**AMMS mask channels:**
* Red Channel - Ambient Occlusion
* Green Channel - Cavity
* Blue Channel - Metalness
* Alpha Channel - Glossiness

### AMBIENT OCCLUSION:
ambient occlusion, in principle, is like bounce light and how much shadow the object creates just by being near things.
like how there will be a shadow underneath a car in the bleakest and flattest of cloudy days. there's no directed light casting the shadow, theres just not much room under the car for ambient and bounce light to.....bounce into



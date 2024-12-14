[Link to Original Guide](https://docs.google.com/document/d/1gvPCLmzzqGyFC0iMZpp_7Lb75MRw-8xWXqEgkAnCVxs/edit?tab=t.0#heading=h.tyjnpceyzpgl)

**Written by Millica**

# What You'll Need
* Frosty Editor (Latest Version)
* Target files to modify (in this case I’m using Davrin and the ‘Dreadfade’ hair)

# STEPS

## Step 1: Open the Description File
* In the Frosty Editor, use the filter box to search for "description".
* Select and open the description file. Keep it open for later use.

## Step 2: Open the Target Head Preset
* Locate the head preset of your target. For this example, search for "Davrin_Head" in the filter box.
* Open the file.

## Step 3: Find the Desired Hair
* Use the filter box to search for the hair you want. For this guide, search for "Dreadfade".
* Open the related files.

## Step 4: Locate the Hair Files
* You need two specific hair files:
* One that ends with _item.
* One that ends with _bindasset or _bindstrandasset (names may vary).

👉 Open both files.

## Step 5: Replace the Head Preset's Hair
* In the "Davrin_Head_Preset" file, expand the "Items" section.
* Find Davrin's hair entry.
* Replace this entry with the hair file ending in _item (e.g., "Dreadfade_Item").

## Step 6: Adjust the Bind Asset File
* With the _bindasset file open, locate the "MeshDrivenStrands" setting.
* Untick this option to disable it.

## Step 7: Update the Description File with Bundles
* Finally, add the following bundles to the description file (opened in Step 1):
* The bundle for the target hair _item (e.g., Dreadfade_Item bundle).
* The bundle for the target _bindasset (e.g., Dreadfade_BindAsset bundle).
⚠️ Make sure you're copying bundles for the target hair, not Davrin's original hair files!

## Launch and Test
🎉 That’s it! Save your changes, launch the game, and see your mod in action!


### Troubleshooting

If the hair is floating far away, set the _strand file like this!
Make sure your “ParentJointIndex” and “DisplacementGridParentJointIndex” is 19


If it’s still floating
Make sure you uncheck “UseJointWrapTransform” in the _item file.

## Credits
Written by Millica
Special thanks to gssmods for consultation
Crubino's project file used for guidance
Feel free to experiment with different presets and hairstyles. Happy modding! 😊

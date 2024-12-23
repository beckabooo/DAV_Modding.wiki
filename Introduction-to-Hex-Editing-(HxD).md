# Intro to Hex Editing
_by Gabett_


Picture this: you have an idea for a mod. Even better, you find the file you need to edit to make it happen.

…And then the editor says this:

![01](https://github.com/user-attachments/assets/fedc88ec-ac2a-4fdc-999d-152797287df4)

_Could not find the type […]._

Not ideal.

But don’t give up just yet! You can still edit the file, you just need to employ

✧･ﾟ: *✧･ﾟ:*　Hex Editing　*:･ﾟ✧*:･ﾟ✧

Yay!

**Tools you will need:**

* Your friend, the **Frosty Editor**.
* Some  kind of hex editor. We are going to use **HxD** in this guide. You can download it here: https://mh-nexus.de/en/hxd/
* A software to view yaml files. I use **Visual Studio Code** for this.

Once you have HxD installed, it will look something like this:

![02](https://github.com/user-attachments/assets/c99ebb4d-db43-4267-ae81-8b745b5578f5)

Set it aside for now and return to the Frosty Editor.

Before anything else, go to _Tools -> Options_ and check the option to **Export debug offsets**.

![03](https://github.com/user-attachments/assets/71b53e77-0d2f-466e-a84c-5afbe8409c52)

Now find the file you want to edit. I’m going to show you how I tweaked the timer on the wisps, so I look for _PLC_Wisp_.

Right click and **Export** it.

![04](https://github.com/user-attachments/assets/56db2660-0448-4af7-8257-43a4b3927306)

Save it once as a **yaml (.yaml)** file and then export it again and save it as a **binary (.bin)** file.

![05](https://github.com/user-attachments/assets/1b92b165-e6fe-4fe6-af8a-72879ffc6011)

Now look for exactly what you want to tweak in the Editor. For the wisp mod, I had to edit the Speed value of the _TimerEntityData_ which was the seventh entry (**index 6**) of the Objects list.

![06](https://github.com/user-attachments/assets/0ab39735-9bef-419e-a6c0-f91aa72b548f)

The next step is to find this same value within our exported yaml file.

Searching for _TimerEntityData_ will get us to the right entry. Mind the **member index**, as there are often multiple of the same type of entry, but the member indices can help you orient yourself.

![07](https://github.com/user-attachments/assets/020986a4-7669-4e57-b395-bb7fd8a87e93)

See that string of random characters separated by hyphens? It is the **GUID** (Globally Unique Identifier) of our entry, and you can copy and search for it to get to the right place.

![08](https://github.com/user-attachments/assets/364290d1-b822-4027-8b96-4de125664cd8)

Here we can see the same data we did in the Editor, including the Speed value that needs changing.

Now see those zeros followed by numbers and/or letters at the start of each line? These are our **offsets** (the ones we asked the Editor to export in the Options menu.)

Take note of the offset of the value you want to change and open your binary file in **HxD**.

You can find your offset by using the first seven characters to identify the right row and the last character to identify to right column.

![9](https://github.com/user-attachments/assets/112360c3-e5e4-440e-b938-366b7dce9f0e)

![10](https://github.com/user-attachments/assets/cb3c5162-3c9c-401a-b667-629423311fd3)

But it’s much easier to double click **Offset in the bottom left corner** and ask it to bring you to the right place.

![11](https://github.com/user-attachments/assets/dd0965c7-b45f-4546-abab-f4406f949345)

We can see that our value starts at 00 and ends at 03 (since the next entry starts at 04)

![10](https://github.com/user-attachments/assets/b35172fb-6789-4541-8878-0c3e0a80a904)

This, **00 00 80 3F**, is the series of characters that stands for “1” in decimal and needs to be edited to change the speed of the timer. To remove the timer, we can overwrite it with zeros:

![12](https://github.com/user-attachments/assets/fbf53826-d017-419e-a8eb-134a06521d2b)

Notice how the numbers are red now? This is how HxD shows you what you edited. They will turn back to their original colors once you save your file.

To figure out what to replace the existing characters with, you can always look for a different entry with the value you want and copy it over. For example, if I wanted to halve the timer’s speed instead of nullify it, I could go:

![13](https://github.com/user-attachments/assets/41c3293d-5b89-4863-b18e-33bb01ad5711)

Once you made your changes and saved the file, you can return to the Frosty Editor to **Import** it.

![14](https://github.com/user-attachments/assets/c71a0d32-42d7-4499-abf7-d2921a18d04a)

Don’t forget to close the edited file's tab in the Editor and open it again to see the changes.

![15](https://github.com/user-attachments/assets/6c3dc08c-1b5d-4a0b-8cb0-46421771174e)



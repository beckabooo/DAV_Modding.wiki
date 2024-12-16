# Changing NPC Eye Color 
for this sample youre going to need to find the meshvariationdb so for bellara its: prototype/paperdoll/npclight_follower_bellara_paperdoll_bundlegenbp_autobundlegen/MeshVariationDb_Win32. 

there are 111 entries and you might need to edit about from entry 38 to 71 I think? im not sure its a quick and dirty edit so im not 100 percent i got them all.

this is what the entry would look like there are 4 vector parameters but sometimes there are 7 vector parameter entries. what you only need to edit is the vector parameter for tint01_outer, tint02_middle and tint03_inner

oh and make sure you are editing the shader: materials-> [1]-> material variation-> shader->  human_eyeball_master

![image](https://github.com/user-attachments/assets/a6b819d0-7c90-4bfb-8fe1-ef133a4898b2)

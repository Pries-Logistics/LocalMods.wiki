# Scania R 2009

1. Run ETS2, make sure your current truck is **Scania R 2009**, and make a quick save (via Scroll Lock key).

2. Navigate to your ETS2 data folder (typically in Documents\Euro Truck Simulator 2) and copy contents of the archive in it.

![ModsArchive](https://camo.githubusercontent.com/4186d9f22745c83dd269bb55dbb0de825273cfa0d52d07a2f4e8d233931b04e3/68747470733a2f2f692e696d6775722e636f6d2f46494d535956672e706e67)

3. Navigate to profiles, choose the folder that was edited most recently and open it, then go to save\quicksave and decrypt **game.sii** using the **SII_Decypt.exe** which can be downloaded from [here](https://hub.prieslogistics.eu/Driver/Downloads).
*(It's recommended to put the SIIdecrypt in the save folder where game.sii is and just drag&drop the file on the decryptor.)*

4. Open the **game.sii** file using a plain text editor (for example notepad, notepad++, VS Code).

5. Use the Find tool (Ctrl+F) to find *my_truck* and copy its name.

![](https://imgur.com/afZZkyb.png)

6. Paste the truck's name in the Find tool and search for the truck configuration (the truck's name might be appearing multiple times in the document, choose the one that looks similar to the image below).

![](https://i.imgur.com/kmpP09B.png)

7. Scroll down to line *accessories: <number>* and increase the number by **3**.

8. Scroll further down to the first *vehicle_accessory* and paste following lines right above it:

```  
vehicle_addon_accessory : _nameless.XXX.044b.7eb0 {
 slot_name: 1
 slot_name[0]: slot_0
 slot_hookup: 1
 slot_hookup[0]: "pries.scaniaold.sw"
 wear: 0
 data_path: "/def/vehicle/truck/scania.r/accessory/steering_w/standard.sii"
}
 
vehicle_addon_accessory : _nameless.XXX.044b.7f40 {
 slot_name: 1
 slot_name[0]: slot_1
 slot_hookup: 1
 slot_hookup[0]: "Pries.ScaniaR2009.normal"
 wear: 0
 data_path: "/def/vehicle/truck/scania.r/accessory/set_glass/set1.dlc_toys.sii"
}
 
vehicle_addon_accessory : _nameless.XXX.044b.7f41 {
 slot_name: 1
 slot_name[0]: slot_1
 slot_hookup: 1
 slot_hookup[0]: "Pries.ScaniaR2009.topline"
 wear: 0
 data_path: "/def/vehicle/truck/scania.r/accessory/set_glass/set1.dlc_toys.sii"
}
 
vehicle_addon_accessory : _nameless.XXX.044b.7f42 {
 slot_name: 1
 slot_name[0]: slot_1
 slot_hookup: 1
 slot_hookup[0]: "Pries.ScaniaR2009.highline"
 wear: 0
 data_path: "/def/vehicle/truck/scania.r/accessory/set_glass/set1.dlc_toys.sii"
}
```
9. Replace *XXX* with numbers/letters from the *vehicleaccessory*'s name.
For example:

![](https://imgur.com/97Bh9gD.png)

10. Find the accessory, which *datapath* contains *.../scania.r/accessory/steering_w/...*, copy it's name and then delete the accessory.

![](https://imgur.com/i0fbWYT.png)

11. Find the accessory with the name **copied in the previous step** in the accessories list and replace it with the name of the **first** vehicle_addon_accessory that you set in Step 8.

10. Add three new entries called *accessories[XX]:* to the **end of the list** (replace the XX with a number one higher than on the previous line) and copy & paste the name of the **second and third** accessories added in previous steps (the order does not matter).
The accessories list should now look similar to this:

![](https://imgur.com/rGMwEax.png)

11. Scroll all the way down to the end of the file, where you can find *bus_job_log*. Increase *entries: <number>* by **4** and paste these lines right below it:
```
 entries[X]: pries.scaniaold.sw
 entries[X]: pries.scaniar2009.topline
 entries[X]: pries.scaniar2009.normal
 entries[X]: pries.scaniar2009.highline
 ```

12. Replace the X with the next numbers in the list:

![](https://imgur.com/pTWNl5q.png)

13. Paste the following code below the last closing bracket - }, shown above. 
```
accessory_hookup_data : pries.scaniaold.sw {
 model: "/home/PriesMods/Scania/SteeringWheel/OldGen/StreamlineANDR2009.pmd"
 coll: ""
 look: default
 variant: default
 electric_type: aux_light
 name: ""
 icon: ""
 info: 0
 price: 0
 unlock: 0
 suitable_for: 0
 conflict_with: 0
 defaults: 0
 overrides: 0
 require: 0
 steam_inventory_id: nil
}

accessory_hookup_int_data : pries.scaniar2009.topline {
 data: 0
 model: "/home/PriesMods/Scania/ScaniaR2009/Interior/Topline/R2009_Topline.pmd"
 coll: ""
 look: default
 variant: default
 electric_type: aux_light
 name: ""
 icon: ""
 info: 0
 price: 0
 unlock: 0
 suitable_for: 0
 conflict_with: 0
 defaults: 0
 overrides: 0
 require: 0
 steam_inventory_id: nil
}

accessory_hookup_data : pries.scaniar2009.normal {
 model: "/home/PriesMods/Scania/ScaniaR2009/Interior/Normal/R2009_Normal.pmd"
 coll: ""
 look: default
 variant: default
 electric_type: aux_light
 name: ""
 icon: ""
 info: 0
 price: 0
 unlock: 0
 suitable_for: 0
 conflict_with: 0
 defaults: 0
 overrides: 0
 require: 0
 steam_inventory_id: nil
}

accessory_hookup_data : pries.scaniar2009.highline {
 model: "/home/PriesMods/Scania/ScaniaR2009/Interior/Highline/R2009_Highline.pmd"
 coll: ""
 look: default
 variant: default
 electric_type: aux_light
 name: ""
 icon: ""
 info: 0
 price: 0
 unlock: 0
 suitable_for: 0
 conflict_with: 0
 defaults: 0
 overrides: 0
 require: 0
 steam_inventory_id: nil
}
```
14. Save the file and close it.

15. Go back to ETS2 and load the quicksave.

If you followed all steps correctly, the cabin will be replaced with a custom-themed Pries one.
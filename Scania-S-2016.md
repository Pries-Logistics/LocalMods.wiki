# Scania S 2016

1. Run ETS2, make sure your current truck is **Scania S 2016**, and make a quick save (via Scroll Lock key).

2. Navigate to your ETS2 data folder (typically in Documents\Euro Truck Simulator 2) and copy contents of the archive in it.

![ModsArchive](https://camo.githubusercontent.com/4186d9f22745c83dd269bb55dbb0de825273cfa0d52d07a2f4e8d233931b04e3/68747470733a2f2f692e696d6775722e636f6d2f46494d535956672e706e67)

3. Navigate to profiles, choose the folder that was edited most recently and open it, then go to save\quicksave and decrypt **game.sii** using the **SII_Decypt.exe** which can be downloaded from [here](https://hub.prieslogistics.eu/Driver/Downloads).
*(It's recommended to put the SIIdecrypt in the save folder where game.sii is and just drag&drop the file on the decryptor.)*

4. Open the **game.sii** file using a plain text editor (for example notepad, notepad++, VS Code).

5. Use the Find tool (Ctrl+F) to find *my_truck* and copy its name.

![](https://imgur.com/FIpNeDW.png)

6. Paste the truck's name in the Find tool and search for the truck configuration (the truck's name might be appearing multiple times in the document, choose the one that looks similar to the image below).

![](https://imgur.com/zD7BGUc.png)

7. Scroll down to line *accessories: <number>* and increase the number by **2**.

8. Scroll further down to the first *vehicle_accessory* and paste following lines right above it:

```sii
vehicle_addon_accessory : _nameless.XXX.044b.7a30 {
 slot_name: 1
 slot_name[0]: slot_0
 slot_hookup: 1
 slot_hookup[0]: "Pries.New_gen.Steer_wheel"
 wear: 0
 data_path: "/def/vehicle/truck/scania.r_2016/accessory/steering_w/v8.sii"
}

vehicle_addon_accessory: _nameless.XXX.ad3f.21b1 {
 slot_name: 1
 slot_name[0]: slot_10
 slot_hookup: 1
 slot_hookup[0]: "pries.scania_s.normal_roof"
 wear: 0
 data_path: "/def/vehicle/truck/scania.s_2016/accessory/set_glass/set1.dlc_toys.sii"
}

vehicle_addon_accessory: _nameless.XXX.ad3f.21b2 {
 slot_name: 1
 slot_name[0]: slot_10
 slot_hookup: 1
 slot_hookup[0]: "pries.scania_s.high_roof"
 wear: 0
 data_path: "/def/vehicle/truck/scania.s_2016/accessory/set_glass/set1.dlc_toys.sii"
}
```
9. Replace *XXX* with numbers/letters from the *vehicleaccessory*'s name.
For example:

![](https://imgur.com/SrczXls.png)

10. Find the accessory, which *datapath* contains *.../scania.s_2016/accessory/steering_w/...*, copy it's name and then delete the accessory.

![](https://imgur.com/DreQiiU.png)

11. Find the accessory with the name **copied in the previous step** in the accessories list and replace it with the name of the **first** vehicle_addon_accessory that you set in Step 8.

10. Add two new entries called *accessories[XX]:* to the **end of the list** (replace the XX with a number one higher than on the previous line) and copy & paste the name of the **second and third** accessories added in previous steps (the order does not matter).
The accessories list should now look similar to this:

![](https://imgur.com/gz0nU1U.png)

11. Scroll all the way down to the end of the file, where you can find *bus_job_log*. Increase *entries: <number>* by **3** and paste these lines right below it:
```sii
 entries[X]: pries.new_gen.steer_wheel
 entries[X]: pries.scania_s.normal_roof
 entries[X]: pries.scania_s.high_roof
 ```

12. Replace the X with the next numbers in the list:

![](https://i.imgur.com/XppPx37.png)

13. Paste the following code below the last closing bracket - }, shown above. 
```sii
accessory_hookup_data: pries.scania_s.normal_roof {
 model: "/home/PriesMods/Scania/ScaniaS/Interior/NormalRoof/ScaniaSNormalRoof10.pmd"
 look: default
 variant: default
}

accessory_hookup_data: pries.scania_s.high_roof {
 model: "/home/PriesMods/Scania/ScaniaS/Interior/HighRoof/ScaniaSHighRoof10.pmd"
 look: default
 variant: default
}

accessory_hookup_data : pries.new_gen.steer_wheel {
 model: "/home/PriesMods/Scania/SteeringWheel/PriesNewGenSteeringWheel0.pmd"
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
 sync_over_network: true
 steam_inventory_id: nil
}
```
14. Save the file and close it.

15. Go back to ETS2 and load the quicksave.

If you followed all steps correctly, the cabin will be replaced with a custom-themed Pries one.
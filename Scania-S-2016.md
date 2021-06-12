# Local Mod Installation Guide - Scania S 2016

1. Run ETS2, make sure your current truck is **Scania S 2016**, and make a quick save (via **Scroll Lock** key).

2. Navigate to your ETS2 data folder (typically in *Documents\Euro Truck Simulator 2*) and copy contents of the archive in it.<br>
![Screenshot](https://i.imgur.com/FIMSYVg.png)

3. Navigate to profiles, choose the folder that was edited most recently and open it, then go to *save\quicksave* and decrypt **game.sii** using the **SII_Decypt.exe** which can be downloaded from [here](https://hub.prieslogistics.eu/Driver/Downloads).<br>
*(It's recommended to put the SII_decrypt in the save folder where game.sii is and just drag&drop the file on the decryptor.)*

4. Open the **game.sii** file using a plain text editor (for example notepad, notepad++, VS Code).

5. Use the Find tool (Ctrl+F) to find *my_truck* and copy it's name.<br>
![Screenshot](https://i.imgur.com/wF0Z6Xi.png)

6. Paste the truck's name in the Find tool and search for the truck configuration (the truck's name might be appearing multiple times in the document, choose the one that looks similar to the image below).<br>
![Screenshot](https://i.imgur.com/Ei3tqvi.png)

7. Scroll down to line *accessories: \<number\>* and increase the number by **2**.

8. Scroll further down to the first *vehicle_accessory* and paste following lines right above it:<br>
```
vehicle_addon_accessory : _nameless.XXX.0001.0000 {
 slot_name: 1
 slot_name[0]: slot_0
 slot_hookup: 1
 slot_hookup[0]: "pries.sca16_exc_sw"
 wear: 0
 data_path: "/def/vehicle/truck/scania.s_2016/accessory/steering_w/v8.sii"
}
    
vehicle_addon_accessory : _nameless.XXX.0001.0001 {
 slot_name: 1
 slot_name[0]: slot_3
 slot_hookup: 1
 slot_hookup[0]: "pries.sca_h_n"
 wear: 0
 data_path: "/def/vehicle/truck/scania.s_2016/accessory/set_glass/set1.dlc_toys.sii"
}
    
vehicle_addon_accessory : _nameless.XXX.0001.0002 {
 slot_name: 1
 slot_name[0]: ml1
 slot_hookup: 1
 slot_hookup[0]: "pries.sca_h_l"
 wear: 0
 data_path: "/def/vehicle/truck/scania.s_2016/accessory/intlight_bck/raven.sii"
}
```

1. Replace *XXX* with numbers/letters from the *vehicle_accessory*'s name.<br>
For Example:<br>
![screenshot](https://i.imgur.com/wWQ0jEH.png)

8. Find the accessory, which *data_path* contains *.../scania.s_2016/accessory/steering_w/...*, **copy it's name** and then **delete it**.<br>
![screenshot](https://i.imgur.com/iV5Z4Fl.png)

1. Find the accessory with the name** copied in previous step** in the accessories list and **replace** it with the name of the **first** *vehicle_addon_accessory* that you set in **Step 7**.

2. Add two new entries called *accessories[XX]:* to the **end of the list** (replace the XX with a number one higher than on the previous line) and copy&paste names of the remaining two accessories added in previous steps.<br>
The accessories list should now look similar to this:<br>
![screenshot](https://i.imgur.com/jRcE3Y2.png)

11. Scroll **all the way down** to the end of the file. You should find *bus_job_log* there.

12. Increase *entries* by 4 and **paste these lines right below it**.
```
 entries[X]: pries.sca16_exc_sw
 entries[X]: pries.sca_h_n
 entries[X]: flare.vehicle.intlight_bck.yel_pn
 entries[X]: pries.sca_h_l
```

13. Replace the X with according numbers **starting from 0** (like in image below).<br>
![screenshot](https://i.imgur.com/btWUsJE.png)

14. Paste the following code **between the last two closing brackets** - **}**<br>
```
accessory_hookup_data : pries.sca16_exc_sw {
 model: "/home/PriesMods/Scania/Scania16_sw_exc/s_sw_n_1.pmd"
 coll: ""
 look: s_sw_n_p
 variant: s_sw_n_p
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
   
accessory_hookup_int_data : pries.sca_h_n {
 model: "/home/PriesMods/Scania/ScaniaS_exc/High/pries_sca_h_n.pmd"
 coll: ""
 look: p_s_h_n
 variant: p_s_h_n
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

flare_vehicle : flare.vehicle.intlight_bck.yel_pn {
 light_type: electrics
 type: spot
 setup: candela_hue_saturation
 ambient_color: (0, 0, 0)
 diffuse_color: (50, 46, 100)
 specular_color: (10, 46, 100)
 range: 2
 cut_range: 0
 cut_direction: forward
 attenuation_start_range: -1
 forward_distance: false
 inner_angle: 1
 outer_angle: 100
 fade_distance: &7f800000
 fade_span: &7f800000
 yaw_offset: 0
 pitch_offset: 0
 roll_offset: 0
 always_on: false
 dir_type: wide
 flare_inner_angle: 0
 flare_outer_angle: 0
 scaling_start_distance: 0
 scaling_end_distance: &7f800000
 scale_factor: 1
 default_scale: 1
 model: ""
 visual_offset: &3e99999a
 state_change_duration: &3da9fbe7
}

accessory_hookup_data : pries.sca_h_l {
 model: "/home/PriesMods/Scania/Scania_2016_lights/High/scania_h_l_ml1.pmd"
 coll: ""
 look: s_l_h_n
 variant: s_l_h_n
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

15. **Save the file** and close it.

16. Go back to ETS2 and **load the quicksave**.

17. If you followed all steps correctly, the cabin will be replaced with a custom-themed Pries one.
1. A normal homing of all axes using the z endstop for Z (this is not part of this plugin).
   Now we have a zero point in Z. Everything is now relative to this point. So, a new
   homing would change everything because the homing is not as precise. This is one point,
   why absolute offset values (of a calibration result) are not so relevant.
2. Determine the height of the nozzle by touching the tip of the nozzle on the z endstop
   (this can be slightly different to the homed one):
   ![nozzle-position](https://user-images.githubusercontent.com/28778989/221304410-21439073-023c-474f-bcf8-0866a8ee4d4b.png)
3. Determine the height of the mag-probe by probing the switch body at the z-endstop:
   ![switch-position](https://user-images.githubusercontent.com/28778989/221304459-a0b864e3-7af3-46c8-ab76-5535110f7144.png)
4. Calculate the offset between the tip of the nozzle and the trigger point of the
   mag-probe:

   $nozzle switch offset = mag probe height - nozzle height + switch offset$

   
   ![switch-offset](https://user-images.githubusercontent.com/28778989/221304654-1bbe52f5-72d2-4b41-a6ba-b78dfe3da72c.png)

5. Determine the height of the print surface by probing one point with the mag-probe.
6. Now, calculate the final offset:

   $probe offset = probed height - calculated nozzle switch offset$

7. Finally, the calculated offset is applied by using the `SET_GCODE_OFFSET` command
   (a previous offset is reset first!).

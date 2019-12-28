Below is documentation for the **settings.yml** file in the plugin. Please note that no other files should be edited.

**General:**
`Play_Sounds`: true/false - play sounds upon placing blueprints.

**Block**:
* `Show_Error_Preview`: true/false - show a preview of the blocks that are in the way using `Error_Block`.
* `Error_Block`: bukkit material - the block used to show a player what block is in the way.
* `Block_Timeout`: integer - the amount of time (in seconds) the error preview is shown.
* `No_Place_Outside_Claims`: true/false - should a player be able to place blueprints outside claims?
* `No_Place_Block_In_Way`: true/false - should a blueprint not be placed with blocks in the way?
* `No_Place_Admin_Claim`: true/false - should a blueprint be placed if even one block of it goes into an admin claim?
* `Ignore_Blocks`: bukkit material(s) - list of blocks that the plugin will ignore if they are in the way.

**Messages:**
* *Pretty straight forward but here is some explanation*
* `Message_Prefix`: prefix the plugin will use for every message (INCLUDE A SPACE AT THE END!)
* `Reload_Success`: message sent upon reload being successful.
* `Build_Success`: message sent upon blueprint placement being successful.
* `Blueprint_Not_In_Claim`: message sent when blueprint hasn't been placed in a claim.
* `Player_Not_Trusted`: message sent when a player is not trusted in the claim the blueprint has been placed in.
* `Blueprint_In_Admin_Claim`: message sent when a blueprint is placed in an admin claim.
* `Show_Error_True_Message`: message sent if in the config `Show_Error_Preview` is true, and there are blocks in the way.
* `Show_Error_False_Message`: message sent if in the config `Show_Error_Preview` is false, and there are blocks in the way.



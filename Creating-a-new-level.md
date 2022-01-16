# A simple guide on how to create a simple level

## Workspace setup
To setup the workspace.
* Go to ``Rampancy > Open Level UI``
  * [[/images/CreateLevel/Rampancy3.png|Open Level UI]]
* Go to ``Rampancy > Tool Output``
  * [[/images/CreateLevel/Rampancy5.png|Tool output]]
* Go to ``Windows > Realtime CSG Window``
  * [[/images/CreateLevel/Rampancy4.png|Realtime CSG Window]]

And dock them where you want.

In the Rampancy Level UI, under the Materials tab click the ``Sync materials from Halo1mcc``.
This might take a while so please wait.
When its done you should have a representation of shaders from Halo 1 under ``Halo1mcc/TagData``

[[/images/CreateLevel/Rampancy7.png|Sync materials from Halo1mcc]]


## Basics
Open the project in unity and then click the ``Rampancy > Create new level``
[[/images/CreateLevel/Rampancy1.png|Create new level]]

In the popup enter a name for the level with out any spaces and click create.

[[/images/CreateLevel/Rampancy2.png|Create new level popup]]

In the realtime CSG window click the Generate tab and then box

[[/images/CreateLevel/Rampancy6.png|Realtime CSG]]

In the main scene view click and drag out a large box, w 40m x l 40m x h 30m
Select the top face of the box we created (use the realtime csg window, Surfaces)
[[/images/CreateLevel/Rampancy8.png|Set sky mat]]

Select the floor and set it to the ``metal plate floor_mat`` and the walls to ``metal flat floor_mat``
The scene should look like this now.

[[/images/CreateLevel/Rampancy9.png|Scene example]]

Press f6 now to compile the level, this will build the base level data and the scenario tags.

### Guerilla / Sapien setup
Open the level scenario file, you should find it in ``tags\levels\test\test.scenario``
Now add a sky to the file, ``skies > add`` and then open select ``sky\clear afternoon\clear afternoon`` and ``ctrl > s`` to save it.

Now go back to Rampancy and press f6 again to compile, now that we have a sky set the lightmap baking will have a light source to light the level with.

Open the level in Sapien next to place a player spawn.
In the hierarchy view select ''Player starting points'' and right click to place a spawn point some where in the level.

[[/images/CreateLevel/Sapien1.png|Sapiensetup]]

Save the level and then go back to Rampancy.

Press F5 to open the level in Tag Test.

You should now be playing your test level :D

### Errors
Hopefully you don't get any but if you do check the ``Tool Output`` window for the output of tool after pressing f6, the output will be listed there.
A clear compile looks like

[[/images/CreateLevel/Rampancy10.png|Tool output]]

If there are some geometry errors check the ''Debug Geo'' object to find the trouble area.

[[/images/CreateLevel/Rampancy11.png|Debug Geo]]


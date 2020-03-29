_**We use Unreal Engine and Microsoft's open source AirSim simulator for computing the driving performance.**_

**Setting up the Unreal Engine**
1. Install [Unreal Engine](https://www.unrealengine.com/) Version 4.18
2. Download the following Unreal Assets:
    - https://mshare.xyz/file/AAADl2
    - http://www.mediafire.com/file/1xd6z5egby4zyiy/City_pack.rar
    - http://www.mediafire.com/file/7o2q4xctbz56q61/MRT_Rel1.zip

---

**Setting up the AirSim Simulator**
1. Install [Visual Studio 2017](https://visualstudio.microsoft.com/vs/older-downloads). Make sure to include the following in your Visual Studio installation:    
    - Windows 8.1 SDK
    - Latest version of the .Net SDK
2. Clone the [AirSim](https://github.com/Microsoft/AirSim.git) repo and follow the build [guide](https://microsoft.github.io/AirSim/docs/build_windows/).
3. Insert the AirSim plugin into the Unreal environment provided in the [first link](https://mshare.xyz/file/AAADl2). You can use the following tutorials to guide you.
    - https://microsoft.github.io/AirSim/docs/unreal_custenv/
    - https://www.youtube.com/watch?v=1oY8Qu5maQQ
    
    Make sure to delete the `mantinee` component from the World Outliner to be able to use the AirSim vehicle. 

---

**After completing the above steps, you now have a running Unreal environment with the AirSim plugin installed into it.**

Now create a new Unreal project, and add all the downloaded assets into the `Content` folder of the project. 
The folder should now look like this:

```
├── City_Pack
├── Collections
├── Developers
├── MRT
├── ModularNeighborhoodPack
├── Vehicle
└── VehicleBP   

```

1. Download the following [test road](https://github.com/ahmedkrmn/AirSim/raw/master/DrivingTracks/rank1_road1.umap) and add it in a new directory called `Maps` in the `Content` folder.
2. Insert the AirSim plugin into the project.

Now run the project in Unreal and load the new downloaded map. You can now test the road :)
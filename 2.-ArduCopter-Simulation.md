The following steps are for setting up and running the ArduCopter SITL in Linux. All documentation was retrieved from the following [source](https://ardupilot.org/dev/docs/building-setup-linux.html#building-setup-linux).


## Setting Up the Simulator
1. Install Basic Packages
```
sudo apt-get update
sudo apt-get install git
sudo apt-get install gitk git-gui
```

2. Navigation To a `Downloads` Directory and Clone the Ardupilot Repo
```
cd ~/Downloads
git clone https://github.com/ArduPilot/ardupilot.git
```

3. Navigate to the `ardupilot` Directory and Update/Install Packages
```
cd ardupilot
git submodule update --init --recursive
Tools/environment_install/install-prereqs-ubuntu.sh -y
```

4. Reload the Path and Initialize the Simulator
```
. ~/.profile
sim_vehicle.py -w
```


## Adding Locations
There are several in-built locations for simulation - but none of them are useful for AAV. Thus, new locations can be added as follows.

1. Navigate to the Locations.txt File `ardupilot/Tools/autotest/locations.txt`

2. Open the Text File and Add Your Tag and Location (lat, long, alt, heading) to the List

Some Notable Locations as Follows
```
SUAS = 38.145018, -76.428149, 6.7, 0
Kentland = 37.196976, -80.578274, 522, 0
```

## Running the Simulator
1. Update Mavlink (Good Practice Prior to Every Simulation)
```
pip install --upgrade pymavlink MAVProxy --user
```

2. Navigate to the ArduCopter (ArduPlane, ArduRover, etc.) Directory and Run the Simulation (--console and --map are Optional for Visualization)
```
cd ~/Downloads/ardupilot/ArduCopter
sim_vehicle.py -L SUAS --console
```

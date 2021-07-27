The following steps allow for Mission Planner installation on Ubuntu 18.04 or above. It is important to note that there are some things that are not compatible (list below) - but it works for the most part.

1. Install Dependencies
```
sudo apt install mono-runtime libmono-system-windows-forms4.0-cil libmono-system-core4.0-cil libmono-system-management4.0-cil libmono-system-xml-linq4.0-ci
```

2. Install Mono
```
sudo apt install mono-complete
```

3. [Download](https://firmware.ardupilot.org/Tools/MissionPlanner/MissionPlanner-latest.zip) the Latest Zipped Version of Mission Planner

4. Unzip File to Directory (Creating a MissionPlanner Folder in Downloads is Recommended)

5. Go Into the Directory and **Run** Mission Planner
```
mono MissionPlanner.exe
```




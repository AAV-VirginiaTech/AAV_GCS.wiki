This repository includes all the files used in addition to the base AUVSI SUAS Interoperability System (Interop) for AAV's Ground Control Setup on **Ubuntu 20.04**. The setup provided in the following sections may not work with 18.04 or below! The base Interop documentation can be found [here](https://github.com/auvsi-suas/interop). The following programs must be installed:

- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Docker Engine](https://docs.docker.com/engine/installation)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [Mavproxy](https://ardupilot.org/mavproxy/docs/getting_started/download_and_installation.html#)
- [QGroundControl](https://docs.qgroundcontrol.com/master/en/getting_started/download_and_install.html)
- [Python 3](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu)

## Tips and Tricks

- Don't Run Ubuntu in a Virtual Machine. This has caused issues in the past. Either [Dual Boot](https://itsfoss.com/install-ubuntu-1404-dual-boot-mode-windows-8-81-uefi/) or Single Boot Ubuntu for usage.

- When you receive Interop details at check-in (INTEROP_SERVER_IP, USERNAME, PASSWORD, etc.), copy the code lines from _3. Interop Integration_ and modify them to include the exact information. This will make server integration easier when at the flight line as you can copy-paste with ease.

- Make sure that all **altitude** values for taget waypoints output as **absolute (MSL)**. This should be done automatically by the file generation script.

- Make sure to update the airdrop process in the `mission_to_files.py` scripts to ensure proper airdrop command creation in the automatically produced mission files!

- Keep This Document Updated!!!
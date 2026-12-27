# Installing ACME on a Raspberry Pi

ACME requires **Python 3.12** or newer. Which steps are necessary on a Raspberry Pi depends on the Python version that comes with the installed Raspberry Pi OS version:

<!-- TODO verify the shipped Python versions before publishing -->
| Raspberry Pi OS | Based on  | Python version | What to do                                                                                  |
|:----------------|:----------|:---------------|:--------------------------------------------------------------------------------------------|
| "Trixie"        | Debian 13 | 3.13           | Use the installed Python in a virtual environment. See [Trixie or newer](#installation-for-raspberry-pi-os-trixie-or-newer). |
| "Bookworm"      | Debian 12 | 3.11           | The installed Python is too old. Install a newer Python version with *pyenv*. See [Bookworm](#installation-for-raspberry-pi-os-bookworm). |
| "Bullseye" or older | Debian 11 or older | 3.9 or older | Upgrade the operating system if possible. Otherwise see [older versions](#installation-for-older-raspberry-pi-os-versions). |

You can check the installed Python version with the following command:

```sh title="Check the Python Version"
python3 --version
```

Some of the external Python packages that ACME uses contain native code. If no pre-built package is available for a Raspberry Pi, especially for the 32-bit versions of Raspberry Pi OS, then these packages are built during the installation. This requires some extra system libraries, which are listed in the sections below.


## Installation for Raspberry Pi OS "Trixie" or Newer

Raspberry Pi OS "Trixie" comes with Python 3.13, so no other Python version needs to be installed. It is still recommended to install ACME in a virtual environment to keep the system installation clean.

### Installing Extra Libraries

The following command installs the support for virtual environments, and the system libraries that are needed if some of the external Python packages must be built during the installation:

```sh title="Install Extra Libraries"
sudo apt update
sudo apt install -y python3-venv libgeos-dev libpq-dev
```

### Creating a Virtual Environment

The following commands create a virtual environment *acme-venv* in the home directory and activate it:

```sh title="Create and Activate a Virtual Environment"
python3 -m venv ~/acme-venv
source ~/acme-venv/bin/activate
```

The virtual environment must be activated again in every new shell before ACME can be run.

### Next Steps

Continue with the [installation of ACME](../setup/Installation.md) itself.


## Installation for Raspberry Pi OS "Bookworm"

Raspberry Pi OS "Bookworm" comes with Python 3.11, which is too old to run ACME. Do **not** replace the system's Python version, because the operating system depends on it. Instead, install a newer Python version with [pyenv](https://github.com/pyenv/pyenv){target=new} in a virtual environment.

### Installing Extra Libraries and Components

*pyenv* builds Python from its source code. This requires a couple of system libraries and tools that must be installed first. Some of them are also needed if some of the external Python packages must be built during the installation.

<!-- TODO verify that all packages are available on Bookworm before publishing -->
```sh title="Install Extra Libraries and Components"
sudo apt update
sudo apt install -y build-essential git curl tk-dev libncurses-dev libreadline-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev libatlas-base-dev libgeos-dev gfortran cmake libpq-dev
```

### Installing pyenv

The easiest way to install *pyenv* is to run the automatic installer as described [here](https://github.com/pyenv/pyenv#automatic-installer){target=new}:

```bash title="pyenv Automatic Installation"
curl https://pyenv.run | bash
```

After this installation is finished, follow the on-screen instructions to update the *.bashrc* file so that *pyenv* and its virtual environments are always initialized.

### Installing Python

The following commands install the latest Python 3.13 version and create a virtual environment *acme-3.13* from it:

```sh title="Install Python and Create a Virtual Environment"
pyenv install 3.13
pyenv virtualenv 3.13 acme-3.13
```

!!! Warning "This takes time"
	Building Python on a Raspberry Pi can take a long time, especially on older models like the Raspberry Pi 3B. Make sure that the Raspberry Pi has a sufficient power supply and cooling, and that the installation is not interrupted.

See [How to Install pyenv](HowTo-pyenv.md) for further details, e.g. how to enable the virtual environment for a directory.

### Next Steps

Activate the virtual environment and continue with the [installation of ACME](../setup/Installation.md) itself.


## Installation for older Raspberry Pi OS Versions

Raspberry Pi OS "Bullseye" and older versions come with a Python version that is much older than the version required by ACME. If possible, upgrade the Raspberry Pi to a current Raspberry Pi OS version and follow the instructions above.

If an upgrade is not possible then follow the instructions for [Raspberry Pi OS "Bookworm"](#installation-for-raspberry-pi-os-bookworm) to install a newer Python version with *pyenv*. Some of the libraries listed there may have different names on older versions, or may not be available at all. In this case, leave them out of the installation command, or look for the corresponding package of the older version.

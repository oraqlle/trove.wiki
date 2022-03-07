## Installing DDS

Copy the command pertaining to your system.

```shell
# For Linux, writes a file in the working directory called "dds"
curl dds.pizza/get/linux -Lo dds
```

```shell
# For macOS, writes a file in the working directory called "dds"
curl dds.pizza/get/macos -Lo dds
```

```powershell
# Writes a file in the working directory called "dds.exe"
Invoke-WebRequest dds.pizza/get/windows -OutFile dds.exe
```

#### Additional steps

On Linux, macOS or other Unix systems you'll have to mark the file as an executable.

```shell
# Add the executable bit to the file mode for the file named "dds"
chmod +x dds
```

### Add to PATH

```shell
./dds install-yourself
```

## Adding Trove

Run this single command to install the Trove to you local database:
```shell
dds pkg repo add "https://trovepi.dev"
```

## Clone Template Package

Clone the [DDS template](https:/githib.com/oraqlle/dds-template) into your own GitHub and then clone this onto your local machine.

**Note:** More details on [[Templates]] page.

## Verify

In the clone's directory, run:

```shell
dds build -t :gcc
```

The output should be:
```shell
Hello from the DDS-template
```

**Note:** _For information on file extensions conventions, see [DDS file extensions](https:/dds.pizza/docs/guide/packages.html)._

## Setup Package

Edit the variables of the *.json5 meta-data files.

### package.json5

- Add a word denoting the name of your package between the single quotes following the variable `name:`.
- Add a version.
- Add a namespace for your package to be contained within.
- Add any package dependencies.

### library.json5

- Add a word for the name of the library you are creating in the single quotes following `name:`.
- If any packages dependencies were added, you have to specify which libraries your using in your own library/package.

**Note:** _Full instructions for adding and using dependencies can be found on the [[Adding Dependencies]] page._
**Note:** _To create a package with multiple libraries, checkout the [[Multiple Libraries]] page._

You may also edit the names of any of the directories and files you want, just make sure to update the `#include` macros with in the code while its small.

## Start Coding

Your package is now setup for building with DDS. Add 
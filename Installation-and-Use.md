# GWAT User Manual

## Installation

### From releases

Builds for Windows and Linux can be found in our [releases](https://github.com/gravitywaveanalysistool/gwat/releases/tag/stable)

#### MacOS

Unfortunately, due to issues with M1 macs and Apple's dislike of non approved developers, users must build GWAT to use it on MacOS, refer to [Building on Linux/MacOS](https://github.com/gravitywaveanalysistool/gwat/wiki/Installation-and-Use#linuxmacos)

### GDL installation

GWAT relies on IDL®* or GDL to calculate gravity wave parameters. If you do not need gravity wave parameters, but only graphs, GWAT will run just fine without either.

To install GDL refer to [GDL's webpage](https://github.com/gnudatalanguage/gdl)

#### Windows

On Windows, you will need to add GDL to the PATH environment variable.

*IDL is a registered trademark of [NV5 Geospatial Solutions Inc.](https://www.nv5geospatialsoftware.com/Products/IDL)

### Building GWAT from source

To build GWAT, you need [python 3.x](https://www.python.org/downloads/) and [pip](https://packaging.python.org/en/latest/tutorials/installing-packages/) installed.

#### Linux/MacOS

```
git clone https://github.com/PiesArentSquare/csc380-team-e.git
cd csc380-team-e
chmod +x build.sh
./build.sh
```

#### Windows

```
git clone https://github.com/PiesArentSquare/csc380-team-e.git
cd csc380-team-e
build.bat
```

If the last line gives an error run
```
./build.bat
```


## Supported Data Formats


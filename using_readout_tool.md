# About
Illustrates how to use the Readout tool `xhptdc_readout.exe`.

# Build the Project
If you want to build the project, please refer to [Readout Tool ReadMe](https://github.com/cronologic-de/xhptdc8_babel/blob/main/rust/readout/README.md).

# Run the Application
## Prerequisites
- The following files are needed to be copied to exe directory or to be on the PATH, carefully select the DLL corresponding to the same platform you are running the tool on:
  * xhptdc8_util.dll/xhptdc8_util_64.dll
  * xhptdc8_driver.dll/xhptdc8_driver_64.dll
- Just run from Windows command line:
```CMD
.\xhptdc8_readout_64.exe
```
Or, for 32Bit Windows:
```CMD
.\xhptdc8_readout.exe
```

# Command-line Options 
## Usage

```CMD
-----------------------------------------------------------------------------
                 xHPTDC8 Readout Tool Application
-----------------------------------------------------------------------------

Initializing xHPTDC8 device... Done
xHPTDC8 Readout Tool 1.0
Where users can gather data directly from the device to test it without having to write specific code.

USAGE:
    xhptdc8_readout.exe [FLAGS] [OPTIONS]

FLAGS:
    -b, --binary     The content of the TDCHit structure bit by bit, so 96 bits per hit. Default is csv.
        --csv        (Default) One line of text per hit, seperated by commas, "time, channel, type, bin"
    -l, --log        Enable to display log message.
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -c, --config <YAML_FILE>...    A list of YAML files for the configuration.
    -f, --filesno <NUMBER>         The number of files to be written. Default is 0.
    -n, --hitsno <HITS_NUMBER>     The number of hits per file. Default is 10,000.
    -o, --output <FILE>            The file to which the output will be written. Default is "output.csv"
```

## Examples

### Nothing specified 
If nothing is passed to the application command line:
1. All installed devices serials will be displayed.
2. Hits will be read from the device using default values:

| Parameter | Default Value |
| ------- | ------ |
| File Format | csv   |
| Output File Name | output.csv  |
| Configuration Files | None |
| Hits Number | 10,000 |
| Files Number | 1 |

For instance:
```CMD
xhptdc8_readout.exe
```

The following will be displayed:
```CMD
-----------------------------------------------------------------------------
                 xHPTDC8 Readout Tool Application
-----------------------------------------------------------------------------

Initializing xHPTDC8 device... Done

Installed Devices Serials for TDC(s): 1
1) index 0: xHPTDC8 serial 21.108

Configuring device using default configuration...Done
████████████████████████████████████████████████████████████████████████████████████████████████████████████████ 100/100

Cleaning up... Done
-----------------------------------------------------------------------------
                          End of Application
-----------------------------------------------------------------------------
```

### With Parameters
For this command:
```CMD
xhptdc8_readout -c C:\Temp\yaml1 -f=10 -b -o MyFileName -n 50000
```
The following will be done:
| Parameter | Default Value | Notes | 
| ------- | ------ | ------ |
| File Format | binary   | Because of the `-b` flag |
| Output File Name | MyFileName0001.dat to MyFileName0010.dat |  `.dat` because of `-b`, 10 files because of `-f=10` |
| Configuration Files | C:\Temp\yaml1 | Applying configuration from yaml1 on default configuration |
| Hits Number | 50,000 | 50,000 per file, for 10 files |
| Files Number | 10 | From MyFileName0001 to MyFileName0010 | 


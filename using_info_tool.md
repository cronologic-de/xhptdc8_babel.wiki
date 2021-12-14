# About
Illustrates how to use the info tool `xhptdc_info.exe`.

# Build the Project
If you want to build the project, please refer to [Info-Tool ReadMe](https://github.com/cronologic-de/xhptdc8_babel/blob/main/go/info/src-cgo/README.md).

# Run the Application
## Prerequisites
1. `xhptdc8_driver_64.DLL` is either on the %PATH% of the system, or in the same folder of `xhptdc8_info.exe`/`xhptdc8_info_64.exe`
## Run
Just run from Windows command line:
```CMD
.\xhptdc8_info_64.exe
```
Or, for 32Bit Windows:
```CMD
.\xhptdc8_info.exe
```

# Command-line Options 
## Usage

```CMD
Command:
  xhptdc8_info_64.exe [TDC] [Flags]
Usage:
  [TDC]   is either an integer as the index of the TDC, or a serial number of the TDC
		  passed as a value of the flag -tdc, i.e. -tdc=[TDC]	
  [Flags] Can be one or more of the following flags:
          -v            show size and version information for all selected structures
          -static       show static_info
          -temp         show temperature_info
          -temperature  show_temperature_info
          -fast         show fast_info
          -clock        show clock_info
          -all          show all infos structures
          -h            show this help
          -d            output requested data in JSON only with no headers
```

## Examples
### Nothing specified 
If nothing is passed to the application command line, then the following will be displayed:
1. All installed devices serials, sorted by serial number.
2. Help about the command line options.
3. Static information of all TDC(s) installed.
For instance:
```CMD
>.\xhptdc8_info_64.exe
```

The following will be displayed:
```CMD
-----------------------------------------------------------------------------
               xHPTDC8 Information Utility Application
-----------------------------------------------------------------------------

Installed Devices Serials for 1 TDC(s):
1 ) index: 0 xHPTDC8 serial 21.108


About the application
Command:
  xhptdc8_info_64.exe [TDC] [Flags]
Usage:
  [TDC]   is either an integer as the index of the TDC, or a serial number of the TDC
  [Flags] Can be one or more of the following flags:
          -tdc=[TDC]    is either an integer as the index of the TDC, or a serial number of the TDC
          -v            show size and version information for all selected structures
          -static       show static_info
          -temp         show temperature_info
          -temperature  show_temperature_info
          -fast         show fast_info
          -clock        show clock_info
          -all          show all infos structures
          -h            show this help
          -d            output requested data in JSON only with no headers



Static Information of all TDC(s):
static_info of xHPTDC8 serial 21.108 at index 0
{
  "size": 80,
  "version": 1,
  "board_id": 10,
  "driver_revision": "0.0.18",
  "driver_build_revision": 1,
  "firmware_revision": 0,
  "board_revision": 0,
  "board_configuration": 0,
  "subversion_revision": 0,
  "chip_id": [
    "0x8010",
    "0x8010"
  ],
  "board_serial": 21.108,
  "flash_serial_high": "0x0",
  "flash_serial_low": "0x0",

  "flash_valid": 0,
  "calibration_date": "2020-01-01 00:00"
}

-----------------------------------------------------------------------------
                          End of Application
-----------------------------------------------------------------------------
```

### TDC is specified with no other option
If only a TDC is specified with no other options, then the following will be displayed:
1. All xHPTDC8 are listed, sorted by serial number.
2. Only static info of the selected board is displayed.

For instance:
Using TDC index (starting at 0) in the list:
```CMD
>.\xhptdc8_info_64.exe -tdc=0
```
or, using TDC serial number: 
```CMD
>.\xhptdc8_info_64.exe -tdc=21.108
```

The following is displayed:
```CMD
-----------------------------------------------------------------------------
               xHPTDC8 Information Utility Application
-----------------------------------------------------------------------------

Installed Devices Serials for 1 TDC(s):
1 ) index: 0 xHPTDC8 serial 21.108

static_info of xHPTDC8 serial 21.108 at index 0
{
  "board_id": 10,
  "driver_revision": "0.0.18",
  "driver_build_revision": 1,
  "firmware_revision": 0,
  "board_revision": 0,
  "board_configuration": 0,
  "subversion_revision": 0,
  "chip_id": [
    "0x8010",
    "0x8010"
  ],
  "board_serial": 21.108,
  "flash_serial_high": "0x0",
  "flash_serial_low": "0x0",
  "flash_valid": 0,
  "calibration_date": "2020-01-01 00:00"
}
-----------------------------------------------------------------------------
                          End of Application
-----------------------------------------------------------------------------
```

### TDC is specified with one structure
If a TDC is specified with one structure (e.g. _fast_info_), then the following will be displayed:
1. All xHPTDC8 are listed, sorted by serial number.
2. Only the information of the selected structure (e.g. _fast_info_) of the selected board is displayed.

For instance:
Using TDC index (starting at 0) in the list:
```CMD
>.\xhptdc8_info_64.exe -tdc=0 -fast
```

The following is displayed:
```CMD
-----------------------------------------------------------------------------
               xHPTDC8 Information Utility Application
-----------------------------------------------------------------------------

Installed Devices Serials for 1 TDC(s):
1 ) index: 0 xHPTDC8 serial 21.108

fast_info of xHPTDC8 serial 21.108 at index 0
{
  "fpga_rpm": 0,
  "alerts": 0,
  "pcie_pwr_mgmt": 0,
  "pcie_link_width": 1,
  "pcie_max_payload": 0,
  "state": 0
}
-----------------------------------------------------------------------------
                          End of Application
-----------------------------------------------------------------------------
```

### TDC is specified with one structure, and with `-v`
If a TDC is specified with one structure (e.g. _fast_info_), then the following will be displayed:
1. All xHPTDC8 are listed, sorted by serial number.
2. Only the information of the selected structure (e.g. _fast_info_) of the selected board is displayed, with `size` and `version` displayed.

For instance:
Using TDC index (starting at 0) in the list:
```CMD
> .\xhptdc8_info_64.exe -tdc=0 -fast -v
```

The following is displayed:
```CMD
-----------------------------------------------------------------------------
               xHPTDC8 Information Utility Application
-----------------------------------------------------------------------------

Installed Devices Serials for 1 TDC(s):
1 ) index: 0 xHPTDC8 serial 21.108

fast_info of xHPTDC8 serial 21.108 at index 0
{
  "size": 32,
  "version": 2,
  "fpga_rpm": 0,
  "alerts": 0,
  "pcie_pwr_mgmt": 0,
  "pcie_link_width": 1,
  "pcie_max_payload": 0,
  "state": 0
}
-----------------------------------------------------------------------------
                          End of Application
-----------------------------------------------------------------------------
```

### TDC is specified with `-all`
If a TDC is specified with one structure (e.g. _fast_info_), then the following will be displayed:
1. All xHPTDC8 are listed, sorted by serial number.
2. All the information of the selected structure are displayed.

For instance:
Using TDC index (starting at 0) in the list:
```CMD
> .\xhptdc8_info_64.exe -tdc=21.108 -all
```

The following is displayed:
```CMD
-----------------------------------------------------------------------------
               xHPTDC8 Information Utility Application
-----------------------------------------------------------------------------

Installed Devices Serials for 1 TDC(s):
1 ) index: 0 xHPTDC8 serial 21.108

clock_info of xHPTDC8 serial 21.108 at index 0
{
  "cdce_locked": 0,
  "cdce_version": 0,
  "use_ext_clock": 0,
  "fpga_locked": 0
}
fast_info of xHPTDC8 serial 21.108 at index 0
{
  "fpga_rpm": 0,
  "alerts": 0,
  "pcie_pwr_mgmt": 0,
  "pcie_link_width": 1,
  "pcie_max_payload": 0,
  "state": 0
}
static_info of xHPTDC8 serial 21.108 at index 0
{
  "board_id": 10,
  "driver_revision": "0.0.18",
  "driver_build_revision": 1,
  "firmware_revision": 0,
  "board_revision": 0,
  "board_configuration": 0,
  "subversion_revision": 0,
  "chip_id": [
    "0x8010",
    "0x8010"
  ],
  "board_serial": 21.108,
  "flash_serial_high": "0x0",
  "flash_serial_low": "0x0",
  "flash_valid": 0,
  "calibration_date": "2020-01-01 00:00"
}
temperature_info of xHPTDC8 serial 21.108 at index 0
{
  "tdc": [
    46.3,
    46.3
  ],
  "fpga": 65
}
-----------------------------------------------------------------------------
                          End of Application
-----------------------------------------------------------------------------
```
### Running from PowerShell
When running from PowerShell, board serial should be enclosed within two Single quotations, e.g.
```CMD
.\xhptdc8_info_64.exe -tdc='20.277' -temp
```
Otherwise, you might get an error:
```CMD
Error: Board index entered < 20 > is out of bound.
```

---

## Additional Information
### Commandline Flags Formats
Commandline parser is based on [`flag` Go Standard Library](https://pkg.go.dev/flag), all formats supported by `flag` are supported consequently by the application.

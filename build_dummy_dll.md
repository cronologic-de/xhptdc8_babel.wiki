# Build Dummy DLL

## Introduction
Building the Dummy DLL code to get xHPTDC8_dummy.dll and xHPTDC8_dummy.lib for both x64 and x86 outputs of 

## Build Using MSBuild 

### Prerequisites
The following are prerequisite for the Windows environment for the script to run successfully:
1. MSBuild is installed 
2. PowerShell is up and running 
3. User has administrator privilege 
4. Probably, the PowerShell Execution Policy should allow running scripts, you might need to do something like _Set-ExecutionPolicy unrestricted -scope currentuser_  

## Steps 
1. Run PowerShell as an administrator 
2. Locate the directory where "build_ms.ps1" script is located, should be under <your repository>\xhptdc8_babel\dummy
3. Run the script

# To Build the Visual Studio Solution:
1. Install the latest Wwise SDK, CMake and Python.
2. Run 'configure_project.py' By default this will create a Visual Studio 2019 x64 solution under /build/. Run 'configure_project.py -h' to see available options. Adding the reaper path is useful (eg: 'configure_project.py -reaper64_dir "C:\Program Files\REAPER (x64)"') as this will automatically copy the DLL to your plugins folder as well as configure Reaper to open in the debugger. To reconfigure simply delete the build directory and re-run the python script.
3. (Optional) Replace reaper_plugin_functions.h with a version for your reaper install by running [developer] Write C++ API functions header action from your Reaper installation.
4. If the Python configuration works properly, you'll find a VS Solution file at /build/reaper_waapi_transfer.sln

Note: You should only need to run configure_project.py once to begin working with the source, or anytime you need to make changes to the project settings. After that you should be able to Build the dll from the solution.

# Editing the Source
1. Open /build/reaper_waapi_transfer.sln
2. Modify the source with any changes you desire
3. Editing from within the solution will directly modify the source files. Editing types.h will modify the file reaper_waapi_transfer/types.h.

# Building the DLL
1. Open /build/reaper_waapi_transfer.sln
2. With the appropriate build settings, [Release/Debug] & [x64], select Build > Build Solution from the Dropdown Menu, or use hotkey [Ctrl]+[Shift]+B
3. If the build succeeded, the plugin will be in /build/reaper_waapi_transfer/[Release OR Debug]/reaper_waapi_transfer_x64.dll


Note: You should only need to run configure_project.py once to begin working with the source, or anytime you need to make changes to the project settings.
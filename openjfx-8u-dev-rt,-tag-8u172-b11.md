Environment
===========

1. Install Visual Studio 2010
2. Install Visual Studio 2010 SP1
3. Install every MSI packages inside Windows SDK 7.1 ISO (setup.exe fails on Windows 8.1)
4. Create symbolic link *C:\Program Files (x86)\Microsoft SDKs\Windows\v7.1* to *C:\Program Files\Microsoft SDKs\Windows\v7.1*, if the latter is created by (3).
5. Edit *C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\Tools\VCVarsQueryRegistry.bat*, replace _\v7.0A_ with _\v7.1_
6. Install DXSDK_Jun10 (DirectX SDK 2010 June)
7. Install cygwin and packages listed in official [Building OpenJFX 8u](https://wiki.openjdk.java.net/display/OpenJFX/Building+OpenJFX+8u#BuildingOpenJFX8u-Windows) wiki.
8. Install Gradle 1.8 and Ant 1.8.4
9. Start *Visual Studio x64 Win64 Command Prompt (2010)*
10. Inside above console, executes:

    ```
    set DXSDK_DIR=C:/Program Files (x86)/Microsoft DirectX SDK (June 2010)
    set WINSDK_DIR=C:/Program Files (x86)/Microsoft SDKs/Windows/v7.1
    # cygwin command prompt, should be like:
    C:\...\cygwin64\bin\mintty.exe -i /Cygwin-Terminal.ico -
    ```

11. Inside cygwin console, executes:

    ```
    # add path to gradle 1.8 and ant 1.8.4
    export PATH=$PATH:/cygdrive/c/..../gradle-1.8/bin:/cygdrive/c/..../apache-ant-1.8.4/bin
    ```

12. Edit 
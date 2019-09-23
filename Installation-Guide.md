* Provide Following following commands in sequence. 
    > set HTTP_PROXY=http://user:password@proxy.mycompany.com:1234

    > set HTTPS_PROXY=http://user:password@proxy.mycompany.com:1234

  **Installing Chocolatey**
    >@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

   > choco feature enable -n allowGlobalConfirmation

**Install CMake:**

   > choco install cmake --installargs 'ADD_CMAKE_TO_PATH=System'

**Install the rest of the tools:**

   >choco install git python ninja dtc-msys2 gperf

* Installing west
>pip3 install -U west

* To get the Repository use below Command in CMD. 
    > west init -m https://github.com/Embedded-Linux-Support/zephyr.git [Local Folder Path]

*  Change Directory to [Local Folder Path]
  > CD [Local Folder Path]

* Now Give command 
    >west update

**Install Python Dependencies**
  > pip3 install -r zephyr/scripts/requirements.txt
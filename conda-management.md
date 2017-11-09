## conda/pip package installation/management

### general conda info and configuration

    conda --version
    conda info
    conda info --envs
    conda list
    python -V
    #conda channels are controlled in the .condarc file

### managing environments and python versions

    conda update python #update subversion
    conda create -n py35 python=3.5 anaconda

### use windows power shell with conda (but anaconda prompt installed with anaconda is better)

Settings - Tools - Terminal - Application Settings Shell Path
change to:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe

    # change your python version for powershell
    # Browse to the PowerShell executable, right-click, run as administrator.
    # in powershell
    Set-ExecutionPolicy Unrestricted
    # restart powershell as administrator
    (Get-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH).Path
    # let powershell know which python version you want to use
    $newPath=’C:\Users\epa_lan_id\AppData\Local\Continuum\Anaconda3\python.exe’
    Set-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH –Value $newPath

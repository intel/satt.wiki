# Joule 5xx REF OS IOT USAGE

see requisites page for host PC setup

## SW Build
* REF OS IOT has to be build to get all the needed symbol and object files
* Own REF OS IOT has to be flashed to 5xx 
* Own REF OS IOT SW build has to be accessible from the tracing host PC

## Trace connection SSH
Recommend way of tracing is use SSH connection. Prepare 5xx SSH connection to work with SSH keys so that password is not needed. User should be root or user with root rights.

## Configuring SATT for REF OS IOT


### Configure SATT

    > satt config

    Current configuration:
       None

    Select target OS:
       0) Linux
       1) Android
       2) ChromeOS
       3) Yocto
    3

    Selected OS = Yocto

    Autoselect control bus: SSH

    Set SSH IP address:
       Give IP address to connect (current 127.0.0.1): <give your devices IP address>

    Set Login ID for the SSH:
       Give Login ID (*current: root): <just hit enter>

    Autoselect trace destination: RAM

    Select kernel paths:

       Hint: folder which contains kernel module binaries under kernel sub folder
       dir   - kernel
       file  - modules.dep
       files - modules.*

       Give kernel modules path: 




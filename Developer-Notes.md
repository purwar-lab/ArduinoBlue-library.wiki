# Bluetooth Module
The HM10 and HM11 are known to work with the application.
If a bluetooth module doesn't work, it could be because that the baud rate are not correct.
See "CHANGE BLUETOOTH MODULE BAUD RATE" on https://sites.google.com/stonybrook.edu/premo/tutorials/snappyxo-robot-tutorial
If HM10 is disconnecting often, the chances are the power supply to the HM10 is unstable or there is interference. 

# Release
When releasing, please keep in mind the release steps:
1. Create a new branch with release-VERSION#
2. Update library.properties version#.
3. Get rid of all unnecessary examples. 
4. Test the library and all its example codes.
5. Delete path_send_text.ino from release version. 
6. Update library.properties.
7. Create the release. (https://help.github.com/en/articles/creating-releases)


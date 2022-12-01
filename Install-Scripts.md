Now In this part you will understand how they work (or don't for your case :) )\
# Debian Install Script
```
#!/bin/bash
git clone https://www.github.com/JohnVictoryz/SimplePythonBrowser
cd SimplePythonBrowser
cat LICENSE
echo "\nDo you agree with the lisense (y/n)"
read x
if [ ${x} = "y" ] 
then
    echo "\nDo you want to update the system on installation(recommented) (y/n)"
    read d
    if [ ${d} = "y" ]
    then
        sudo apt update
    else
        echo "\nWe won't update the system"
    fi
    sudo apt install python, python3, python-pip, python3-pip
    pip install PyQt5, PyQtWebEngine, sip, requests
    echo "\nSimple Python Browser instaled all the dependeses successfully for updates check the github for info on updating"
else
    echo "\nInstallation exited with error code (205) that means the user did not accept the lisence"
fi
```
## Lets start from line 1 to 6
1.    Firstly we choose to use the bash to execute our code
2.    Then we clone the repository
3.    We go to the directory of the repository
4.    We display the license
5.    Then we print if you want to accept it
6.    And we take the input
## Lets Discuss The if statement into 2 Parts:
   ### Part 1
           1.We Check the condition
           2.We display if they want to update the system
           3.We take the input
           4.Check the condition
            4.1 If choose to upgrade
                 Update using apt
            4.2 If choose to not upgrade
                 Display Not going to upgrade
           5.Installing using apt python, python3 , python-pip(aka: pip), python3-pip
           6.Using pip to install needed libraries
           7.Display that we are done
   ### Part 2
            1. Display that the user didn't agree so the install was aborted
            2. Close the if statement

    


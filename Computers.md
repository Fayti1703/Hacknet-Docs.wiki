# Computers

Each computer in Hacknet Extensions are defined with a .xml file.

An example computer file can be found here: https://pastebin.com/NwtgTdPW

***

## **1. Fundamentals & Display**

![](https://i.imgur.com/8yuYWTG.png)

`<Computer id="advExamplePC" name="Extension Example PC" ip="167.194.132.7" security="2" allowsDefaultBootModule="false" icon="chip" type="1" > `

* **id:** This is the ID of the defined computer. Keep in mind that other scripts of Hacknet will use this instead of the .xml file's name.
* **name:** This is the name that will be displayed to the player.
* **ip:** This is the IP of the defined computer. If not set, Hacknet will assign a random IP to the computer.
* **security:** This is to define how hard it is to hack into this computer. This can be set to a value between 0-5. (See: Computer Security)
* **allowsDefaultBootModule:** Boolean. If set to true, the computer will display the last daemon specified in the computer. (See: Daemons)

* **icon:** This is to specify the icon displayed when the player connects to the defined computer.

> **ORIGINAL SET:** laptop, chip, kellis, tablet, ePhone, ePhone2

> **LABYRINTHS ONLY:** Psylance, PacificAir, Alchemist, DLCLaptop, DLCPC1, DLCPC2, DLCServer

* **type:** This is to define the type of the computer. The primary purpose is to define whether Junk Files and/or IRC will be generated or not.

> 1= corporate, 2 = Home, 3 = server 4 = empty

***

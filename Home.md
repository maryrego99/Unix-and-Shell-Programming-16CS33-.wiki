# hciconfig
### Command name: hciconfig
### Command description:
* hciconfig is used to configure Bluetooth devices. 
* hciX is the name to a Bluetooth device installed in the system. 
* If hciX is not given, hciconfig prints the name and basic information about all the Bluetooth devices installed in the system. 
* If hciX is given but no command is given, it prints basic information on device hciX only. 
* Basic information is interface type, BD address, ACL MTU, SCO MTU, flags (up, init, running, raw, page scan enabled, inquiry scan enabled, inquiry, authentication enabled, encryption enabled).  

### Options:  
**-h, --help**  
`Gives a list of possible commands.`  
**-a, --all**  
`Other than the basic info, prints features, packet type, link policy, link mode, name, class, version.`

***

**Explanation of Output:**  
Displayed the interface type, BD address, ACL MTU, SCO MTU and flags  

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRZ_9ukfl7R_s8DJOI7B1xiI-VlUOLxUhLF5PDBJToHZEtsHjaqBA)
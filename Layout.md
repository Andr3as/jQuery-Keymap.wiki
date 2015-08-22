#Create your own keymap layout
You can use the [online editor](http://andrano.de/Keymap/createLayout.html) to create one or a normal text editor.

##Syntax:
Every keymap layout is written in JSON and have to define the following elements:

###line
Defines the maximum number of keys and white space of the keymap

###keys
Array of rows

###rows

Array of keys

###key
Object to define key
- code: JavaScript keycode of key
- name: Displayed name of the key
- value: Name of the key, not displayed
- type: Type of element, default: key; Values: space (Seperator between two keys), break (end of line, start a new one)
- width: Width of key, (optional), default: 1 (defined by width of complete keymap divided through number of maximum of keys)
- height: Height of key, (optional), default: 1
- offset: Offset of key, (optional), default: 0
- z-index: Z-Index of key, default: 1, Values: keys with height-attribute >1: 2

##Examples
[Layout mac_qwertz](https://github.com/Andr3as/jQuery-Keymap/blob/master/layouts/mac_quertz.json)
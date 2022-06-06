# worlds.yml
worlds.yml is a file that contains information on how you'd like the plugin to load, and affect specific worlds. All attributes are case sensitive. Attributes in **bold** are required. Attributes in _italics_ are not.

## **Contents**
* [Required Attributes](https://github.com/Z4OLLIEZ4/Space/wiki/World-Configuration#Required-Attributes)
* [Optional Attributes](https://github.com/Z4OLLIEZ4/Space/wiki/World-Configuration#Optional-Attributes)
* [Example Configuration File](https://github.com/Z4OLLIEZ4/Space/wiki/World-Configuration#Example-Configuration-File)

## **Required Attributes**
There are a few attributes that space requires in order to load a world successfully.

### **<u>oxygen</u>**
* This attribute determines whether a world will be freely breathable or require protective gear
* This can only accept the arguments `true` or `false`

_Example:_
```yaml
oxygen: false
```

### **<u>microgravity</u>**
* This attribute determines whether a planet will have slow-falling or not
* This can only accept the arguments `true` or `false`

_Example:_
```yaml
microgravity: true
```

### **<u>microgravity-level</u>**
* This attribute determines how quickly players will fall in microgravity enabled worlds
* This is not used if `microgravity: false`
* This can accept integers between 1-15

_Example:_
```yaml
microgravity-level: 1
```

### **<u>Optional Attributes</u>**



### **<u>Example Configuration File</u>**
# worlds.yml
worlds.yml is a file that contains information on how you'd like the plugin to load, and affect specific worlds. All attributes are case sensitive. Attributes in **bold** are required. Attributes in _italics_ are not.

## **Contents**
* [Attributes](https://github.com/Z4OLLIEZ4/Space/wiki/World-Configuration#Attributes)
* [Example Configuration File](https://github.com/Z4OLLIEZ4/Space/wiki/World-Configuration#Example-Configuration-File)

## **Attributes**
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
* This can accept integers between 1-15. Higher numbers will mean slower falling.

_Example:_
```yaml
microgravity-level: 1
```

### **<u>mob-microgravity</u>**
* This attribute determines whether mobs in the world will be affected by microgravity or not
* This is independent to the `microgravity` option
* This can only accept the arguments `true` or `false`

_Example:_
```yaml
mob-microgravity: true
```

### **<u>item-microgravity</u>**
* This attribute determines whether items in the world will be affected by microgravity or not
* This is independent to the `microgravity` option
* This can only accept the arguments `true` or `false`

_Example:_
```yaml
item-microgravity: true
```

### **<u>display-name</u>**
* This attribute determines the display name of the world in the rocket
* This can accept any string argument

_Example:_
```yaml
display-name: "Space"
```

### **<u>enhanced-creepers</u>**
* This attribute determines whether the world will use [enhanced creepers](enhanced-creeper)
* This can only accept the arguments `true` or `false`

_Example:_
```yaml
enhanced-creepers: true
```

### **<u>radioactive</u>**
* This attribute determines whether the world will be radioactive
* This can only accept the arguments `true` or `false`

_Example:_
```yaml
radioactive: true
```

### **<u>dead-astronauts</u>**
* This attribute determines whether the world will use [dead astronauts](Dead-Astronaut)
* This can only accept the arguments `true` or `false`

_Example:_
```yaml
dead-astronauts: true
```

### **<u>Example Configuration File</u>**
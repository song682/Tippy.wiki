# Config Setting

Detailed info about the setting of this mod.  
Configuration file is at`config/tippy.cfg`.   

# Full view:    
```Config
# Configuration file  
behavior {  
    # Tip switch interval in seconds [range: 1 ~ 3600, default: 10]      I:switchInterval=10  
}  
  
  
colors {  
    # Content text color (RGB hex) [range: 0 ~ 16777215, default: 16777215]     
    I:contentColor=16777215  
  
    # Title text color (RGB hex) [range: 0 ~ 16777215, default: 16755200]    
    I:titleColor=16755200  
}  
  
  
position {  
    # Horizontal position [range: 0 ~ 1000, default: 10]
    I:posX=10  
  
    # Vertical position (negative = from bottom) [range: -1000 ~ 1000, default: -30]
    I:posY=-30  
}
```

# What does it means？

- `switchInterval` : This is a setting that manage the duration of a tip displaying on the screen. (The unit of this value is **seconds**. Defalut is 10s.)
- `contentColor` : Manage your content color. (Use decimal color codes. Default is white.) 
- `titleColor` : Manage your title color. (Use decimal color codes. Default is orange.) 
- `posX/posY` : Positon of your tips. （Negative posY number is meaning it rendering from bottom. The unit of this value is **pixel**.)
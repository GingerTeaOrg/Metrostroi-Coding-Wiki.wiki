#  cl_init.lua


***

## ENT:Animate(clientProp, value, min, max, speed, damping, stickyness)
Animates a prop according to its hardcoded pose parameters. The pose parameter needs to have the name "position" defined in the model's qc file.

> ``clientProp``:Name of the prop to be animated, defined in ENT.ClientProp.   
> ``value``: Percentage of pose parameter. Can be static integer or name of a variable. Obviously the latter should be used.   
> ``min``: minimum value of the pose parameter as defined in qc   
> ``max``: maximum value of the pose parameter as defined in qc   
> ``speed``: How quickly the animation should try to follow the animation change. It's best to play around with this value, in order to ascertain what speed looks most natural.   
> ``damping``: TODO: Find out.   
> ``stickyness``: TODO: Find out.    



***



## function ENT:AnimateFrom(clientProp,from,min,max)

> TODO: Find out what it does. Never used it before or seen it used.


***


## function ENT:CreateRT(name, w, h)

Create a rectangle of a certain dimension. Used for things like the LCD screens.

> ``name``: Name of the rectangle object   
> ``w``: Width   
> ``h``: height   


***


## function ENT:DrawDigit(cx,cy,digit,scalex,scaley,thickness)

This seems to draw a segment display number. Probably used on those trains with a segmented display.   

> TODO   




***


## function ENT:DrawOnPanel(index,func,overr)   

> TODO   


***   

## function ENT:DrawRTOnPanel(index,rt,overr)   

> TODO

***

self:DrawOnPanel

self:DrawSchedule

self:GetNW2Int

self:GetPackedBool

self:HideButton

self:HidePanel

self:PlayOnce

self:SetLightPower

self:SetNW2Int

self:SetSoundState

self:ShowHide

self:ShowHideSmooth

self:ShowHideSmoothFrom

self:UpdateTextures





#  init.lua







#  shared.lua
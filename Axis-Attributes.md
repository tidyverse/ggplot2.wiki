# Axis Attributes
[[Return to opts() list|+opts()-List]]

## Base Plot
```s
#create simple dataframe for plotting
xy <- data.frame(x=1:10, y=10:1)

#create base plot
plot <- ggplot(data = xy)+
geom_point(aes(x = x, y = y))

#plot base plot
plot
```
[[http://imgur.com/7y9Dr.png]]
## axis.text.x (text)
```s
#color doesn't work, need colour
plot + opts(axis.text.x = theme_text(colour = 'red', angle = 45, size = 10, hjust = -3, vjust = 7, face = 'italic'))
```
[[http://imgur.com/uwldX.png]]
## axis.text.y (text)
```s
#color doesn't work, need colour
plot + opts(axis.text.y = theme_text(colour = 'red', angle = 45, size = 10, hjust = -3, vjust = 7, face = 'italic'))
```

## axis.title.x (text)
```s
#color doesn't work, need colour
plot + opts(axis.title.x = theme_text(colour = 'red', angle = 45, size = 10, hjust = -3, vjust = 7, face = 'italic'))
```

## axis.title.y (text)
```s
#color doesn't work, need colour
plot + opts(axis.text.y = theme_text(colour = 'red', angle = 45, size = 10, hjust=1, vjust=1, face='bold'))
```
## axis.line (segment)
```s
#color doesn't work, need colour
plot + opts(axis.line = theme_segment(colour = 'red', size = 3, linetype = 'dashed'))
```
[[http://imgur.com/12WWu.png]]
## axis.ticks (segment)
```s
#color doesn't work, need colour
plot + opts(axis.ticks = theme_segment(colour = 'red', size = 3, linetype = 'dashed'))
```
[[http://imgur.com/fwBAV.png]]
## axis.ticks.length (unit)
```s
plot + opts(axis.ticks.length = unit(1, "cm"))
```
## axis.ticks.margin (unit)
```s
plot + opts(axis.ticks.margin = unit(1, "cm"))
```
[[http://imgur.com/R6LLB.png]]
# Axis Attributes
[[Return to opts() list|+opts()-List]]

## Base Plot
```s
#create simple dataframe for plotting
x <- 1:10
y <- 10:1
xy <- as.data.frame(cbind(x,y))

#create base plot
plot <- ggplot(data = xy)+
geom_point(aes(x = x, y = y))

#plot base plot
plot
```
## axis.text.x (text)
```s
#color doesn't work, need colour
plot + opts(axis.text.x = theme_text(colour = 'red', angle = 45, size = 10, hjust = -3, vjust = 7, face = 'italic'))
```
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
plot + opts(axis.title.y = theme_text(colour = 'red', angle = 45, size = 10, hjust = -3, vjust = 7, face = 'italic'))
```
## axis.line (segment)
```s
#color doesn't work, need colour
plot + opts(axis.line = theme_segment(colour = 'red', size = 3, linetype = 'dashed'))
```
## axis.ticks (segment)
```s
#color doesn't work, need colour
plot + opts(axis.ticks = theme_segment(colour = 'red', size = 3, linetype = 'dashed'))
```
## axis.ticks.length (unit)
```s
plot + opts(axis.ticks.length = unit(1, "cm"))
```
## axis.ticks.margin (unit)
```s
plot + opts(axis.ticks.margin = unit(1, "cm"))
```
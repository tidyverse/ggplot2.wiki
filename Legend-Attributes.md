# Legend Attributes
[[Return to opts() list|+opts()-List]]

## Base Plot
```s
#create simple dataframe for plotting
xy <- data.frame(x=1:10, y=10:1, type = rep(LETTERS[1:2], each=5))

#create base plot
plot <- ggplot(data = xy)+
geom_point(aes(x = x, y = y, color=type))

#plot base plot
plot
```
[[http://i.imgur.com/mCJDb.png]]
## legend.background (rect)
```s
#color doesn't work, need colour
plot + opts(legend.background = theme_rect(colour = 'purple', fill = 'pink', size = 3, linetype='dashed'))
```
[[http://i.imgur.com/HCzNH.png]]
## legend.key (rect)
```s
#color doesn't work, need colour
plot + opts(legend.key = theme_rect(colour = 'purple', fill = 'pink', size = 0.5, linetype='dashed'))
```
[[http://i.imgur.com/VmcfX.png]]
## legend.key.size (unit)
```s
plot + opts(legend.key.size = unit(2, "cm"))
```
[[http://i.imgur.com/HctdR.png]]
## legend.key.width (unit)
```s
plot + opts(legend.key.width = unit(5, "cm"))
```
[[http://i.imgur.com/Ml0Hj.png]]
## legend.text (text)
```s
#color doesn't work, need colour
plot + opts(legend.text = theme_text(colour = 'red', angle = 45, size = 10, hjust = 3, vjust = 3, face = 'bold'))
```
[[http://i.imgur.com/2iJVk.png]]
## legend.title (text)
```s
#color doesn't work, need colour
plot + opts(legend.title = theme_text(colour = 'red', angle = 45, size = 10, hjust = 3, vjust = 7, face = 'italic'))
```
[[http://i.imgur.com/Wpiv8.png]]
## legend.position (?)
```s
#get rid of the legend
plot + opts(legend.position = 'none')
#move the legend, accepts left, right, top bottom
plot + opts(legend.position = 'left')
#define relative coordinates on plot c(x, y) between 0 and 1 
plot + opts(legend.position = c(0.5, 0.5))
```
[[http://i.imgur.com/be874.png|align=left]][[http://i.imgur.com/DSs42.png|alight=right]]
## legend.justification (?)
```s
#Justification defines which side of the legend that the legend.position coordinates refer to
plot + opts(legend.justification = 'right', legend.position=c(0.25,0.3))
#can use left, right, centre or numeric value (0 ≤ x ≤ 1)
```
[[http://i.imgur.com/h6doV.png]]
## Text labels

```r
library(ggplot2)
p = ggplot(data.frame(x=1,y=1,label="alpha")) 
 
p + geom_text(aes(x,y,label=label))

## use the parse argument to interpret the plotmath expression
( p2 = p + geom_text(aes(x,y,label=label), parse=TRUE) )
```

## Axis labels, ...
```r
p2 + xlab(expression(beta)) + opts(title = expression(gamma))
```
## Facet labels
```r
qplot(x,y, data=data.frame(x=1:2,y=1:2, f = factor(c("alpha","beta"))), geom="point") +
facet_grid(.~f, labeller= label_parsed)
```
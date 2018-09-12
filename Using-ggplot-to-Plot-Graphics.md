## Como construir boxplots e vioplots utilizando ggplot ##

OBS: Para utilizar a função `ggplot`, deve-se importar as seguintes libraries:

```r
library(ggplot2)
library(doBy)
library(plyr)
library(scales)
```

### 1º Formato dos dados ###


Inicialmente os dados devem estar categorizados como a tabela a segir:

```
value	category
------------------
5	category A
4	category A	
2	category A	
8	category A
3	category A
1	category A
7	category A
8	category A
8	category A
5	category A
4	category B
9	category B
12	category B
10	category B
6	category B
9	category B
1	category B
5	category B
7	category B
8	category B
```



### 2º Gerando o boxplot ###

A partir da tabela deve-se criar um objeto dataframe:

```r
dfchart <- data.frame(value, category)
```

Deve-se também criar um objeto summary, afim de calcular o valor das medianas,
que serão exibidas como labels nos boxplots:

```r
aChart <- summaryBy(value ~ category, dfchart, FUN = c(median))
```

As medianas calculadas para o boxplot de cada categoria devem se armazenadas em um vetor:

```r
meds <- ddply(dfchart, .(category), summarize, med = median(value))
```

Agora vamos gerar a visualização dos boxplots, exibindo o valor das medianas, a partir 
do objeto ggplot, onde geom_boxplot é utilizado para o formato de grafico boxplot:

```r
ggplot(dfchart, aes(category, value)) + 
  geom_boxplot(outlier.shape = NA) + 
  ggtitle("Example") + ylab("values") + xlab("categories") +
  geom_text(data = meds, aes(y = med, label = round(med,2)),size = 6, vjust = -0.5) + 
  theme(axis.title.x = element_text(size=20), axis.text.x  = element_text(size=20), 
        axis.title.y = element_text(size=20), axis.text.y  = element_text(size=20),
        plot.title = element_text(size=30)) +
  coord_cartesian(ylim=c(0, 20))
```

A figura a seguir exibe o boxplot gerado:

[[https://github.com/aserg-ufmg/wiki/blob/master/images/Preprint/ExampleGraph.png]]

### 2º Gerando o vioplot ###

Para utilizarmos o modelo de gráfico vioplot, basta trocarmos a função geom_boxplot
por geom_violim, como no script a seguir:


```r
ggplot(dfchart, aes(category, value)) + 
  geom_violin() + 
  ggtitle("Example") + ylab("values") + xlab("categories") +
  geom_text(data = meds, aes(y = med, label = round(med,2)),size = 6, vjust = -0.5) + 
  theme(axis.title.x = element_text(size=20), axis.text.x  = element_text(size=20), 
        axis.title.y = element_text(size=20), axis.text.y  = element_text(size=20),
        plot.title = element_text(size=30)) +
  stat_summary(fun.y=median, geom="point", size=2, color="red") +
  coord_cartesian(ylim=c(0, 20)) 
```

A função stat_summary faz com que seja exibido um marcador, no caso um ponto, na posição
proposta (mediana).

A figura a segir exibe o vioplot gerado:

[[https://github.com/aserg-ufmg/wiki/blob/master/images/ExampleGraph2.png]]

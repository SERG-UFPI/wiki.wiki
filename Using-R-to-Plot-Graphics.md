# Como construir boxplots em R #

OBS: Os gráficos construídos no R devem ser salvo com a extensão .pdf

## 1° Passo: Obter dados de um arquivo ##

Para ler um arquivo (no formato .csv) basta utilizar o seguinte comando:

```{r}
table <- read.table("file.csv", header=FALSE, sep=',')
````

**Legenda:** 
* `"file.csv"`: caminho absoluto ou relativo (ao workspace atual) do arquivo com os dados.
* `header=FALSE` : não considera a primeira linha como header
* `sep=','` : caractere separador de valores


## 2° Passo: Gerando o boxplot ##

Para gerar o boxplot nós utilizamos o comando boxplot como no exemplo a seguir: 
```{r}
boxplot(table$campo01, table$campo02, ylab="eixo y", xlab="eixo x", names=c("categoria 01", "categoria02"), outline=FALSE)
````

;Legenda:
:    <b>"table$campo01" </b>: caminho absoluto ou relativo (ao workspace atual) do arquivo com os dados.
:    <b>ylab </b>: legenda do eixo das ordenadas (eixo y) 
:    <b>xlab </b>: legenda do eixo das abcisas (eixo x)  
:    <b>names=c("categoria 01", "categoria02") </b>: leganda de cada boxplot gerado na visialização
:    <b>outline=FALSE </b>: exibe ou omite os outliers da distribuição

# Como construir gráficos simples de duas dimensões em R #

OBS: Os gráficos construídos no R devem ser salvo com a extensão .pdf

## 1° Passo: Obter dados de um arquivo ##


Para ler um arquivo (no formato .csv) basta utilizar o seguinte comando:

```{r}
table <- read.table("file.csv", header=FALSE, sep=',')
````

;Legenda:
:	<b>"file.csv"</b> : caminho absoluto ou relativo (ao workspace atual) do arquivo com os dados.
:	<b>header=FALSE</b> : não considera a primeira linha como header
:	<b>sep=','</b> : caractere separador de valores
	

Neste caso será gerada uma matriz com os valores contidos no arquivo na variável table.
Caso necessário você pode obter a matriz transposta com o seguinte comando:

```{r}
table <- t(table)
````

## 2° Passo: Obter valores dos eixos x e y ##


Para plotar o gráfico é necessário definir os valores dos eixos x e y. Tais valores devem estar no formato de um vetor.
Dispondo da tabela obtida no passo anterior você pode definir suas colunas ou linhas como os valores de x ou y com o seguinte comando:

```{r}
x <- t(table[1]) # Para obter a coluna 1 da tabela no formato de um vetor; ou
x <- table[,1]  
````

```{r}
x <- table[1,] # Para obter a linha 1 da tabela no formato de um vetor
````


## 3° Passo: Plotar o gráfico ##


Dispondo dos vetores x e y basta utilizar o comando:

```{r}
plot(x, y, type='l', log='y', xlab="Label X", ylab="Label Y", col="black")
````

;Legenda:

:  <b>x</b> -  Vetor contendo os valores do eixo x
:  <b>y</b> -  Vetor contendo os valores do eixo y
:  <b>type='l'</b> - Plota um gráfico de linhas
:  <b>log='y'</b> - Gráfico em escala logarítmica
:  <b>xlab="Label X"</b> - Titulo do eixo x
:  <b>ylab="Label Y"</b> - Titulo do eixo y
:  <b>col="black"</b> - Cor da linha


Outros tipos: http://stat.ethz.ch/R-manual/R-devel/library/graphics/html/plot.html

# Opcionais (executados após gráfico ser plotado) #


## Adicionar título ao gráfico ##


```{r}
title(main = "Title")
````


## Alterando intervalos dos eixos ##


Para alterar o intervalo você deve inicialmente adicionar o argumento xaxt = 'n' ou yaxt = 'n' ao comando plot para ocultar o eixo x ou y, respectivamente.
	
Ex:
```{r}
plot(x, y, type='l', log='y', xlab="Label X", ylab="Label Y", col="black", xaxt = 'n')
````

Feito isso defina o novo intervalo de dados do eixo desejado,

Ex:
```{r}
interval <- 10^(0:log(max(x),10)) # Intervalo de dados exponencial de base 10, que resultará em 0, 10, 100, 1000, ... , até 10^log(max(x),10)
````

Dispondo do novo intervalo de dados basta inseri-lo no gráfico com o comando:

```{r}
axis(1, at= interval ) # Setar novo intervalo para o eixo x
````


## Adicionar novas linas ao gráfico ##


Para adicionar novas linhas ao gráfico basta utilizar o seguinte comando:

```{r}
lines(newX, newY, type="l", col="red")
````

## Alterar o tamanho da fonte dos eixos ou título ##


Para alterar o tamanho da fonte dos eixos ou título basta adicionar os seguintes argumentos no comando plot:

```{r}
cex.lab=1.5, cex.main=1.5, cex.axis=1.5
````

cex.main altera o tamanho da fonte do tílulo 
cex.lab altera o tamanho da fonte do label dos eixos 
cex.axis altera o tamanho da fonte da escala dos eixos 

# Dicas #


Para obter mais informações sobre qualquer função disponível no R, basta utilizar o comando '?function_name' que será apresentada informações sobre a função solicitada.

RStudio é uma IDE de desenvolvimento da linguagem que está disponível para Windows, Linux e Mac e pode ser bastante útil, principalmente para iniciantes na linguagem. Disponível em: http://www.rstudio.com/.

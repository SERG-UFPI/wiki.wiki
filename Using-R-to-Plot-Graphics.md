== Como construir boxplots em R ==

OBS: Os gráficos construídos no R devem ser salvo com a extensão .pdf

=== 1° Passo: Obter dados de um arquivo ===

<br/>
Para ler um arquivo (no formato .csv) basta utilizar o seguinte comando:

<pre>table <- read.table("file.csv", header=FALSE, sep=',')</pre>

;Legenda:
:	<b>"file.csv"</b> : caminho absoluto ou relativo (ao workspace atual) do arquivo com os dados.
:	<b>header=FALSE</b> : não considera a primeira linha como header
:	<b>sep=','</b> : caractere separador de valores
	
<br/>

=== 2° Passo: Gerando o boxplot ===
<br/>
Para gerar o boxplot nós utilizamos o comando boxplot como no exemplo a seguir: 
<pre>boxplot(table$campo01, table$campo02, ylab="eixo y", xlab="eixo x", names=c("categoria 01", "categoria02"), outline=FALSE)</pre>

;Legenda:
:    <b>"table$campo01" </b>: caminho absoluto ou relativo (ao workspace atual) do arquivo com os dados.
:    <b>ylab </b>: legenda do eixo das ordenadas (eixo y) 
:    <b>xlab </b>: legenda do eixo das abcisas (eixo x)  
:    <b>names=c("categoria 01", "categoria02") </b>: leganda de cada boxplot gerado na visialização
:    <b>outline=FALSE </b>: exibe ou omite os outliers da distribuição

== Como construir gráficos simples de duas dimensões em R ==

OBS: Os gráficos construídos no R devem ser salvo com a extensão .pdf

=== 1° Passo: Obter dados de um arquivo ===

<br/>
Para ler um arquivo (no formato .csv) basta utilizar o seguinte comando:

<pre>table <- read.table("file.csv", header=FALSE, sep=',')</pre>

;Legenda:
:	<b>"file.csv"</b> : caminho absoluto ou relativo (ao workspace atual) do arquivo com os dados.
:	<b>header=FALSE</b> : não considera a primeira linha como header
:	<b>sep=','</b> : caractere separador de valores
	
<br/>
Neste caso será gerada uma matriz com os valores contidos no arquivo na variável table.
Caso necessário você pode obter a matriz transposta com o seguinte comando:

<pre>table <- t(table)</pre>

=== 2° Passo: Obter valores dos eixos x e y ===

<br/>
Para plotar o gráfico é necessário definir os valores dos eixos x e y. Tais valores devem estar no formato de um vetor.
Dispondo da tabela obtida no passo anterior você pode definir suas colunas ou linhas como os valores de x ou y com o seguinte comando:

<pre>x <- t(table[1]) # Para obter a coluna 1 da tabela no formato de um vetor; ou
x <- table[,1]  </pre>

<pre>x <- table[1,] # Para obter a linha 1 da tabela no formato de um vetor</pre>


=== 3° Passo: Plotar o gráfico ===

<br/>
Dispondo dos vetores x e y basta utilizar o comando:

<pre>plot(x, y, type='l', log='y', xlab="Label X", ylab="Label Y", col="black")</pre>

;Legenda:

:  <b>x</b> -  Vetor contendo os valores do eixo x
:  <b>y</b> -  Vetor contendo os valores do eixo y
:  <b>type='l'</b> - Plota um gráfico de linhas
:  <b>log='y'</b> - Gráfico em escala logarítmica
:  <b>xlab="Label X"</b> - Titulo do eixo x
:  <b>ylab="Label Y"</b> - Titulo do eixo y
:  <b>col="black"</b> - Cor da linha

<br/>
Outros tipos: http://stat.ethz.ch/R-manual/R-devel/library/graphics/html/plot.html

== Opcionais (executados após gráfico ser plotado) ==


=== Adicionar título ao gráfico ===

<br/>
<pre>title(main = "Title")</pre>


=== Alterando intervalos dos eixos ===

<br/>
Para alterar o intervalo você deve inicialmente adicionar o argumento xaxt = 'n' ou yaxt = 'n' ao comando plot para ocultar o eixo x ou y, respectivamente.
	
Ex: <pre>plot(x, y, type='l', log='y', xlab="Label X", ylab="Label Y", col="black", xaxt = 'n')</pre>

Feito isso defina o novo intervalo de dados do eixo desejado,

Ex: <pre>interval <- 10^(0:log(max(x),10)) # Intervalo de dados exponencial de base 10, que resultará em 0, 10, 100, 1000, ... , até 10^log(max(x),10)</pre>

Dispondo do novo intervalo de dados basta inseri-lo no gráfico com o comando:

<pre>axis(1, at= interval ) # Setar novo intervalo para o eixo x</pre>


=== Adicionar novas linas ao gráfico ===

<br/>
Para adicionar novas linhas ao gráfico basta utilizar o seguinte comando:

<pre>lines(newX, newY, type="l", col="red")</pre>

=== Alterar o tamanho da fonte dos eixos ou título ===

<br/>
Para alterar o tamanho da fonte dos eixos ou título basta adicionar os seguintes argumentos no comando plot:

<pre>cex.lab=1.5, cex.main=1.5, cex.axis=1.5</pre>

cex.main altera o tamanho da fonte do tílulo <br/>
cex.lab altera o tamanho da fonte do label dos eixos <br/>
cex.axis altera o tamanho da fonte da escala dos eixos <br/>

== Dicas ==

<br/>
Para obter mais informações sobre qualquer função disponível no R, basta utilizar o comando '?function_name' que será apresentada informações sobre a função solicitada.

RStudio é uma IDE de desenvolvimento da linguagem que está disponível para Windows, Linux e Mac e pode ser bastante útil, principalmente para iniciantes na linguagem. Disponível em: http://www.rstudio.com/.

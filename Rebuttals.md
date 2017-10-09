A nice document on how to write good rebuttals:

* [Responding to peer review](http://matt.might.net/articles/peer-review-rebuttals/) by Matthew Might

## Examples of Rebuttals

### Example 1:

**Revisor 1**

> Se pegarmos um momento específico no tempo, por exemplo, 
o dia de hoje, quantos bugs ficam tipicamente em aberto e quantos 
resultados em média a ferramenta mostra?

>> Em junho, existiam mais de 16 mil bugs em aberto no Mozilla,
considerando somente bugs criados entre janeiro e maio de 2014. Em
média, mostramos 3.2 recomendações para tais bugs.

> Na Figura 3, a precisão das estimativas ficou em torno de 0.3. 
Este valor é considerado bom ou ruim? Existem maneiras de melhorar este resultado?

>> O resultado é pelo menos razoável, pois, em média, de cada três
sugestões, uma é relevante. Um desenvolvedor com alguma experiência no
sistema pode rapidamente avaliar essas (três) recomendações (em média)
e escolher a melhor. Além disso, estamos investigando novos algoritmos
de classificação, que podem melhorar nossos resultados.

**Revisor 2**

> Na avaliação, os autores utilizaram como critério de similaridade bugs que 
foram resolvidos pelo mesmo autor, no entanto, espera-se que exista uma percentagem 
de bugs similares que foram resolvidos por autores diferentes. Qual é essa percentagem? 
Ela influencia Precision e Likelihood, pois quanto maior a percentagem, menor será 
o resultado de Precision e Likelihood.

>> Sim, os resultados de Precision e Likelihood ficam maiores no cenário descrito.

> Na tabela 2, os bugs de 2012-09-06 foram todos corrigidos como parte de 
apenas um commit? Um argumento a adicionar é que como houve um gap de mais 
de um mês entre os commits, provavelmente o desenvolvedor demorou algum tempo 
tentando lembrar do código antes de corrigir o bug, o que não aconteceria se 
ele tivesse resolvido junto com os outros. 

>> Não olhamos as datas dos commits, mas os marcados na resolução do bug.
Tentaremos adicionar sua sugestão na versão final.

>Essa ferramenta está disponível para o uso do público?

>> Estamos colocando NextBug publicamente disponível (o link será
disponibilizado na versão final, em caso de aceitação).

> O artigo tem alguns erros gramaticais, como composed by ao invés de 
composed of. Seria bom dar uma revisada no inglês para a versão final.

>> Faremos uma revisão detalhada do texto, tentando eliminar tais erros.

**Revisor 3**

> I would like to see a different evaluation. Simple precision/likelihood 
metrics do not show its actual benefits (...) I believe more usage in real 
scenarios is needed before such contributions can be demonstrated. (...) 
Is the tool being used (or planned to) in actual development?

>> The reviewer raises interesting concerns. To address exactly such
concerns, we just finished a detailed survey with Mozilla developers.
To summarize our central results, 77% of such developers found our
recommendations relevant. Moreover, 85% confirmed that a tool to
recommend similar bugs would be useful to the Mozilla community, and
it would allow them to "do more work in less time", as explicitly
stated by one of the developers. We promise to add a comment on this
survey in the Conclusion, in case of acceptance.

## Example 2:

**Revisor #1:**

>> We acknowledge the paper misses some motivation regarding the
proposed technique based on structural dependencies. Such discussion
will be included in the Introduction and Sec. 2.1.2.

>> The point of "increase cohesion and/or decrease coupling" will be
clarified in the paper. Basically, since all computations of variables
{fc,fcb} are encapsulated in the extracted method and the original
method will no longer depend on those variables,
a developer can mention that such extraction is likely to increase
cohesion and/or decrease coupling, although we have not evaluated it
with quality metrics.

**Revisor #2:**

>> We acknowledge that we need to better motivate the use of JExtract,
which will be included in the Introduction.

>> The "4.4%" is indeed a bit vague. Extract Method is the top-4 mostly
used refactoring according to [4]. Rename (74.8%), Extract Local
Variable (5.6%), and Move (5.5%) are the ones that developers apply
more. We will incorporate such information into the paper.

>> A general code quality tool that indicates opportunities for
improvement based on low-cohesion/high-coupling follows a different
technique than JExtract, which is based on structural dependencies.
Therefore, it is expected than these tools
detect different Extract Method opportunities, although we have not
evaluated it. This point requires further investigation and it will be
included as future work in the paper.

>> As described in Section 2.1.3, JExtract has some parameters.
Parameter "Maximum Recommendations per Method" is preset as 3 (but
changeable). However, JDeodorant only presents one single
recommendation. Thus, a fairer comparison is between JExtract
Top 1 and JDeodorant. We'll highlight it in the paper.

>> We strongly acknowledge that evaluation with real developers in real
scenarios would be far better. However, it is not trivial to get
access to such an oracle. To mitigate, we will include a brief
paragraph in each study reporting the major threats to
the conclusion validity:

  >> * Study #1: Despite having a low probability of being synthesized,
invalid entries in our oracle would affect equally our results and the
results generated by JDeodorant, which at least makes our comparison
of the tools fair.

  >> * Study #2: The selected systems are well-known projects (most of
them largely used in production environments). Therefore, we can at
least assume that they have a professional internal design quality and
their methods encapsulate relevant design decisions.

**Revisor #3:**

>> Na Seção 2.5, será incluído um Diagrama de Componentes. O foco é
prover uma explicação detalhada da arquitetura da ferramenta e seus
pontos de extensão de modo a facilitar que outras ferramentas possam
ser integradas ao plug-in.

>> De fato, a combinação de ferramentas de refatoração deve ser
abordada. Assim, será incluída uma discussão sobre integração de
ferramentas de identificação de refatoração voltadas a diferentes
tipos (e.g., Move Method).
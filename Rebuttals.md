A nice document on how to write good rebuttals:

* [Responding to peer review](http://matt.might.net/articles/peer-review-rebuttals/) by Matthew Might

## Examples of Rebuttals

### Example 1:

**Revisor 1**

  >> Se pegarmos um momento específico no tempo, por exemplo, 
o dia de hoje, quantos bugs ficam tipicamente em aberto e quantos 
resultados em média a ferramenta mostra?

  >>> Em junho, existiam mais de 16 mil bugs em aberto no Mozilla,
considerando somente bugs criados entre janeiro e maio de 2014. Em
média, mostramos 3.2 recomendações para tais bugs.

  >> Na Figura 3, a precisão das estimativas ficou em torno de 0.3. 
Este valor é considerado bom ou ruim? Existem maneiras de melhorar este resultado?

  O resultado é pelo menos razoável, pois, em média, de cada três
sugestões, uma é relevante. Um desenvolvedor com alguma experiência no
sistema pode rapidamente avaliar essas (três) recomendações (em média)
e escolher a melhor. Além disso, estamos investigando novos algoritmos
de classificação, que podem melhorar nossos resultados.

**Revisor 2**

  >> Na avaliação, os autores utilizaram como critério de similaridade bugs que 
foram resolvidos pelo mesmo autor, no entanto, espera-se que exista uma percentagem 
de bugs similares que foram resolvidos por autores diferentes. Qual é essa percentagem? 
Ela influencia Precision e Likelihood, pois quanto maior a percentagem, menor será 
o resultado de Precision e Likelihood.

  Sim, os resultados de Precision e Likelihood ficam maiores no cenário descrito.

  >> Na tabela 2, os bugs de 2012-09-06 foram todos corrigidos como parte de 
apenas um commit? Um argumento a adicionar é que como houve um gap de mais 
de um mês entre os commits, provavelmente o desenvolvedor demorou algum tempo 
tentando lembrar do código antes de corrigir o bug, o que não aconteceria se 
ele tivesse resolvido junto com os outros. 

  Não olhamos as datas dos commits, mas os marcados na resolução do bug.
Tentaremos adicionar sua sugestão na versão final.

  >> Essa ferramenta está disponível para o uso do público?

  Estamos colocando NextBug publicamente disponível (o link será
disponibilizado na versão final, em caso de aceitação).

  >> O artigo tem alguns erros gramaticais, como composed by ao invés de 
composed of. Seria bom dar uma revisada no inglês para a versão final.

  Faremos uma revisão detalhada do texto, tentando eliminar tais erros.

**Revisor 3**

  >> I would like to see a different evaluation. Simple precision/likelihood 
metrics do not show its actual benefits (...) I believe more usage in real 
scenarios is needed before such contributions can be demonstrated. (...) 
Is the tool being used (or planned to) in actual development?

  The reviewer raises interesting concerns. To address exactly such
concerns, we just finished a detailed survey with Mozilla developers.
To summarize our central results, 77% of such developers found our
recommendations relevant. Moreover, 85% confirmed that a tool to
recommend similar bugs would be useful to the Mozilla community, and
it would allow them to "do more work in less time", as explicitly
stated by one of the developers. We promise to add a comment on this
survey in the Conclusion, in case of acceptance.

## Example 2:

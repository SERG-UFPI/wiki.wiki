* Configure seu editor de texto para quebrar linhas automaticamente, não permitindo linhas com mais de 80 caracteres. O meu editor já está configurado para isso, mas quando abro o .tex do GitHub isso descomenta algumas partes do texto. Exemplo:

        %This is a very long ...... line, with over 80 characters

   Quando abro o documento, o resultado é:

        %This is a very long ...... line, with over 80 characters

Note que parte do comentário agora está descomentado. Isso me obriga a verificar cada comentário no texto, e facilita a introdução de erros.
* Quebre o arquivo principal em vários arquivos, um por seção. Isso evita erros de merge, facilita escrita paralela, além de economizar tempo de spell checking (ao invés de rodar o spell checking no documento todo, um co-autor o faz somente nos arquivos de seu interesse).
* Não use letras maiúsculas para a extensão de arquivos, pois extensões no Linux são sensitivas à caixa, ao contrário do Windows.
* Crie um makefile para facilitar a compilação, com alvos para visualização e spell checking.
* Configure o editor para codificar 'tabs' como espaços, usando geralmente 3 ou 4 espaços (facilita leitura de outros co-autores que utilizam diferentes editores).
# Babelfish
Babelfish é um serviço de parse de qualquer arquivo independentemente da linguagem. Ele possui drivers disponíveis para diversas linguagens, maiores informações em https://doc.bblf.sh/using-babelfish/getting-started.html. 

## Máquina
O Babelfish funciona em Linux, MacOS e Windows. Utilizamos uma máquina linux para instalar o servidor Babelfish localmente, caso queira utilizar windows, só funciona com a versão Windows 10 PRO.

## Instalar o Docker 
O uso do Docker é opcional para Linux, mas não deixar de ser recomendado utilizá-lo. Utilizamos o Docker para executar o Babelfish localmente. Segue um tutorial de como instalar o Docker em ambiente Linux. Segue o link https://docs.docker.com/install/linux/docker-ce/ubuntu/

## Instalar o servidor do Babelfish localmente
Com o Docker instalado, o próximo tutorial será de como instalar o servidor babelfirsh e os drivers necessários. Seguem os links  https://doc.bblf.sh/using-babelfish/getting-started.html, https://github.com/bblfsh/python-client


## Código do cliente python
A seguir tem-se os códigos fontes da nossa implementação em python que utiliza o Babelfish para obter informações dos imports e chamadas de funções nas seguintes linguagens: javascript, java, python, php e ruby.
Segue o link https://github.com/SERG-UFPI/client-python-babelfish
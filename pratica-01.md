Ativadade 1

1 - Qual é a diferença entre a saída de um comando ls comum e o comando 
ls -la? Que tipo de arquivos a flag -a tornou visíveis? 

R: O comando ls comum mostra os arquivos comuns, enquanto o comando ls -la 
tambêm mostra os arquivos ocultos (arquivos com '.' no começo).


2 - O que o comando ln -s realizou? Por que a criação de links 
simbólicos para apontar para a versão ativa de uma aplicação 
(current-api) é uma prática padrão na indústria para atualizações e 
deploys atômicos (zero downtime)?

R: O comando ln -s cria um link simbólico, que funciona como um atalho 
apontando para um arquivo ou pasta. Ele permite atualizar o sistema e 
redirecionar caminhos de forma instantânea.


Atividade 2 

- Elaborar e executar no terminal um comando (ou sequência de comandos) 
para localizar e remover com segurança todos os arquivos .tmp presentes 
no projeto;

R: Foi utilizado o comando "find . -type f -name "*.tmp" -delete". A 
ideia foi usar o comando find para navegar pela pasta principal e 
subpastas, localizando e removendo (-delete) todos os arquivos que 
terminam em .tmp (-type f -name "*.tmp").

- Copiar o modelo oficial config/env.template para o local de configuração 
ativa backend/.env;

R: Foi usado o comando "cp config/env.template backend/.env" para copiar 
o arquivo env.template da pasta config para a pasta backend com o nome 
de .env

- Criar ou ajustar o arquivo .gitignore para assegurar que arquivos 
temporários (*.tmp), logs de execução (logs/*.log) e o arquivo sensível 
de credenciais (backend/.env) não sejam incluídos no controle de versão.

R: Foi usado o comando "nano .gitignore" para criar e editar o arquivo 
.gitignore, adicionando a regra de exclusão para os arquivos *.tmp, 
logs/*.log e backend/.env.


Atividade 3

1 - Como você estruturaria um comando find para listar apenas arquivos 
modificados nos últimos 7 dias dentro do diretório logs/? 

R: Utilizaria o comando "find logs/ -type f -mtime -7" 

2 - Qual a diferença técnica essencial entre os parâmetros -mtime -7 e 
-mtime +7? 

R: O parâmetro -mtime -7 seleciona arquivos modificados há menos de 7 
dias, enquanto o parâmetro -mtime +7 seleciona os arquivos modificados 
há mais de 7 dias

3 - Como adicionar a flag -size para filtrar apenas arquivos com 
mais de 10 megabytes?

R: Adicionando o parâmetro -size +10M

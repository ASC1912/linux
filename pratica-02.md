
Atividade 01:

1 - O que significa a máscara octal 600 em termos de permissões de leitura, 
escrita e execução para o dono, grupo e outros? 

R: Significa que o dono possui permissão para ler e alterar o arquivo 
(sem permissão de execução), enquanto o grupo e outros não possuem 
nenhuma permissão.


2 - Por que o arquivo backend/.env exige estritamente essa restrição 
(600) em um servidor real?

R: Garante que apenas o dono tenha acesso ao arquivo .env, que possui 
informações sensíveis que não podem ser compartilhadas a 
outros usuários.


3 - Por que conceder permissão chmod 777 em diretórios de aplicação 
web é considerado uma falha crítica de segurança pela comunidade de 
infraestrutura?

R: Porque libera acesso total para qualquer usuário do servidor, 
deixando a aplicação vulnerável.



Atividade 02:

R: Executei o comando nano backend/.env, alterei o PORT para 8080 e logo 
abaixo inseri uma nova linha adicionando 'MAX_REQUEST_LIMIT=100'. Para 
salvar e sair usei o atalho Ctrl + O, Enter e Ctrl + X.


Atividade 03:

1 - Identificação de Ataque de Força Bruta: Qual endereço IP realizou o 
maior número de tentativas de login com erro (código HTTP 401) no 
endpoint /api/v1/login, e quantas tentativas foram registradas? 

R: O maior número de tentativas foi 10 realizado pelo IP 192.168.1.15. O 
comando usado foi:  grep "/api/v1/login" logs/access.log | grep " 401 " 
| cut -d' ' -f1 | sort | uniq -c | sort -nr 

O grep filtra as linhas que deram erro 401 na rota de login. O cut -d' ' 
-f1 extrai apenas o endereço IP. O sort | uniq -c agrupa e conta quantas 
vezes cada IP apareceu e o sort -nr ordena o resultado em ordem 
decrescente.


2 - Identificação de Falhas Críticas: Quantas requisições no total receberam 
código HTTP 500 (Internal Server Error) no arquivo de log? 

R: 4 requisições. Foi utilizado o comando: grep " 500 " logs/access.log 
| wc -l

O grep filtra as linhas que deram erro 500, enquanto o wc -l conta o 
número total de linhas retornadas pelo filtro.


3 - Geração de Relatório: Exporte a lista consolidada e ordenada de IPs 
suspeitos que geraram erros (4xx ou 5xx) para o arquivo 
logs/relatorio-incidentes.txt.

R: Foi usado o comando: grep -E " [45][0-9]{2} " logs/access.log | cut 
-d' ' -f1 | sort | uniq -c | sort -nr > logs/relatorio-incidentes.txt

Bloco grep -E " [45][0-9]{2} ": Filtra as linhas que deram erros com 
códigos que começam com 4 ou 5 (3 dígitos).

Blocos cut -d' ' -f1 | sort | uniq -c | sort -nr: Extrai os IPs, conta 
quantos erros cada um gerou e ordena do maior para o menor.

Bloco > logs/relatorio-incidentes.txt: Cria o arquivo e salva toda a 
 saída dentro dele.



Atividade 04:

1 - Como você utilizaria o comando sed com a flag -i para alterar 
diretamente a linha PORT=8080 para PORT=3000 no arquivo backend/.env sem 
precisar abrir um editor interativo? 

R: Utilizaria o comando: sed -i 's/PORT=8080/PORT=3000/' backend/.env


2 - Por que o uso de sed em pipelines de automação (CI/CD) é preferível 
à edição manual em editores visuais?

R: Pois o sed permite automatizar as edições com mais velocidade e reduz 
erros de digitação.



Atividade 05:

No Linux Ubuntu, por que a permissão chmod 777 em diretórios de upload 
de um servidor web representa uma vulnerabilidade crítica de execução 
remota de código? Qual é a configuração correta de usuário, grupo e 
permissões octais para mitigar esse risco em aplicações web?

R: Usar chmod 777 permite que qualquer usuário grave e execute arquivos, 
permitindo que um invasor execute comandos maliciosos. O recomendado é 
definir o usuário e o grupo da pasta como www-data:www-data e utilizar 
chmod 755 para pastas e chmod 644 para arquivos

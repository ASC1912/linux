Atividade 1:

1 - O significado das principais informações retornadas pelo cabeçalho HTTP 
do curl -I (código de status HTTP, tipo de conteúdo MIME e servidor); 

R: Ela trouxe as seguintes informações: 

HTTP/1.0 200 OK - indica que a requisição deu certo
Servidor: SimpleHTTP/0.6 Python/3.12.3 - indica 
qual servidor processou a requisição. 
Conteúdo MIME: text/javascript - informa que o arquivo retornado é um 
script javascript


2 - Para que serve o arquivo ~/.bashrc e por que é necessário executar o 
comando source ~/.bashrc para que os novos aliases tenham efeito 
imediato na sessão atual.

R: O arquivo ~/.bashrc é o arquivo de configuração do Bash carregado 
toda vez que um novo terminal é aberto, usado para salvar variáveis de 
ambiente e alias de forma permanente. O comando source ~/.bashrc é 
necessário para recarregar esse arquivo na sessão atual, sem precisar 
fechar e reabrir o terminal.



Atividade 2:

1 - Geração de Chaves Ed25519: Gerar um novo par de chaves utilizando a 
criptografia moderna de curva elíptica (Ed25519), com o comentário 
"deploy@app-producao.local", salvando os arquivos em 
~/.ssh/id_ed25519_app sem senha (passphrase vazia); 

R: foi usado o comando: ssh-keygen -t ed25519 -C 
"deploy@app-producao.local" -f ~/.ssh/id_ed25519_app -N ""

ssh-keygen -t ed25519 : gera a chave ssh.
-C "deploy@app-producao.local" : define o comentário
-f ~/.ssh/id_ed25519_app : define o arquivo onde será salvo
-N "" : deixa a passphrase vazia.


2 - Hardening de Permissões: Aplicar as permissões octais defensivas 
recomendadas na pasta ~/.ssh e no arquivo de chave privada 
~/.ssh/id_ed25519_app;

R: Foram usados os comandos: chmod 700 ~/.ssh para a pasta e chmod 600 
~/.ssh/id_ed25519_app para o arquivo. Garantindo que apenas o dono tenha 
acesso a elas.


3 - Autorização de Acesso: Cadastrar a chave pública gerada na lista de 
chaves autorizadas (~/.ssh/authorized_keys) e aplicar a permissão octal 
adequada nesse arquivo;

R: Foi usado os comandos: 
cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys - Para cadastrar 
a chave pública na lista de chaves autorizadas.

chmod 600 ~/.ssh/authorized_keys - Aplica a permissão octal onde apenas 
o dono consegue ler e escrever.


4 - Auditoria da Estrutura: Validar o resultado final com o comando ls 
-la ~/.ssh.

R: O comando ls -la ~/.ssh retornou o seguinte:

total 20
drwx------  2 aluno aluno 4096 dez  4 20:08 .
drwxr-x--- 16 aluno aluno 4096 dez  4 20:00 ..
-rw-------  1 aluno aluno  107 dez  4 20:22 authorized_keys
-rw-------  1 aluno aluno  419 dez  4 20:08 id_ed25519_app
-rw-r--r--  1 aluno aluno  107 dez  4 20:08 id_ed25519_app.pub



Atividade 3:

1 - Quais são e o que fazem as 3 diretivas de segurança fundamentais 
recomendadas para proteger servidores expostos à internet 
(PasswordAuthentication no, PermitRootLogin no e PubkeyAuthentication 
yes)? 

R: PasswordAuthentication no - Desativa o login por senha tradicional 
via SSH 

PermitRootLogin no - Impede o acesso direto como superusuário (root) via SSH 

PubkeyAuthentication yes - Habilita a autenticação por par de chaves 
criptográficas


2 - Por que manter a autenticação tradicional por login e senha aberta 
na porta 22 torna o servidor vulnerável a ataques automatizados de força 
bruta e dicionário?

R: Porque a porta 22 é a porta padrão do SSH e por isso é vulnerável a
ataques automáticos



Atividade 4:


1 - No Linux, por que o cliente OpenSSH se recusa terminantemente a 
utilizar uma chave privada caso ela esteja com permissão 644 ou 777, 
exibindo o erro 'Permissions are too open'? Explique a fundamentação 
técnica de segurança defensiva por trás dessa decisão de projeto.

R: O OpenSSH recusa chaves privadas com permissões 644 ou 777 porque 
essas permissões permitem que outros usuários ou processos locais leiam 
(e até alterem) o arquivo. Por adotar o princípio de falha segura 
(fail-closed) e menor privilégio, o OpenSSH bloqueia a conexão em vez 
de apenas emitir um alerta, obrigando o uso de permissões restritas 
exclusivamente ao proprietário.

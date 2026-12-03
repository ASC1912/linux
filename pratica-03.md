Atividade 1:

1 - O que os operadores & e > logs/api.log 2>&1 realizaram na linha de 
execução da aplicação? 

R: O operador & no final serve para rodar o comando em segundo plano. O 
operador > logs/api.log 2>&1 redireciona a saída padrão e de erros para 
logs/api.log


2 - O que a variável especial $! capturou para ser 
salva dentro de pids/api.pid? 

R: Ela capturou o ID do último processo iniciado em segundo 
plano.


3 - Qual é a diferença técnica essencial entre o sinal SIGTERM (kill 
-15) e o sinal SIGKILL (kill -9)? Por que na administração de servidores 
web é uma péssima prática iniciar o encerramento de serviços diretamente 
com kill -9?

R: SIGTERM pede pro para o processo encerrar de uma forma mais segura, 
enquanto o SIGKILL encerra o processo imediatamente sem chance de 
limpeza. É considerado uma prática ruim pelo risco de corromper 
arquivos ou dados no banco.



Atividade 2:

1 - Auditoria de Memória RAM: Exibir a memória RAM em unidades legíveis para 
humanos (-h), identificando: quanta memória total existe, quanta está 
sendo usada por processos ativos e quanta está alocada para 
buffers/cache do sistema operacional; 

R: Foi usado o comando 'free -h' para a auditoria da RAM
Total: 3,8 Gi
Usada: 1,1 Gi
Buff/cache: 1,7 Gi


2 - Auditoria de Armazenamento: Verificar a porcentagem de espaço em disco 
utilizada na partição raiz (/); 

R: Foi usado o comando 'df -h /' para a auditoria de armazenamento da raiz
Uso: 41%


3 - Auditoria de Portas Ocupadas: Inicie novamente a API em background 
(na porta 8080) e execute um comando de inspeção de rede (lsof -i, ss ou 
fuser) que comprove exatamente qual processo (nome e PID) está escutando 
na porta 8080. Em seguida, encerre o processo graciosamente.

R: Comando usado para iniciar a API: python3 -m http.server 8080 
--directory backend > logs/api.log 2>&1 &

Comando usado para salvar o ID do processo: echo $! > pids/api.pid

Comando usado de inspeção de rede usado: ss -tulpn | grep 8080 
Retornou: 
tcp LISTEN 0 5 0.0.0.0:8080 0.0.0.0:* users:(("python3",pid=4964,fd=3))

Comando usado para encerrar o processo: kill -15 $(cat pids/api.pid)



Atividade 3:

1 - Qual é a diferença conceitual entre as colunas VIRT (Virtual Image), 
RES (Resident Size) e SHR (Shared Memory)?

R: VIRT é o total de memória virtual reservado pelo processo, RES é a 
quantidade de memória RAM física que está sendo usada e o SHR é a 
quantidade que pode ser compartilhada com outros processos.


2 - Ao monitorar um processo web em execução (Node.js ou Python), qual 
dessas três métricas reflete com maior precisão a quantidade real de 
memória física que o processo está ocupando na máquina?

R: A métrica RES (Resident Size)



Atividade 4:

No Linux Ubuntu, por que processos que são encerrados abruptamente com 
kill -9 podem deixar portas TCP presas em estado TIME_WAIT ou conexões 
de banco de dados órfãs? Como uma aplicação Node.js ou Python deve 
tratar o sinal SIGTERM para realizar um encerramento gracioso (Graceful 
Shutdown)?

R: O kill -9 encerra o processo na hora, impedindo qualquer limpeza. 
Isso força o fechamento brusco dos sockets (deixando conexões TCP presas 
em TIME_WAIT) e impede o encerramento formal das conexões com o banco de 
dados, gerando conexões órfãs que consomem recursos até dar timeout. 
Aplicações Node.js ou Python devem capturar o sinal SIGTERM para parar 
de aceitar novas requisições, esperar as requisições em andamento 
terminarem, fechar corretamente as conexões com o banco de dados e só 
então encerrar o processo com status 0.

Atividade 1:

Explique com suas próprias palavras como o script verifica a existência 
do arquivo de log, como a interpolação da variável de data/hora gera 
cópias de segurança com nomes únicos e qual é a relevância de manter um 
log das próprias execuções de manutenção.

R: O bloco if [ -f "$LOGS_DIR/access.log" ] verifica se o arquivo de log 
existe. A variável DATA_HORA captura o momento exato e é inserida no 
nome do backup (access_$DATA_HORA.log), garantindo nomes únicos sem 
sobrescrever cópias antigas. O log é importante pois serve como um 
histórico da execução, permitindo conferir o sucesso ou falhas.


Atividade 2:

Explique o que representa cada um dos 5 campos da sintaxe do Cron e 
indique qual seria a expressão exata para executar o mesmo script a cada 
15 minutos em dias úteis (segunda a sexta).

R: Campos de esquerda pra direita: Minuto - Hora - Dia do Mês - Mês - 
Dia da semana
 
Para executar o script a cada 15 minutos em dias úteis seria: 
*/15 * * * 1-5 $HOME/app-producao/scripts/manutencao-logs.sh


Atividade 3:

1 - Apresente o conteúdo completo do arquivo .service criado, liste os 
comandos systemctl utilizados e explique o impacto da diretiva 
Restart=always.

Conteúdo do .service:

[Unit]
Description=App producao
After=network.target

[Service]
Type=simple
User=aluno
WorkingDirectory=/home/aluno/app-producao
ExecStart=/usr/bin/python3 -m http.server 8000
Restart=always

[Install]
WantedBy=multi-user.target


Comandos usados:
sudo systemctl daemon-reload

sudo systemctl enable app-producao

sudo systemctl start app-producao

sudo systemctl status app-producao

sudo journalctl -u app-producao


O Restart=always faz o Systemd monitorar o processo e reiniciá-lo 
automaticamente caso sofra crash ou seja encerrado


Atividade 4:

No Linux Ubuntu, qual é a diferença arquitetural entre agendar scripts 
periódicos via Cron e gerenciar processos contínuos via Systemd? Quando 
uma tarefa de backend deve ser um Cron job e quando deve ser um Systemd 
Service?

R: O Cron é um agendador baseado em tempo voltado para jobs em lote 
(batch), executando scripts pontuais que se encerram ao terminar. Já o 
Systemd é o gerenciador de inicialização e serviços do sistema, mantendo 
processos contínuos rodando em segundo plano com monitoramento e 
reinício automático. Usamos Cron para tarefas periódicas e Systemd 
quando a aplicação de backend precisa ser persistente e estar sempre 
disponível

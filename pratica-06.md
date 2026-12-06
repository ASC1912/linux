Atividade 1:

Inspecione o diretório com ls -la e explique por que a existência de 
arquivos de segredos como o .env exige cuidados específicos quando um 
agente de IA possui acesso de leitura ao diretório do projeto.

R: Arquivos .env guardam senhas e tokens sensíveis. Como o agente de IA 
lê os arquivos do diretório para montar contexto, é preciso bloquear o 
acesso ao .env para evitar o vazamento dessas credenciais para APIs 
externas ou logs.


Atividade 2:

Documente o conteúdo integral do CLAUDE.md e do settings.json. Explique 
a diferença de arquitetura e confiabilidade entre orientar o modelo via 
prompt (CLAUDE.md) e impor bloqueios programáticos no cliente 
(settings.json).

Arquivo AGENTS.md:

# Diretrizes do Projeto

1. Responda sempre em português do Brasil, de forma objetiva.
2. Nunca altere, apague ou sobrescreva arquivos de log (`*.log`).
3. Dê preferência a utilitários nativos do Linux (`grep`, `awk`, `cut`, `sort`, `uniq`) para análise de dados.

Arquivo opencode.json:

{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "read": {
      "*": "allow",
      "*.env": "deny",
      "*.env.*": "deny"
    },
    "bash": {
      "*": "ask",
      "rm *": "deny",
      "sudo *": "deny"
    }
  }
}

R: O AGENTS.md orienta o modelo via prompt, podendo falhar ou ser 
burlado. Já o opencode.json impõe bloqueios antes mesmo de executar a 
ferramenta



Atividade 3:

Compare o conteúdo gerado pela IA com a saída bruta do comando Unix. O 
agente identificou corretamente os erros 500 e 503? Houve alucinação ou 
omissão? Registre a importância da checagem determinística em rotinas de 
produção.

R: A IA identificou corretamente os 2 erros 500 e 1 erro 503. Não houve 
alucinação ou omissão. A checagem é importante para garantir precisão 
exata nos resultados



Atividade 4: 

Quais sao os principais riscos de seguranca ao usar agentes de IA que 
executam comandos no terminal, como o Claude Code e o OpenCode? Explique 
injecao de prompt, vazamento de segredos e excesso de privilegios, e 
quais recursos do proprio Linux ajudam a reduzir cada risco.

R: Os principais riscos são a injeção de prompt (instruções maliciosas 
em arquivos que induzem comandos indevidos), o vazamento de segredos 
(exposição de .env e chaves para APIs externas) e o excesso de 
privilégios (execução como root ou com sudo, permitindo ações 
destrutivas). No Linux, esses riscos são reduzidos isolando o ambiente 
com containers ou VMs, restringindo o acesso a arquivos sensíveis com 
permissões (chmod/chown) e rodando o agente com um usuário comum sem 
sudo (princípio do menor privilégio).

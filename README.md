# Skill: Segurança para apps feitos com IA

Skill para o Claude que aplica, desde o início de cada projeto, as proteções contra as falhas mais comuns de sites e apps feitos com IA ("vibe coding"):

- painel/admin aberto
- troca de ID na URL
- chave de API no navegador
- preço, cupom, Pix e plano premium manipulados pelo cliente
- virar admin no cadastro
- códigos fáceis de adivinhar
- prompt injection na IA
- XSS
- senhas no GitHub
- banco de dados aberto

Também cobre a segurança das contas: gerenciador de senhas, verificação em duas etapas, revisão de acessos conectados, alertas de chave vazada no GitHub e backup dos leads.

O arquivo principal é o [`SKILL.md`](SKILL.md). Ele traz as regras, as proteções padrão das funções no servidor, um checklist de testes antes de publicar e o modelo de relatório.

## Como usar
No Claude, adicione a pasta como skill. Ela entra em ação sozinha sempre que um site, app, cotador, painel, API ou automação é criado, revisado ou publicado.

## Origem
A skill foi criada depois de uma auditoria real no meu cotador de planos de saúde. Essa auditoria encontrou um painel aberto sem senha e uma função de IA que aceitava chamadas vindas de fora do site, e as duas falhas foram corrigidas.

Feito por Rhuann Carvalho, corretor de planos de saúde e estudante de Análise e Desenvolvimento de Sistemas.

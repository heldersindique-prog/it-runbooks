# Runbook 08 - Sem Acesso a Aplicacao Interna

**Prioridade:** P2 - Alto
**Categoria:** Acesso / Software
**Tempo estimado de resolucao:** 10 a 25 minutos

## Descricao do Problema

Utilizador nao consegue aceder a uma aplicacao interna da empresa. Pode aparecer erro de autenticacao, pagina nao encontrada ou timeout de ligacao.

## Perguntas de Triagem

- Qual e a aplicacao afetada?
- O erro e de autenticacao ou de ligacao?
- O problema afeta so este utilizador ou outros tambem?
- O utilizador consegue aceder a outras aplicacoes internas?
- Esta na rede da empresa ou em VPN remota?

## Passos de Diagnostico

1. Confirmar que a VPN esta ligada se o utilizador estiver remoto
2. Tentar aceder pelo URL direto em modo anonimo no browser
3. Limpar cache: Ctrl + Shift + Delete no browser
4. Confirmar que as credenciais estao corretas e a password nao expirou
5. Confirmar com IT se a aplicacao esta operacional

## Solucoes Possiveis

VPN desligada: ligar VPN e tentar novamente
Cache corrompida: limpar cache do browser
Credenciais incorretas: redefinir password
Aplicacao em manutencao: informar utilizador e aguardar
Sem permissao: solicitar acesso ao administrador

## Criterios de Escalamento

Escalar para nivel 2 se a aplicacao estiver inacessivel para todos os utilizadores, se houver erro de servidor ou se o problema persistir apos todos os passos.

# Runbook 06 - Email Nao Envia Nem Recebe

**Prioridade:** P2 - Alto
**Categoria:** Software / Rede
**Tempo estimado de resolucao:** 15 a 30 minutos

---

## Descricao do Problema

Utilizador reporta que nao consegue enviar ou receber emails. Pode aparecer erro de ligacao, timeout ou a caixa de entrada nao atualiza.

---

## Perguntas de Triagem

- O problema e so no Outlook ou tambem no webmail?
- Acontece com envio, recepcao ou ambos?
- Ha mensagens de erro visiveis?
- O problema e recente ou sempre aconteceu?
- Outros utilizadores tem o mesmo problema?

---

## Passos de Diagnostico

### 1. Testar no webmail
- Aceder ao webmail via browser
- Se funcionar no webmail o problema e no cliente Outlook

### 2. Verificar estado do Outlook
- Verificar barra inferior do Outlook
- Deve mostrar Ligado ao Microsoft Exchange ou similar
- Se mostrar Desligado ou A trabalhar offline clicar para religar

### 3. Desativar modo offline
- Outlook > Enviar e Receber > Trabalhar Offline
- Desativar se estiver ativo

### 4. Verificar regras e filtros
- Outlook > Ficheiro > Gerir Regras e Alertas
- Verificar se existe regra a mover ou eliminar emails

### 5. Reparar perfil do Outlook
- Painel de Controlo > Mail > Mostrar Perfis
- Reparar ou recriar o perfil

---

## Solucoes Possiveis

| Causa | Solucao |
|-------|---------|
| Modo offline ativo | Desativar em Enviar e Receber |
| Perfil corrompido | Reparar ou recriar perfil |
| Password expirada | Atualizar credenciais no Outlook |
| Servidor de email em baixo | Aguardar e escalar para infraestrutura |
| Regra a eliminar emails | Verificar e remover regras incorretas |
| Caixa cheia | Libertar espaco ou aumentar quota |

---

## Criterios de Escalamento

Escalar para nivel 2 se:
- Problema afeta multiplos utilizadores
- Servidor de email nao responde
- Erro de certificado SSL no Outlook
- Problema persiste apos recreacao do perfil

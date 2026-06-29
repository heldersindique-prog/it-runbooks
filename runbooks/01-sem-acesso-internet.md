# Runbook 01 - Sem Acesso a Internet

**Prioridade:** P1 - Critico  
**Categoria:** Rede  
**Tempo estimado de resolucao:** 15 a 30 minutos

---

## Descricao do Problema

Utilizador reporta que nao consegue aceder a internet. Paginas nao carregam, email nao sincroniza ou aplicacoes online nao respondem.

---

## Perguntas de Triagem

- O problema afeta so este utilizador ou varios ao mesmo tempo?
- O equipamento esta ligado por cabo ou Wi-Fi?
- Quando foi a ultima vez que funcionou?
- Houve alguma alteracao recente no equipamento?
- O cabo de rede esta fisicamente ligado?

---

## Passos de Diagnostico

### 1. Verificar conectividade basica
ping 8.8.8.8
- Responde: problema de DNS, nao de ligacao
- Nao responde: problema de rede ou gateway

### 2. Verificar gateway
ipconfig /all

ping [gateway]
- Gateway nao responde: problema no router ou cabo

### 3. Verificar DNS
nslookup google.com
- Falha: configurar DNS manual 8.8.8.8

### 4. Verificar adaptador de rede
- Painel de Controlo > Centro de Rede > Estado do Adaptador
- Desativar e reativar o adaptador

### 5. Renovar IP
ipconfig /release

ipconfig /renew

ipconfig /flushdns

---

## Solucoes Possiveis

| Causa | Solucao |
|-------|---------|
| Cabo desligado | Ligar cabo ou verificar porta do switch |
| IP invalido | ipconfig /release e /renew |
| DNS incorreto | Configurar 8.8.8.8 manualmente |
| Adaptador com erro | Desativar e reativar adaptador |
| Driver corrompido | Atualizar ou reinstalar driver de rede |
| Router sem ligacao | Reiniciar router e aguardar 2 minutos |

---

## Criterios de Escalamento

Escalar para nivel 2 se:
- Problema afeta multiplos utilizadores simultaneamente
- Gateway nao responde apos reinicio do router
- Problema persiste apos todos os passos acima
- Suspeita de falha de hardware no switch ou router

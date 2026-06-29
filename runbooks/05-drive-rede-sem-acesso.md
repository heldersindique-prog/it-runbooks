# Runbook 05 - Drive de Rede Sem Acesso

**Prioridade:** P2 - Alto
**Categoria:** Acesso / Rede
**Tempo estimado de resolucao:** 10 a 25 minutos

---

## Descricao do Problema

Utilizador nao consegue aceder a uma pasta ou drive de rede partilhada. Pode aparecer erro de acesso negado, caminho nao encontrado ou drive desligada.

---

## Perguntas de Triagem

- O erro e acesso negado ou caminho nao encontrado?
- O problema afeta so este utilizador ou toda a equipa?
- A drive estava a funcionar antes?
- O utilizador esta na rede da empresa ou em VPN?
- Houve alteracoes recentes de password?

---

## Passos de Diagnostico

### 1. Verificar ligacao a rede
ping [servidor-de-ficheiros]
- Sem resposta: problema de rede ou servidor offline

### 2. Verificar permissoes
- Confirmar com administrador se o utilizador tem permissao na pasta
- Verificar grupos do utilizador no Active Directory

### 3. Tentar acesso manual
\servidor\pasta
- Escrever o caminho UNC diretamente no Explorador de Ficheiros

### 4. Remontar a drive
- Clique direito em Este PC > Ligar unidade de rede
- Inserir o caminho correto e credenciais

### 5. Limpar credenciais guardadas
- Painel de Controlo > Gestor de Credenciais
- Remover credenciais antigas do servidor

---

## Solucoes Possiveis

| Causa | Solucao |
|-------|---------|
| Drive desligada apos reinicio | Remontar drive com opcao de reconectar |
| Credenciais expiradas | Limpar e reinserir credenciais |
| Sem permissao | Solicitar acesso ao administrador |
| Servidor offline | Escalar para infraestrutura |
| VPN nao ligada | Ligar VPN e tentar novamente |

---

## Criterios de Escalamento

Escalar para nivel 2 se:
- Servidor de ficheiros nao responde ao ping
- Problema afeta todos os utilizadores
- Permissoes corretas mas acesso continua negado

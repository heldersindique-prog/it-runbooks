# Runbook 03 - Impressora Offline

**Prioridade:** P3 - Normal
**Categoria:** Hardware / Software
**Tempo estimado de resolucao:** 10 a 20 minutos

---

## Descricao do Problema

Utilizador reporta que a impressora aparece como offline no Windows ou que os trabalhos de impressao ficam na fila sem imprimir.

---

## Perguntas de Triagem

- A impressora esta ligada e com luzes acesas?
- E uma impressora de rede ou ligada por USB?
- O problema afeta so este utilizador ou todos?
- Funcionava antes e deixou de funcionar?
- Ha trabalhos presos na fila de impressao?

---

## Passos de Diagnostico

### 1. Verificar estado fisico
- Confirmar que a impressora esta ligada a corrente
- Confirmar que esta ligada ao PC ou a rede
- Verificar papel e tinteiros

### 2. Limpar fila de impressao
- Painel de Controlo > Dispositivos e Impressoras
- Clique direito na impressora > Ver o que esta a imprimir
- Cancelar todos os trabalhos

### 3. Definir como impressora predefinida
- Painel de Controlo > Dispositivos e Impressoras
- Clique direito > Definir como impressora predefinida

### 4. Reiniciar servico de spooler
net stop spooler

net start spooler

### 5. Remover e reinstalar impressora
- Painel de Controlo > Dispositivos e Impressoras
- Remover dispositivo
- Adicionar impressora novamente

---

## Solucoes Possiveis

| Causa | Solucao |
|-------|---------|
| Fila de impressao bloqueada | Cancelar todos os trabalhos e reiniciar spooler |
| Cabo USB desligado | Religar cabo e reiniciar impressora |
| IP de rede alterado | Reinstalar impressora com novo IP |
| Driver corrompido | Desinstalar e reinstalar driver |
| Impressora offline manualmente | Clique direito > Usar impressora online |

---

## Criterios de Escalamento

Escalar para nivel 2 se:
- Impressora de rede com IP alterado sem acesso ao router
- Driver incompativel com versao do Windows
- Problema de hardware confirmado na impressora

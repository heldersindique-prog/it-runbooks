# Runbook 02 - PC Lento

**Prioridade:** P2 - Alto
**Categoria:** Hardware / Software
**Tempo estimado de resolucao:** 20 a 45 minutos

---

## Descricao do Problema

Utilizador reporta que o computador esta lento, demora a arrancar, a abrir aplicacoes ou a responder a acoes basicas.

---

## Perguntas de Triagem

- O problema e recente ou sempre foi assim?
- Acontece com todas as aplicacoes ou so com algumas?
- O computador foi reiniciado recentemente?
- Ha quanto tempo o equipamento esta em uso?
- Foram instalados programas novos recentemente?

---

## Passos de Diagnostico

### 1. Verificar uso de CPU e RAM
- Abrir Gestor de Tarefas: Ctrl + Shift + Esc
- Verificar separador Desempenho
- CPU acima de 90% ou RAM acima de 85% em repouso e anormal

### 2. Identificar processos pesados
- Separador Processos no Gestor de Tarefas
- Ordenar por CPU e por Memoria
- Identificar processos com consumo elevado

### 3. Verificar espaco em disco
winver
- Disco com menos de 10% livre causa lentidao severa
- Explorador de Ficheiros > Este PC > verificar espaco

### 4. Verificar programas no arranque
- Gestor de Tarefas > Arranque
- Desativar programas desnecessarios

### 5. Verificar temperatura
- Instalar HWMonitor ou similar
- CPU acima de 90C indica problema de arrefecimento

---

## Solucoes Possiveis

| Causa | Solucao |
|-------|---------|
| RAM insuficiente | Fechar aplicacoes, considerar upgrade |
| Disco cheio | Libertar espaco, esvaziar reciclagem |
| Malware | Executar scan com Windows Defender |
| Arranque lento | Desativar programas no arranque |
| Disco fragmentado | Desfragmentar HDD ou verificar saude SSD |
| Temperatura elevada | Limpar ventoinha, repor pasta termica |
| Driver desatualizado | Atualizar drivers via Windows Update |

---

## Criterios de Escalamento

Escalar para nivel 2 se:
- Hardware com falha confirmada
- Suspeita de malware que nao e removido pelo antivirus
- RAM ou disco com erros no diagnostico
- Problema persiste apos todos os passos acima

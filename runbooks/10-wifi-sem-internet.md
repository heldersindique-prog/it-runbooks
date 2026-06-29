# Runbook 10 - Wi-Fi Liga mas Sem Internet

**Prioridade:** P1 - Critico
**Categoria:** Rede
**Tempo estimado de resolucao:** 10 a 20 minutos

## Descricao do Problema

Utilizador reporta que o Wi-Fi aparece como ligado mas nao consegue aceder a internet. O icone de rede pode mostrar um triangulo amarelo ou simbolo de globo.

## Perguntas de Triagem

- O problema afeta so este utilizador ou todos os dispositivos?
- O dispositivo liga a rede Wi-Fi correta?
- Outros dispositivos na mesma rede funcionam?
- O problema e recente ou sempre aconteceu nesta rede?
- Foi alterada a password do Wi-Fi recentemente?

## Passos de Diagnostico

1. Verificar se outros dispositivos funcionam na mesma rede
2. Esquecer a rede Wi-Fi e ligar novamente com a password correta
3. Executar o diagnostico de rede do Windows: clique direito no icone de rede > Diagnosticar problemas
4. Verificar se o IP atribuido e valido: ipconfig no terminal
5. Renovar o IP: ipconfig /release seguido de ipconfig /renew
6. Verificar DNS: nslookup google.com - se falhar configurar DNS manual 8.8.8.8

## Solucoes Possiveis

IP invalido 169.x.x.x: renovar IP com ipconfig /release e /renew
DNS incorreto: configurar DNS manual 8.8.8.8
Password Wi-Fi alterada: esquecer rede e ligar com nova password
Driver Wi-Fi desatualizado: atualizar driver no Gestor de Dispositivos
Problema no router: reiniciar o router e aguardar 2 minutos

## Criterios de Escalamento

Escalar para nivel 2 se o problema afeta todos os dispositivos da rede, se o router nao responde apos reinicio ou se ha suspeita de falha de hardware no ponto de acesso.

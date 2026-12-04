# SimuS-Web 2.0

Implementação da proposta de IDX, sem ADX. A versão 1.2 e seus manuais foram preservados.

- Registrador IDX de 16 bits, visível na interface e zerado no reset.
- LDX, STX, INX e DCX com os identificadores 10, 6, 58 e 59.
- Modo 11 indexado: `%operando`, obrigatório, de −32768 a 65535, codificado em dois bytes little-endian; instrução de três bytes. Disponível para dados, saltos, JSR e TRAP.
- Modo 10 imediato com largura determinada pela instrução: AC usa 8 bits; LDS/LDX usam 16 bits.
- LDS/LDX atualizam N/Z de 16 bits e preservam C; INX/DCX preservam flags.
- Busca de código e acessos de palavra circulam entre FFFF e 0000. Contadores incluem os bytes efetivamente acessados.
- Manuais próprios em Markdown e HTML: `manual_simus_v2.0` (utilização e referência completa) e `manual_sapiens_v2.0` (arquitetura e codificação).

## Compatibilidade

Os exemplos são distribuídos em linguagem de montagem. Abra o fonte e compile normalmente na versão 2.0; não há migração de binários a realizar. LDS/LDX atualizam N/Z conforme a arquitetura 2.0. ADX é rejeitada como instrução desconhecida.

## Validação

Execute `node testar_idx_v20.cjs`. A suíte verifica emissão de opcodes, limites e formatos de deslocamentos, rejeição de modos, reset, circularidade, IDX anterior em LDX/STX, flags, saltos, JSR/RET, TRAP indexado, desassemblagem e o vetor com saída 10, 20, 30. Reutiliza as regressões de contadores, HI/LO e montador, adaptando as expectativas de opcode de LDS para a arquitetura 2.0.

Os testes da CPU usam um ambiente JavaScript com interface simulada. Não substituem uma inspeção visual da interface no navegador.

Resultado: 60 montagens da suíte IDX, 125 verificações de contadores e 246 casos do montador aprovados; 47 exemplos preservaram os resultados de execução da versão 1.2. HI/LO e desassemblagem também passaram. O exemplo está em `exemplo_idx_v2.0.asm`.

Verificação ampliada: `node verificar_exemplos_v20.cjs` compara 133 fontes antigos em três cenários cada. Todos os 47 de ExemplosOk passaram; 132 fontes preservam o comportamento da 1.2. A cópia histórica Exemplos/contagem_regressiva.asm não possui HLT e depende da queda fora do programa; use a versão aprovada em ExemplosOk. Erros preexistentes das demais cópias históricas estão registrados em `RELATORIO_exemplos_v2.0.md`.

## Correção de preservação de IDX nas TRAPs — 29/11/2026

As TRAPs gráficas 20–25 e aritméticas 30–33 deixam de zerar IDX ao retornar sucesso. A causa era uma substituição global no gerador `implementar_v20.cjs`, que inseria a inicialização de IDX em todas as ocorrências de `this.ac = 0`. A alteração agora se restringe ao reset da CPU; o reset continua inicializando IDX em zero. A correção preserva os retornos em AC e as flags.

`node testar_preservacao_idx_traps_v20.cjs` reproduz o problema no HTML antigo e verifica o corrigido com 1010 casos: endereçamento direto, indireto e indexado, caminhos de sucesso e erro, flags, resultados, reset e identidade entre HTML gerado e salvo. `node testar_regressao_correcao_idx_v20.cjs` compara a versão anterior e a corrigida nos fontes da pasta, incluindo os exemplos nativos IDX. A comparação da Forca está em `analise_segundo_trabalho/corrigidos/Analise_Forca_IDX_v2.html`.

Após substituir o HTML, recarregue o simulador no navegador. Programas que salvavam/restauravam IDX para contornar o defeito continuam válidos; esse salvamento não é mais necessário ao redor dessas TRAPs. Rotinas assembly que alterem IDX por conta própria ainda devem definir sua convenção de preservação.

## Operando indexado de 16 bits — 03/12/2026

O modo 11 passa a buscar dois bytes de operando little-endian: `EA = (IDX + operando16) & 0xFFFF`. Instruções indexadas ocupam três bytes. O montador aceita −32768 a 65535, números, constantes e rótulos. A base fixa de um vetor pode ficar na instrução (`LDA %VETOR`), com IDX como índice em bytes. O desassemblador mostra `%0xHHHH`. JSR salva o PC após os três bytes, e os contadores incluem as duas leituras do operando.

Os programas são distribuídos em fontes Assembly: abra e monte normalmente na versão atualizada; os rótulos são recalculados automaticamente. A CPU, o montador, a listagem e o desassemblador usam o mesmo formato. Acesso de palavras e uso do IDX anterior em LDX/STX são preservados.

Validação: `node testar_idx_v20.cjs`, `node testar_idx16_v20.cjs` e `node testar_preservacao_idx_traps_v20.cjs`. O diagrama atualizado está em `diagramas_sapiens/sapiens_v2.0_com_idx_corrigido.svg`.

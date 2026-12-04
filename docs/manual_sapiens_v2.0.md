# Sapiens 2.0 — Manual de Arquitetura

Implementado em [SimuS-Web 2.0](../apps/simus-web-v2.0.html). Manual de utilização: [SimuS 2.0](manual_simus_v2.0.html). ADX não é implementada.

## 1. Modos e largura dos operandos

O byte de instrução mantém seis bits de identificador e dois de modo: `byte = (identificador << 2) | modo`.

| Bits | Modo | Sintaxe | Bytes totais |
|------|------|---------|--------------|
| 00 | Direto | LDA 0x2000 | 3 |
| 01 | Indireto | LDA @0x2000 | 3 |
| 10 | Imediato único | LDA #10; LDS #1000; LDX #1000 | 2 para AC; 3 para SP/IDX |
| 11 | Indexado | LDA %VETOR; LDA %-2 | 3 |

IDX é um registrador de 16 bits, inicialmente 0000. Endereço efetivo indexado: `(IDX + operando16) & 0xFFFF`. O operando ocupa dois bytes em little-endian; são aceitos valores de −32768 a 65535, com negativos em complemento de dois. `%0` é obrigatório sem deslocamento; `%` isolado é erro. Não há leitura de ponteiro no indexado. O cálculo do endereço preserva IDX e flags.

Direto/indireto contêm endereço de 16 bits; indireto lê um ponteiro de 16 bits. Endereços, ponteiros, dados e imediatos de 16 bits usam little-endian. LDA/STA e operações de AC usam dados de 8 bits; LDS/STS/LDX/STX usam 16 bits. Acesso de palavra em FFFF usa 0000 para o byte alto.

Imediatos normais: AC aceita −128…255; SP/IDX aceitam −32768…65535. O montador rejeita valores fora da faixa sem truncar. Valores negativos são codificados em complemento de dois. A CPU deve deduzir a largura pelo identificador da instrução, assim como o montador.

## 2. Instruções e opcodes escolhidos

Os identificadores preservam o mapa de instruções da versão anterior. Os quatro identificadores estavam livres. Nas colunas de modo, os bytes estão em hexadecimal; o identificador é decimal.

| Instrução | Identificador | Direto / sem operando | Indireto | Imediato | Indexado |
|-----------|---------------|----------------------|----------|----------|----------|
| STX | 6 | 18 | 19 | — | 1B |
| LDX | 10 | 28 | 29 | 2A | 2B |
| INX | 58 | E8 | — | — | — |
| DCX | 59 | EC | — | — | — |

STX acompanha STA/STS, LDX acompanha LDA/LDS e INX/DCX formam um par junto de PUSH/POP. Nenhuma instrução existente precisa ser renumerada. Combinações indicadas por traço são reservadas e rejeitadas pelo montador.

| Instrução | Operação | Bytes | Flags |
|-----------|----------|-------|-----------------|
| LDX | Carrega IDX com imediato ou palavra de memória | 3 em todos os modos | Atualiza N pelo bit 15 e Z pelos 16 bits; preserva C |
| STX | Grava IDX em memória como palavra | 3 em todos os modos permitidos | Preserva N/Z/C |
| INX | IDX = (IDX + 1) mod 65536 | 1 | Preserva N/Z/C |
| DCX | IDX = (IDX − 1) mod 65536 | 1 | Preserva N/Z/C |

LDX %0 calcula o endereço usando IDX anterior, lê ambos os bytes e só depois substitui IDX. STX %0 grava o valor anterior de IDX no endereço calculado.

## 3. Formatos e validação

São aceitas as bases já existentes, decimal, hexadecimal (0x ou H) e binário (0b ou B), também para indexado. O sinal negativo deve ser explícito; não reinterpretar valores positivos como negativos. Hexadecimal com sufixo deve começar por dígito; não misturar prefixo e sufixo.

| Fonte | Valor | Bytes do operando (baixo, alto) |
|-------|-------|--------------------------------|
| %0 | 0 | 00 00 |
| %15, %0x0F, %0FH, %0b1111, %1111B | +15 | 0F 00 |
| %-15, %-0x0F, %-0FH | −15 | F1 FF |
| %256 | 256 | 00 01 |
| %32767 | 32767 | FF 7F |
| %-32768, %0x8000 | −32768 / 32768 | 00 80 |
| %-1, %0xFFFF, %65535 | −1 / 65535 | FF FF |
| %65536, %-32769 | Fora da faixa | Erro |

Constantes e símbolos devem ser resolvidos antes de validar a faixa. `%ROTULO` soma o endereço do rótulo a IDX. Assim, o operando pode ser a base fixa de um vetor e IDX seu índice em bytes; não há subtração automática de IDX. Um valor positivo acima de 32767 e seu equivalente negativo produzem o mesmo endereço na soma módulo 65536. O limite existente de ROTULO+n é independente desta indexação e permanece na faixa 1–8.

### 3.1. Extração dos bytes do endereço: HI e LO

`HI(ROTULO)` extrai o byte alto do endereço de um rótulo: `(endereço >> 8) & 0xFF`. `LO(ROTULO)` extrai o byte baixo: `endereço & 0xFF`. A sintaxe adotada é HI/LO; LOW/HIGH não são aliases previstos.

O argumento deve ser um único rótulo que identifica uma posição de memória, definido com ou sem dois pontos conforme a sintaxe aceita pelo montador. Constantes definidas por EQU não são aceitas, inclusive na forma `NOME: EQU valor` e mesmo quando seu valor é um endereço ou referencia um rótulo. Literais numéricos, expressões como VETOR+1 e chamadas aninhadas também não são argumentos válidos desta sintaxe.

```asm
ORG 0x1234
VETOR: DS 10

ORG 0x2000
    LDA #LO(VETOR)     ; AC = 0x34
    LDA #HI(VETOR)     ; AC = 0x12
    LDX #VETOR         ; IDX = 0x1234
    HLT
END 0x2000
```

HI/LO retornam valores numéricos de 8 bits e podem ser usados como imediatos e em DB/DW, sujeitos às faixas da instrução ou diretiva. Por exemplo, `DB LO(VETOR), HI(VETOR)` gera os mesmos dois bytes little-endian que `DW VETOR`. A avaliação ocorre após resolver o endereço final do rótulo; referências a rótulos definidos adiante são permitidas. Nomes de operadores e rótulos seguem a convenção do montador de não distinguir maiúsculas e minúsculas.

`LDA #VETOR` continua usando o endereço completo como valor imediato: é aceito se couber em 8 bits e rejeitado se ultrapassar 255. Não há seleção implícita nem truncamento de uma parte do endereço. Para VETOR em 0x1234, a mensagem deve orientar:

```text
O endereço de VETOR (0x1234) não cabe no imediato de LDA.
Use LO(VETOR), HI(VETOR) ou LDX #VETOR.
```

Exemplos de rejeição:

```asm
BASE EQU 0x1234
    LDA #LO(BASE)      ; erro: BASE é constante EQU, não rótulo
    LDA #HI(0x1234)    ; erro: argumento numérico, não rótulo
    LDA #LO(VETOR+1)   ; erro: expressão, não um único rótulo
```

O montador deve manter a distinção entre rótulos de memória e constantes EQU na tabela de símbolos. Erros devem distinguir argumento inválido, símbolo não definido e constante EQU usada onde se exige rótulo. HI/LO são recursos do montador e não exigem opcodes novos.

## 4. Modos permitidos

| Instruções | Direto | Indireto | Imediato | Indexado |
|------------|--------|----------|----------|----------|
| LDA, ADD, ADC, SUB, SBC, AND, OR, XOR | Sim | Sim | 8 bits | Sim |
| LDS, LDX | Sim | Sim | 16 bits | Sim |
| STA, STS, STX | Sim | Sim | Não | Sim |
| JMP, JN, JP, JZ, JNZ, JC, JNC, JSR, TRAP | Sim | Sim | Não | Sim, implementado |
| SHL, SHR, SRA | Não | Não | Quantidade 0…8 | Não |

Instruções sem operando mantêm um byte e modo canônico 00. IN/OUT mantêm porta de um byte e modo canônico 00; não aceitam prefixos de endereçamento. SHL/SHR/SRA continuam em modo 10 com um byte de quantidade.

Para saltos indexados, usa-se o endereço calculado como destino, sem ler memória nessa posição. Para TRAP, ele é o início do bloco de parâmetros.  JSR salva o PC após consumir o deslocamento. O cálculo do endereço preserva flags; a execução de cada instrução segue suas regras próprias.

## 5. Mapa dos identificadores

Identificadores de seis bits em decimal, separados dos bytes completos:

| ID | Instrução | ID | Instrução |
|----|-----------|----|-----------|
| 0 | NOP | 32 | JMP |
| 4 | STA | 36 | JN |
| 5 | STS | 37 | JP |
| 6 | STX | 40 | JZ |
| 8 | LDA | 41 | JNZ |
| 9 | LDS | 44 | JC |
| 10 | LDX | 45 | JNC |
| 11 |   | 48 | IN |
| 12 | ADD | 49 | OUT |
| 13 | ADC | 52 | JSR |
| 14 | SUB | 54 | RET |
| 15 | SBC | 56 | PUSH |
| 16 | OR | 57 | POP |
| 17 | XOR | 58 | INX |
| 20 | AND | 59 | DCX |
| 24 | NOT | 60 | TRAP |
| 28 | SHL | 63 | HLT |
| 29 | SHR | | |
| 30 | SRA | | |

Continuam livres: 1, 2, 3, 7, 18, 19, 21, 22, 23, 25, 26, 27, 31, 33, 34, 35, 38, 39, 42, 43, 46, 47, 50, 51, 53, 55, 61 e 62.

## 6. Exemplos de codificação

| Fonte | Bytes hexadecimais |
|-------|--------------------|
| LDA #0x12 | 22 12 |
| LDS #0x1234 | 26 34 12 |
| LDX #0x1234 | 2A 34 12 |
| LDX 0x2000 | 28 00 20 |
| LDX @0x2000 | 29 00 20 |
| LDX %0 | 2B 00 00 |
| STX 0x2000 | 18 00 20 |
| STX %-2 | 1B FE FF |
| LDA %0 | 23 00 00 |
| STA %1 | 13 01 00 |
| INX | E8 |
| DCX | EC |
| JMP %0 | 83 00 00 |

## 7. Exemplo

```asm
ORG 0
    LDX #VETOR
    LDA #3
    STA RESTANTES
LOOP:
    LDA %0
    OUT 0
    INX
    LDA RESTANTES
    SUB #1
    STA RESTANTES
    JNZ LOOP
    HLT
RESTANTES: DB 0
VETOR: DB 10, 20, 30
END 0
```

Saída prevista: 10, 20, 30. SUB produz a condição de término, como nos exemplos atuais.Transferências entre IDX e SP podem passar por uma variável DW com STX/LDS ou STS/LDX. Este exemplo executa no SimuS-Web 2.0.


## 8. Compatibilidade, reset e contadores

IDX inicia em 0000 e é restaurado por reset e compilação. INX/DCX são circulares e preservam N/Z/C; LDS/LDX atualizam N pelo bit 15 e Z pelo valor de 16 bits, preservando C. ADX está excluída.

LDS imediato muda de 27h para 26h; 27h passa a ser LDS indexado. Os exemplos existentes são fontes Assembly e compilam normalmente na 2.0. A coleção ExemplosOk foi validada na nova arquitetura.

LDX/STX transferem dois bytes de dados. Indexado busca dois bytes de operando sem ler ponteiro. INX/DCX buscam apenas o opcode. Cada byte de código ou dado conta um acesso, mantendo as regras da versão 1.2.


## Operando indexado de 16 bits — atualização de 03/12/2026

O modo 11 mantém seu opcode e passa a ocupar **3 bytes: opcode, byte baixo e byte alto do operando**. A CPU soma a palavra a IDX, módulo 65536. O operando pode ser um deslocamento negativo ou uma base fixa de 0 a 65535. O desassemblador apresenta a palavra como `%0xHHHH`, permitindo remontagem sem ambiguidade.

![Diagrama conceitual do Sapiens 2.0 com operando indexado de 16 bits](diagramas_sapiens/sapiens_v2.0_com_idx_corrigido.svg)

Exemplo com a mesma posição em dois vetores de bytes:

```asm
ORG 0
    LDX #5
    LDA %VETOR_A
    STA %VETOR_B
    HLT
ORG 0x2000
VETOR_A: DB 10, 20, 30, 40, 50, 60
ORG 0x3000
VETOR_B: DS 6
END 0
```

O programa copia o sexto byte (60) de VETOR_A para VETOR_B. IDX é um deslocamento em bytes: para palavras de 16 bits, avance dois bytes por elemento. LDX indexado calcula o endereço com IDX anterior e depois substitui IDX; STX grava o IDX anterior.

**Fontes Assembly:** os programas são distribuídos em linguagem de montagem. Abra e monte normalmente na versão atualizada; o montador recalcula os endereços dos rótulos considerando os três bytes de cada instrução indexada. Cada instrução indexada busca três bytes de código; JSR salva o PC após esses três bytes. Os demais modos mantêm seus tamanhos.

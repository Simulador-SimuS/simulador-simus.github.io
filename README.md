<meta name="description" content="Simulador Didático, Livro de Arquitetura de Computadores">
<meta name="keywords" content="simulador, eletrônica, computação, assembly, linguagem de montagem, simulação, arquitetura de computadores, ensino, processador, organização de computadores, brasil, html, javascript, windows, linux, android, celular, ensino de computação, simulador de processador, 8085, simus, sapiens">


<br>
<br>
<center>
<table align="center">
<tr>
<td>
<img src="capa.jpg" name="Livro" data-align="bottom" data-hspace="1" data-vspace="1" data-border="0" width="140" height="200" />
</td>
<td>
<img src="selo.jpg" name="Selo" data-align="bottom" data-hspace="1" data-vspace="1" data-border="0" width="200" height="200" />
</td>
</tr>
</table>
</center>
<br>

# 1. Simulador SimuS 

## 1.1 Apresentação

O **SimuS** é um simulador desenvolvido para o processador didático **Sapiens**, detalhado no livro **[Arquitetura e Organização de Computadores - Uma Introdução](https://www.grupogen.com.br/livro-arquitetura-e-organizacao-de-computadores-uma-introducao-gabriel-pereira-da-silva-e-jose-antonio-dos-santos-borges-editora-ltc-9788521638650)** (Clique para acessar) da editora LTC (2024). Este livro é fruto da vasta experiência dos autores ao longo de anos ministrando cursos de graduação em áreas tecnológicas. Sua missão é apresentar, de maneira acessível, o funcionamento dos computadores a alunos de disciplinas de Organização ou Arquitetura de Computadores, abrangendo cursos como Bacharelado em Ciência da Computação, Engenharia de Computação, Bacharelado em Sistemas de Informação, Licenciatura em Computação, Cursos Superiores de Tecnologia e, mais recentemente, Ciência de Dados. Em 2025, o livro foi indicado como um dos cinco finalistas para o prêmio [Jabuti Acadêmico](https://www.premiojabuti.com.br/academico/semifinalistas-academico).


O uso de exemplos de programas em linguagem de montagem é enfatizado como crucial para a compreensão, e para isso, é disponibilizado um simulador didático gratuito no repositório [Simulador Simus](https://github.com/Simulador-Simus/SimuS), contendo código-fonte, executáveis para diversos sistemas operacionais e um manual detalhado. Além disso, todos os exemplos em linguagem de montagem utilizados no livro e respostas para os exercícios propostos no Capítulo de Linguagem de Montagem estão disponíveis no mesmo repositório.

## 1.2 Características

<details markdown="1">
  
  <summary>Clique aqui para ver mais detalhes</summary>

No simulador SimuS mantivemos a interface básica do seu predecessor, o simulador Neanderwin, mas com o acréscimo de algumas funcionalidades. Desde o início do projeto nosso objetivo era facilitar ao máximo as atividades didáticas do professor e o apoio mais completo possível para as dificuldades comuns do aluno. Para isso foi disponibilizado um ambiente integrado para desenvolvimento, com versões para os sistemas operacionais Windows e Linux, com os seguintes módulos: 
- **Editor de textos** integrado, que possibilita a abertura, edição e  salvamento  de  arquivos em linguagem de montagem.
- **Montador (assembler)** também integrado, gerando o código  objeto final em  linguagem  de   montagem. Possui compatibilidade com programas escritos para os processadores Neander ou Neander-X.
- **Simulador** da arquitetura, com possibilidade, além da visualização, de modificação dos  elementos   arquiteturais do processador, tais como registrador de instrução, apontador de instrução, apontador de pilha, acumulador, flags N, Z e C; além da execução passo-a-passo ou direta.
- **Módulo de depuração**, definindo pontos de parada e variáveis em  memória para serem monitoradas,  em caso de mudança de valor a execução é interrompida.
- **Visualização** e modificação da memória simulada, no formato hexadecimal os endereços e também para seu conteúdo, agora expandida para 64 Kbytes.
- **Ferramenta de apoio** ao aprendizado de instruções, com  ajuda integrada ao editor de textos,  para  a geração de  código em  linguagem  de montagem  do processador Sapiens.
- **Utilitário** para conversão de bases binária, decimal e hexadecimal.
- **Simulador de dispositivos de E/S**,  que inclui os tradicionais painel com 8 chaves e visor hexadecimal, além de um teclado de 12 teclas e um “banner” de 16 linhas. Estes  dispositivos  são acessados no espaço de endereçamento de E/S convencional com as instruções IN e OUT.
- **Dispositivos especiais** como uma  console  virtual, acessada  pelo  mecanismo de TRAP descrito em detalhes na documentação. Com esse mecanismo   outros   módulos   mais complexos  possam   ser  facilmente   instalados,  sem necessidade  de   expor   esta   complexidade   para   osusuários.
- **Gerador/carregador de imagem** da memória simulada, podendo ser salva em formato hexadecimal. Note que neste caso a compatibilidade entre o Simus e o Neanderwin não é mantida, ou seja, a imagem salvaem um simulador não pode ser carregada em outro.

O processador Sapiens tem um modelo de arquitetura cujo diagrama em blocos pode ser visalizado a seguir:

<img src="sapiens.png" name="SimuS" data-align="bottom" data-hspace="1" data-vspace="1" data-border="0" width="500" height="350" />

Ao longo do tempo diversos acréscimos foram feitos ao simulador SimuS, entre os quais destacamos:
- **Arduino**: a possibilidade de controlar atuadores e sensores conectados aos pinos de um Arduino, que por sua vez está ligado ao hospedeiro via interface USB, com uso do protocolo Firmata. 
- **Raspberyy Pi**: o simulador pode ser compilado e executado no Raspberry Pi, controlando sensores e atuadores que estejam conectados à sua interface GPIO. 
- **Python**: uma versão do simulador para uma extensão do processador Sapiens com um acumulador de 16 bits foi desenvolvida na linguagem python.

</details>

## 1.3 Download e Manuais
  
### Simulador Executável
- [Versão executável do simulador SimuS](https://github.com/Simulador-Simus/SimuS)
- [Descrição do SimuS e do processador Sapiens](docs/SimuS.pdf)

### Simulador Web

A versão 2.0 acrescenta o registrador IDX de 16 bits e o endereçamento indexado à arquitetura Sapiens. No modo 11, o operando tem dois bytes little-endian e a instrução ocupa três bytes: `endereço = (IDX + operando16) mod 65536`. O operando pode ser uma base fixa, como em `LDA %VETOR`, com IDX como índice em bytes. Abra e monte normalmente seus fontes Assembly na versão atualizada.

- [SimuS Web (v 2.0)](apps/simus-web-v2.0.html)
- [Manual de utilização do SimuS Web 2.0 (PT)](docs/manual_simus_v2.0.html) · [Markdown](docs/manual_simus_v2.0.md)
- [Arquitetura Sapiens 2.0: instruções, codificação e IDX](docs/manual_sapiens_v2.0.html) · [Markdown](docs/manual_sapiens_v2.0.md)

- [Diagrama do processador Sapiens 2.0 com IDX](docs/diagramas_sapiens/sapiens_v2.0_com_idx_corrigido.svg)

Versões anteriores e seus manuais:
- [SimuS Web (v 1.0)](./simus-web-v1.0.html)
- [SimuS Web (v 1.2)](apps/simus-web-v1.2.html)
- [Manual de usuário do SimuS Web (PT)](docs/manual_simus.md)
- [Manual de usuario de SimuS Web (ES)](docs/manual_simus_es.md)
- [SimuS Web User's Manual (EN)](docs/manual_simus_en.md)
- [Repositório com fontes e programas de exemplo em linguagem de montagem](https://github.com/Simulador-SimuS/simus-web)
- **[Colabore respondendo ao questionário de avaliação do SimuS Web](https://forms.gle/PUVQ8RV5vdRxCXQcA)**

### Repositório
Repositório com exemplos em linguagem de montagem do Sapiens:
- [Código dos exemplos utilizados](https://github.com/Simulador-SimuS/SimuS/tree/master/Exemplos)

# 2. Ferramentas
- [Conversor binário, hexadecimal e de inteiros com sinal](./tools/conversor_binhex.html)
- [Simulador de Cache](./tools/simulador_cache_localidade.html)
- [Manual do Simulador de Cache](./tools/manual_simulador_cache.md)
- [Simulador de Escalonamento de Páginas de Memória Virtual](./tools/simulador_paginas.html)
- [Simulador de Sistemas de Arquivos FAT16](./tools/simulador_fat16.html)
- [Configurador RAID](./tools/raid_configurator.html)
- [Latência de acesso aos longo do tempo](./tools/latencia_interativa.html)

# 3. Slides de apoio
Slides de apoio para o conteúdo do livro **Arquitetura e Organização de Computadores**:

  - [Slides do Capítulo 1](./docs/Capítulo 1.pdf)
  - [Slides do Capítulo 2](./docs/Capítulo 2.pdf)
  - [Slides do Capítulo 3](./docs/Capítulo 3.pdf)
  - [Slides do Capítulo 4](./docs/Capítulo 4.pdf)
  - [Slides do Capítulo 5](./docs/Capítulo 5.pdf)
  - [Slides do Capítulo 6](./docs/Capítulo 6.pdf)
  - [Slides do Capítulo 7](./docs/Capítulo 7.pdf)
  - [Slides do Capítulo 8](./docs/Capítulo 8.pdf)
    
# 4. Exercícios resolvidos
Exercícios resolvidos do livro **Arquitetura e Organização de Computadores**:

  - [Exercícios do Capítulo 1](./docs/Exercicios01.pdf)
  - [Exercícios do Capítulo 2](./docs/Exercicios02.pdf)
  - [Exercícios do Capítulo 3](./docs/Exercicios03.pdf)
  - [Exercícios do Capítulo 4](./docs/Exercicios04.pdf)
  - [Exercícios do Capítulo 5](./docs/Exercicios05.pdf)
  - [Exercícios do Capítulo 6](./docs/Exercicios06.pdf)
  - [Exercícios do Capítulo 7](./docs/Exercicios07.pdf)
  - [Exercícios do Capítulo 8](./docs/Exercicios08.pdf)

# 5. Histórico
- [Histórico do livro Arquitetura e Organização de Computadores ](docs/historia.md)

      
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-5XWJPK4F3P"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-5XWJPK4F3P');
</script>

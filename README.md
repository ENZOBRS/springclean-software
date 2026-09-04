# SpringClean

Otimizador de sistema para Windows, focado em quem joga no PC.

Limpa arquivos temporários acumulados, troca planos de energia e mostra em tempo real o que está consumindo CPU, RAM e GPU no seu computador.

## Funcionalidades

**Limpeza de Disco** — remove arquivos temporários e de prefetch acumulados. Tem opção de criar um ponto de restauração do Windows antes de limpar.

**Limpeza Profunda** — limpa cache de DNS, lixo do Windows Update e cache de navegadores (Chrome, Edge, Brave, Opera GX).

**Planos de Energia** — troca entre Economia, Equilibrado e Desempenho Máximo sem precisar entrar nas configurações do Windows.

**Modo Jogo** — monitor de sistema: uso de CPU, memória, GPU e quais processos estão consumindo mais recursos no momento.

**Feedback** — manda sugestão ou reporta problema direto pelo app.

**Iniciar com o Windows** — opção de abrir o app automaticamente ao ligar o PC.

## Visual

Tema escuro, fundo preto com detalhes em verde.

## Como usar

1. Baixe o `springclean.jar`.
2. Instale o Java 21 (https://adoptium.net/), se ainda não tiver.
3. Dê dois cliques no arquivo, ou rode `java -jar springclean.jar` pelo terminal.

Ainda não tem instalador que dispense o Java — está nos planos.

## Status

Primeira versão, ainda em teste. Vou continuar ajustando funcionalidades e a interface.

## Feito com

Java 21, Spring Boot, JavaFX, AtlantaFX, OSHI.

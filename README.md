# SpringClean

Otimizador de sistema para Windows, focado em quem joga no PC.

Limpa arquivos temporários acumulados, troca planos de energia e mostra em tempo real o que está consumindo CPU, RAM e GPU no seu computador.

## Funcionalidades

**Limpeza de Disco** — remove arquivos temporários e de prefetch acumulados. Tem opção de criar um ponto de restauração do Windows antes de limpar.

<img width="1363" height="835" alt="Captura de tela 2026-09-04 165528" src="https://github.com/user-attachments/assets/85f6e1a1-414d-4fc7-b741-d25d815e1e61" />


**Limpeza Profunda** — limpa cache de DNS, lixo do Windows Update e cache de navegadores (Chrome, Edge, Brave, Opera GX).

<img width="1357" height="837" alt="Captura de tela 2026-09-04 165545" src="https://github.com/user-attachments/assets/f281241b-8ac2-4cd8-b8e4-1df9733d00d8" />


**Planos de Energia** — troca entre Economia, Equilibrado e Desempenho Máximo sem precisar entrar nas configurações do Windows.

<img width="1360" height="837" alt="Captura de tela 2026-09-04 165552" src="https://github.com/user-attachments/assets/4098bdd4-9b91-4816-bf77-f2341376c7a6" />


**Modo Jogo** — monitor de sistema: uso de CPU, memória, GPU e quais processos estão consumindo mais recursos no momento.

<img width="1361" height="837" alt="Captura de tela 2026-09-04 165612" src="https://github.com/user-attachments/assets/f59758ff-87f6-46cd-b925-7b19ef4fc53a" />


**Feedback** — manda sugestão ou reporta problema direto pelo app.

**Iniciar com o Windows** — opção de abrir o app automaticamente ao ligar o PC.

## Visual

Tema escuro, fundo preto com detalhes em verde.

## Como usar

-Tutorial no Discord https://discord.gg/pMw9fQnVu
1. Baixe o `springclean.jar`.
2. Instale o Java 21 (https://adoptium.net/), se ainda não tiver.
3. Dê dois cliques no arquivo, ou rode `java -jar springclean.jar` pelo terminal.

Ainda não tem instalador que dispense o Java — está nos planos.

## Status

Primeira versão, ainda em teste. Vou continuar ajustando funcionalidades e a interface.

## Feito com

Java 21, Spring Boot, JavaFX, AtlantaFX, OSHI.

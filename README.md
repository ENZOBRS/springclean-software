# SpringClean

Otimizador de sistema para Windows, feito para quem joga no PC: limpa o lixo que se acumula, troca o plano de energia e prepara o computador para jogar.

## Baixar

1. Baixe o instalador mais recente em **[Releases](https://github.com/ENZOBRS/springclean-software/releases/latest)** (`SpringClean-<versão>.exe`).
2. Dê dois cliques. Não precisa instalar o Java: ele já vem dentro do instalador.
3. O Windows vai pedir permissão de administrador. O SpringClean precisa dela para limpar pastas do sistema e trocar o plano de energia.

> **Aviso do Windows:** o instalador ainda não é assinado digitalmente, então o SmartScreen pode mostrar "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**. Para conferir o arquivo, o SHA-256 da versão mais recente está em [`latest.txt`](latest.txt), e cada release mostra o código do arquivo.

Se você já tem a versão 2.0.19 ou mais nova, o próprio app avisa quando há versão nova: **Configurações > Atualização**.

## O que faz

- **Visão geral:** mostra todos os seus discos, quanto dá para liberar, o uso de processador, memória e placa de vídeo e o plano de energia atual.
- **Limpeza:** apaga arquivos temporários, cache de navegadores (Chrome, Edge, Brave, Opera GX) e restos do Windows Update. Só mexe em arquivos com mais de 24 horas, não segue atalhos de pasta e pula o que estiver em uso. A Lixeira vem desmarcada.
- **Planos de energia:** alterna entre Economia, Equilibrado e Desempenho Máximo sem entrar nas configurações do Windows.
- **Modo Jogo:** avisa quando detecta um jogo aberto, troca para o plano de Desempenho Máximo e fecha os programas que você marcar (por exemplo, Spotify). Ao desativar, tudo volta como estava.
- **Configurações:** iniciar com o Windows (como administrador, escondido), segundo plano com ícone perto do relógio, botão de atualização e formulário de feedback.

## Segurança e privacidade

- O app não envia dados seus. O botão de feedback só abre um formulário no navegador.
- A atualização lê dois arquivos públicos deste repositório (`latest.txt` e o instalador da release) e só abre o instalador se o SHA-256 conferir. Não usa chave nem senha.
- A limpeza só age em pastas permitidas e nunca apaga arquivos pessoais fora delas.

## Feedback e ajuda

- Formulário de feedback: **Configurações > Abrir formulário**, dentro do app.
- Tutorial no Discord: https://discord.gg/pMw9fQnVu

## Status

Em desenvolvimento ativo (versão 2.x). Se algo travar ou faltar, conte pelo formulário.

## Versão antiga (v1)

A v1 era um `.jar` que exigia o Java 21 e abria sem permissão de administrador. Está na release `v1.0.0` só para referência; use a versão 2.

## Feito com

Java 21, Spring Boot, JavaFX, AtlantaFX, OSHI, JNA.

# SpringClean

Otimizador de sistema para Windows, feito para quem joga no PC: limpa o lixo que se acumula, troca o plano de energia, mostra o FPS durante o jogo e mede como o PC se saiu.

<img src="imagens/visao-geral.png" alt="Tela Visão geral do SpringClean, com o espaço livre do disco e o que dá para liberar" width="800">

## Como instalar

Não precisa instalar o Java: ele já vem dentro do instalador.

### 1. Baixe o instalador

Abra a página da **[versão mais recente](https://github.com/ENZOBRS/springclean-software/releases/latest)** e clique no arquivo que termina em **`.exe`**. Os arquivos "Source code" não são o instalador.

<img src="imagens/instalar-1-baixar.png" alt="Página da versão no GitHub, com o arquivo SpringClean .exe destacado" width="800">

Se o navegador avisar que o arquivo não é baixado com frequência, escolha **Manter**.

### 2. Abra o arquivo

Dê dois cliques no arquivo baixado. O Windows pode mostrar o aviso abaixo, porque o instalador ainda não é assinado digitalmente. Clique em **Mais informações** e depois em **Executar assim mesmo**.

<img src="imagens/instalar-2-aviso.png" alt="Ilustração do aviso do Windows: clique em Mais informações e depois em Executar assim mesmo" width="800">

Só faça isso com o arquivo baixado desta página. Para conferir, compare o SHA-256 dele com o que está em [`latest.txt`](latest.txt).

### 3. Permita a instalação

Quando o Windows pedir permissão, clique em **Sim**. O SpringClean precisa dela para limpar pastas do sistema e trocar o plano de energia.

<img src="imagens/instalar-3-permissao.png" alt="Ilustração do pedido de permissão do Windows, com o botão Sim destacado" width="800">

### 4. Abra o SpringClean

Quando a instalação termina, o **SpringClean** abre sozinho. Depois, use o atalho da Área de Trabalho ou do menu Iniciar. No canto de baixo do menu deve aparecer **Administrador ativo**.

Os avisos dos passos 2 e 3 são ilustrações e podem mudar um pouco no seu Windows.

### Como atualizar

Se você já tem a versão 2.0.19 ou mais nova, abra **Configurações** e clique em **Procurar atualização**. O app baixa, confere e abre o instalador para você.

A partir da 2.0.35, o app avisa na Visão geral quando sai uma versão nova. Se a janela estiver fechada e ele estiver perto do relógio, aparece uma notificação. Nada é baixado sem você clicar.

## O que faz

### Limpeza

Apaga arquivos temporários, cache dos navegadores (Chrome, Edge, Brave, Opera e Opera GX) e restos do Windows Update. Só mexe em arquivos com mais de 24 horas e pula o que estiver em uso. A Lixeira vem desmarcada; se você marcar, ela é esvaziada inteira, sem volta. Senhas, histórico e favoritos não são tocados.

<img src="imagens/limpeza.png" alt="Tela Limpeza, com as categorias e o tamanho de cada uma" width="800">

### Modo Jogo

Avisa quando detecta um jogo aberto. Ao ativar, usa o plano de desempenho máximo e fecha só os programas que você marcar. Ao desativar, o plano de energia anterior volta; os programas fechados não reabrem sozinhos.

<img src="imagens/modo-jogo.png" alt="Tela Modo Jogo, com o uso do PC e os programas em segundo plano" width="800">

### Desempenho: FPS por cima do jogo

Mostra FPS, uso, temperatura e clock em um painel pequeno por cima do jogo. São três modos: FPS em destaque, Tabela e Só o essencial.

<img src="imagens/painel-no-jogo.png" alt="Os três modos do painel: FPS em destaque, Tabela e Só o essencial" width="800">

**Como usar**

1. Abra **Desempenho** e ligue **Mostrar por cima do jogo**.
2. Escolha o modo, o tamanho e a posição. Quem tem dois monitores também escolhe a tela.
3. Abra o jogo em **janela sem borda** (Borderless). Em tela cheia exclusiva o jogo cobre o painel.

<img src="imagens/desempenho.png" alt="Tela Desempenho, com as opções do painel e o uso do PC" width="800">

### Driver da temperatura do processador (opcional)

Para ler a temperatura do processador, o app precisa do **PawnIO**, um driver gratuito feito por outra pessoa. Ele não vem junto com o SpringClean.

**Você não precisa dele** para ver FPS, uso e clock, nem para limpar o PC ou gravar um jogo. A temperatura das placas NVIDIA também aparece sem ele. Sem o driver, só falta a temperatura do processador.

**Como instalar**

1. Abra o SpringClean e confira se embaixo do menu aparece **Administrador ativo**.
2. Vá em **Desempenho** e procure **Temperatura do processador**.
3. Clique em **Ativar** e depois em **Baixar e instalar**. São cerca de 3 MB.
4. Espere. Quando der certo, aparece **Ativada** com a temperatura ao lado. Se o app pedir, reinicie o PC.

Se já aparecer **Remover driver**, o PawnIO já está no seu PC, talvez por causa de outro programa. Não precisa instalar de novo.

**Como remover**

No mesmo lugar, clique em **Remover driver** e confirme. Outros programas que usam o PawnIO também perdem a leitura. Se quiser tirar tudo, remova o driver antes de desinstalar o SpringClean: ele é um programa separado.

**Antes de instalar, saiba que:**

- Um driver roda com acesso profundo ao Windows. Instale só se quiser ver essa temperatura.
- Alguns jogos com anti-cheat podem não abrir com ele. Se isso acontecer, remova o driver, reinicie o PC e tente de novo. Não testamos com todos os anti-cheats.
- O app baixa a versão 2.2.0 da [página do autor no GitHub](https://github.com/namazso/PawnIO.Setup/releases) e só instala se o SHA-256 do arquivo conferir.
- A leitura foi testada em um Ryzen 7 5700X3D. Em Intel ainda não foi testada.

### Diagnóstico: como foi o jogo

Grava os números enquanto você joga e mostra FPS médio, 1% low, uso, temperaturas e um gráfico do FPS. Nada é gravado sem você pedir.

**Como usar**

1. Abra **Diagnóstico** e clique em **Gravar jogo**.
2. Jogue o tempo que quiser, no mínimo 1 minuto. Se você sair do jogo, a gravação pausa e continua quando você voltar.
3. Clique em **Parar e salvar**, ou feche o jogo.
4. Clique em **Copiar para o especialista** e cole na conversa com quem vai analisar o seu PC. O texto leva as peças, as configurações e as medidas do jogo, e a tela mostra tudo o que foi copiado.

<img src="imagens/diagnostico.png" alt="Tela Diagnóstico com o resultado de um jogo: FPS médio, 1% low, uso, temperaturas e gráfico" width="800">

**O que significam os números**

- **FPS médio:** quantas imagens por segundo o jogo mostrou, em média.
- **1% low:** o FPS nos piores momentos. Se for muito menor que a média, o jogo deu travadas.
- **Frametime:** o tempo de cada imagem, em milésimos de segundo. Quanto menor, mais fluido.

O app só mede: ele não sabe a causa de uma queda. Menus e lobby também entram na conta.

### Energia

Alterna entre Economia, Equilibrado e Desempenho máximo sem entrar nas configurações do Windows.

<img src="imagens/energia.png" alt="Tela Energia, com o plano Equilibrado ativo" width="800">

### Configurações

Iniciar com o Windows, continuar rodando perto do relógio, procurar atualização e enviar feedback.

<img src="imagens/configuracoes.png" alt="Tela Configurações" width="800">

As fotos usam números de exemplo.

## Antes e depois: v1 e v2

### O design

| v1 | v2 |
|---|---|
| <img src="imagens/v1-inicio.png" alt="Tela inicial na v1" width="420"> | <img src="imagens/visao-geral.png" alt="Tela inicial na v2" width="420"> |
| <img src="imagens/v1-limpeza.png" alt="Limpeza na v1" width="420"> | <img src="imagens/limpeza.png" alt="Limpeza na v2" width="420"> |
| <img src="imagens/v1-modo-jogo.png" alt="Modo Jogo na v1" width="420"> | <img src="imagens/modo-jogo.png" alt="Modo Jogo na v2" width="420"> |
| <img src="imagens/v1-energia.png" alt="Energia na v1" width="420"> | <img src="imagens/energia.png" alt="Energia na v2" width="420"> |

### O que mudou

| | v1 | v2 |
|---|---|---|
| **Instalação** | Arquivo `.jar`, precisava instalar o Java | Instalador `.exe` com o Java incluído |
| **Administrador** | Abria sem permissão de administrador | Abre como administrador pelo atalho, sem perguntar toda vez |
| **Espaço para liberar** | Mostrava "1.2 GB" fixo ao abrir | Mede de verdade, por categoria e por disco |
| **Lixeira** | Não limpava | Limpa, se você marcar |
| **Modo Jogo** | Só mostrava o uso do PC | Também avisa quando um jogo abre, fecha o que você marcar e troca o plano de energia |
| **FPS no jogo** | Não tinha | Painel por cima do jogo e gravação com relatório |
| **Histórico** | Não tinha | Mostra as limpezas já feitas |
| **Segundo plano** | Não tinha | Continua perto do relógio ao fechar a janela |
| **Atualização** | Baixar de novo na mão | Botão dentro do app |

A v2 não tem duas opções da v1: limpar o cache de DNS e criar ponto de restauração.

### O peso do app

A versão 2.0.24 lê o uso do PC direto do Windows, sem abrir outros programas, e parou de redesenhar a tela sem necessidade.

| Com a tela Visão geral aberta | 2.0.23 | 2.0.24 |
|---|---|---|
| **Processador** (parte do PC inteiro) | cerca de 8% | cerca de 0,4% |
| **Memória em uso** | cerca de 700 MB | cerca de 290 MB |
| **Programas abertos por trás em 30 s** | 16 | 0 |

Média de duas medições de 30 segundos em um PC com Ryzen 7 5700X3D (16 threads) e 16 GB de memória. No seu PC os números mudam.

## Segurança e privacidade

- O app não envia dados seus. O botão de feedback só abre um formulário no navegador.
- **Copiar para o especialista** só copia o texto. Quem decide para onde mandar é você.
- O FPS vem do Windows, pelo PresentMon, da Intel. O painel é uma janela comum e não entra no processo do jogo. Mesmo assim, não testamos com todos os anti-cheats.
- O app confere sozinho se há versão nova: ao abrir e a cada 6 horas (se falhar, tenta de novo em 10 minutos). Ele só lê o `latest.txt` e não envia dados seus.
- A atualização lê dois arquivos públicos deste repositório (`latest.txt` e o instalador da release) e só abre o instalador se o SHA-256 conferir. Não usa chave nem senha.
- A limpeza só age em pastas permitidas e nunca apaga arquivos pessoais fora delas.

## Feedback 

- Formulário de feedback: **Configurações > Abrir formulário**, dentro do app.


## Status

Em desenvolvimento ativo (versão 2.x). Testado em Windows 11 com processador Ryzen e placa NVIDIA. Em outras placas, alguns dados podem não aparecer. Se algo travar ou faltar, conte pelo formulário.

## Versão antiga (v1)

A v1 era um `.jar` que exigia o Java 21 e abria sem permissão de administrador. Está na release `v1.0.0` só para referência; use a versão 2.

## Feito com

Java 21, Spring Boot, JavaFX, AtlantaFX, OSHI, JNA e PresentMon. PawnIO é opcional.

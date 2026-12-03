<p align="center">
  <img src="docs/icone.png" width="96" alt="Ícone do Bora Correr">
</p>

<h1 align="center">Bora Correr</h1>

<p align="center">
  <b>Um clique e você está no grid.</b><br>
  Abre todos os programas da sua corrida de uma vez, na ordem certa, no Windows.
</p>

<p align="center">
  <a href="https://github.com/alexandrecostamkt/bora-correr-app/releases/latest"><img src="https://img.shields.io/github/v/release/alexandrecostamkt/bora-correr-app?label=vers%C3%A3o&color=E10600" alt="Versão"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1014" alt="Windows 10 e 11">
  <a href="https://github.com/alexandrecostamkt/bora-correr-app/releases/latest/download/BoraCorrer.exe"><img src="https://img.shields.io/badge/baixar-BoraCorrer.exe-E10600" alt="Baixar"></a>
</p>

<p align="center">
  <img src="docs/tela-principal.png" width="860" alt="Tela principal do Bora Correr com o perfil iRacing aberto">
</p>

---

## O problema que ele resolve

Antes de toda corrida o ritual é o mesmo: abrir o iRacing, o Garage 61, o Crew Chief, o SimHub, o Discord da equipe, o overlay, o app do volante… São cinco, seis programas, um de cada vez. Quando falta algum, você só percebe na volta de apresentação: o spotter não fala, a telemetria não gravou, o rádio da equipe ficou mudo.

O Bora Correr guarda essa lista para você. Na hora de correr é um clique só, e tudo abre sozinho, na ordem que você definiu.

## O que você ganha

- **Mais tempo de pista.** A preparação que levava minutos acontece enquanto você ajusta o cinto.
- **Nada esquecido.** Telemetria, spotter, overlays e comunicação abrem sempre, em toda corrida.
- **Menos estresse na largada.** Nada de caçar ícone na área de trabalho com o briefing começando.
- **O mesmo ritual toda vez.** A mesma ordem e os mesmos tempos, do treino ao campeonato.
- **Pronto quando o PC liga.** Se quiser, o computador já liga com tudo aberto.

## Funcionalidades

### 🔍 Acha os programas instalados no seu PC
Clique em **Buscar programas instalados**. O Bora Correr lista o que está no Menu Iniciar e na Área de Trabalho, e você só marca o que usa. Nada é adicionado sem você escolher. Não achou algum? Use **Procurar .exe…** ou arraste o programa (ou o atalho) para dentro da janela.

<p align="center"><img src="docs/buscar-programas.png" width="760" alt="Busca de programas instalados"></p>

### 🏁 Perfis para cada tipo de corrida
Crie quantos perfis quiser, cada um com a sua lista: **iRacing**, **Liga / Campeonato**, **Treino**, **ACC**, **Stream**… Dá para criar, renomear, duplicar e excluir.

### ⏱️ Ordem e tempo de espera
Os programas abrem de cima para baixo. Mude a ordem arrastando ou com ▲ ▼, e defina quantos segundos esperar antes de abrir o próximo. Exemplo: abrir o SimHub e esperar 5 s antes do simulador, para ele já estar lendo a telemetria quando o carro entrar na pista.

### 🛡️ Abrir como administrador
Marque **Admin** nos programas que precisam disso (alguns apps de volante e de telemetria). O Windows pede a confirmação normalmente.

### ✅ Sabe o que já está aberto
Se o Discord já estava aberto, ele aparece como **Já estava aberto** e não abre uma segunda cópia. Cada programa mostra o andamento: na fila, abrindo, aberto, próximo em 3 s.

### ⏹️ Fechar tudo no fim da corrida
Um botão fecha todos os programas do perfil de uma vez, do jeito certo, como se você clicasse no X de cada um. Se algum travar, o Bora Correr oferece **forçar o fechamento**. Se houver navegador na lista, ele avisa antes, porque fechar o navegador fecha todas as janelas dele.

### 🖥️ Liga o PC e já está pronto
Marque **Iniciar com o Windows** e escolha **e já abrir direto o perfil…**. Quando o computador liga, o perfil abre sozinho numa janelinha que mostra o progresso e some quando termina.

### 🖱️ Atalho na Área de Trabalho
**Criar atalho deste perfil na Área de Trabalho** gera um ícone que abre aquele perfil direto, sem passar pela tela principal. Tenha um atalho para a Liga e outro para o Treino, por exemplo.

### 🎨 Com a cara da sua equipe
Em **Personalizar cores e logo** você coloca a logo da equipe, troca o nome que aparece no topo, escolhe a cor de destaque (ou usa a cor da própria logo) e o fundo. Tem **modo escuro e modo claro**, e as letras se ajustam sozinhas para ficar sempre legíveis.

<p align="center">
  <img src="docs/personalizar.png" width="49%" alt="Tela de personalização">
  <img src="docs/modo-claro.png" width="49%" alt="Bora Correr no modo claro">
</p>

### ⬆️ Atualização automática
Quando sai uma versão nova, o Bora Correr avisa ao abrir e pergunta se você quer atualizar. Com um clique ele baixa, confere se o arquivo veio inteiro, troca e reabre já atualizado. Ele nunca atualiza sem perguntar e nunca durante a abertura dos programas. Em **⚙ Configurações** você vê a versão instalada e pode procurar atualizações a qualquer hora.

## Instalação

1. Baixe o **[BoraCorrer.exe](https://github.com/alexandrecostamkt/bora-correr-app/releases/latest/download/BoraCorrer.exe)** da versão mais nova (ou veja todas em [Releases](https://github.com/alexandrecostamkt/bora-correr-app/releases)).
2. Crie a pasta `C:\BoraCorrer\` e coloque o arquivo lá. Evite deixar em Downloads: assim a atualização automática sempre consegue trocar o arquivo.
3. Dê dois cliques para abrir.
4. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o app não tem assinatura digital paga, não porque tenha algum problema.

Não precisa instalar mais nada: o `.exe` já vem com tudo, inclusive o .NET.

## Primeiro uso em 5 passos

1. Clique em **Buscar programas instalados** e marque os que você usa para correr.
2. Arrume a ordem e o tempo de espera de cada um.
3. Marque **Admin** só nos que precisam.
4. Clique em **▶ BORA CORRER!** e veja tudo abrir.
5. Se quiser, marque **Iniciar com o Windows** ou crie o atalho do perfil na Área de Trabalho.

## Ideias de perfis

| Perfil | Programas | Dica |
|---|---|---|
| **iRacing (corrida oficial)** | Discord → Crew Chief → Garage 61 → SimHub → iRacing | Discord primeiro, para já entrar no canal da equipe. |
| **Liga / Campeonato** | Discord → Crew Chief → overlay → OBS → simulador | Deixe uns segundos de espera antes do OBS, para os overlays já estarem abertos. |
| **Treino** | Garage 61 → simulador | Leve e rápido, só o necessário para treinar e comparar voltas. |
| **Stream** | OBS → app de chat → overlays → simulador | Crie um atalho na Área de Trabalho só para ele. |

## Perguntas frequentes

**Ele abre algum programa sozinho na primeira vez?**
Não. O app começa vazio e só abre o que você escolher.

**Funciona sem internet?**
Sim. A internet só é usada para ver se tem versão nova.

**Ele coleta algum dado meu?**
Não. Nada sai do seu PC. A única conexão é a consulta às versões aqui no GitHub.

**Onde ficam as minhas configurações?**
Em `%APPDATA%\BoraCorrer`, fora do `.exe`. Por isso os seus perfis, cores e logo continuam iguais depois de atualizar.

**O antivírus reclamou. E agora?**
Programas novos e sem assinatura digital às vezes são barrados por precaução. Baixe sempre daqui, das [Releases](https://github.com/alexandrecostamkt/bora-correr-app/releases), e, se precisar, adicione `C:\BoraCorrer\` como exceção no antivírus.

**Um programa não abriu. O que eu faço?**
Veja a mensagem ao lado dele na lista. Se ele precisa de administrador, marque **Admin**. Se mudou de lugar depois de uma atualização, remova-o da lista e adicione de novo pela busca.

**Como desinstalar?**
Desmarque **Iniciar com o Windows**, apague o `BoraCorrer.exe`, os atalhos que criou e a pasta `%APPDATA%\BoraCorrer`. Pronto, não sobra nada.

## Requisitos

- Windows 10 ou 11 (64 bits)
- Cerca de 70 MB de espaço

## Contato

Desenvolvido por **[@alexandrecostamkt](https://wa.me/5581988829809?text=Ol%C3%A1%20tudo%20bem%3F%20Quero%20saber%20mais%20sobre%20o%20Bora%20Correr.)**. Clique para falar comigo no WhatsApp: dúvidas, sugestões e problemas são bem-vindos. O mesmo link fica no pé da tela do app.

## Novidades

| Versão | O que mudou |
|---|---|
| **1.2.2** | As atualizações agora vêm do repositório `bora-correr-app`. |
| **1.2.1** | O contato pelo WhatsApp já abre com uma mensagem pronta. |
| **1.2.0** | Crédito do desenvolvedor com link para o WhatsApp, modo escuro e claro, letras brancas em qualquer fundo escuro e dicas no tema do app. |
| **1.1.0** | Atualização automática e a tela de Configurações. |
| **1.0** | Primeira versão: busca de programas, perfis, ordem e espera, Fechar tudo, início com o Windows, atalho e personalização. |

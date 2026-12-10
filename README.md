<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="Logotipo do Kairos em letras laranja, mostarda, turquesa e marrom sobre fundo creme. À esquerda, duas cápsulas do tempo fechadas; à direita, uma cápsula laranja aberta com a tampa ao lado. Embaixo, quatro listras nas cores do app.">
</p>

<p align="center">
  <b>Um app para guardar as melhores memórias da semana e reencontrá-las no futuro.</b><br>
  <sub>App iOS · SwiftUI · SwiftData · MusicKit · App Intents · Apple Developer Academy, 2025</sub>
</p>

<p align="center">
  <a href="https://apps.apple.com/br/app/kairos-memories-worth-keepin/id6752028028?l=en-GB"><img src=".github/assets/badge-app-store-ptbr.svg" width="162" alt="Baixar na App Store"></a>
</p>

<p align="center">
  <a href="#sobre">o app</a> ·
  <a href="#telas">as telas</a> ·
  <a href="#meu-papel">o meu papel</a> ·
  <a href="#arquitetura">a arquitetura</a> ·
  <a href="#contato">contato</a>
</p>

<a id="sobre"></a>
<img src=".github/assets/div-01.svg" width="100%" alt="Divisor da seção 01">

## Sobre

A semana passa rápido, e o que ela teve de bom vai junto: a foto do almoço com os amigos, a música que tocou sem parar.

O **Kairos**[^1] guarda essas memórias. Você junta as fotos e as músicas da semana, monta uma colagem com elas e, se quiser, fecha tudo numa **cápsula do tempo** que só abre na data que você escolher.

O Kairos está disponível na **App Store**.

<a id="telas"></a>
<img src=".github/assets/div-02.svg" width="100%" alt="Divisor da seção 02">

## As telas

<img align="right" width="210" src=".github/assets/frame-memorias.svg" alt="Tela Memories do Kairos, com moldura laranja: convite para criar uma cápsula, a semana de 22 a 28 de março com duas fotos e o botão Create Collage">

### Memórias da semana

Cada semana tem o seu espaço. Entram fotos da galeria e músicas buscadas no catálogo do **Apple Music**, com a capa de cada faixa ou álbum.

**Pela Siri:** com uma música tocando, diga *"Add current song to Kairos"*. Ela vira memória sem você abrir o app.

### Colagem

Uma vez por semana, as memórias viram uma colagem. Fotos, capas de músicas e **99 stickers** são arrastados livremente pela tela, e a colagem pronta é salva como memória.

<br clear="right">

<img align="left" width="210" src=".github/assets/frame-historico.svg" alt="Tela History do Kairos, com moldura mostarda: seletores de mês e ano, filtro All e a semana de 22 a 28 de março">

### Histórico

Todas as semanas ficam guardadas, organizadas por **mês e ano**. O filtro **All** mostra tudo de uma vez.

Cada semana abre os detalhes das memórias, com a opção de compartilhar a foto ou a música.

<br clear="left">

<img align="right" width="210" src=".github/assets/frame-capsula.svg" alt="Tela Time Capsule do Kairos, com moldura turquesa: abas Closed e Open e uma cápsula mostarda da semana de 22 a 28 de março, com o tempo que falta para abrir">

### Cápsula do tempo

A cápsula guarda as memórias da semana atual. Você escolhe a cor (mostarda, turquesa ou laranja), a **data e a hora de abertura** e escreve uma mensagem para o seu eu do futuro.

Até a data chegar, ela fica na aba **Closed** e o card mostra quanto tempo falta. Depois, passa para a aba **Open**, com as memórias e a mensagem.

<br clear="right">

<a id="meu-papel"></a>
<img src=".github/assets/div-03.svg" width="100%" alt="Divisor da seção 03">

## O meu papel

Fui um dos seis integrantes do time. Fiquei com a cápsula do tempo, no front-end e no back-end, e com a música, da tela à integração com o MusicKit.

<p align="center">
  <img src=".github/assets/papel.svg" width="100%" alt="Dois blocos. À esquerda, a cápsula do tempo, no front-end e no back-end: nas telas, criar cápsula, cards com contagem regressiva, abertas e fechadas e memórias da cápsula; em dados e lógica, os modelos em SwiftData e a abertura pela data. À direita, a música: a tela de adicionar música e a integração com o MusicKit, do pedido de permissão do Apple Music à busca de músicas e álbuns, com capa, artista e ano. Embaixo, uma faixa: e ajustes pontuais no front-end de outras telas do app.">
</p>

| | O que eu fiz |
|---|---|
| **Cápsula · front-end** | Criação, cards com contagem regressiva, abas Closed e Open e as telas da cápsula. |
| **Cápsula · back-end** | Modelos em SwiftData e a lógica que cria e abre a cápsula pela data. |
| **Música** | Tela de adicionar música e a integração com o MusicKit: permissão, busca e conversão em memória. |
| **Outras telas** | Ajustes pontuais no front-end. |

<a id="arquitetura"></a>
<img src=".github/assets/div-04.svg" width="100%" alt="Divisor da seção 04">

## Arquitetura

O caminho de uma memória, da entrada até a cápsula:

<p align="center">
  <img src=".github/assets/arquitetura.svg" width="100%" alt="Arquitetura do Kairos. As memórias entram por foto da galeria, por música buscada no Apple Music com MusicKit ou pela música que está tocando, via Siri. Tudo é guardado no aparelho com SwiftData, nos modelos Memory e Capsule, e aparece na semana, com memórias e colagem, no histórico, por mês e ano, e na cápsula, fechada até a data. A colagem junta fotos, músicas e stickers, é uma por semana e vira imagem salva como memória. O ciclo da cápsula: memórias da semana atual, cor, data e mensagem, fechada com contagem regressiva e aberta na data marcada.">
</p>

Quatro decisões técnicas:

1. **Tudo no aparelho:** memórias e cápsulas ficam no SwiftData. Não tem conta nem servidor.
2. **Música por dois caminhos:** busca no catálogo com MusicKit ou, pela Siri, um App Intent que lê a música tocando no player do sistema.
3. **Colagem como imagem:** a composição é renderizada com `ImageRenderer` e salva como mais uma memória da semana.
4. **Estado da cápsula pela data:** a cápsula fica fechada enquanto a data de abertura não chega e passa para aberta quando ela chega.

<img src=".github/assets/div-05.svg" width="100%" alt="Divisor da seção 05">

## Em números

| 6 semanas | 6 pessoas | 99 stickers |
|:---:|:---:|:---:|
| <sub>de agosto a outubro de 2025</sub> | <sub>desenvolvimento e design</sub> | <sub>para usar na colagem</sub> |

Quinto challenge da **Apple Developer Academy**, disponível na App Store.

### Equipe

- [**Anna Martuti**](https://www.linkedin.com/in/amartuti/)
- **Letícia Marini**
- [**Lucas Peixoto**](https://www.linkedin.com/in/lucas-peixoto-goncalves/)
- [**Ludivik de Paula**](https://www.linkedin.com/in/ludivik-de-paula/)
- [**Vidal Bernal**](https://www.linkedin.com/in/vidal-daniel-cabrera-bernal-900774259/)

<details>
<summary><b>Stack completa</b></summary>
<br>

| Camada | Tecnologia |
|---|---|
| Interface | Swift · SwiftUI |
| Dados | SwiftData (`Memory`, `Capsule`, `MemoryCapsule`) |
| Música | MusicKit (catálogo do Apple Music e player do sistema) |
| Siri | App Intents · App Shortcuts |
| Colagem | `ImageRenderer` |
| Layout | MasonryStack |
| Plataforma | iOS 18 · iPhone |

</details>

<a id="contato"></a>
<img src=".github/assets/div-06.svg" width="100%" alt="Divisor da seção 06">

## Contato

Veja a política de privacidade do Kairos [aqui](https://github.com/martuti/Kairos/blob/main/README.md).

Quer conversar sobre o Kairos, sobre SwiftUI ou sobre um projeto seu? Me encontre aqui:

<p>
  <a href="https://github.com/marlonribasoficial"><b>GitHub</b></a> ·
  <a href="https://www.linkedin.com/in/marlon-ribas/"><b>LinkedIn</b></a>
</p>

<sub>Apple e o logo da Apple são marcas comerciais da Apple Inc., registradas nos EUA e em outros países. App Store é uma marca de serviço da Apple Inc.</sub>

[^1]: Em grego, *kairós* é o momento certo, o instante que importa. É diferente de *chrónos*, o tempo que passa no relógio.

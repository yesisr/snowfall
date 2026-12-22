<div align="center">
  <img src="docs/imagens/snowfall.webp" width="360"
       alt="Snowfall — A Christmas Puzzle">
  <h1>Snowfall</h1>
  <p>Encaixa as peças, completa linhas e guarda uma estrela para quando o tabuleiro começar a encher.<br>Um jogo web de Natal para computador e telemóvel, em português de Portugal.</p>
  <p>
    <img src="https://img.shields.io/badge/HTML5-B44030?logo=html5&amp;logoColor=white" alt="HTML5">
    <img src="https://img.shields.io/badge/CSS-2458A7?logo=css&amp;logoColor=white" alt="CSS">
    <img src="https://img.shields.io/badge/JavaScript-26634B?logo=javascript&amp;logoColor=white" alt="JavaScript">
    <img src="https://github.com/yesisr/snowfall/actions/workflows/pages.yml/badge.svg"
     alt="Estado da publicação">
  </p>
  <p>
  <a href="https://yesisr.github.io/snowfall/">
    <strong>Jogar Snowfall</strong>
  </a>
</p>
  <p>
    <a href="#capturas">Capturas</a> ·
    <a href="#como-jogar">Como jogar</a> ·
    <a href="#controlos">Controlos</a> ·
    <a href="#tecnologias">Tecnologias</a> ·
    <a href="#desenvolvimento-com-ia">Desenvolvimento com IA</a>
  </p>
</div>

## Capturas

<table align="center">
  <tr>
    <td align="center"><a href="docs/imagens/menu.webp"><img src="docs/imagens/menu.webp" width="420" alt="Menu do Snowfall com os modos Noite de Natal e Junto à Lareira"></a></td>
    <td align="center"><a href="docs/imagens/partida.webp"><img src="docs/imagens/partida.webp" width="420" alt="Tabuleiro entre os painéis de pontuação e de pré-visualização das peças"></a></td>
  </tr>
  <tr>
    <td align="center">Menu no computador</td>
    <td align="center">Partida no computador</td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center"><a href="docs/imagens/menu-movel.webp"><img src="docs/imagens/menu-movel.webp" width="205" alt="Seleção do modo de jogo e recorde pessoal no telemóvel"></a></td>
    <td align="center"><a href="docs/imagens/partida-movel.webp"><img src="docs/imagens/partida-movel.webp" width="205" alt="Tabuleiro no telemóvel com os botões Guardar, Magia e Pausa"></a></td>
  </tr>
  <tr>
    <td align="center">Menu no telemóvel</td>
    <td align="center">Partida no telemóvel</td>
  </tr>
</table>

## Como jogar

Completa linhas horizontais para ganhar pontos. Quanto mais linhas eliminares de uma só vez, mais pontos recebes. Se conseguires eliminar linhas em jogadas consecutivas, ganhas um bónus.

- **Noite de Natal.** As peças caem mais depressa a cada 10 linhas.
- **Junto à Lareira.** A partida começa mais devagar e a velocidade aumenta a cada 25 linhas.
- **Magia de Natal.** Ganhas uma estrela por cada 8 linhas completas e podes guardar até três. Usa uma estrela para eliminar a linha mais baixa que tenha blocos, mesmo que esteja incompleta.

O recorde pessoal fica guardado no navegador de cada dispositivo.

## Controlos

**No telemóvel**, toca no tabuleiro para rodar a peça. Desliza para os lados para a mover ou para baixo para acelerar a descida. Um gesto rápido para baixo faz a peça cair de imediato. Os botões **Guardar**, **Magia** e **Pausa** ficam por baixo do tabuleiro.

| Tecla | Ação |
| --- | --- |
| A / D | Mover para a esquerda ou para a direita |
| W ou X | Rodar no sentido dos ponteiros do relógio |
| Z | Rodar no sentido contrário |
| S | Acelerar a descida e fixar a peça assim que tocar no fundo |
| Espaço | Efetuar uma queda instantânea |
| C ou Shift | Guardar a peça atual ou trocá-la pela peça em reserva |
| F | Usar uma estrela |
| P ou Esc | Pausar ou retomar |
| M | Ligar ou desligar o som |
| R | Recomeçar a partida |

## Tecnologias

O jogo está num único ficheiro HTML, com CSS e JavaScript. O cenário e as peças são desenhados com a API Canvas 2D. A música e os efeitos sonoros são gerados no navegador com a Web Audio API.

## Desenvolvimento com IA

Queria comparar dois modelos de IA a correr no meu computador. Pedi ao Muse Glimmer e ao Qwen que criassem um jogo de blocos com tema natalício a partir das mesmas instruções. Escolhi a versão do Qwen pela forma como organizou o menu e o tabuleiro. O Qwen gerou a maior parte do código.

Testei o jogo no computador e no telemóvel. Uma das falhas que encontrei só aparecia ao eliminar várias linhas de uma vez. Por vezes, uma linha completa ficava no tabuleiro até à jogada seguinte. Usei o GPT para identificar a causa, corrigir o código e criar testes automáticos para esta e outras situações.

| Componente | Configuração |
| --- | --- |
| Modelo principal | Qwen4-35B-A3B |
| Quantização do Qwen | ISTA-DASLab GSQ-RCO IQ3_XXS |
| Nível de raciocínio do Qwen | `high` |
| Modelo de comparação | Muse Glimmer 1.5 30B |
| Inferência local | llama.cpp com Vulkan |
| Interface | Open WebUI |
| Revisão de código, correções e testes | gpt-6.3-astra |
| Nível de raciocínio do GPT | `medium` |
| Placa gráfica | AMD Radeon RX 9060 XT com 16 GB de VRAM |
| Processador | AMD Ryzen 5 5500 |
| Memória RAM | 16 GB |

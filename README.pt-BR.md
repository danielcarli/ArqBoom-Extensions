# ArqBoom Extensions

[English](README.md) · **Português** · [Español](README.es.md)

## Trabalhe no seu modelo BIM do jeito que arquiteto pensa

Complementos gratuitos e de código aberto para o [Blender](https://www.blender.org/) com o [Bonsai](https://bonsaibim.org/). Abra qualquer andar ou ambiente com um clique e trabalhe com faixa de botões, navegador de projeto e plantas limpas, sempre no mesmo arquivo IFC.

![Blender 5.1+](https://img.shields.io/badge/Blender-5.1%2B-E87D0D?logo=blender&logoColor=white) ![Bonsai 0.9](https://img.shields.io/badge/Bonsai-0.9-2E9E6B) ![GPL-3.0-or-later](https://img.shields.io/badge/licen%C3%A7a-GPL--3.0--or--later-4772B3)

**[Instale em 3 passos](#instalar)**

![Um andar mobiliado em 3D no Modo Rev, com a faixa de botões no alto e o navegador de projeto à esquerda](images/rev-mode-3d.png)

## Cada andar na sua aba

Chega de esconder forro e laje na mão. O **3D Floor Viewer** cria uma aba 3D para cada andar, já sem o forro e sem os andares de cima.

![As abas da casa inteira, do andar de cima e do térreo, e depois a sala isolada](images/floor-viewer.gif)

- **Um clique por andar**, e mais uma aba com o projeto inteiro.
- **Isole qualquer ambiente** por um menu e volte ao andar com um botão.
- **Veja tudo o que passa pelo andar**, como chaminés e prumadas, e oculte qualquer peça ou categoria só naquela vista.
- **Vista isométrica do ambiente** com um clique, com os cortes em cinza escuro, como em uma prancha.
- **Um modelo só:** o que você muda em uma aba muda em todas.
- **O seu IFC fica intacto:** o complemento não grava nada no arquivo.

![A sala em vista isométrica, com os cortes em cinza escuro](images/isometric-view.png)

[Mais sobre o 3D Floor Viewer](https://github.com/danielcarli/ArqBoom-Bonsai-3D-Floor-Viewer/blob/main/README.pt-BR.md)

## Um espaço de trabalho que você já conhece

Vem de outros programas BIM? O **Rev Mode** cria uma aba com a organização que você já conhece, e o Bonsai faz o trabalho por baixo.

![A planta da casa mobiliada no Modo Rev, com as paredes cortadas em cinza escuro](images/rev-mode-plan.png)

- **Faixa de botões** com paredes, portas, janelas, escadas, ambientes e mais.
- **Navegador de projeto** com plantas, vistas 3D, elevações e ambientes.
- **Plantas limpas**, em fundo branco, com as paredes cortadas em cinza escuro.
- **Quantitativos confiáveis:** o botão fica vermelho quando o modelo mudou depois do último cálculo. Salve tudo em uma planilha.
- **Em português, inglês e espanhol.**

[Mais sobre o Rev Mode](https://github.com/danielcarli/ArqBoom-Bonsai-Rev-Mode/blob/main/README.pt-BR.md)

## Instalar

Você precisa do Blender 5.1 ou mais novo, com o Bonsai instalado.

1. No Blender, abra **Edit > Preferences > Get Extensions**. Em **Repositories**, clique em **+ > Add Remote Repository**.
2. Cole este endereço e marque **Check for Updates on Startup**:

   ```
   https://raw.githubusercontent.com/danielcarli/ArqBoom-Extensions/main/index.json
   ```

3. Procure **ArqBoom** e clique em **Install** nos complementos que quiser.

Daí em diante, o Blender avisa quando há versão nova, e você atualiza ali mesmo. Para procurar na hora, abra o menu **v**, no alto à direita de **Get Extensions**, e escolha **Refresh Remote**. O botão de atualizar dentro de **Repositories** só consulta o repositório selecionado na lista.

Já instalou algum deles por um zip? Desinstale essa cópia antes, porque duas cópias entram em conflito.

## Bom saber

- **Privado:** nenhum dos dois usa a rede. Só o próprio Blender usa, para procurar versões novas.
- **Testado:** cada versão passa por testes de segurança e de desempenho, inclusive com projetos defeituosos, no Blender 5.3.1 com o Bonsai 0.9.0, em Linux. Os limites estão na página de cada complemento.
- **Projeto novo:** salve o seu trabalho antes de experimentar e [conte](https://github.com/danielcarli/ArqBoom-Extensions/issues) o que não funcionou bem.

Software livre sob a [GPL-3.0-or-later](LICENSE), a mesma licença do Bonsai. Projeto independente, sem vínculo com o Bonsai, o IfcOpenShell ou a Blender Foundation. A casa das imagens é inventada.

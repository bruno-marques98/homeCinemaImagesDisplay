
# Cenários

## 1. Descrição do Projeto

O **Cenários** é um site interativo que apresenta diferentes ambientes visuais animados, concebidos para proporcionar uma experiência imersiva e visualmente apelativa.

O utilizador pode escolher entre quatro cenários distintos, cada um com elementos gráficos, personagens, animações e ambientes próprios.

O projeto foi desenvolvido com HTML, CSS e JavaScript puro, sem dependências de bibliotecas ou frameworks externos.

## 2. Cenários Disponíveis

### 2.1. Mar com Corais

Um ambiente subaquático com diferentes elementos da vida marinha.

Inclui:
- Peixes de várias espécies, cores e dimensões.
- Cardumes com movimentos independentes.
- Tubarões e golfinhos.
- Medusas e um polvo.
- Caranguejos no fundo do mar.
- Corais e vegetação marinha.
- Bolhas de ar que sobem continuamente.
- Raios de luz que atravessam a água.
- Efeitos de profundidade e iluminação.

### 2.2. Céu Estrelado

Um ambiente noturno com elementos astronómicos e luminosos.

Inclui:
- Centenas de estrelas com diferentes tamanhos e cores.
- Estrelas com efeitos de brilho intermitente.
- Estrelas cadentes.
- Lua com textura e iluminação.
- Aurora com tonalidades verdes e violetas.
- Morros e silhuetas de árvores.
- Pirilampos luminosos.
- Reflexos da lua sobre a água.

### 2.3. Quinta

Um cenário rural com animais e elementos naturais.

Inclui:
- Vacas.
- Porcos.
- Ovelhas.
- Cavalos.
- Galinhas.
- Patos.
- Abelhas.
- Borboletas.
- Árvores e flores.
- Casa e celeiro.
- Sol e nuvens.
- Vegetação e erva em movimento.
- Fumo a sair da chaminé.

Os animais deslocam-se autonomamente pelo cenário, podendo parar e simular comportamentos de alimentação.

### 2.4. Dinossauros

Um ambiente pré-histórico com dinossauros e elementos vulcânicos.

Inclui:
- Dinossauros de diferentes espécies.
- Tiranossauros.
- Triceratops.
- Outros dinossauros de grandes dimensões.
- Palmeiras e vegetação tropical.
- Montanhas e paisagens pré-históricas.
- Vulcão em atividade.
- Meteoros e partículas incandescentes.
- Fumo e cinzas.
- Efeitos de lava e iluminação.
- Pequenos tremores de ecrã associados à atividade vulcânica.

## 3. Estrutura do Projeto

O projeto está concentrado num único ficheiro HTML, dividido em três componentes principais:

### HTML
Responsável pela estrutura da aplicação:
- Página inicial.
- Grelha de seleção dos cenários.
- Secções individuais para cada cenário.
- Elementos de navegação.
- Elemento Canvas para renderização gráfica.

### CSS
Responsável pela apresentação visual:
- Cores e gradientes.
- Layout responsivo.
- Cartões de seleção.
- Animações CSS.
- Efeitos de iluminação.
- Adaptação ao tema claro e escuro.
- Botões de navegação e ecrã inteiro.

### JavaScript
Responsável pela lógica e animações:
- Desenho dos elementos gráficos.
- Gestão dos diferentes cenários.
- Movimento dos animais e objetos.
- Geração aleatória de elementos.
- Animações contínuas.
- Gestão da navegação.
- Redimensionamento dos elementos gráficos.

## 4. Tecnologias Utilizadas

| Tecnologia | Responsabilidade |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilos e animações visuais |
| JavaScript | Lógica e interatividade |
| Canvas API | Renderização dos cenários |
| RequestAnimationFrame | Ciclo de animação |
| Fullscreen API | Visualização em ecrã inteiro |

Não são necessárias bibliotecas externas, frameworks ou serviços de terceiros.

## 5. Funcionamento das Animações

Os cenários utilizam a API Canvas do HTML5 para desenhar os elementos gráficos diretamente no ecrã.

O sistema de animação funciona através de um ciclo contínuo baseado em `requestAnimationFrame`.

Cada cenário possui três componentes principais:

- **BG (Background):** desenha o ambiente e os elementos de fundo.
- **O (Objects):** gere os objetos, animais e personagens presentes no cenário.
- **FG (Foreground):** desenha partículas, efeitos luminosos e elementos em primeiro plano.

Os objetos possuem funções próprias para atualizar a sua posição e desenhar a respetiva representação gráfica.

A posição dos elementos é atualizada continuamente, permitindo criar movimentos independentes e naturais.

O sistema também utiliza valores aleatórios para variar posições, velocidades, dimensões e intervalos de movimento.

## 6. Navegação e Controlos

A aplicação possui uma interface simples e intuitiva.

### Página inicial
- Apresenta o título "Cenários".
- Disponibiliza quatro cartões para selecionar os ambientes.
- Cada cartão apresenta um ícone e o nome do cenário.

### Dentro de um cenário
- O botão "← Início" permite regressar à página inicial.
- O botão "⛶ Ecrã inteiro" permite ativar ou desativar o modo de ecrã inteiro.
- A tecla `Escape` permite regressar à página inicial quando não existe uma sessão de ecrã inteiro ativa.

A navegação é gerida através do `location.hash` e do evento `hashchange`.

## 7. Design Responsivo

O site está preparado para diferentes dimensões de ecrã, incluindo computadores, tablets e smartphones.

Características:
- Grelha de cartões adaptável à largura disponível.
- Dimensões dos elementos gráficos ajustadas ao tamanho do ecrã.
- Redimensionamento automático dos Canvas.
- Utilização de `devicePixelRatio` para melhorar a qualidade de renderização.
- Botões posicionados de forma acessível.
- Suporte para áreas seguras de dispositivos móveis.

## 8. Tema Visual

O site suporta automaticamente os temas claro e escuro através de CSS Variables e da media query `prefers-color-scheme`.

A página inicial utiliza cores e gradientes específicos para distinguir cada cenário.

Os cenários possuem fundos próprios, com diferentes paletas de cores para representar os respetivos ambientes.

## 9. Desempenho

Foram implementadas algumas técnicas para otimizar a renderização:

- Apenas o cenário ativo é atualizado.
- Os elementos são desenhados diretamente em Canvas.
- A animação utiliza `requestAnimationFrame`.
- O intervalo entre frames é limitado para evitar saltos excessivos.
- Os objetos são organizados pela sua posição vertical para respeitar a sobreposição visual.
- Os Canvas são redimensionados quando as dimensões da janela mudam.

## 10. Execução

O projeto não necessita de instalação ou configuração de dependências.

Para executar:

1. Abrir o ficheiro `index.html`.
2. Utilizar um navegador moderno, como Chrome, Firefox, Edge ou Safari.
3. Selecionar um dos quatro cenários disponíveis.

Também pode ser alojado num servidor web estático.

## 11. Objetivo

O objetivo do projeto é proporcionar uma experiência visual interativa, com ambientes animados e elementos gráficos dinâmicos.

A arquitetura simples permite adicionar novos cenários, personagens, objetos e efeitos sem necessidade de introduzir frameworks ou dependências adicionais.

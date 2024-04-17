## Amostragem dos Widget's que serão utilizados no projeto final

## Tela de Login: 

### Text Field (Campo de Texto): 

**Principais Parâmetros**: 
* _controller_: Controlador para o campo de texto, permite acessar o valor inserido pelo usuário. 
* _keyboardType_: Define o tipo de teclado a ser exibido. Neste caso, pode ser definido como     - prefixIcon: Ícone exibido antes do texto inserido pelo usuário, pode representar um usuário ou e-mail. 
* _hintText_: Texto exibido quando o campo está vazio, pode ser "Nome de usuário" ou "E-mail". 

### Raised Button (Botão Elevado):

Descrição: Botão utilizado para enviar os dados de login.

**Principais Parâmetros**:
* _onPressed_: Função chamada quando o botão é pressionado.
* _child_: Define o conteúdo do botão (texto, ícone, etc.).
* _color_: Cor de fundo do botão.
* _textColor_: Cor do texto do botão.


## Tela do Menu:

### GridView (Grade de Visualização):

Descrição: Organiza os elementos em uma grade, ideal para exibir o menu com quadrados.

**Principais Parâmetros**:
* _gridDelegate_: Define o layout da grade (quantidade de colunas, espaçamento entre itens, etc.).
* _children_: Lista de widgets a serem exibidos na grade.

### GestureDetector (Detector de Gestos):

Descrição: Permite detectar toques e gestos em um determinado widget.

**Principais Parâmetros**: 
* _onTap_: Função chamada quando o widget é tocado.
* _child_: Define o widget que responde aos gestos.

### Container (Contêiner):

Descrição: Utilizado para envolver outros widgets e aplicar estilos.

**Principais Parâmetros**:
* width e `height`: Define a largura e altura do contêiner.
* color: Cor de fundo do contêiner.
* child: Define o conteúdo do contêiner.
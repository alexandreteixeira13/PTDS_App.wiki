# Lista de widgets utilizados


## Text:

 * Função: Exibe um texto formatado

* Parametros:

  - `Data`: string a ser exibida

  - `Style`: estilo do texto

  - `Textalign`: alinhamento do texto

  - `Maxlines`: número maximo de linhas

* Exemplo:

`Text(
  'App GIT!',
  style: TextStyle(
    color: Colors.blue,
    fontSize: 20.0
  ),
)`

## Image:

 * Função: Exibe uma imagem

* Parametros:

  - `Image`: objeto do tipo imageprovider
  - `Fit`: como a imagem se ajusta ao espaço disponivel

* Exemplo:

`Image(
image:networkimage('https://www.infraestruturameioambiente.sp.gov.br/wp-content/uploads/sites/233/2018/05/Mapa_Risco_Erosao_Costeira-2017.jpg'),
fit: boxfit.cover,
)`

## Icon:

 * Função: Material de decoração

* Parametros:

  - `icon`: icon a ser exibido

  - `color`: cor do icone

* Exemplo:

`icon(
icon.star,
color:colors:red,)`

## Appbar:

 * Função: Um container que carrega conteudo no topo da tela

* Parametros:

  - `Title`: primeiro widget apresentado na appbar


* Exemplo:

`appbar(
Title: text('Appbar'),
)`

## Container:

 * Função: Contém outros widgets

* Parametros:

  - `Child`: widget a ser contindo

  - `Color`: cor de fundo

  - `Padding`: Espaço interno

  - `Margin`: Espaço externo

  - `Decoration`: Bordas, sombras e outros efeitos

* Exemplo:

`Container(
  child: Text('Exemplo de Container'),
  color: Colors.amber,
  padding: Const EdgeInsets.all(10),
  margin: Const EdgeInsets.only(top: 15),
  decoration: BoxDecoration(
    borderRadius: BorderRadius.circular(10),
  ),
)`

## Stack:

 * Função: é utilizado para posicionar e sobrepor elementos na interface do usuário com flexibilidade e precisão.

* Parametros:

  - `children`: lista obrigatiria de widgets que serão posicionados dentro do Stack. A ordem dos widgets na lista define a ordem de sobreposição, com o primeiro widget na lista ficando na base e o último no topo.

  - `fit`: como os Widgets filhos devem se adaptar ao espaço disponivel.

* Exemplo:

`Stack(
  children: <Widget>[
    Container(
      width: 100,
      height: 100,
      color: Colors.red,
    ),
    const Text('APP GIT'),
  ]
 )`

## Scaffold:

 * Função: Estrutura basica para a tela do aplicativo

* Parametros:

  - `body`: Conteúdo da tela.

* Exemplo:

`scaffold(
appbar: appbar(title: text('appbar')),
body: center(
             child: const Text('conteudos da tela'),
),
)`

## ElevatedButton 

* Função: Exibe um botão clicável para ações do usuário. 

* Parâmetros: 
  - `onPressed`: Função chamada ao clicar no botão.
  - `child`: Widget exibido dentro do botão (como um texto ou ícone).
  - `style`: Estilo do botão (cor, elevação, etc).

* Exemplo: 

`ElevatedButton(
onPressed: () {
},
child: Text('Clique aqui'),
)`

## Drawer

* Função: Exibe um menu lateral deslizante para navegação. 

* Parâmetros: 
  - `child`: O conteúdo do menu (geralmente um `ListView` ou `Column` com `ListTiles`).
  - `elevation`: Elevação do drawer para efeito de sombra.

* Exemplo: 

  `Drawer(
  child: ListView(
    children: <Widget>[
      ListTile(title: Text("Opção 1")),
      ListTile(title: Text("Opção 2")),
    ],
  ),
)`


## ListTile

* Função: Exibe um item de lista com título, subtítulo e ícone.

* Parâmetros:
  - `leading`: Ícone ou widget mostrado à esquerda.
  - `title`: Título principal do item.
  - `subtitle`: Texto adicional exibido abaixo do título.
  - `trailing`: Ícone ou widget mostrado à direita.

* Exemplo:

`ListTile(
  leading: Icon(Icons.map),
  title: Text('Mapa'),
  subtitle: Text('Veja a localização'),
  trailing: Icon(Icons.navigate_next),
)`

## ListView

* Função: Exibe uma lista de widgets com rolagem vertical ou horizontal.

* Parâmetros:
  - `children`: Lista de widgets a serem exibidos.
  - `scrollDirection`: Direção de rolagem (vertical ou horizontal).
  - `padding`: Espaçamento ao redor dos itens da lista.

* Exemplo:

`ListView(
  children: <Widget>[
    ListTile(title: Text('Item 1')),
    ListTile(title: Text('Item 2')),
  ],
)`

## Checkbox

* Função: Exibe uma caixa de seleção.

* Parâmetros:
  - `value`: Valor booleano (true para marcado, false para desmarcado).
  - `onChanged`: Função chamada quando o valor é alterado.

* Exemplo:

`Checkbox(
  value: true,
  onChanged: (bool? value) {
    // Função ao marcar ou desmarcar
  },
)`

## TextField

* Função: Entrada de texto pelo usuário.

* Parâmetros:
  - `controller`: Controlador do campo de texto para manipular o valor.
  - `decoration`: Estilização do campo, como ícones e labels.
  - `keyboardType`: Tipo de teclado exibido (numérico, texto, etc).

* Exemplo:

`TextField(
  decoration: InputDecoration(
    labelText: 'Digite seu nome',
    border: OutlineInputBorder(),
  ),
)`
#  Documentação de Código: Bico de Tucano Companion

Esta página detalha a estrutura técnica e a lógica de funcionamento do código em **Flutter / Dart** do aplicativo.

---

## 1. Inicialização do App (`main`)
O ponto de entrada do aplicativo configura o `MaterialApp`, remove a faixa vermelha de debug do canto superior e define a tela inicial (`MainApp`):

```dart
void main() {
  runApp(
    const MaterialApp(
      debugShowCheckedModeBanner: false,
      title: "Bico de Tucano Companion",
      home: MainApp(),
    ),
  );
}
```

## 2.Carregamento de Dados Locais
```dart 
class _MainAppState extends State<MainApp> {
  List inicio = [];

  @override
  void initState() {
    super.initState();
    carregarJson();
  }

  Future<void> carregarJson() async {
    String dados = await rootBundle.loadString('assets/inicio.json');
    setState(() {
      inicio = json.decode(dados);
    });
  }
} 
```


## 3.Construção Dinâmica de Cartões
```dart
...inicio.asMap().entries.map((item) {
  int index = item.key;
  var dados = item.value;

  return GestureDetector(
    onTap: () {
      // Ao tocar, navega para a página específica baseada no índice
    },
    child: Container(
      decoration: BoxDecoration(
        color: const Color(0xFF25492D).withValues(alpha: 0.40),
        borderRadius: BorderRadius.circular(15),
      ),
      child: Text(dados["titulo"]),
    ),
  );
}),
```

## 4.Navegação por Páginas
```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => const PersonagensPage(),
  ),
);
```

## 5.Barra de Navegação Inferior
```dart
BottomNavigationBar(
  backgroundColor: const Color(0xFF25492D),
  selectedItemColor: const Color(0xFFFFCB68),
  unselectedItemColor: const Color(0xFFE0E8DF),
  items: const [
    BottomNavigationBarItem(icon: Icon(Icons.home), label: "Início"),
    BottomNavigationBarItem(icon: Icon(Icons.people), label: "Personagens"),
    BottomNavigationBarItem(icon: Icon(Icons.public), label: "Fases"),
    BottomNavigationBarItem(icon: Icon(Icons.sports_esports), label: "Mecânicas"),
    BottomNavigationBarItem(icon: Icon(Icons.menu_book), label: "Jogo"),
    BottomNavigationBarItem(icon: Icon(Icons.more_horiz), label: "Athenovie"),
  ],
);
```
# Especificação das Telas
## Componentes Comuns (Presentes nas Telas 1, 2, 3 e 4)
### Barra de Status (Talismã / Temporizador)

**Finalidade: Exibir progresso de fragmentos e tempo restante.**

Widgets: Container, Row, Card, Image.asset, Text.

**Classe/Atributo/Método:** GameStatus.talismanCollected, GameStatus.talismanTotal, GameStatus.timer.

Barra de Navegação Inferior (Bottom Navigation)

**Finalidade:** Navegar entre as telas do protótipo.

**Widgets:** BottomNavigationBar (ou Container customizado com Row), InkWell, Image.asset, Text.

**Classe/Atributo/Método:** NavItem.label, NavItem.iconPath, Navigator.pushNamed().
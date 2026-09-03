<html>
<body>
<!--StartFragment--><html><head></head><body><h1>2. Especificação Técnica das Telas</h1><h2>2.1. Tela Inicial (Home Screen)</h2><ul><li><p><strong>Finalidade:</strong> Servir como painel principal do aplicativo, apresentando o título da obra, acesso direto às categorias de conteúdo, pré-visualização das fases do jogo e a barra global de navegação.</p></li></ul>
Elemento Visual | Widget Flutter | Classe / Atributo / Método Associado
-- | -- | --
Estrutura Base | Scaffold | backgroundColor: Color(0xFF85B6E3)
Cabeçalho (Título) | Container / Text | AppContent.appTitle
Grid de Categorias | Row / GestureDetector | List<CategoryItem> em AppContent.categories
Imagens de Categoria | ClipRRect / Image.asset | CategoryItem.imagePath
Rótulo de Categoria | Text | CategoryItem.title
Cards de Fases | Row / Expanded | List<GamePhase> em AppContent.gamePhases
Botões de Fase | ElevatedButton | GamePhase.title
Navegação Inferior | BottomNavigationBar | Mapeado via arquivo de navegação externa

<h1>3. Fluxo de Inicialização dos Objetos</h1><ol><li><p>O aplicativo é iniciado através da função <code inline="">main()</code>.</p></li><li><p>O método <code inline="">DataLoaderService.loadContent()</code> lê os arquivos de dados assincronamente via <code inline="">rootBundle</code>.</p></li><li><p>Os dados brutos são mapeados diretamente para a instância da classe <code inline="">AppContent</code>.</p></li><li><p>O widget <code inline="">FutureBuilder</code> aguarda a resolução do objeto e constrói as telas dinamicamente passando as propriedades para cada componente visual.</p></li></ol></body></html><!--EndFragment-->
</body>
</html>

Painel de Rick e Morty
Aluno: Rafael Sales da Mata Matrícula: 01780786

Descrição e objetivo
Aplicativo frontend que consome a API de Rick and Morty e exibe duas telas:

Personagens: listagem com imagem, nome, status, espécie, gênero, origem e localização atual; filtros por nome, status, espécie e gênero; paginação.
Episódios: listagem com nome, código (ex.: S01E01), temporada, número do episódio e data de exibição; filtros por nome e código; paginação.
Ambas as telas tratam carregamento, ausência de resultados e falhas de comunicação (com botão "Tentar novamente").

Tecnologias e versões
React 18.3.1 (JavaScript)
Vite 5.4.11 e @vitejs/plugin-react 4.3.4
Node.js 18 ou superior (testado com Node 20) e npm 9 ou superior
Sistemas operacionais
Windows 10/11, macOS e Linux.

Requisitos de ambiente
Git
Node.js 18+ (já inclui o npm)
Conexão com a internet (obrigatória para consultar a API de Rick and Morty e carregar as fontes do Google Fonts)
Passo a passo para executar
Clonar o:
git clone https://github.com/victordn620/dashboard-rick-and-morty
Entre na pasta do projeto:
cd dashboardRickAndMorty
Instalar as dependências:
npm install
Inicie uma aplicação:
npm run dev
Abra no navegador: http://localhost:5173
Para encerrar, pressione Ctrl + Cno terminal. A porta 5173 precisa estar livre.

Build de produção (opcional)
npm run build
npm run preview
API utilizada
Site e documentação: https://rickandmortyapi.com/documentation
Personagens: https://rickandmortyapi.com/api/character(parâmetros page, name, status, species, gender)
Episódios: https://rickandmortyapi.com/api/episode(parâmetros page, name, episode)
Todos os dados são obtidos em tempo de execução; não há dados fixos ou simulados e não existe backend próprio.

Licença
MIT. Veja o arquivo LICENSE .

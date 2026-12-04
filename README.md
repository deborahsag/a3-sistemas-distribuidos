# A3 Sistemas Distribuídos
Avaliação A3 da unidade curricular Sistemas Distribuídos e Mobile (2026/2) da UniBH.

Aluna: Deborah Santos Andrade Guimarães

# Cápsula
## Um novo jeito de guardar ideias
Uma insatisfação diária percebida pela desenvolvedora é constantemente ter ideias brilhantes sendo perdidas em diversos caderninhos, pedaços de papel e notas digitais no celular. 
O aplicativo **Cápsula** veio como uma proposta para mudar essa dinâmica. O objetivo é capturar as suas ideias com o clique de um botão, permitindo que você volte rapidamente ao que estava fazendo. 
O diferencial? **Cápsula** irá lembrá-lo de desenvolver as suas ideias nos seus horários livres, basta informar com qual urgência você deseja ser notificado.
Quando estiver com tempo, revisite a sua ideia e crie um projeto - uma página customizável na qual você poderá guardar listas de afazeres, textos e referências.

## Por que **"Cápsula"**?
Uma vez que você gravou a sua ideia, ela não poderá mais ser editada (apenas os seus atributos como título e frequência de notificação).
A proposta é que o _app_ sirva como uma cápsula do tempo, para que você lembre das suas ideias exatamente da forma como elas foram concebidas.

## Resumo dos Endpoints Disponíveis
Para a avaliação, foi implementada uma API com CRUD para Ideias e Projetos. Foram desenvolvidas as seguintes rotas:

* POST `/ideias`: cria uma ideia no banco;
* POST `/projetos`: cria um projeto no banco;
* GET `/ideias`: lista todas as ideias do banco;
* GET `/ideias/{ideia_id}`: retorna uma ideia a partir do seu identificador;
* GET `/projetos`: lista todos os projetos do banco;
* GET `/projetos/{projeto_id}`: retorna um projeto a partir do seu identificador;
* PUT `/ideias/{ideia_id}`: atualiza campos mutáveis do registro de ideia (título, tipo de notificação, status de arquivado);
* PUT `/projetos/{projeto_id}`: atualiza campos mutáveis do registro de projeto (título, tipo de notificação, status de arquivado), adiciona ou altera campos customizáveis (caixa de texto, lista de tarefas)
* DELETE `/ideias/{ideia_id}`: Remove uma ideia do banco de dados.
* DELETE `/projetos/{projeto_id}`: Remove um projeto do banco de dados.

## Tecnologias e Pré-requisitos
* Python 3.12+
* FastAPI (Framework web)
* Uvicorn (Servidor web ASGI)
* Firebase Firestore (Banco de dados serverless e NoSQL da Google Cloud)
* Pydantic (Biblioteca para definir modelos para validação)

## Como configurar e executar
### Configuração do banco de dados
1. Faça o cadastro no Google Cloud
2. Vá para o Console do Firebase
3. Crie um projeto
4. Em "Bancos de dados e armazenamento", siga o passo a passo para ativar o Firestore
5. Em "Configurações" > "Contas de serviço", selecione a opção "Python" e clique em "Gerar nova chave privada". 
Um documento .json será baixado.

### Passo a passo no terminal (Linux)
1. Clone este repositório para seu ambiente local
2. Instale as dependências necessárias (você pode usar um ambiente virtual Python):
    ```bash
    pip install fastapi uvicorn firebase-admin pydantic
    ```
3. No arquivo .env, que se encontra na raiz do projeto, coloque o caminho para a chave privada do Firebase na variável `FIREBASE_CREDENTIALS`:
    ```txt
   FIREBASE_CREDENTIALS=caminho/para/a/chave-privada.json
   ```
4. Para executar apenas a API, execute o comando:
   ```bash
   uv run fastapi dev
   ```
   O servidor será executado em: `http://127.0.0.1:8000`


5. Para utilizar o sistema com o front-end, clone o repositório [A3 Usabilidade](https://github.com/deborahsag/a3-usabilidade) e instale as especificações citadas. 
Execute o comando:
   ```bash
   flutter run -d web-server --web-port 8080
   ```
   O aplicativo será executado em [http://localhost:8080](http://localhost:8080). Use de preferência o navegador Microsoft Edge para acessá-lo.
   Se por alguma razão outra porta deva ser usada para a execução, será necessário também alterar a variável de ambiente no arquivo .env.

## Documentação (Swagger UI)
Para testar as rotas implementadas sem o front-end, acesse **[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)** enquanto o sistema é executado no terminal.
A biblioteca Pydantic foi implementada de forma que apareça automaticamente, no Swagger, um exemplo de corpo de requisição que seja consistente com os _schemas_ da API.

## Demonstração
Uma breve demonstração das principais rotas e uma visão geral do funcionamento do front-end está disponível em https://www.youtube.com/watch?v=GRkdZVRIt3c.

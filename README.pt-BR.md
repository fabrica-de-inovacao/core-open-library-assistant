# C.O.R.E. AI

**Infraestrutura aberta e extensível para descoberta, recuperação e análise de literatura científica, com foco inicial em comunidades acadêmicas sub-representadas.**

[English](README.md) · Português (Brasil)

C.O.R.E. é a sigla de **Corpus Orchestration & Retrieval Engine**. O projeto conecta fontes acadêmicas a um fluxo comum para encontrar artigos, recuperar metadados e textos completos quando disponíveis e organizar os resultados para análise. O espaço de trabalho reúne esses recursos para que pesquisadores possam montar um corpus a partir de uma pergunta e voltar às fontes dos resultados. A síntese assistida por IA é uma das aplicações dessa infraestrutura.

O foco inicial é a produção científica de comunidades sub-representadas nos grandes índices acadêmicos. O projeto nasceu com a [SBC OpenLib](https://sol.sbc.org.br/), biblioteca digital de acesso aberto da Sociedade Brasileira de Computação, para facilitar a descoberta de trabalhos da comunidade brasileira de computação. A busca separada no [OpenAlex](https://openalex.org/) já amplia o alcance para um índice acadêmico mais abrangente.

**Nosso objetivo é tornar o C.O.R.E. útil para quem pesquisa em qualquer parte do mundo.** Queremos reunir mais bibliotecas digitais e índices acadêmicos de diferentes países, idiomas e áreas do conhecimento. Buscamos pessoas para ajudar a construir essa expansão em código aberto. [Veja como contribuir](#como-contribuir).

## Da pergunta de pesquisa à lista de leitura

1. **Busque.** Comece com uma pergunta como “Como os cursos de computação ensinam testes de software no Brasil?” Revise os termos propostos e execute a busca na SBC OpenLib ou no OpenAlex.
2. **Monte o corpus.** Adicione artigos pelo DOI ou envie PDFs que você tenha permissão para processar. Acompanhe a extração de metadados e do texto disponível. O worker pode usar OCR em PDFs digitalizados; quando o texto completo não está disponível, os resultados podem se basear nos resumos.
3. **Explore e exporte.** Faça perguntas sobre o material, gere uma síntese a partir dos artigos reunidos ou examine as relações de citação. Exporte as referências em BibTeX ou RIS para um gerenciador bibliográfico, ou em CSV para uma planilha. A [API de exportação](src/app/api/export/route.ts) também oferece JSON.

O C.O.R.E. apoia a descoberta e a síntese em revisões de literatura. A cobertura depende da fonte escolhida e dos documentos disponíveis. Confira as afirmações e citações geradas nos artigos originais e, se estiver conduzindo uma revisão sistemática, registre separadamente suas decisões de triagem.

## Como funciona

- **[Workspace](src/app/workspace) e [API](src/app/api):** Next.js 16, React 19 e TypeScript cuidam da busca, chat, autenticação, exportação e atualização de progresso via eventos enviados pelo servidor (SSE).
- **[Busca e enriquecimento](src/server/tools):** SBC OpenLib e OpenAlex fornecem os resultados de busca. Crossref ajuda a resolver DOIs; Semantic Scholar fornece metadados de citação e recomendações quando disponíveis.
- **[Orquestração](src/server/queue) e [worker Python](worker):** BullMQ agenda lotes de artigos no Redis. Um serviço FastAPI encaminha os trabalhos para o arq, que executa o enriquecimento, a extração de texto e o OCR.
- **[Armazenamento](src/server/db):** PostgreSQL e Drizzle armazenam conversas, execuções de busca e registros de artigos. pgvector permite buscas por similaridade.
- **[Provedores de IA](src/lib/llm/registry.ts):** O AI SDK integra OpenAI, Google Gemini e Groq para geração de texto. Os embeddings usam OpenAI ou Google.

## Como rodar localmente

Você precisa de **Node.js 22** (versão usada pelo [Dockerfile da aplicação](Dockerfile)), **Yarn Classic 1.x**, **Docker** e uma chave de API de um provedor para usar os recursos de IA. Os passos abaixo usam um shell compatível com Bash e uma chave da OpenAI.

### 1. Clone o repositório e suba os serviços de dados

```bash
git clone https://github.com/fabrica-de-inovacao/core-open-library-assistant.git
cd core-open-library-assistant
yarn install --frozen-lockfile

docker network create core-dev
docker run -d --name core-dev-postgres --network core-dev \
  -p 127.0.0.1:5432:5432 -e POSTGRES_PASSWORD=core-dev \
  pgvector/pgvector:pg16
docker run -d --name core-dev-redis --network core-dev \
  -p 127.0.0.1:6379:6379 redis:7-alpine
```

### 2. Configure a aplicação

Crie um arquivo `.env` na raiz do repositório. As credenciais do banco abaixo são para desenvolvimento local. Substitua os valores de exemplo antes de iniciar a aplicação.

```dotenv
DATABASE_URL=postgresql://postgres:core-dev@127.0.0.1:5432/postgres
REDIS_URL=redis://127.0.0.1:6379/0
AUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
PYTHON_WORKER_URL=http://127.0.0.1:8917

AUTH_SECRET=replace-with-a-random-secret
USER_SECRET_ENCRYPTION_KEY=replace-with-a-separate-32-byte-base64-key
WORKER_API_KEY=replace-with-a-random-secret

LLM_PROVIDER=openai
LLM_MODEL=gpt-4o-mini
OPENAI_API_KEY=replace-with-your-openai-key
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
```

Execute `node -p "require('node:crypto').randomBytes(32).toString('base64')"` uma vez para cada segredo. Mantenha a chave de criptografia estável se salvar credenciais de provedores na aplicação.

Você pode entrar como **revisor anônimo** no ambiente local. Para entrar com Google, configure `AUTH_GOOGLE_ID` e `AUTH_GOOGLE_SECRET` e registre `http://localhost:3000/api/auth/callback/google` como URL de retorno OAuth.

### 3. Aplique as migrações e inicie o workspace

```bash
yarn db:migrate

docker build -t core-dev-worker ./worker
docker run -d --name core-dev-worker --network core-dev \
  --add-host=host.docker.internal:host-gateway \
  -p 127.0.0.1:8917:8917 --env-file .env \
  -e DATABASE_URL=postgresql://postgres:core-dev@core-dev-postgres:5432/postgres \
  -e REDIS_URL=redis://core-dev-redis:6379/0 \
  -e NEXT_PUBLIC_APP_URL=http://host.docker.internal:3000 \
  core-dev-worker

yarn dev
```

Abra [localhost:3000](http://localhost:3000), entre e faça uma busca na SBC OpenLib. Se a extração parar, verifique o worker em [localhost:8917/health](http://localhost:8917/health) ou execute `docker logs core-dev-worker`. Para voltar a rodar o projeto, use `docker start core-dev-postgres core-dev-redis core-dev-worker` e depois `yarn dev`.

As requisições ao OpenAlex são feitas sem chave de API e seguem os [limites de acesso anônimo](https://help.openalex.org/api/authentication). Provedores de modelos podem receber o material usado nas requisições de IA e cobrar pelo uso. Para hospedar o projeto no Coolify, veja o [guia de deploy](COOLIFY_DEPLOY.md).

## Como contribuir

Ajude a ampliar o acervo pesquisável do C.O.R.E. Você pode sugerir uma biblioteca digital ou um índice acadêmico, implementar e testar uma integração ou melhorar o suporte a buscas e artigos em outros idiomas. Se já tiver uma fonte em mente, abra uma issue com o nome, os tipos de pesquisa que ela cobre e um link para a API ou a documentação de acesso, se houver.

Use as [issues](https://github.com/fabrica-de-inovacao/core-open-library-assistant/issues) para relatar um problema, sugerir um recurso ou corrigir a documentação. Para problemas de busca ou extração, inclua uma consulta reproduzível ou um DOI público, a fonte selecionada e o resultado esperado. Não inclua chaves de API, documentos privados nem dados pessoais.

Ao abrir um pull request, descreva a mudança para quem usa o projeto e como você a verificou. Rode `yarn lint` e `yarn build` para mudanças na aplicação. Se a instalação ou o fluxo de uso mudar, atualize as duas versões do README.

## Licença

O código do projeto é licenciado exclusivamente sob a [GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`). A seção 13 exige que quem operar uma versão modificada ofereça o código-fonte correspondente às pessoas que interagem com essa versão pela rede.

As dependências mantêm suas licenças próprias, incluindo o [PyMuPDF](https://pymupdf.io/licensing) usado pelo worker de extração. Artigos, PDFs e dados obtidos de serviços externos continuam sujeitos às licenças e aos termos de origem.

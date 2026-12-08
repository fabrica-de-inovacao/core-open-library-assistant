# C.O.R.E. AI

**Open, extensible infrastructure for discovering, retrieving, and analyzing scholarly literature, with an initial focus on underrepresented research communities.**

English · [Português (Brasil)](README.pt-BR.md)

C.O.R.E. stands for **Corpus Orchestration & Retrieval Engine**. It connects scholarly sources to a shared workflow for finding papers, retrieving metadata and available full text, and organizing the results for analysis. Its research workspace brings these capabilities together so researchers can build a corpus around a question and trace results back to their sources. AI-assisted synthesis is one application of this infrastructure.

The first focus is research from communities that are underrepresented in major scholarly indexes. The project started with [SBC OpenLib](https://sol.sbc.org.br/), the open-access digital library of the Brazilian Computer Society, to make Brazilian computing research easier to discover. A separate [OpenAlex](https://openalex.org/) search already reaches a wider scholarly index.

**Our goal is to make C.O.R.E. useful to researchers anywhere in the world.** We want to bring together more digital libraries and scholarly indexes across countries, languages, and disciplines. We're looking for open-source contributors to help us get there. [See how to contribute](#contributing).

## From research question to reading list

1. **Search.** Start with a question such as “How do computing courses teach software testing in Brazil?” Review the proposed search terms and run the search against SBC OpenLib or OpenAlex.
2. **Build a corpus.** Add papers by DOI or upload PDFs you have permission to process. Follow extraction progress as metadata and available text are gathered. The worker can use OCR on scanned PDFs; when full text is unavailable, results may be based on abstracts.
3. **Explore and export.** Ask follow-up questions, generate a synthesis based on the collected papers, or inspect citation relationships. Export references as BibTeX or RIS for a reference manager, or as CSV for a spreadsheet. The [export API](src/app/api/export/route.ts) also supports JSON.

C.O.R.E. helps with discovery and synthesis in a literature review. Search coverage depends on the selected source and available documents. Check generated claims and citations against the original papers, and record screening decisions separately if you are conducting a systematic review.

## How it works

- **[Workspace](src/app/workspace) and [API](src/app/api):** Next.js 16, React 19, and TypeScript handle search, chat, authentication, exports, and live progress via server-sent events.
- **[Search and enrichment](src/server/tools):** SBC OpenLib and OpenAlex provide search results. Crossref helps resolve DOIs; Semantic Scholar supplies citation metadata and recommendations where available.
- **[Job orchestration](src/server/queue) and [Python worker](worker):** BullMQ schedules article batches on Redis. A FastAPI service passes article jobs to arq for enrichment, PDF text extraction, and OCR.
- **[Storage](src/server/db):** PostgreSQL and Drizzle store chats, search runs, and article records. pgvector supports similarity search.
- **[AI providers](src/lib/llm/registry.ts):** The AI SDK connects to OpenAI, Google Gemini, and Groq for generation. Embeddings use OpenAI or Google.

## Run locally

You need **Node.js 22** (the version used by the [app Dockerfile](Dockerfile)), **Yarn Classic 1.x**, **Docker**, and a model provider API key for AI features. The steps below use a Bash-compatible shell and an OpenAI key.

### 1. Clone and start the data services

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

### 2. Configure the application

Create a `.env` file in the repository root. The database credentials below are for local development. Replace the placeholders before starting the app.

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

Run `node -p "require('node:crypto').randomBytes(32).toString('base64')"` once for each secret. Keep the encryption key stable if you store provider credentials in the app.

You can use the **anonymous reviewer** sign-in locally. For Google sign-in, set `AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`, and register `http://localhost:3000/api/auth/callback/google` as the OAuth callback URL.

### 3. Migrate the database and start the workspace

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

Open [localhost:3000](http://localhost:3000), sign in, and try an SBC OpenLib search. Check the worker at [localhost:8917/health](http://localhost:8917/health) or run `docker logs core-dev-worker` if extraction stalls. On subsequent runs, use `docker start core-dev-postgres core-dev-redis core-dev-worker`, then `yarn dev`.

OpenAlex requests currently run without an API key and are subject to its [anonymous access limits](https://help.openalex.org/api/authentication). Model providers may receive material used in AI requests and may charge for usage. For self-hosting with Coolify, see the [deployment guide (Portuguese)](COOLIFY_DEPLOY.md).

## Contributing

Help us expand beyond our starting corpus. Suggest a digital library or scholarly index, help build and test a source integration, or improve support for searches and papers in other languages. If you have a source in mind, open an issue with its name, the research it covers, and a link to its API or access documentation if available.

Start with the [issue tracker](https://github.com/fabrica-de-inovacao/core-open-library-assistant/issues) for a bug, feature idea, or documentation correction. For search and extraction bugs, share a reproducible query or public DOI, the selected source, and the expected result. Leave out API keys, private documents, and personal data.

For a pull request, describe the user-facing change and how you verified it. Run `yarn lint` and `yarn build` for application changes, and update both README versions if the setup or workflow changes.

## License

Project code is licensed under the [GNU Affero General Public License v3.0 only](LICENSE) (`AGPL-3.0-only`). Section 13 requires operators of modified versions to offer the corresponding source code to users who interact with those versions over a network.

Dependencies retain their own licenses, including [PyMuPDF](https://pymupdf.io/licensing) in the extraction worker. Papers, PDFs, and data retrieved from external services remain subject to their respective licenses and terms.

# Anhanguera — Sistema Acadêmico Pro

## Stack
- **Frontend**: React + Vite, porta 5000 (`client/`)
- **Backend**: Express.js, porta 3001 (`server/index.js`)
- **Banco de dados**: PostgreSQL (Replit built-in, via `DATABASE_URL`)
- **Workflow**: `npm run dev` → concurrently inicia server (3001) + Vite (5000)

## Tema & Branding
- Instituição: **Anhanguera**
- Logo: `client/public/logo.png` (pirâmide laranja)
- Tema: laranja (`#ea580c`) com branco; sidebar gradiente `#9a3412 → #c2410c → #f97316`
- CSS: `client/src/index.css`

## Banco de Dados — Tabelas
| Tabela | Descrição |
|--------|-----------|
| `students` | Alunos matriculados |
| `candidates` | Candidatos em processo de admissão |
| `employees` | Colaboradores (docentes + administrativos) |
| `courses` | Cursos ativos |
| `classes` | Turmas |
| `subjects` | Disciplinas |
| `grades` | Notas e frequência |
| `library_books` | Acervo da biblioteca |
| `library_loans` | Empréstimos de livros |
| `protocols` | Protocolos administrativos |
| `ombudsman` | Manifestações da ouvidoria |
| `internships` | Estágios dos alunos |
| `contracts` | Contratos institucionais |
| `employee_timesheets` | Ponto eletrônico de colaboradores |
| `payroll` | Folha de pagamento |
| `vestibular` | Processos seletivos |
| `pedagogical_occurrences` | Ocorrências pedagógicas |
| `financial_entries` | Lançamentos financeiros |
| `announcements` | Comunicados e avisos |
| `activity_log` | Log de atividades do sistema |

## Módulos do Sistema
### Painel
- **Dashboard** — KPIs, gráfico de matrículas, eventos próximos, log de atividades
- **Alertas** — Central de alertas críticos, avisos e informativos
- **Comunicados** — Avisos para alunos, professores e colaboradores

### Alunos
- **Admissão** — Funil de admissão, cadastro de candidatos, checklist de docs
- **Cancelamento** — Cancelamentos, trancamentos, motivos e análise
- **Descontos & Bolsas** — PROUNI, bolsas, convênios, aplicação de descontos
- **Todos os Alunos** — Base completa com filtros e busca
- **Notas & Frequência** — Lançamento de notas bimestrais e controle de frequência
- **Estágios** — Gestão de estágios, empresas conveniadas
- **Ocorrências Pedagógicas** — Registro e acompanhamento de ocorrências
- **Vestibular** — Processos seletivos, ENEM, SISU

### Colaboradores (RH)
- **Todos os Colaboradores** — Quadro completo com KPIs de RH
- **Admissão RH** — Formulário completo de admissão + checklist
- **Demissão RH** — Processo de desligamento + cálculo automático de verbas rescisórias
- **Folha de Pagamento** — Geração automática com INSS, IRRF, FGTS, benefícios

### Financeiro
- **Datas Contábeis** — Calendário de vencimentos, histórico de pagamentos
- **Gestão Financeira** — DRE, EBITDA, distribuição por curso
- **Inadimplentes** — Gestão de alunos com parcelas em aberto
- **Contratos** — Contratos com empresas e parceiros

### Documentos
- **Documentação** — Controle de docs por aluno
- **Declarações** — Emissão de declarações (matrícula, histórico, etc.)
- **Protocolo** — Abertura e acompanhamento de protocolos administrativos
- **Ouvidoria** — Manifestações anônimas e identificadas

### Acadêmico
- **Cursos & Turmas** — Grade curricular, avaliação MEC
- **Biblioteca** — Acervo, empréstimos e devoluções
- **Calendário Acadêmico** — Eventos e prazos do semestre
- **Relatórios** — Geração de 12 tipos de relatórios

## Arquivos Principais
- `server/index.js` — Express + pg, todas as rotas API
- `client/src/App.jsx` — Todos os módulos React (arquivo único)
- `client/src/index.css` — Design system completo
- `client/vite.config.js` — Proxy `/api` → `localhost:3001`
- `package.json` — Root com `concurrently`

## API Endpoints Principais
- `GET /api/dashboard/kpis` — KPIs do dashboard
- `GET/POST /api/students` — Alunos
- `GET/POST /api/employees` — Colaboradores
- `GET/POST /api/payroll` — Folha de pagamento
- `POST /api/payroll/generate` — Gerar folha automaticamente
- `GET/POST /api/library/books` — Biblioteca
- `GET/POST /api/library/loans` — Empréstimos
- `GET/POST /api/protocols` — Protocolos
- `GET/POST /api/ombudsman` — Ouvidoria
- `GET/POST /api/internships` — Estágios
- `GET/POST /api/vestibular` — Vestibular
- `GET/POST /api/announcements` — Comunicados
- `GET/POST /api/grades` — Notas
- `GET/POST /api/contracts` — Contratos
- `GET/POST /api/occurrences` — Ocorrências pedagógicas

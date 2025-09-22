# Aquarela Gestão de Fluxo

Sistema completo de gestão empresarial com front-end React/TypeScript e banco de dados Supabase.

## 🚀 Funcionalidades

### Autenticação e Autorização
- ✅ Sistema de login com Supabase Auth
- ✅ Controle de acesso baseado em roles (ADMIN, MANAGER, OPERATOR)
- ✅ Proteção de rotas
- ✅ Verificação automática de sessão
- ✅ Recuperação de senha

### Gestão de Clientes
- ✅ Cadastro, edição e exclusão de clientes
- ✅ Busca por CPF, email e nome
- ✅ Sistema de tags para categorização
- ✅ Histórico de compras
- ✅ Gestão de carnês/parcelas
- ✅ Estatísticas de clientes

### Gestão de Produtos
- ✅ Cadastro, edição e exclusão de produtos
- ✅ Controle de estoque
- ✅ Código de barras único
- ✅ Categorização de produtos
- ✅ Alertas de estoque baixo
- ✅ Estatísticas de produtos

### Sistema de Vendas (PDV)
- ✅ Interface de PDV moderna
- ✅ Busca de produtos por código de barras
- ✅ Múltiplos métodos de pagamento
- ✅ Vinculação com clientes
- ✅ Controle de caixas
- ✅ Cancelamento de vendas

### Gestão de Caixas
- ✅ Abertura e fechamento de caixas
- ✅ Controle de saldo
- ✅ Estatísticas por caixa
- ✅ Histórico de transações
- ✅ Múltiplos caixas simultâneos

### Transações Financeiras
- ✅ Registro de receitas e despesas
- ✅ Categorização de transações
- ✅ Relatórios de fluxo de caixa
- ✅ Filtros por período, categoria e método
- ✅ Estatísticas financeiras

### Dashboard
- ✅ Visão geral do negócio
- ✅ Gráficos e métricas em tempo real
- ✅ Resumo de vendas, clientes e produtos
- ✅ Alertas importantes

## 🛠️ Tecnologias

### Front-end
- **React 18** - Biblioteca UI
- **TypeScript** - Linguagem tipada
- **Vite** - Build tool
- **Tailwind CSS** - Framework CSS
- **Shadcn/ui** - Componentes UI
- **React Router** - Roteamento
- **Supabase** - Backend as a Service
- **React Hook Form** - Formulários
- **Zod** - Validação

### Backend (Supabase)
- **PostgreSQL** - Banco de dados
- **Supabase Auth** - Autenticação
- **Row Level Security (RLS)** - Segurança
- **Edge Functions** - Funções serverless
- **Storage** - Armazenamento de arquivos
- **Realtime** - Atualizações em tempo real

## 📦 Instalação e Configuração

### Pré-requisitos
- Node.js 18+
- Conta no Supabase (gratuita)
- Git

### 1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/aquarela-gestao-fluxo.git
cd aquarela-gestao-fluxo
```

### 2. Configure o Supabase

#### 2.1 Criar Projeto no Supabase
1. Acesse [supabase.com](https://supabase.com)
2. Faça login e clique em "New Project"
3. Preencha os dados:
   - **Name**: `aquarela-gestao`
   - **Database Password**: Crie uma senha forte
   - **Region**: Escolha a região mais próxima
4. Clique em "Create new project"

#### 2.2 Configurar Autenticação
1. No painel do projeto, vá para **Authentication > Settings**
2. Em **Site URL**, adicione: `http://localhost:3000`
3. Em **Redirect URLs**, adicione: `http://localhost:3000/auth/callback`
4. Clique em "Save"

#### 2.3 Obter Credenciais da API
1. Vá para **Settings > API**
2. Copie:
   - **Project URL** (ex: `https://xyz.supabase.co`)
   - **anon public** (chave anônima)

#### 2.4 Criar as Tabelas do Banco
1. Vá para **SQL Editor**
2. Clique em "New query"
3. Cole todo o conteúdo do arquivo `backend/supabase-schema.sql`
4. Clique em "Run"

### 3. Configure o Frontend

#### 3.1 Instalar Dependências
```bash
npm install
```

#### 3.2 Configurar Variáveis de Ambiente
```bash
cp env.example .env
```

Edite o arquivo `.env`:
```env
# Configurações do Supabase
VITE_SUPABASE_URL=https://seu-projeto.supabase.co
VITE_SUPABASE_ANON_KEY=sua_chave_anonima_aqui
```

### 4. Iniciar o Projeto
```bash
npm run dev
```

O projeto estará disponível em `http://localhost:3000`

## 🔐 Usuários de Teste

Após configurar o Supabase, você pode criar usuários de teste:

### Via Supabase Dashboard
1. Vá para **Authentication > Users**
2. Clique em "Add user"
3. Crie os seguintes usuários:

| Email | Senha | Role |
|-------|-------|------|
| admin@aquarela.com | admin123 | admin |
| manager@aquarela.com | manager123 | manager |
| operator@aquarela.com | operator123 | operator |

### Via Aplicação
1. Acesse a aplicação
2. Use a funcionalidade de registro (se disponível)
3. Ou use o SQL para inserir diretamente no banco

## 🌐 Hospedagem

### Opção 1: Netlify (Recomendado)

#### 1. Preparar o Projeto
```bash
# Build do projeto
npm run build
```

#### 2. Configurar Netlify
1. Acesse [netlify.com](https://netlify.com)
2. Faça login e clique em "New site from Git"
3. Conecte seu repositório GitHub
4. Configure:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
   - **Node version**: `18`

#### 3. Configurar Variáveis de Ambiente
1. No painel do Netlify, vá para **Site settings > Environment variables**
2. Adicione:
   - `VITE_SUPABASE_URL`: sua URL do Supabase
   - `VITE_SUPABASE_ANON_KEY`: sua chave anônima

#### 4. Configurar Domínio
1. Vá para **Domain settings**
2. Configure seu domínio personalizado (opcional)
3. Atualize as URLs no Supabase:
   - **Site URL**: `https://seu-site.netlify.app`
   - **Redirect URLs**: `https://seu-site.netlify.app/auth/callback`

### Opção 2: Vercel

#### 1. Preparar o Projeto
```bash
# Build do projeto
npm run build
```

#### 2. Configurar Vercel
1. Acesse [vercel.com](https://vercel.com)
2. Faça login e clique em "New Project"
3. Importe seu repositório GitHub
4. Configure:
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`

#### 3. Configurar Variáveis de Ambiente
1. No painel do Vercel, vá para **Settings > Environment Variables**
2. Adicione:
   - `VITE_SUPABASE_URL`: sua URL do Supabase
   - `VITE_SUPABASE_ANON_KEY`: sua chave anônima

#### 4. Configurar Domínio
1. Vá para **Settings > Domains**
2. Configure seu domínio personalizado (opcional)
3. Atualize as URLs no Supabase:
   - **Site URL**: `https://seu-site.vercel.app`
   - **Redirect URLs**: `https://seu-site.vercel.app/auth/callback`

## 📁 Estrutura do Projeto

```
aquarela-gestao-fluxo/
├── src/
│   ├── components/          # Componentes reutilizáveis
│   ├── contexts/            # Contextos React (Auth, Notifications)
│   ├── hooks/               # Custom hooks
│   ├── lib/                 # Configurações (Supabase)
│   ├── pages/               # Páginas da aplicação
│   ├── services/            # Serviços de API e Supabase
│   └── utils/               # Utilitários
├── public/                  # Arquivos estáticos
├── backend/                 # Backend Node.js (opcional)
│   ├── supabase-schema.sql  # Schema do banco
│   └── SUPABASE_SETUP.md    # Guia de configuração
├── env.example              # Exemplo de variáveis de ambiente
└── package.json
```

## 🔧 Scripts Disponíveis

```bash
npm run dev          # Desenvolvimento com hot reload
npm run build        # Build para produção
npm run preview      # Preview da build
npm run lint         # Linting
```

## 🔒 Segurança

- Autenticação com Supabase Auth
- Row Level Security (RLS) no banco
- Validação de dados com Zod
- Controle de acesso baseado em roles
- Tokens JWT seguros
- HTTPS obrigatório em produção

## 📊 Funcionalidades Avançadas

### Dashboard em Tempo Real
- Métricas atualizadas automaticamente
- Gráficos interativos
- Alertas de estoque baixo
- Resumo de vendas do dia

### Sistema de Notificações
- Notificações toast
- Alertas de erro
- Confirmações de ações
- Feedback visual

### Responsividade
- Interface adaptável para mobile
- Componentes otimizados
- Navegação touch-friendly

### Performance
- Lazy loading de componentes
- Otimização de imagens
- Cache de dados
- Debounce em buscas

## 🚨 Troubleshooting

### Erro: "Invalid API key"
- Verifique se as variáveis de ambiente estão corretas
- Confirme se não há espaços extras

### Erro: "Connection failed"
- Verifique se a URL do Supabase está correta
- Confirme se o projeto está ativo

### Erro: "Table does not exist"
- Execute novamente o `supabase-schema.sql`
- Verifique se não houve erros na execução

### Erro: "RLS policy violation"
- Verifique se as políticas foram criadas
- Confirme se o usuário está autenticado

### Erro: "CORS policy"
- Verifique se as URLs estão configuradas no Supabase
- Confirme se o frontend está rodando na porta correta

## 📞 Suporte

Para suporte:

1. **Documentação Supabase**: [supabase.com/docs](https://supabase.com/docs)
2. **Discord Supabase**: [discord.supabase.com](https://discord.supabase.com)
3. **Issues GitHub**: Abra uma issue no repositório

## ✅ Checklist de Verificação

- [ ] Projeto criado no Supabase
- [ ] Autenticação configurada
- [ ] Credenciais copiadas
- [ ] Tabelas criadas
- [ ] RLS configurado
- [ ] Arquivo .env configurado
- [ ] Frontend rodando
- [ ] Primeiro usuário criado
- [ ] Login funcionando
- [ ] Hospedagem configurada
- [ ] URLs atualizadas no Supabase

## 🎯 Próximos Passos

1. **Configurar Storage**: Para upload de imagens de produtos
2. **Edge Functions**: Para lógica complexa no servidor
3. **Realtime**: Para atualizações em tempo real
4. **Analytics**: Para métricas avançadas
5. **Backup**: Configurar backup automático

---

**Aquarela Gestão de Fluxo** - Sistema completo para gestão empresarial com Supabase 🚀

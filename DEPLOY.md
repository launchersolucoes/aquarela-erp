# 🚀 Guia de Deploy - Aquarela Gestão de Fluxo

Este guia irá te ajudar a fazer o deploy do projeto na Netlify ou Vercel.

## 📋 Pré-requisitos

- ✅ Projeto configurado localmente
- ✅ Supabase configurado e funcionando
- ✅ Conta na Netlify ou Vercel
- ✅ Repositório no GitHub

## 🌐 Deploy na Netlify

### 1. Preparar o Projeto

```bash
# Certifique-se de que tudo está funcionando
npm run build
```

### 2. Conectar ao Netlify

1. Acesse [netlify.com](https://netlify.com)
2. Faça login e clique em **"New site from Git"**
3. Conecte seu repositório GitHub
4. Selecione o repositório do projeto

### 3. Configurar Build

Configure as seguintes opções:

- **Build command**: `npm run build`
- **Publish directory**: `dist`
- **Node version**: `18`

### 4. Configurar Variáveis de Ambiente

1. No painel do Netlify, vá para **Site settings > Environment variables**
2. Adicione as seguintes variáveis:

```
VITE_SUPABASE_URL=https://seu-projeto.supabase.co
VITE_SUPABASE_ANON_KEY=sua_chave_anonima_aqui
```

### 5. Configurar Domínio

1. Vá para **Domain settings**
2. Configure seu domínio personalizado (opcional)
3. Anote a URL do site (ex: `https://seu-site.netlify.app`)

### 6. Atualizar Supabase

1. No painel do Supabase, vá para **Authentication > Settings**
2. Atualize as URLs:
   - **Site URL**: `https://seu-site.netlify.app`
   - **Redirect URLs**: `https://seu-site.netlify.app/auth/callback`

### 7. Fazer Deploy

1. Clique em **"Deploy site"**
2. Aguarde o build completar
3. Teste a aplicação

## 🌐 Deploy na Vercel

### 1. Preparar o Projeto

```bash
# Certifique-se de que tudo está funcionando
npm run build
```

### 2. Conectar ao Vercel

1. Acesse [vercel.com](https://vercel.com)
2. Faça login e clique em **"New Project"**
3. Importe seu repositório GitHub
4. Selecione o repositório do projeto

### 3. Configurar Build

O Vercel deve detectar automaticamente que é um projeto Vite. Se não detectar:

- **Framework Preset**: Vite
- **Build Command**: `npm run build`
- **Output Directory**: `dist`

### 4. Configurar Variáveis de Ambiente

1. No painel do Vercel, vá para **Settings > Environment Variables**
2. Adicione as seguintes variáveis:

```
VITE_SUPABASE_URL=https://seu-projeto.supabase.co
VITE_SUPABASE_ANON_KEY=sua_chave_anonima_aqui
```

### 5. Configurar Domínio

1. Vá para **Settings > Domains**
2. Configure seu domínio personalizado (opcional)
3. Anote a URL do site (ex: `https://seu-site.vercel.app`)

### 6. Atualizar Supabase

1. No painel do Supabase, vá para **Authentication > Settings**
2. Atualize as URLs:
   - **Site URL**: `https://seu-site.vercel.app`
   - **Redirect URLs**: `https://seu-site.vercel.app/auth/callback`

### 7. Fazer Deploy

1. Clique em **"Deploy"**
2. Aguarde o build completar
3. Teste a aplicação

## 🔧 Configurações Avançadas

### Configurar Domínio Personalizado

#### Netlify
1. Vá para **Domain settings**
2. Clique em **"Add custom domain"**
3. Digite seu domínio
4. Configure os registros DNS conforme instruções

#### Vercel
1. Vá para **Settings > Domains**
2. Clique em **"Add Domain"**
3. Digite seu domínio
4. Configure os registros DNS conforme instruções

### Configurar HTTPS

Ambas as plataformas configuram HTTPS automaticamente.

### Configurar Cache

#### Netlify
Adicione ao `netlify.toml`:
```toml
[[headers]]
  for = "/static/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

#### Vercel
O Vercel configura cache automaticamente.

## 🚨 Troubleshooting

### Erro: "Build failed"
- Verifique se todas as dependências estão instaladas
- Confirme se o Node.js 18+ está sendo usado
- Verifique os logs de build para mais detalhes

### Erro: "Environment variables not found"
- Confirme se as variáveis estão configuradas corretamente
- Verifique se os nomes das variáveis estão corretos
- Faça um novo deploy após configurar as variáveis

### Erro: "Supabase connection failed"
- Verifique se as credenciais do Supabase estão corretas
- Confirme se o projeto Supabase está ativo
- Verifique se as URLs estão configuradas no Supabase

### Erro: "Authentication not working"
- Verifique se as URLs estão configuradas no Supabase
- Confirme se o domínio está correto
- Teste a autenticação localmente primeiro

## 📊 Monitoramento

### Netlify
- **Analytics**: Vá para **Analytics** no painel
- **Functions**: Vá para **Functions** para logs
- **Forms**: Vá para **Forms** para submissões

### Vercel
- **Analytics**: Vá para **Analytics** no painel
- **Functions**: Vá para **Functions** para logs
- **Speed Insights**: Vá para **Speed Insights** para performance

## 🔄 Deploy Automático

Ambas as plataformas fazem deploy automático quando você faz push para o branch principal.

### Configurar Branch de Deploy

#### Netlify
1. Vá para **Site settings > Build & deploy**
2. Configure o branch de deploy (geralmente `main` ou `master`)

#### Vercel
1. Vá para **Settings > Git**
2. Configure o branch de produção

## 📈 Performance

### Otimizações Automáticas

- **Code Splitting**: Automático
- **Minificação**: Automática
- **Compressão**: Automática
- **CDN**: Automático

### Monitoramento

- Use o **Lighthouse** para testar performance
- Monitore métricas no painel da plataforma
- Configure alertas para downtime

## 🔒 Segurança

### Headers de Segurança

Ambas as plataformas configuram headers de segurança automaticamente.

### HTTPS

HTTPS é configurado automaticamente e obrigatório.

### Rate Limiting

Configure rate limiting se necessário:

#### Netlify
```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
```

#### Vercel
Configure via `vercel.json`:
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        }
      ]
    }
  ]
}
```

## 📞 Suporte

### Netlify
- **Documentação**: [docs.netlify.com](https://docs.netlify.com)
- **Community**: [community.netlify.com](https://community.netlify.com)
- **Status**: [status.netlify.com](https://status.netlify.com)

### Vercel
- **Documentação**: [vercel.com/docs](https://vercel.com/docs)
- **Community**: [github.com/vercel/vercel/discussions](https://github.com/vercel/vercel/discussions)
- **Status**: [vercel-status.com](https://vercel-status.com)

---

🎉 **Parabéns!** Seu projeto está no ar e funcionando!

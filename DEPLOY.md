# 🚀 Guia de Deploy - Kanban Board

Este guia fornece instruções passo a passo para hospedar sua aplicação Kanban Board gratuitamente na internet usando diferentes plataformas.

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter:
- ✅ Todos os arquivos do projeto Kanban Board
- ✅ Conta no GitHub (para GitHub Pages)
- ✅ Navegador web moderno
- ✅ Conexão com internet

## 🌟 Opção 1: GitHub Pages (Recomendado)

GitHub Pages é uma das formas mais simples e populares de hospedar sites estáticos gratuitamente.

### Passo 1: Criar Conta no GitHub

1. Acesse [github.com](https://github.com)
2. Clique em "Sign up" se não tiver conta
3. Preencha os dados solicitados
4. Verifique seu email

### Passo 2: Criar Novo Repositório

1. **Faça login no GitHub**
2. **Clique no botão "+" no canto superior direito**
3. **Selecione "New repository"**
4. **Configure o repositório**:
   - **Repository name**: `kanban-board` (ou nome de sua preferência)
   - **Description**: `Ferramenta Kanban para organização de tarefas`
   - **Visibilidade**: Public (necessário para GitHub Pages gratuito)
   - **Initialize**: Não marque nenhuma opção adicional
5. **Clique em "Create repository"**

### Passo 3: Upload dos Arquivos

#### Método 1: Interface Web (Mais Simples)

1. **Na página do repositório criado, clique em "uploading an existing file"**
2. **Arraste todos os arquivos** do projeto para a área de upload:
   - `index.html`
   - Pasta `css/` com `styles.css` e `responsive.css`
   - Pasta `js/` com `app.js`, `kanban.js` e `storage.js`
   - `README.md`
   - Outros arquivos do projeto
3. **Adicione uma mensagem de commit**: `Adicionar aplicação Kanban Board`
4. **Clique em "Commit changes"**

#### Método 2: Git Command Line (Para Usuários Avançados)

```bash
# Clone o repositório vazio
git clone https://github.com/SEU_USUARIO/kanban-board.git
cd kanban-board

# Copie todos os arquivos do projeto para esta pasta

# Adicione os arquivos ao Git
git add .
git commit -m "Adicionar aplicação Kanban Board"
git push origin main
```

### Passo 4: Ativar GitHub Pages

1. **No repositório, vá para "Settings"** (aba no topo)
2. **Role para baixo até encontrar "Pages"** no menu lateral
3. **Configure o GitHub Pages**:
   - **Source**: Deploy from a branch
   - **Branch**: main (ou master)
   - **Folder**: / (root)
4. **Clique em "Save"**

### Passo 5: Acessar Sua Aplicação

1. **Aguarde alguns minutos** para o deploy ser processado
2. **GitHub mostrará a URL** da sua aplicação: `https://SEU_USUARIO.github.io/kanban-board`
3. **Clique na URL** para acessar sua aplicação online
4. **Compartilhe o link** com quem desejar!

### Atualizações Futuras

Para atualizar sua aplicação:
1. Modifique os arquivos localmente
2. Faça upload das alterações para o GitHub
3. As mudanças aparecerão automaticamente no site em alguns minutos

---

## 🎯 Opção 2: Netlify

Netlify oferece deploy ainda mais simples com funcionalidades avançadas.

### Passo 1: Preparar Arquivos

1. **Organize todos os arquivos** em uma pasta
2. **Crie um arquivo ZIP** com todo o conteúdo (opcional)

### Passo 2: Deploy via Drag & Drop

1. **Acesse [netlify.com](https://netlify.com)**
2. **Clique em "Get started for free"** se não tiver conta
3. **Na dashboard, encontre a seção "Want to deploy a new site without connecting to Git?"**
4. **Arraste a pasta do projeto** (ou arquivo ZIP) para a área indicada
5. **Aguarde o upload e processamento**

### Passo 3: Configurar Domínio (Opcional)

1. **Após o deploy, clique no nome do site**
2. **Vá em "Site settings" > "Change site name"**
3. **Escolha um nome personalizado**: `meu-kanban-board.netlify.app`
4. **Salve as alterações**

### Passo 4: Acessar Aplicação

1. **Netlify fornecerá uma URL**: `https://meu-kanban-board.netlify.app`
2. **Teste a aplicação** para garantir que tudo funciona
3. **Compartilhe o link**

### Deploy Contínuo (Avançado)

Para atualizações automáticas:
1. **Conecte com repositório Git** (GitHub, GitLab, Bitbucket)
2. **Configure build settings** (deixe em branco para sites estáticos)
3. **Cada push** no repositório atualizará automaticamente o site

---

## ⚡ Opção 3: Vercel

Vercel é outra excelente opção para hospedagem gratuita.

### Passo 1: Instalar CLI (Opcional)

```bash
npm install -g vercel
```

### Passo 2: Deploy via Interface Web

1. **Acesse [vercel.com](https://vercel.com)**
2. **Faça login** com GitHub, GitLab ou Bitbucket
3. **Clique em "New Project"**
4. **Importe repositório** ou faça upload de arquivos
5. **Configure projeto** (deixe configurações padrão)
6. **Clique em "Deploy"**

### Passo 3: Deploy via CLI

```bash
# Na pasta do projeto
vercel

# Siga as instruções no terminal
# Escolha configurações padrão
```

---

## 🔧 Opção 4: Servidor Próprio

Para quem tem servidor próprio ou VPS.

### Requisitos do Servidor

- **Servidor web**: Apache, Nginx, ou similar
- **Acesso SSH/FTP** ao servidor
- **Domínio configurado** (opcional)

### Passo 1: Upload via FTP

```bash
# Usando SCP
scp -r kanban-board/ usuario@servidor.com:/var/www/html/

# Ou use cliente FTP como FileZilla
```

### Passo 2: Configurar Servidor Web

#### Apache (.htaccess)
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.html [QSA,L]
```

#### Nginx
```nginx
server {
    listen 80;
    server_name seudominio.com;
    root /var/www/html/kanban-board;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Cache para arquivos estáticos
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 🛠️ Solução de Problemas

### Problemas Comuns no Deploy

#### Site não carrega
- **Verifique se `index.html` está na raiz**
- **Confirme que todos os arquivos foram enviados**
- **Aguarde alguns minutos** para propagação

#### CSS/JS não carregam
- **Verifique caminhos relativos** nos arquivos
- **Confirme estrutura de pastas** está correta
- **Limpe cache do navegador**

#### Erro 404 em GitHub Pages
- **Verifique se repositório é público**
- **Confirme que GitHub Pages está ativado**
- **Aguarde até 10 minutos** para primeira ativação

#### Funcionalidades não funcionam
- **Abra console do navegador** (F12) para ver erros
- **Verifique se JavaScript está habilitado**
- **Teste em navegador diferente**

### Verificação de Deploy

Para confirmar que tudo está funcionando:

1. ✅ **Página carrega** sem erros
2. ✅ **Layout está correto** em desktop e mobile
3. ✅ **Tarefas de exemplo** aparecem
4. ✅ **Modal de nova tarefa** abre
5. ✅ **Filtros funcionam** corretamente
6. ✅ **Drag and drop** funciona entre colunas
7. ✅ **LocalStorage** salva dados (recarregue página para testar)

---

## 📈 Otimizações Pós-Deploy

### Performance

1. **Minificar arquivos CSS/JS** (para sites com muito tráfego)
2. **Otimizar imagens** se adicionar no futuro
3. **Configurar cache** no servidor
4. **Usar CDN** para arquivos estáticos

### SEO (Opcional)

Adicione ao `<head>` do `index.html`:

```html
<meta name="description" content="Ferramenta Kanban para organização de tarefas - Gratuita e responsiva">
<meta name="keywords" content="kanban, tarefas, organização, produtividade">
<meta property="og:title" content="Kanban Board - Organizador de Tarefas">
<meta property="og:description" content="Organize suas tarefas com esta ferramenta Kanban gratuita">
<meta property="og:type" content="website">
```

### Analytics (Opcional)

Para acompanhar uso da aplicação:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## 🎉 Parabéns!

Sua aplicação Kanban Board agora está online e acessível para qualquer pessoa com o link! 

### Próximos Passos

1. **Teste todas as funcionalidades** no ambiente online
2. **Compartilhe o link** com colegas e amigos
3. **Colete feedback** para melhorias futuras
4. **Considere personalizar** cores e layout
5. **Explore funcionalidades avançadas** mencionadas no README

### Suporte

Se encontrar problemas durante o deploy:
- 📖 Consulte a documentação da plataforma escolhida
- 🔍 Verifique logs de erro no console do navegador
- 💬 Busque ajuda em comunidades de desenvolvedores
- 📧 Entre em contato para suporte técnico

**Boa sorte com seu novo Kanban Board online! 🚀**


# 📋 Kanban Board - Organizador de Tarefas

Uma ferramenta interativa no estilo Kanban para organizar e acompanhar atividades de trabalho, desenvolvida com HTML, CSS e JavaScript vanilla. O sistema oferece interface responsiva, funcionalidades de arrastar e soltar, e persistência automática de dados no navegador.

## 🚀 Características Principais

### ✨ Funcionalidades Core
- **Gestão Completa de Tarefas**: Criar, editar, mover e excluir tarefas com facilidade
- **Sistema Kanban**: Quatro colunas organizacionais (A Fazer, Em Andamento, Aguardando Resposta, Concluído)
- **Drag & Drop**: Arraste tarefas entre colunas para atualizar status instantaneamente
- **Filtros Avançados**: Busca por texto, filtros por prioridade e prazo
- **Persistência Automática**: Dados salvos automaticamente no LocalStorage do navegador
- **Interface Responsiva**: Design adaptável para desktop, tablet e mobile

### 🎨 Design e Usabilidade
- **Visual Moderno**: Interface limpa inspirada no Trello com cores diferenciadas por status
- **Responsividade Total**: Layout adaptativo com breakpoints para diferentes dispositivos
- **Acessibilidade**: Suporte a navegação por teclado e leitores de tela
- **Feedback Visual**: Notificações toast, animações suaves e estados de hover
- **Modo Escuro**: Suporte automático baseado na preferência do sistema

### 🔧 Tecnologias Utilizadas
- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Flexbox, Grid, variáveis CSS e media queries
- **JavaScript ES6+**: Classes, módulos, async/await e APIs modernas
- **LocalStorage API**: Persistência de dados no navegador
- **Drag and Drop API**: Funcionalidade nativa de arrastar e soltar

## 📁 Estrutura do Projeto

```
kanban-board/
├── index.html              # Página principal da aplicação
├── css/
│   ├── styles.css          # Estilos principais
│   └── responsive.css      # Estilos responsivos
├── js/
│   ├── app.js             # Ponto de entrada da aplicação
│   ├── kanban.js          # Classe principal do Kanban
│   └── storage.js         # Sistema de persistência
├── assets/                # Recursos estáticos (futuro)
├── README.md              # Documentação do projeto
└── ESPECIFICACOES.md      # Especificações técnicas detalhadas
```

## 🛠️ Instalação e Uso

### Requisitos
- Navegador web moderno (Chrome 60+, Firefox 55+, Safari 12+, Edge 79+)
- Servidor web local (opcional, mas recomendado)

### Instalação Local

1. **Clone ou baixe o projeto**:
   ```bash
   git clone [URL_DO_REPOSITORIO]
   cd kanban-board
   ```

2. **Abra diretamente no navegador**:
   - Navegue até a pasta do projeto
   - Abra o arquivo `index.html` em seu navegador

3. **Ou use um servidor local** (recomendado):
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   
   # Node.js (com npx)
   npx serve .
   
   # PHP
   php -S localhost:8000
   ```

4. **Acesse a aplicação**:
   - Abra `http://localhost:8000` no navegador

## 📖 Guia de Uso

### Primeiros Passos

Ao abrir a aplicação pela primeira vez, você encontrará tarefas de exemplo já criadas para demonstrar as funcionalidades. Estas tarefas podem ser editadas ou excluídas conforme necessário.

### Criando Tarefas

1. **Clique no botão "Nova Tarefa"** no cabeçalho
2. **Preencha os campos obrigatórios**:
   - **Título**: Nome descritivo da tarefa (máximo 100 caracteres)
   - **Prioridade**: Alta, Média ou Baixa
3. **Campos opcionais**:
   - **Descrição**: Detalhes adicionais (máximo 500 caracteres)
   - **Prazo**: Data limite para conclusão
4. **Clique em "Salvar Tarefa"**

### Editando Tarefas

- **Duplo clique** em qualquer tarefa para abrir o modal de edição
- **Ou clique no ícone de edição** (✏️) no canto superior direito da tarefa
- Modifique os campos desejados e salve as alterações

### Movendo Tarefas

- **Arraste e solte** tarefas entre as colunas para alterar o status
- **Ou edite a tarefa** e altere o campo "Status" no modal

### Sistema de Filtros

#### Busca por Texto
- Digite no campo "Buscar" para filtrar tarefas por título ou descrição
- A busca é realizada em tempo real conforme você digita

#### Filtro por Prioridade
- Selecione "Alta", "Média", "Baixa" ou "Todas" no dropdown de prioridade
- Apenas tarefas com a prioridade selecionada serão exibidas

#### Filtro por Prazo
- **Vencidas**: Tarefas com prazo anterior à data atual
- **Hoje**: Tarefas com prazo para hoje
- **Esta semana**: Tarefas com prazo nos próximos 7 dias
- **Todos**: Exibe todas as tarefas independente do prazo

#### Limpando Filtros
- Clique no botão "Limpar Filtros" para remover todos os filtros ativos

### Atalhos de Teclado

- **Ctrl/Cmd + N**: Criar nova tarefa
- **Ctrl/Cmd + E**: Exportar tarefas
- **Ctrl/Cmd + I**: Importar tarefas
- **Ctrl/Cmd + B**: Criar backup
- **Escape**: Fechar modal aberto

## 🔧 Funcionalidades Avançadas

### Backup e Restauração

#### Exportação de Dados
```javascript
// Via console do navegador
KanbanUtils.exportTasks();
```
- Gera arquivo JSON com todas as tarefas
- Inclui metadados como data de exportação e versão
- Download automático do arquivo

#### Importação de Dados
```javascript
// Via console do navegador
KanbanUtils.importTasks();
```
- Abre seletor de arquivo para importar JSON
- Valida estrutura dos dados antes da importação
- Substitui todas as tarefas atuais

#### Backup Automático
- Backups são criados automaticamente antes de sair da página
- Mantém os 3 backups mais recentes no LocalStorage
- Pode ser acionado manualmente via console

### Informações do Storage
```javascript
// Via console do navegador
KanbanUtils.showStorageInfo();
```
Exibe informações detalhadas sobre:
- Número total de tarefas
- Tamanho dos dados armazenados
- Disponibilidade do LocalStorage
- Data da última atualização

### Limpeza de Dados
```javascript
// Via console do navegador
KanbanUtils.clearAllData();
```
- Remove todas as tarefas e configurações
- Solicita confirmação antes da exclusão
- Ação irreversível

## 🎨 Personalização

### Cores e Temas

O sistema utiliza variáveis CSS para facilitar personalização:

```css
:root {
    /* Cores principais */
    --primary-color: #1976d2;
    --success-color: #4caf50;
    --warning-color: #ff9800;
    --error-color: #f44336;
    
    /* Cores das colunas */
    --todo-color: #e3f2fd;
    --doing-color: #fff3e0;
    --waiting-color: #fce4ec;
    --done-color: #e8f5e8;
}
```

### Adicionando Novas Colunas

Para adicionar uma nova coluna ao Kanban:

1. **Modifique o HTML** em `index.html`:
```html
<div class="kanban-column" data-status="review">
    <div class="column-header">
        <h2 class="column-title">
            <span class="column-icon">🔍</span>
            Em Revisão
        </h2>
        <span class="task-count" id="reviewCount">0</span>
    </div>
    <div class="column-content" id="reviewColumn"></div>
</div>
```

2. **Atualize o JavaScript** em `kanban.js`:
```javascript
this.columns = {
    todo: { name: 'A Fazer', icon: '📝', color: '#e3f2fd' },
    doing: { name: 'Em Andamento', icon: '⚡', color: '#fff3e0' },
    review: { name: 'Em Revisão', icon: '🔍', color: '#f3e5f5' },
    waiting: { name: 'Aguardando Resposta', icon: '⏳', color: '#fce4ec' },
    done: { name: 'Concluído', icon: '✅', color: '#e8f5e8' }
};
```

3. **Adicione estilos CSS** em `styles.css`:
```css
.kanban-column[data-status="review"] {
    border-top: 4px solid #9c27b0;
}
```

## 🌐 Deploy e Hospedagem

### GitHub Pages

1. **Crie um repositório no GitHub**
2. **Faça upload dos arquivos** do projeto
3. **Ative o GitHub Pages**:
   - Vá em Settings > Pages
   - Selecione "Deploy from a branch"
   - Escolha "main" branch e "/ (root)"
4. **Acesse sua aplicação** em `https://seuusuario.github.io/nome-do-repositorio`

### Netlify

1. **Acesse [netlify.com](https://netlify.com)**
2. **Arraste a pasta do projeto** para a área de deploy
3. **Ou conecte com repositório Git**:
   - Clique em "New site from Git"
   - Conecte com GitHub/GitLab/Bitbucket
   - Selecione o repositório
   - Configure build settings (deixe em branco para sites estáticos)
4. **Deploy automático** será realizado

### Vercel

1. **Instale a CLI do Vercel**:
   ```bash
   npm i -g vercel
   ```
2. **Na pasta do projeto, execute**:
   ```bash
   vercel
   ```
3. **Siga as instruções** no terminal
4. **Deploy automático** com URL personalizada

### Servidor Próprio

Para hospedar em servidor próprio:

1. **Faça upload dos arquivos** via FTP/SFTP
2. **Configure o servidor web** (Apache/Nginx)
3. **Exemplo de configuração Nginx**:
```nginx
server {
    listen 80;
    server_name seudominio.com;
    root /caminho/para/kanban-board;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## 🔒 Segurança e Privacidade

### Armazenamento Local
- **Dados permanecem no navegador**: Nenhuma informação é enviada para servidores externos
- **Privacidade total**: Suas tarefas ficam apenas no seu dispositivo
- **Controle completo**: Você pode exportar, importar ou limpar dados a qualquer momento

### Validação de Dados
- **Sanitização de entrada**: Prevenção contra XSS através de escape de HTML
- **Validação de formulários**: Campos obrigatórios e limites de caracteres
- **Tratamento de erros**: Captura e tratamento adequado de exceções

### Limitações do LocalStorage
- **Limite de 5-10MB** por domínio (varia por navegador)
- **Dados podem ser limpos** pelo usuário ou navegador
- **Não sincroniza** entre dispositivos diferentes

## 🐛 Solução de Problemas

### Problemas Comuns

#### Tarefas não aparecem após recarregar
- **Causa**: LocalStorage pode estar desabilitado
- **Solução**: Verifique as configurações de privacidade do navegador

#### Drag and drop não funciona
- **Causa**: JavaScript desabilitado ou navegador muito antigo
- **Solução**: Ative JavaScript e use navegador moderno

#### Layout quebrado em mobile
- **Causa**: CSS não carregou completamente
- **Solução**: Recarregue a página ou limpe cache do navegador

#### Filtros não funcionam
- **Causa**: Erro de JavaScript
- **Solução**: Abra console do navegador (F12) e verifique erros

### Debug e Desenvolvimento

Para desenvolvedores que desejam modificar o código:

1. **Abra as ferramentas de desenvolvedor** (F12)
2. **Console disponível**:
   - `kanban` - Instância principal
   - `kanbanStorage` - Sistema de storage
   - `KanbanUtils` - Utilitários
3. **Logs detalhados** são exibidos no console
4. **Modo desenvolvimento** ativo em localhost

### Relatando Bugs

Se encontrar problemas:

1. **Descreva o comportamento esperado** vs. atual
2. **Inclua passos para reproduzir** o problema
3. **Informe navegador e versão** utilizada
4. **Anexe screenshot** se aplicável
5. **Verifique console** para mensagens de erro

## 🚀 Roadmap e Melhorias Futuras

### Versão 2.0 (Planejada)
- **Sincronização na nuvem**: Backup automático em serviços como Google Drive
- **Colaboração**: Compartilhamento de quadros entre usuários
- **Notificações**: Lembretes de prazos via browser notifications
- **Temas personalizados**: Múltiplas opções de cores e layouts
- **Relatórios**: Gráficos de produtividade e estatísticas

### Versão 2.1 (Planejada)
- **PWA completo**: Instalação como app nativo
- **Modo offline**: Funcionalidade completa sem internet
- **Anexos**: Upload de arquivos nas tarefas
- **Comentários**: Sistema de notas e histórico
- **Integrações**: APIs de calendário e email

### Contribuições

Contribuições são bem-vindas! Para contribuir:

1. **Fork o repositório**
2. **Crie uma branch** para sua feature
3. **Implemente as mudanças** com testes
4. **Documente** as alterações
5. **Abra um Pull Request**

## 📄 Licença

Este projeto está licenciado sob a **MIT License**. Você é livre para:

- ✅ Usar comercialmente
- ✅ Modificar o código
- ✅ Distribuir
- ✅ Usar privadamente

**Condições**:
- Incluir aviso de copyright
- Incluir texto da licença

## 👨‍💻 Autor

**Manus AI** - Assistente de IA especializado em desenvolvimento web

---

## 📞 Suporte

Para dúvidas, sugestões ou problemas:

- 📧 **Email**: [seu-email@exemplo.com]
- 🐛 **Issues**: [Link para issues do GitHub]
- 📖 **Documentação**: Este README.md
- 💬 **Discussões**: [Link para discussões do GitHub]

---

*Desenvolvido com ❤️ usando tecnologias web modernas*


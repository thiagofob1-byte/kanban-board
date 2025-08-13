# Especificações Técnicas - Kanban Board

## Estrutura de Dados

### Tarefa (Task)
```javascript
{
  id: string (UUID),
  titulo: string,
  descricao: string,
  prioridade: 'Alta' | 'Média' | 'Baixa',
  prazo: string (YYYY-MM-DD),
  status: 'todo' | 'doing' | 'waiting' | 'done',
  criadoEm: string (ISO date),
  atualizadoEm: string (ISO date)
}
```

## Colunas do Kanban

1. **A Fazer** (todo) - Cor: #e3f2fd (azul claro)
2. **Em Andamento** (doing) - Cor: #fff3e0 (laranja claro)
3. **Aguardando Resposta** (waiting) - Cor: #fce4ec (rosa claro)
4. **Concluído** (done) - Cor: #e8f5e8 (verde claro)

## Funcionalidades Principais

### 1. Gerenciamento de Tarefas
- Adicionar nova tarefa (modal/formulário)
- Editar tarefa existente (clique duplo no cartão)
- Excluir tarefa (botão de exclusão)
- Mover tarefa entre colunas (drag-and-drop)

### 2. Sistema de Filtros
- Filtro por prioridade (Alta, Média, Baixa, Todas)
- Filtro por prazo (Vencidas, Hoje, Esta semana, Todas)
- Busca por título/descrição

### 3. Persistência de Dados
- Salvar automaticamente no LocalStorage
- Carregar dados ao inicializar a aplicação
- Backup/restore opcional

## Design e Layout

### Responsividade
- Desktop: 4 colunas lado a lado
- Tablet: 2 colunas por linha
- Mobile: 1 coluna por vez (navegação por abas)

### Cores por Prioridade
- Alta: #f44336 (vermelho)
- Média: #ff9800 (laranja)
- Baixa: #4caf50 (verde)

### Interações
- Hover effects nos cartões
- Animações suaves para drag-and-drop
- Feedback visual para ações do usuário
- Loading states quando necessário

## Tecnologias Utilizadas
- HTML5 semântico
- CSS3 com Flexbox/Grid
- JavaScript ES6+ vanilla
- LocalStorage API
- Drag and Drop API

## Estrutura de Arquivos
```
kanban-board/
├── index.html
├── css/
│   ├── styles.css
│   └── responsive.css
├── js/
│   ├── app.js
│   ├── kanban.js
│   └── storage.js
├── assets/
│   └── icons/
└── README.md
```


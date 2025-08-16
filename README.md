# UNES - Site Institucional

## 📌 Visão Geral
Projeto de um site institucional simples, desenvolvido apenas com **HTML**, sem CSS, voltado para iniciantes.  
Este projeto foi criado como parte de um curso, utilizando **tabelas** para estruturar o layout, mesmo sabendo que atualmente essa prática não é recomendada.

## ⚠ Aviso
> Projeto concentra apenas no HTML para estrutura, sem CSS, e é para iniciantes.  
> Nesse projeto foram usadas tabelas para estruturar o layout, mesmo sabendo que não é a prática recomendada atualmente.  
> Isso foi feito porque até o momento foi o conteúdo apresentado no curso.

## 📂 Estrutura de Pastas
```
UNES/
│
├── index.html         → Página inicial da universidade
├── quem_somos.html    → Página com informações sobre a instituição
├── contato.html       → Página de contato com formulário
├── imgs/              → Pasta de imagens (logo, fundo, capa)
│
├── settings.json      → Configurações personalizadas do VS Code
└── extensions.txt     → Lista de extensões recomendadas para o VS Code
```

## 🖥 Descrição das Páginas

### index.html
Página principal com:
- Logo da UNES
- Menu de navegação
- Imagem de capa
- Texto sobre a universidade

### quem_somos.html
Página com:
- Apresentação da universidade
- Lista de 5 motivos para estudar na UNES
- Texto adicional

### contato.html
Página de contato com formulário:
- Campo de e-mail
- Campo de assunto
- Campo de descrição
- Botão de envio

## 🎨 Layout e Estilo
- Fundo das páginas definido pelo atributo `background` no `<body>`
- Uso de tabelas para organizar e centralizar o conteúdo

## ⚙ Extensões Recomendadas (VS Code)
Baseado no arquivo `extensions.txt`:
1. Live Server → Atualização automática no navegador
2. Prettier → Formatação de código
3. Auto Rename Tag → Atualização automática de tags
4. HTML CSS Support → Autocomplete de CSS no HTML
5. IntelliSense for CSS class names → Sugestão de classes CSS
6. Path Intellisense → Autocomplete de caminhos
7. Color Highlight → Visualização de cores no código
8. CSS Peek → Acesso rápido a definições de CSS

## 🚀 Como Executar no VS Code
1. Instalar extensões:
   ```bash
   xargs -n 1 code --install-extension < extensions.txt
   ```
2. Abrir o projeto no VS Code:
   - Arquivo → Abrir Pasta → selecione a pasta do projeto
3. Rodar com Live Server:
   - Clique com o botão direito no `index.html` → "Open with Live Server"

## 📌 Melhorias Futuras
- Substituir tabelas por HTML semântico (`<header>`, `<nav>`, `<main>`, `<footer>`)
- Adicionar CSS externo para estilização
- Implementar responsividade com media queries
- Validar formulário com JavaScript

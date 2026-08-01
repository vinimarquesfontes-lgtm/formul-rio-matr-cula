# 📝 Formulário de Matrícula — Estrelas do Amanhã

Formulário web para matrícula de crianças em uma escola de educação infantil fictícia ("Estrelas do Amanhã"), desenvolvido como projeto de estudo de HTML e CSS.

## 🎯 Sobre o projeto

O formulário reúne, em um único fluxo, as informações necessárias para a matrícula: dados da criança (nome, data de nascimento, sexo, informações médicas, certidão de nascimento), dados dos responsáveis e preferências de atividades extracurriculares (esportes, natação, yoga, etc.), utilizando campos de texto, seleção, upload de arquivo (drag & drop) e opções em radio/checkbox.

## 🛠️ Tecnologias utilizadas

- **HTML5** — estruturação semântica do formulário (fieldsets, legends, inputs nativos de data e arquivo)
- **CSS3** — estilização modularizada por componente (`buttons.css`, `layout.css`, `fields/*.css`)
- **Google Fonts** — tipografia Poppins

## 📁 Estrutura do projeto

```
formul-rio-matr-cula/
├── index.html          # Estrutura do formulário
├── assets/             # Ícones e ilustrações (SVG)
└── styles/
    ├── index.css        # Importação geral dos estilos
    ├── globall.css       # Reset e estilos globais
    ├── layout.css        # Layout da página
    ├── buttons.css        # Estilo dos botões
    └── fields/            # Estilos de cada tipo de campo (input, radio, checkbox, droparea)
```

## ▶️ Como executar

Como é um projeto estático (sem dependências ou build), basta abrir o arquivo `index.html` diretamente no navegador, ou usar uma extensão como o **Live Server** (VS Code) para servir o arquivo localmente.

## 🚧 Status

Projeto voltado à prática de front-end (HTML/CSS), sem integração com backend — o envio do formulário ainda não está conectado a uma API.

## 👤 Autor

Desenvolvido por **Vinicius Marques Fontes** como parte de estudos em desenvolvimento web.

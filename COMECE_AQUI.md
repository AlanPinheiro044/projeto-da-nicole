# 🌱 COMECE AQUI - Agrinho 2026

Bem-vindo ao projeto Agrinho 2026! Este arquivo contém as instruções essenciais para começar.

## ⚡ Início Rápido (5 minutos)

### 1️⃣ Abrir o Site Localmente

**No Windows:**
1. Clique com botão direito na pasta do projeto
2. Selecione "Abrir PowerShell aqui"
3. Digite: `python -m http.server 8000`
4. Abra o navegador em: `http://localhost:8000`

**No Mac/Linux:**
```bash
cd /caminho/para/agrinho-tech-2026
python3 -m http.server 8000
# Abra http://localhost:8000 no navegador
```

### 2️⃣ Publicar no GitHub (15 minutos)

```bash
# 1. Criar repositório no GitHub em github.com/new
# 2. Copiar o link do repositório (ex: https://github.com/seu-usuario/agrinho-tech-2026.git)
# 3. Executar no terminal:

git init
git add .
git commit -m "Projeto Agrinho 2026 - Programação e Agricultura"
git branch -M main
git remote add origin https://github.com/seu-usuario/agrinho-tech-2026.git
git push -u origin main

# 4. No GitHub > Settings > Pages > Source: main > Save
# 5. Seu site estará em: https://seu-usuario.github.io/agrinho-tech-2026
```

## 📁 Arquivos Principais

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Página inicial |
| `conceitos.html` | Conceitos de programação |
| `projetos.html` | Projetos práticos |
| `css/style.css` | Todos os estilos |
| `js/main.js` | Interatividade |
| `README.md` | Documentação completa |
| `GITHUB_SETUP.md` | Guia detalhado para GitHub |

## 🎨 Personalizar o Site

### Mudar Cores
Edite `css/style.css` (linhas 1-18):
```css
:root {
    --primary-color: #2e7d32;      /* Verde - mude para sua cor */
    --secondary-color: #0d47a1;    /* Azul */
    --accent-color: #fdd835;       /* Amarelo */
}
```

### Adicionar Imagens
1. Coloque a imagem em `img/`
2. No HTML: `<img src="img/nome.jpg" alt="descrição">`

### Editar Texto
Abra qualquer `.html` e edite o conteúdo diretamente.

## 📚 Estrutura do Projeto

```
agrinho-tech-2026/
├── index.html              ← Página inicial
├── conceitos.html          ← Aprenda programação
├── projetos.html           ← Veja projetos reais
├── css/style.css           ← Todos os estilos
├── js/main.js              ← Interatividade
├── img/                    ← Imagens
├── README.md               ← Documentação
├── GITHUB_SETUP.md         ← Como publicar
└── COMECE_AQUI.md          ← Este arquivo
```

## 🚀 Próximos Passos

1. **Teste localmente** - Abra no navegador e explore
2. **Personalize** - Mude cores, texto e imagens
3. **Publique** - Siga as instruções do GITHUB_SETUP.md
4. **Compartilhe** - Mostre para amigos e professores
5. **Melhore** - Adicione novos projetos e conteúdo

## ❓ Dúvidas Frequentes

**P: Como adicionar uma nova página?**
R: Crie um novo arquivo `.html` copiando a estrutura do `index.html` e atualize o menu de navegação.

**P: Como mudar o nome do site?**
R: Edite a tag `<title>` em cada arquivo HTML.

**P: Posso usar este site para fins comerciais?**
R: Sim! É código aberto. Apenas mantenha a atribuição.

**P: Como adicionar um formulário que funcione?**
R: Use serviços como Formspree, Basin ou Firebase para processar formulários.

## 🔗 Links Úteis

- [GitHub Pages Docs](https://docs.github.com/en/pages)
- [HTML/CSS/JS Referência](https://developer.mozilla.org/)
- [Font Awesome Icons](https://fontawesome.com/icons)
- [Google Fonts](https://fonts.google.com/)

## 💡 Dicas Profissionais

✅ **Sempre teste em mobile** - Use F12 no navegador para ver como fica em celular
✅ **Mantenha o código limpo** - Use indentação e comentários
✅ **Faça commits frequentes** - Salve seu progresso no Git
✅ **Otimize imagens** - Use compressores online para reduzir tamanho
✅ **Teste em navegadores diferentes** - Chrome, Firefox, Safari, Edge

## 📞 Precisa de Ajuda?

1. Leia o `README.md` para documentação completa
2. Consulte `GITHUB_SETUP.md` para publicação
3. Veja `PROJECT_INFO.txt` para informações técnicas
4. Abra uma issue no GitHub

---

**Parabéns! Você tem tudo que precisa para começar! 🎉**

Desenvolvido com ❤️ para o Projeto Agrinho 2026.

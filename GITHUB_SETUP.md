# 📖 Guia de Publicação no GitHub

Este guia passo a passo vai ajudá-lo a publicar o site Agrinho 2026 no GitHub e colocá-lo online gratuitamente usando GitHub Pages.

## Pré-requisitos

- Conta no GitHub (crie em https://github.com/signup)
- Git instalado no seu computador (baixe em https://git-scm.com)
- Terminal/Prompt de Comando

## 📝 Passo 1: Criar um Repositório no GitHub

1. Acesse [github.com](https://github.com) e faça login
2. Clique no ícone **+** no canto superior direito
3. Selecione **New repository**
4. Preencha os dados:
   - **Repository name**: `agrinho-tech-2026` (ou outro nome de sua preferência)
   - **Description**: "Site educativo sobre programação e agricultura para o Projeto Agrinho 2026"
   - **Visibility**: Selecione **Public**
   - **Initialize this repository with**: Deixe desmarcado
5. Clique em **Create repository**

## 🔑 Passo 2: Configurar Git Localmente

Abra o terminal/prompt de comando e execute:

```bash
# Configurar seu nome e email (use os mesmos da conta GitHub)
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@github.com"
```

## 📤 Passo 3: Fazer Upload do Projeto

Na pasta do projeto (`agrinho-tech-2026`), execute:

```bash
# Inicializar repositório local
git init

# Adicionar todos os arquivos
git add .

# Criar primeiro commit
git commit -m "Inicial: Site Agrinho 2026 com HTML, CSS e JavaScript"

# Adicionar repositório remoto (substitua SEU_USUARIO)
git remote add origin https://github.com/SEU_USUARIO/agrinho-tech-2026.git

# Fazer upload para GitHub
git branch -M main
git push -u origin main
```

## 🌐 Passo 4: Ativar GitHub Pages

1. No repositório GitHub, vá para **Settings**
2. Na barra lateral, clique em **Pages**
3. Em "Source", selecione:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. Clique em **Save**
5. Aguarde alguns minutos e seu site estará em: `https://seu-usuario.github.io/agrinho-tech-2026`

## 🔄 Passo 5: Fazer Atualizações Futuras

Sempre que quiser atualizar o site:

```bash
# Fazer alterações nos arquivos

# Adicionar mudanças
git add .

# Criar um commit descrevendo a mudança
git commit -m "Descrição da mudança"

# Fazer upload
git push origin main
```

## 📝 Exemplos de Mensagens de Commit

```bash
git commit -m "Adicionar página de FAQ"
git commit -m "Corrigir responsividade no mobile"
git commit -m "Atualizar imagens do hero"
git commit -m "Melhorar performance do CSS"
git commit -m "Adicionar novo projeto prático"
```

## 🎯 Comandos Úteis

```bash
# Ver status do repositório
git status

# Ver histórico de commits
git log

# Desfazer último commit (não enviado)
git reset HEAD~1

# Clonar seu repositório em outro lugar
git clone https://github.com/seu-usuario/agrinho-tech-2026.git
```

## 🚀 Publicar em Domínio Personalizado (Opcional)

Se quiser usar um domínio próprio (ex: agrinho2026.com):

1. Compre um domínio em um registrador (GoDaddy, Namecheap, etc)
2. No repositório GitHub > Settings > Pages
3. Em "Custom domain", adicione seu domínio
4. Configure os registros DNS do seu domínio (instruções variam por registrador)

## 🆘 Solução de Problemas

### Erro: "Permission denied (publickey)"

```bash
# Gerar chave SSH
ssh-keygen -t ed25519 -C "seu-email@github.com"

# Adicionar chave ao ssh-agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Copiar a chave pública
cat ~/.ssh/id_ed25519.pub

# Adicionar em GitHub > Settings > SSH and GPG keys > New SSH key
```

### Erro: "fatal: 'origin' does not appear to be a 'git' repository"

```bash
# Verificar remote
git remote -v

# Se não aparecer nada, adicione:
git remote add origin https://github.com/seu-usuario/agrinho-tech-2026.git
```

### Página não aparece em GitHub Pages

1. Verifique se o repositório é **Public**
2. Aguarde 5-10 minutos após ativar Pages
3. Limpe o cache do navegador (Ctrl+Shift+Delete)
4. Verifique se há um arquivo `index.html` na raiz

## 📊 Monitorar Seu Site

- **Visualizações**: GitHub > Insights > Traffic
- **Estatísticas**: GitHub > Insights > Network
- **Alertas**: Configure webhooks para notificações

## 🎓 Próximos Passos

Após publicar, você pode:

1. **Adicionar mais conteúdo**: Crie novas páginas e seções
2. **Melhorar o design**: Experimente novas cores e layouts
3. **Adicionar funcionalidades**: Integre APIs e ferramentas
4. **Coletar feedback**: Use formulários para entender o que os visitantes acham
5. **Otimizar SEO**: Adicione meta tags e conteúdo relevante

## 📚 Recursos Úteis

- [Documentação GitHub Pages](https://docs.github.com/en/pages)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Markdown Guide](https://www.markdownguide.org/)
- [HTML/CSS/JS Referência](https://developer.mozilla.org/)

---

**Parabéns! Seu site está no ar! 🎉**

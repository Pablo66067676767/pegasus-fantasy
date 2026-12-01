# Pegasus Fantasy

Site de apresentação para aluguel de fantasias.

## Contribuições

`main` mantém a versão estável e `develop` recebe as próximas mudanças. Não envie alterações diretamente para essas branches: proponha-as em um pull request (PR) direcionado a `develop`. A mudança só será incorporada depois da revisão e aprovação.

### 1. Faça um fork

No GitHub, abra [o repositório](https://github.com/Pablo66067676767/pegasus-fantasy), clique em **Fork** e depois em **Create fork**. O fork é uma cópia do projeto na sua conta e permite que você publique suas próprias branches.

### 2. Prepare o Git

Se ainda não tiver o Git instalado, instale-o em [git-scm.com](https://git-scm.com/downloads). Configure o nome e o e-mail que serão associados aos seus commits (use um e-mail confirmado na sua conta do GitHub):

```bash
git config --global user.name "Seu nome"
git config --global user.email "seu-email"
```

### 3. Clone seu fork

No seu fork, clique em **Code**, copie a URL HTTPS e use-a no lugar de `SEU-USUARIO`:

   ```bash
   git clone https://github.com/SEU-USUARIO/pegasus-fantasy.git
   cd pegasus-fantasy
   ```

Configure o repositório original como `upstream` e baixe as branches mais recentes:

   ```bash
   git remote add upstream https://github.com/Pablo66067676767/pegasus-fantasy.git
   git fetch upstream
   ```

`origin` aponta para o seu fork; `upstream` aponta para o projeto original.

### 4. Crie uma branch para sua alteração

Comece sempre da versão mais recente de `develop`. Dê à branch um nome curto que explique o trabalho, por exemplo `feature/adiciona-categoria` ou `fix/corrige-menu`:

   ```bash
   git switch -c feature/descricao-da-mudanca upstream/develop
   ```

### 5. Faça e teste as alterações

Edite somente os arquivos necessários. Abra `index.html` no navegador e confira a página, os links e os recursos que você alterou. Verifique também se o layout continua utilizável em telas menores. Não inclua senhas, tokens ou outros dados privados.

Antes de salvar, confira quais arquivos foram alterados:

   ```bash
   git status
   ```

Adicione apenas os arquivos relacionados à sua mudança, crie um commit com uma mensagem clara e envie sua branch para o fork:

   ```bash
   git add caminho/do/arquivo
   git commit -m "Descreva sua mudança"
   git push -u origin feature/descricao-da-mudanca
   ```

Troque `caminho/do/arquivo`, a mensagem e o nome da branch pelos valores correspondentes ao seu trabalho.

### 6. Abra um pull request

No GitHub, abra seu fork. Clique em **Compare & pull request** (ou em **New pull request**) e confira os destinos:

- **base repository:** `Pablo66067676767/pegasus-fantasy`
- **base:** `develop`
- **head repository:** seu fork
- **compare:** sua branch, por exemplo `feature/descricao-da-mudanca`

Escreva um título objetivo e explique o que mudou, por que a mudança é necessária e como você testou. Preencha o checklist exibido no PR. Não escolha `main` como destino.

### 7. Acompanhe a revisão

Aguarde a análise. Se forem pedidos ajustes, faça-os na mesma branch, crie outro commit e envie novamente:

```bash
git add caminho/do/arquivo
git commit -m "Ajusta mudança após revisão"
git push
```

O PR será atualizado automaticamente. Depois da aprovação, a mudança poderá ser incorporada a `develop`.

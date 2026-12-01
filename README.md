# Pegasus Fantasy

Site de apresentação para aluguel de fantasias.

## Contribuições

`main` mantém a versão estável. As contribuições devem ser propostas para `develop` por meio de um pull request (PR); só serão incorporadas depois da revisão e aprovação.

### Passo a passo

1. Faça um fork deste repositório pelo GitHub.
2. Clone o seu fork e configure o repositório original como `upstream`:

   ```bash
   git clone https://github.com/SEU-USUARIO/pegasus-fantasy.git
   cd pegasus-fantasy
   git remote add upstream https://github.com/Pablo66067676767/pegasus-fantasy.git
   git fetch upstream
   ```

3. Crie uma branch a partir de `develop`:

   ```bash
   git switch -c feature/descricao-da-mudanca upstream/develop
   ```

4. Faça as alterações e teste o site no navegador. Antes de enviar, confira se ele continua funcionando em telas menores.
5. Salve e envie a sua branch:

   ```bash
   git add caminho/do/arquivo
   git commit -m "Descreva a mudança"
   git push -u origin feature/descricao-da-mudanca
   ```

6. No GitHub, abra um pull request do seu fork para `develop`. Explique o que mudou, por que mudou e como testou; preencha também o checklist do PR.
7. Aguarde a revisão. Se forem solicitados ajustes, faça novos commits na mesma branch; eles aparecerão no pull request.

# Sialdrill — Painel Executivo

Versão inicial preparada para versionamento no GitHub e publicação controlada.

## Estrutura

- `index.html`: aplicação do painel (HTML, CSS e JavaScript).
- `_headers`: cabeçalhos HTTP recomendados para Cloudflare Pages.
- `.gitignore`: arquivos locais que não devem ser enviados ao Git.

## Executar localmente

Requer Python 3 instalado no Windows.

1. Abra esta pasta no VS Code.
2. Abra **Terminal > Novo Terminal**.
3. Execute:

   ```powershell
   py -m http.server 8000
   ```

4. Acesse http://127.0.0.1:8000

Para encerrar, pressione `Ctrl + C` no terminal.

## Publicação recomendada

Para manter o código privado e controlar quem acessa o painel:

1. Mantenha o repositório do GitHub como **Private**.
2. Conecte o repositório privado a um projeto Cloudflare Pages.
3. Configure o projeto para publicar a partir da branch `main`.
4. Configure **Cloudflare Access** na frente do domínio do painel e autorize somente os e-mails das pessoas que devem acessar.
5. Teste o endereço em uma janela anônima e confirme que aparece a autenticação antes do painel.

**Importante:** repositório privado não significa, automaticamente, site privado. A proteção do site precisa ser configurada no Cloudflare Access (ou em outro serviço de autenticação). Não compartilhe o endereço como se fosse protegido antes de testar a autenticação.

## Limitações funcionais desta versão

Esta entrega preserva o painel e os dados de demonstração que já estavam no `index.html`. A importação de Excel acontece no navegador de cada pessoa:

- O arquivo selecionado não é enviado para um servidor.
- A importação não atualiza automaticamente o navegador dos demais usuários.
- Os dados importados não ficam centralizados nem sincronizados entre pessoas.
- Alguns cartões, tabelas e indicadores do painel ainda são valores fixos da base de referência; a importação atualiza principalmente as séries HDD, VCA e ramais usadas nos gráficos e nos indicadores vinculados a essas séries.

Para que uma única planilha atualize o painel de todos os usuários, será necessária uma próxima etapa com armazenamento centralizado e autenticação (por exemplo, banco de dados/API). Não coloque planilhas confidenciais no repositório Git.

## Segurança e dados

- Não inclua senhas, tokens, chaves de API ou credenciais neste repositório.
- Não inclua planilhas operacionais no Git sem autorização.
- Restrinja o acesso ao site com Cloudflare Access.
- A proteção de acesso deve ser validada antes de compartilhar o link com a equipe.

## Atualização do projeto

Depois de alterar os arquivos:

```powershell
git add .
git commit -m "Atualiza painel executivo"
git push
```

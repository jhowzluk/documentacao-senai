# Atividades de Fixação — Módulo 04: Versionamento e Deploy da Documentação

---

## 1. Importância do Controle de Versão (Git) na Documentação

Utilizar Git e GitHub para gerenciar arquivos de documentação traz inúmeros benefícios:

1. **Rastreabilidade**: É possível saber quem realizou cada alteração na documentação, quando e por quê (através de mensagens de commit).
2. **Trabalho Colaborativo**: Desenvolvedores e redatores técnicos podem trabalhar simultaneamente nas páginas de documentação usando ramificações (*branches*) separadas, integrando as mudanças via Pull Requests (PRs).
3. **Histórico e Reversão**: Se um deploy de documentação for publicado contendo erros conceituais ou vazamento de segredos, é fácil fazer o rollback para um estado funcional anterior.
4. **CI/CD integrado (Docs-like-code)**: Tratar documentação com o mesmo fluxo de trabalho de desenvolvimento de código nos permite criar pipelines automáticos de verificação ortográfica e publicação instantânea.

---

## 2. Inicialização e Commit Inicial

Para criar e versionar a documentação localmente:

```bash
# Inicializa o repositório Git local
git init

# Adiciona todos os arquivos ao estágio de preparação (staging area)
git add .

# Realiza o commit inicial
git commit -m "Initial commit: estrutura base do MkDocs e apostilas"
```

---

## 3. Publicação manual via GitHub Pages

O MkDocs possui suporte nativo para realizar o deploy direto no GitHub Pages utilizando a biblioteca Python correspondente. O comando compila o site Markdown em HTML estático e empurra os arquivos para o branch `gh-pages` remoto:

```bash
mkdocs gh-deploy
```

O site fica imediatamente acessível em: `https://seu-usuario.github.io/seu-repositorio/`

---

## 4. Deploy Contínuo (CI/CD) com GitHub Actions

Configuramos o deploy automático escrevendo o arquivo de workflow `.github/workflows/deploy.yml` na raiz do repositório:

```yaml
name: Deploy MkDocs

on:
  push:
    branches:
      - main # Dispara a automação quando houver push no branch principal

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Código-Fonte
        uses: actions/checkout@v4

      - name: Configurar o Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Instalar Dependências e Tema
        run: |
          pip install mkdocs mkdocs-material

      - name: Compilar e Publicar no GitHub Pages
        run: |
          mkdocs gh-deploy --force
```

Toda vez que realizarmos `git push origin main`, o GitHub Actions fará o build da documentação e publicará a nova versão sem intervenção manual.

---

## 5. Gerenciamento de Múltiplas Versões do Site de Documentação

A melhor prática para publicar documentações com suporte a múltiplas versões (permitindo que o usuário alterne, por exemplo, entre a documentação da versão `v1.0.0`, `v2.0.0` ou `dev` através de um menu de seleção) no MkDocs é utilizando a biblioteca **`mike`**.

### Como funciona o `mike`?
O `mike` gerencia múltiplos diretórios de builds estáticos dentro do branch `gh-pages`, criando uma estrutura organizada.

1. **Instalação**:
   ```bash
   pip install mike
   ```
2. **Integração no `mkdocs.yml`**:
   Adicionar no arquivo de configuração do MkDocs o suporte a versões:
   ```yaml
   extra:
     version:
       provider: mike
   ```
3. **Publicação de uma nova versão**:
   ```bash
   mike deploy v1.0 "Versão estável 1.0" --push --update-aliases
   ```
4. **Definir versão padrão**:
   ```bash
   mike set-default v1.0 --push
   ```
Isso adiciona um menu suspenso de seleção de versões no canto superior direito do tema Material de forma automatizada.

# Atividades de Fixação — Módulo 03: Criação de Documentação com MKDocs

---

## 1. Estrutura de Diretórios Padrão de um Projeto MKDocs

Ao inicializar um projeto (`mkdocs new nome-projeto`), a seguinte estrutura de arquivos é criada:

* **`mkdocs.yml`**: Arquivo de configuração global do projeto. Nele definimos o título do site, temas visuais, ordem dos links de navegação, extensões Markdown e plugins adicionais.
* **`docs/`**: Pasta que abriga todos os arquivos de texto Markdown (`.md`) da documentação, além de mídias (como imagens e vídeos).
* **`docs/index.md`**: Página inicial (home page) padrão que será renderizada ao abrir o site de documentação.

---

## 2. Inclusão da Página `sobre.md` e Configuração de Navegação

Criamos o arquivo `docs/sobre.md` contendo informações gerais do projeto.
Em seguida, configuramos o menu de navegação no `mkdocs.yml`:

```yaml
site_name: Documentação do Meu Projeto

nav:
  - Principal: index.md
  - Quem Somos / Sobre: sobre.md
```

---

## 3. Personalização de Cores do Tema 'Material'

Para personalizar a identidade visual da documentação, configuramos as paletas de cores primária e de destaque no `mkdocs.yml`:

```yaml
theme:
  name: material
  palette:
    # Cor da barra superior e botões principais (teal / verde-azulado)
    primary: teal
    # Cor para links e destaques interativos (orange / laranja)
    accent: orange
```

Testamos essa alteração abrindo o servidor local com `mkdocs serve` para verificar a harmonia visual.

---

## 4. Instalação e Configuração de Plugin de SEO

O plugin de SEO gera automaticamente meta descriptions para cada página, melhorando a indexação nos mecanismos de busca (Google, Bing).

### Passo 1: Instalar o plugin via terminal
```bash
pip install mkdocs-meta-descriptions-plugin
```

### Passo 2: Registrar o plugin no `mkdocs.yml`
```yaml
plugins:
  - search               # Plugin padrão de busca
  - meta-descriptions    # Plugin de SEO instalado
```

### Como ajuda na otimização de busca?
Motores de busca usam as tags `<meta name="description" content="...">` do HTML para exibir resumos nas páginas de resultados de pesquisa. Este plugin varre o primeiro parágrafo de cada página Markdown e o insere automaticamente na tag meta do HTML correspondente, economizando o trabalho de definir descriptions de forma manual em cada arquivo.

---

## 5. Pesquisa e Instalação de Plugin Adicional

Pesquisamos pelo plugin **`mkdocs-git-revision-date-localized-plugin`**, que insere automaticamente a data e o horário da última modificação do arquivo com base no histórico de commits do Git.

### Instalação:
```bash
pip install mkdocs-git-revision-date-localized-plugin
```

### Configuração no `mkdocs.yml`:
```yaml
plugins:
  - search
  - git-revision-date-localized:
      type: datetime
      locale: pt
```

### Melhoria na documentação:
Exibe na parte inferior de cada página um aviso como *"Última atualização: 05 de julho de 2026 às 12:00"*. Isso confere credibilidade à documentação, pois o leitor sabe exatamente se aquela informação é recente ou se pode estar desatualizada.

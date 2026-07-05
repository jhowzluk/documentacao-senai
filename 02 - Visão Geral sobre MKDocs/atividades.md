# Atividades de Fixação — Módulo 02: Visão Geral sobre MKDocs

## 1. O que é o MKDocs e Vantagens
O **MKDocs** é um gerador de sites estáticos otimizado especificamente para a criação de documentações técnicas. Ele funciona processando arquivos de texto em formato **Markdown** e convertendo-os automaticamente em páginas HTML estilizadas.

### Principais vantagens:
1. **Foco no Conteúdo**: Como utiliza Markdown, o redator não precisa misturar tags HTML ou formatações complexas com o texto.
2. **Alta Velocidade**: Por gerar apenas arquivos estáticos (HTML, CSS e JS), a documentação carrega de forma quase instantânea e consome pouquíssimos recursos do servidor de hospedagem.
3. **Pré-visualização em Tempo Real**: Possui um servidor embutido local que atualiza a página automaticamente no navegador a cada modificação nos arquivos Markdown.
4. **Ecossistema Material**: Suporte nativo ao tema *Material for MkDocs*, uma das interfaces de documentação mais conceituadas e polidas do mercado de desenvolvimento.

---

## 2. Instalação e Criação de Projeto

### Passo 1: Instalação do MKDocs via Python/Pip
Com o Python instalado no sistema hospedeiro, execute:
```bash
pip install mkdocs mkdocs-material
```

### Passo 2: Inicializar o novo projeto
```bash
mkdocs new projeto-documentacao
cd projeto-documentacao
```

### Passo 3: Configurar o arquivo `mkdocs.yml` inicial
```yaml
site_name: Documentação do Meu Projeto
theme:
  name: material
```

---

## 3. Exemplo de Página em Markdown
Arquivo `docs/index.md` criado com a seguinte formatação:

```markdown
# Guia Inicial do Sistema

Este é um documento de demonstração de formatação usando Markdown.

## Passos para Início Rápido:
1. Configure as credenciais no arquivo `.env`.
2. Execute a instalação de dependências.
3. Inicialize o servidor em modo de desenvolvimento.

## Exemplo de Código:
```javascript
const server = require('./api');
server.listen(3000, () => console.log('Online na porta 3000'));
\```
```

Para visualizar localmente, rodamos o comando:
```bash
mkdocs serve
```
Acessamos no navegador em: `http://127.0.0.1:8000/`

---

## 4. Personalização do `mkdocs.yml` e Navegação
Modificamos o `mkdocs.yml` adicionando links e definindo o sumário de navegação:

```yaml
site_name: Central de Documentação Técnica
theme:
  name: material

nav:
  - Início: index.md
  - Sobre o Projeto: sobre.md
  - Guia do Desenvolvedor: desenvolvedor.md
```

---

## 5. Como o Markdown facilita a Documentação

O Markdown facilita a criação por ser uma linguagem de marcação leve e de leitura natural, onde a sintaxe de formatação não obscurece a legibilidade do texto puro.

### Três vantagens de utilizar Markdown:
1. **Portabilidade e Versionamento**: Arquivos Markdown são salvos em texto plano (`.md`), sendo ideais para serem versionados no Git (com diffs limpos e fáceis de ler) em comparação com arquivos binários `.docx` ou `.pdf`.
2. **Independência de Plataforma**: O mesmo arquivo Markdown pode ser lido em qualquer terminal, editor simples, visualizado no GitHub ou compilado para HTML/PDF usando geradores de site.
3. **Escrita sem distrações**: O redator técnico não perde tempo ajustando margens, fontes e layouts com o mouse. Ele digita os símbolos diretamente no teclado enquanto escreve.

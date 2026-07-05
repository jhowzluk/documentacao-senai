# Projeto Prático MkDocs — Módulo de Documentação

Este projeto demonstra a aplicação prática da ferramenta **MkDocs** com o tema **Material** para criação e publicação de documentações técnicas interativas.

## 🚀 Como Executar Localmente

### Pré-requisitos
Certifique-se de possuir o **Python** e o gerenciador de pacotes **pip** instalados em seu computador.

### Passo a Passo
1. Instale o MkDocs e o tema Material:
   ```bash
   pip install mkdocs mkdocs-material
   ```
2. Inicie o servidor local para desenvolvimento e pré-visualização em tempo real:
   ```bash
   mkdocs serve
   ```
3. Abra o navegador e acesse a documentação em:
   `http://127.0.0.1:8000`

---

## 📂 Organização Interna
* **`mkdocs.yml`**: Configurações gerais de tema (tema Material na paleta de cores *deep-purple* e *amber*), plugins e navegação.
* **`docs/`**: Conteúdo bruto em formato Markdown.
  * **`docs/guia.md`**: Contém um fluxograma de login interativo renderizado nativamente com **Mermaid**.
  * **`docs/api/`**: Documentação de API REST.
    * **`docs/api/openapi.yaml`**: Especificação OpenAPI v3 contendo o CRUD de produtos (incluindo o endpoint de exclusão `DELETE /produtos/{id}`).
    * **`docs/api/swagger-ui/index.html`**: Carrega dinamicamente a especificação OpenAPI através do Swagger UI via CDN.
* **`deploy-workflow-example.yml`**: Arquivo explicativo de como configurar uma esteira de publicação automática (CI/CD) no GitHub Pages via GitHub Actions.

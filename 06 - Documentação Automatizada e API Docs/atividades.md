# Atividades de Fixação — Módulo 06: Documentação Automatizada e API Docs

As soluções práticas e integradas do Swagger com o OpenAPI estão descritas e implementadas na pasta de laboratório [projeto-mkdocs](../projeto-mkdocs).

---

## 1. Vantagens da Documentação Automatizada de Código

1. **Consistência Única (Single Source of Truth)**: O código e a documentação evoluem juntos. Alterações em rotas ou assinaturas de métodos no código atualizam a documentação na hora do build, eliminando informações defasadas.
2. **Redução do Trabalho Manual**: Evita que os engenheiros gastem horas redigindo arquivos de texto explicando assinaturas de métodos, parâmetros, cabeçalhos ou payloads manualmente.
3. **Interatividade**: Permite testar as chamadas (request/response) de API em tempo real diretamente do navegador (no caso do Swagger UI), servindo como playground de desenvolvimento.
4. **Agilidade no Onboarding**: Desenvolvedores recém-chegados podem entender o contrato de comunicação entre microsserviços imediatamente sem precisar ler o código-fonte de forma exaustiva.

---

## 2. Estrutura OpenAPI para a API de Produtos

Para documentar os recursos (incluindo o endpoint de exclusão de produtos solicitado no Exercício 5), criamos a especificação OpenAPI em [openapi.yaml](../projeto-mkdocs/docs/api/openapi.yaml):

```yaml
openapi: 3.0.0
info:
  title: API de Produtos
  version: 1.0.0
  description: API fictícia para gerenciar os produtos de uma loja.
paths:
  /produtos:
    get:
      summary: Lista todos os produtos
      responses:
        "200":
          description: Lista de produtos retornada com sucesso
    post:
      summary: Cria um novo produto
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/Produto"
      responses:
        "201":
          description: Produto criado
  /produtos/{id}:
    put:
      summary: Atualiza um produto existente
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: Produto atualizado
    delete:
      summary: Exclui um produto (Módulo 06 — Exercício 5)
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "204":
          description: Produto excluído
components:
  schemas:
    Produto:
      type: object
      properties:
        nome:
          type: string
          example: Teclado
        preco:
          type: number
          example: 120.0
```

Esta especificação é consumida e exibida de forma interativa por meio do Swagger UI configurado em [projeto-mkdocs/docs/api/swagger-ui/index.html](../projeto-mkdocs/docs/api/swagger-ui/index.html).

---

## 3. Pesquisa de Outra Ferramenta: Sphinx

O **Sphinx** é uma ferramenta escrita em Python, amplamente utilizada para gerar documentação a partir do código-fonte (especialmente a partir de *docstrings* de arquivos Python).

### Como integrar o Sphinx com o MKDocs?
Para combinar as facilidades de renderização de documentação de código do Sphinx com o layout elegante do MkDocs, existem duas estratégias principais:

1. **Uso de Plugins do MkDocs (Ex: `mkdocstrings`)**:
   O plugin `mkdocstrings` permite importar docstrings de código Python diretamente para páginas do MkDocs de forma automática e integrada, sem a necessidade de rodar o Sphinx de fato:
   ```yaml
   # No mkdocs.yml
   plugins:
     - mkdocstrings
   ```
2. **Build Combinado**:
   Executar o Sphinx para gerar arquivos HTML da API de código em uma pasta de saída específica, e configurar o MkDocs para servir esta pasta estática através de um iframe ou redirecionamento de menu (similar ao que fazemos com o Swagger UI).

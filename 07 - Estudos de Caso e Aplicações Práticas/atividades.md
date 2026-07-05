# Atividades de Fixação — Módulo 07: Estudos de Caso e Aplicações Práticas

---

## 1. Planejamento de Estrutura de Documentação (Projeto Acadêmico: SafeDrop)

### Escopo e Estrutura Geral no MkDocs:
```text
projeto-safedrop/
├── mkdocs.yml
└── docs/
    ├── index.md             # Visão geral da startup e do produto
    ├── instalacao.md        # Como clonar e configurar o banco/backend
    ├── configuracao.md      # Variáveis do .env e chaves JWT
    └── api/
        ├── index.md         # Explicação da arquitetura de endpoints
        └── openapi.yaml     # Especificação Swagger interativa
```

---

## 2. Fluxo de Trabalho Colaborativo em Equipe

Para gerenciar o desenvolvimento da documentação em grupo, adotamos a divisão de responsabilidades integradas via Git:

* **Membro 1 (Setup e Instalação)**: Responsável pelas páginas de instalação local e dependências do sistema.
* **Membro 2 (API e Contrato)**: Responsável pela escrita das especificações de endpoints e OpenAPI.
* **Membro 3 (Manual do Usuário)**: Responsável por escrever o guia passo a passo com telas do sistema.
* **Membro 4 (Revisão e Deploy)**: Responsável por configurar os plugins do `mkdocs.yml`, validar a formatação do Markdown e gerenciar os pipelines de CI/CD.

### Ferramentas de Coordenação:
* Uso de **GitHub Issues** e **Kanban** para designar quem escreve qual página.
* Trabalho em branches de recursos (`feat/docs-install`, `feat/openapi-setup`) para isolar o trabalho em progresso.

---

## 3. Estudo de Caso: Integração MkDocs + Swagger

### Cenário:
Uma Fintech de pagamento eletrônico precisava documentar sua API de pagamentos para desenvolvedores externos (parceiros). A equipe interna mudava os endpoints frequentemente, gerando atrito e bugs de integração com os parceiros por conta de PDFs desatualizados.

### Solução Adotada:
1. **Migração para Docs-Like-Code**: Toda a documentação foi migrada para arquivos Markdown utilizando MkDocs hospedado no GitHub Pages.
2. **Automação de API com Swagger**: A especificação OpenAPI (`openapi.yaml`) foi colocada na mesma pasta da documentação técnica. O arquivo HTML do Swagger UI foi integrado diretamente na barra lateral de navegação do MkDocs.
3. **Pipeline CI/CD**: A cada deploy de código, a especificação da API era gerada pelo framework do backend, atualizada no repositório de documentação e o GitHub Actions publicava a nova versão online em menos de 2 minutos.

---

## 4. Fluxo de Pull Request e Revisão (Review Process)

Estabelecemos o seguinte pipeline de controle de qualidade para alterações na documentação:

1. **Escrita**: O redator cria um branch específico (ex: `docs/corrigir-token-autenticacao`).
2. **Submissão**: Abre um **Pull Request (PR)** apontando para a branch `main`.
3. **Automações (CI)**: O GitHub Actions valida se o comando `mkdocs build` roda com sucesso (evitando que links quebrados ou erros de formatação quebrem a documentação online).
4. **Revisão Humana**: Pelo menos um outro membro do time deve ler as alterações e deixar comentários ou aprovar o PR.
5. **Merge e Deploy**: Após aprovação e aprovação dos testes automatizados, o merge é efetuado e o site é atualizado.

---

## 5. Documentação de API Completa (Swagger + OpenAPI)

A especificação completa contendo os exemplos de parâmetros, requisição e resposta para a API de gerenciamento de produtos está disponível e funcional no arquivo de laboratório [openapi.yaml](../projeto-mkdocs/docs/api/openapi.yaml) e pode ser visualizada interativamente na interface web [index.html](../projeto-mkdocs/docs/api/swagger-ui/index.html).

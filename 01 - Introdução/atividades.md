# Atividades de Fixação — Módulo 01: Introdução à Documentação

## 1. Importância da Documentação Técnica
A documentação técnica serve como a principal fonte de verdade sobre a arquitetura, regras de negócio e funcionamento interno de um sistema. Ela diminui a dependência de desenvolvedores específicos e reduz o custo e o tempo de manutenção do software.
* **Exemplo de uso prático**: Se um desenvolvedor precisar integrar uma nova forma de pagamento (como Pix) a um sistema legado e possuir um diagrama de arquitetura e uma documentação de fluxo de dados, ele poderá realizar a alteração em poucas horas de forma segura. Sem isso, ele precisaria ler milhares de linhas de código antigo e testar empiricamente para entender onde fazer a alteração, aumentando o risco de introduzir novos bugs.

---

## 2. Estrutura de Documentação para API de Produtos

Uma documentação organizada para uma API de cadastro de produtos de e-commerce deve conter:

### A. Visão Geral
* **Base URL**: `https://api.loja.com/v1`
* **Autenticação**: Bearer Token via Header `Authorization: Bearer <token>`

### B. Endpoints de Produtos
* **`GET /produtos`**: Retorna a lista de produtos cadastrados.
* **`POST /produtos`**: Cadastra um novo produto na base.
  * *Request Body (JSON)*: `{ "nome": "String", "preco": Float }`
* **`PUT /produtos/{id}`**: Atualiza os dados de um produto existente com base em seu ID.
* **`DELETE /produtos/{id}`**: Exclui permanentemente um produto pelo ID.

---

## 3. Tutorial: Registro de Conta no E-commerce

Siga o guia passo a passo para se registrar na plataforma:

1. **Acessar a Página de Cadastro**: Abra seu navegador e entre no link `https://www.loja.com/registrar`.
2. **Preencher os Dados Pessoais**:
   * Digite seu **Nome Completo**.
   * Insira um **E-mail válido** (você precisará dele para confirmar a conta).
3. **Definir sua Senha**:
   * Crie uma senha forte de pelo menos **8 caracteres**, contendo letras e números.
4. **Finalizar o Registro**:
   * Leia e aceite os Termos de Uso.
   * Clique no botão **"Criar Minha Conta"**.
5. **Confirmação**: Acesse sua caixa de entrada do e-mail cadastrado e clique no link de validação enviado para liberar o seu acesso.

---

## 4. Boas Práticas na Escrita de Documentação (Exemplo Comparativo)

### Escrita Inadequada (Prolixa, sem formatação e confusa):
> Para conseguir subir os serviços você tem que ir no terminal e digitar o comando docker-compose up, mas antes você precisa conferir se o seu docker desktop está aberto, senão vai dar erro no terminal e o banco de dados mysql não vai funcionar de jeito nenhum e a porta 3306 vai ficar fechada.

### Escrita Adequada (Clara, organizada e concisa):
> ### Inicialização do Banco de Dados
> Antes de iniciar a aplicação, garanta que o **Docker Desktop** esteja em execução.
> 
> Execute o comando abaixo no terminal da raiz do projeto para inicializar o MySQL na porta `3306`:
> ```bash
> docker compose up -d
> ```

---

## 5. Tipos de Documentação e Atualização
* **Documentação Técnica**: Voltada para desenvolvedores e administradores de infraestrutura (diagramas, arquitetura, infraestrutura).
* **Documentação do Usuário**: Guias, tutoriais e manuais voltados para o cliente final utilizar a interface do software.
* **Documentação de API**: Referência técnica descrevendo como sistemas externos podem integrar e fazer chamadas para o software (endpoints, JSON schemas, headers).

### Importância de manter a documentação atualizada:
Um software é um organismo vivo em constante evolução. Manter as documentações defasadas induz desenvolvedores a cometerem erros de integração (API docs desatualizadas), confunde o usuário final que não encontrará as opções descritas nos tutoriais (user docs desatualizadas) e atrasa a manutenção corretiva por dar visões irreais da arquitetura atual (tech docs desatualizadas).

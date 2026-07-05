# Atividades de Fixação — Módulo 05: Práticas de Escrita Técnica

---

## 1. Guia Conciso de Instalação (Exemplo: Git)

### Instalação do Git no Ubuntu/Debian

Abra o terminal do sistema e execute o comando abaixo para instalar o Git:

```bash
sudo apt update && sudo apt install -y git
```

Para verificar se a instalação ocorreu com sucesso, consulte a versão instalada:

```bash
git --version
```

---

## 2. Simplificação e Objetividade (Reescrita de Parágrafo)

### Versão Original (Redundante):
> "O sistema permite que os usuários façam upload de arquivos, que serão armazenados no servidor para que, posteriormente, os administradores possam acessá-los."

### Versão Reescrita (Direta e Objetiva):
> "Os arquivos enviados por usuários serão armazenados no servidor para acesso dos administradores."

---

## 3. Organização de Instruções de Setup

# Setup de Ambiente Node.js

## 1. Instalação e Teste
1. **Instale o Node.js**: Baixe a versão estável recomendada (LTS) no site oficial `https://nodejs.org`.
2. **Verifique a instalação**: Execute o comando abaixo no terminal para confirmar que o Node está operacional:
   ```bash
   node -v
   ```

## 2. Configuração do Projeto
1. **Inicialize o projeto**: Na pasta do seu sistema, inicie o arquivo de manifesto de dependências:
   ```bash
   npm init -y
   ```
2. **Defina as variáveis de ambiente**: Crie um arquivo `.env` na raiz do projeto e configure as credenciais necessárias da aplicação (ex: `PORT=3000`).

---

## 4. Demonstração de Código e Explicação

Abaixo está um exemplo de uma função em **JavaScript (Node.js)** criada para calcular o desconto de uma compra no e-commerce:

```javascript
/**
 * Calcula o valor final de uma compra aplicando um desconto percentual.
 * @param {number} valorOriginal - O preço inicial da compra.
 * @param {number} desconto - O percentual de desconto (ex: 15 para 15%).
 * @returns {number} O preço final com desconto aplicado.
 */
function calcularDesconto(valorOriginal, desconto) {
    if (desconto < 0 || desconto > 100) return valorOriginal;
    const reducao = valorOriginal * (desconto / 100);
    return valorOriginal - reducao;
}

// Exemplo de uso:
const valorFinal = calcularDesconto(100.00, 15);
console.log(`Valor final: R$ ${valorFinal}`); // Saída: Valor final: R$ 85.00
```

### Explicação de uso:
A função `calcularDesconto` recebe o preço bruto da compra e o percentual de desconto. Ela faz uma checagem de integridade (garantindo que o desconto está entre 0% e 100%) e retorna o valor líquido a ser pago pelo cliente. É ideal para uso em microsserviços de carrinho de compras.

---

## 5. Diagrama de Fluxo de Login (Mermaid)

O fluxo abaixo descreve as etapas de autenticação de um usuário no sistema:

```mermaid
flowchart TD
    A[Usuário entra na página de login] --> B[Digita e-mail e senha]
    B --> C[Clica em 'Entrar']
    C --> D{Verificar credenciais na base?}
    D -- Credenciais Corretas --> E[Redireciona para o Painel Principal / Sucesso]
    D -- Credenciais Incorretas --> F[Exibe erro: 'Dados inválidos' / Falha]
    F --> B
```

# Guia do Usuário

Este guia fornece orientações básicas sobre o setup do projeto localmente e o comportamento dos fluxos principais do sistema.

## ⚙️ Instalação Rápida

1. **Instalar Dependências**: Certifique-se de possuir o Python e o pip instalados no sistema hospedeiro. Em seguida, instale as ferramentas necessárias:
   ```bash
   pip install mkdocs mkdocs-material
   ```
2. **Rodar Localmente**: Inicialize o servidor interno do MkDocs para visualizar as alterações em tempo real:
   ```bash
   mkdocs serve
   ```
3. **Acesso**: Abra o navegador e digite o endereço: `http://127.0.0.1:8000`

---

## 🔒 Fluxo de Autenticação (Login)

O diagrama abaixo representa graficamente a sequência de ações efetuadas pelo usuário e pelo backend durante a verificação de credenciais de login no sistema:

```mermaid
flowchart TD
    A[Usuário entra na página de login] --> B[Digita e-mail e senha]
    B --> C[Clica em 'Entrar']
    C --> D{Verificar credenciais no banco?}
    D -- Credenciais válidas --> E[Acesso liberado: Redireciona para o Painel]
    D -- Credenciais inválidas --> F[Exibe erro: 'Usuário ou senha incorretos']
    F --> B
```

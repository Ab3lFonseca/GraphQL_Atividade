# Projeto Educacional - Consumo de API com GraphQL

Este é um projeto simples desenvolvido durante minha graduação, com o objetivo de aprender a **consumir APIs GraphQL** utilizando **HTML, CSS e JavaScript puro**.

O projeto faz requisições à API pública [GraphQL Zero](https://graphqlzero.almansi.me/), que simula o [JSONPlaceholder](https://jsonplaceholder.typicode.com/) em formato **GraphQL**.

---

## 🚀 Funcionalidades

- Buscar lista de usuários de uma API GraphQL fake.
- Renderizar os dados na tela em forma de cards.
- Exibir informações como:
  - Nome
  - Email
  - Telefone
  - Cidade

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (ES6+)**
- **GraphQL** (via [GraphQL Zero](https://graphqlzero.almansi.me/))

---

## 📂 Estrutura do Projeto

```bash
.
├── index.html      # Página principal com botão e renderização dos usuários
├── styles.css      # Estilos básicos para exibir os cards
├── script.js       # Código JS com a query GraphQL e manipulação do DOM
└── README.md       # Este arquivo
▶️ Como Executar
Baixe ou clone este repositório:

bash
Copiar código
git clone https://github.com/seu-usuario/seu-repositorio.git
Abra o arquivo index.html em qualquer navegador moderno.

Clique no botão "Carregar Usuários" para executar a query GraphQL e exibir os resultados na tela.

📖 Exemplo de Query Usada
graphql
Copiar código
query {
  users(options: { paginate: { page: 1, limit: 5 } }) {
    data {
      id
      name
      email
      phone
      address {
        city
      }
    }
  }
}
🎓 Observações
Este projeto tem fins educacionais e foi criado para estudo na graduação.

Não possui backend próprio, apenas consome dados da API pública GraphQL Zero.

É um projeto simples, mas pode ser expandido futuramente para explorar mais recursos do GraphQL.
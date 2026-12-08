# Lost and Found

Sistema web desenvolvido para apoiar a consulta, o cadastro e a localização de objetos achados e perdidos na comunidade acadêmica do Centro Universitário de Barra Mansa (UBM).

## Sobre o projeto

O **Lost and Found** facilita a visualização e o registro de pertences esquecidos ou encontrados nos prédios do campus acadêmico. A interface apresenta filtros por categoria e prédio, listagens com status e tipo de ocorrência, detalhes do item e opção de contato para devolução.

**Aplicação publicada:** https://achadosfac-dgmk7avz.manus.space

- **Público-alvo:** Alunos, professores, funcionários e comunidade acadêmica da UBM.
- **Parceiro extensionista:** Centro Universitário de Barra Mansa (UBM).

## Tecnologias

| Tecnologia | Versão | Finalidade |
|---|---|---|
| TypeScript | 5.x | Linguagem principal tipada |
| React | 18.x | Construção da interface web |
| Tailwind CSS | 3.x | Estilização e layout |
| tRPC | 10.x | Comunicação entre interface e serviços |
| Drizzle ORM | 0.x | Gerenciamento do banco de dados |
| Node.js | 20.x | Ambiente de execução |
| Manus / OAuth | Cloud | Hospedagem e autenticação |

## Pré-requisitos

- Node.js — https://nodejs.org
- npm
- Git — https://git-scm.com

Para verificar as versões instaladas:

```bash
node --version
npm --version
git --version
```

## Instalação

1. Clone o repositório:

```bash
git clone [URL_DO_REPOSITORIO]
cd Lost-and-Found
```

2. Instale as dependências:

```bash
npm install
```

3. Aplique as migrações do banco de dados, quando aplicável:

```bash
npx drizzle-kit push
```

## Configuração

Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

Configure as variáveis de ambiente:

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DATABASE_URL` | Sim | Conexão com o banco de dados |
| `MANUS_PROJECT_ID` | Sim | Identificador do projeto Manus |
| `MANUS_JWT_SECRET` | Sim | Segredo de autenticação |
| `MANUS_OAUTH_API_URL` | Sim | URL do provedor OAuth |

**Importante:** Preencha os valores de acordo com o ambiente de execução. Não compartilhe senhas ou chaves secretas no GitHub.

## Como executar

Para iniciar a aplicação em ambiente de desenvolvimento:

```bash
npm run dev
```

O endereço local será apresentado no terminal.

## Exemplo de uso

1. **Início e busca:** permite selecionar categorias como Caneta, Caderno, Livro, Mochila, Documento, Eletrônico, Chaves e Outros.
2. **Filtros:** permite filtrar os itens por prédio e tipo de ocorrência (Perdidos ou Achados).
3. **Consulta de itens:** apresenta descrição, localização, data e autor da publicação.
4. **Contato para devolução:** disponibiliza informações do autor e opção de contato para facilitar a devolução do objeto.

## Testes

Para executar os testes:

```bash
npm test
```

A validação também pode ser realizada pela execução local e navegação pelas telas da aplicação.

## Estrutura do projeto

```text
Lost-and-Found/
├── client/             # Interface web
├── server/             # Servidor e procedimentos tRPC
├── drizzle/            # Esquema e migrações do banco
├── docs/               # Documentação do projeto
│   └── manual-tecnico-parcial.md
├── .env.example        # Modelo de variáveis
└── README.md           # Documentação principal
```

## Documentação complementar

- [Manual Técnico Parcial](docs/manual-tecnico-parcial.md)
- [Aplicação publicada](https://achadosfac-dgmk7avz.manus.space)

## Equipe

| Integrante | Papel |
|---|---|
| João Alixandre Vigorito | Desenvolvimento / Coordenação |
| Gustavo Almeida | Desenvolvimento Frontend / Interface |
| Bernardo Ezequiel | Desenvolvimento / Banco de Dados |
| Daniel Marques | Desenvolvimento / Documentação |

## Licença

Este projeto utiliza a licença MIT.

---

Projeto desenvolvido na disciplina **Práticas Extensionistas Integradoras III — Engenharia de Software**, UBM, 2026.

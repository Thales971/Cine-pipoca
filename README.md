# Cine Pipocaa (PostgreSQL)

Projeto simples de banco de dados para uma locadora de filmes, contendo:

- Criação das tabelas (`CLIENTES`, `CATEGORIA`, `FILMES`, `LOCACAO`)
- Inserção de dados de exemplo
- Consultas SQL para responder perguntas comuns (filmes por cliente, total gasto, etc.)

## Requisitos

- PostgreSQL (ex.: 13+)
- `psql` (cliente de linha de comando) ou PgAdmin

## Como executar

### Opção A) Via `psql`

1. Crie um banco (opcional, mas recomendado):

```bash
createdb cine_pipocaa
```

2. Rode o script SQL:

```bash
psql -d cine_pipocaa -f "Cine pipocaa.sql"
```

Se você estiver no Windows e o `createdb/psql` não estiver no PATH, use o terminal do PostgreSQL (SQL Shell / psql) ou configure o PATH para a pasta `bin` da instalação.

### Opção B) Via PgAdmin

1. Crie o banco `cine_pipocaa`.
2. Abra o Query Tool.
3. Cole o conteúdo do arquivo `Cine pipocaa.sql` e execute.

## Modelo de dados (resumo)

- `CLIENTES (CLIENTE_ID PK, NOME_CLIENTE, ENDERECO_CLIENTE)`
- `CATEGORIA (CATEGORIA_ID PK, NOME_CATEGORIA)`
- `FILMES (FILMES_ID PK, NOME_FILME, CATEGORIA_ID FK -> CATEGORIA)`
- `LOCACAO (id PK, id_cliente FK -> CLIENTES, id_filme FK -> FILMES, valor)`

Relacionamentos:

- Uma `CATEGORIA` tem vários `FILMES`.
- Um `CLIENTE` pode ter várias `LOCACAO`.
- Um `FILME` pode aparecer em várias `LOCACAO`.

## Consultas incluídas

O arquivo `Cine pipocaa.sql` contém as consultas abaixo:

1. **Filmes alugados por cada cliente**
   - Lista `NOME_CLIENTE` e `NOME_FILME` para cada locação.

2. **Valor total gasto por cliente (ordem decrescente)**
   - Soma `LOCACAO.valor` por cliente e ordena do maior para o menor.

3. **Quantidade de filmes por categoria**
   - Conta quantos filmes existem em cada categoria (inclui categorias sem filmes via `LEFT JOIN`).

4. **Clientes que nunca alugaram filmes**
   - Retorna clientes sem registros na tabela `LOCACAO`.

5. **Filmes que nunca foram alugados**
   - Retorna filmes que não aparecem em nenhuma locação.

6. **Cliente que mais alugou filmes**
   - Retorna o cliente com maior quantidade de locações.

7. **Filmes e suas categorias**
   - Lista cada filme e o nome da sua categoria.

## Observações

- As consultas foram escritas pensando em PostgreSQL.
- Para manter o resultado correto mesmo se existirem clientes com nomes repetidos, o total gasto é agrupado também pelo `CLIENTE_ID`.

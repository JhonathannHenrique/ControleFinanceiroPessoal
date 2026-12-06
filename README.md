# Controle Financeiro Pessoal

Aplicativo Flutter para registrar receitas e despesas e acompanhar o saldo, com banco de dados **SQLite local** acessado pelo ORM **Floor**.

## Funcionalidades

- **Saldo em destaque:** cartão com saldo total, total de receitas e total de despesas, calculados direto no SQLite com uma consulta agregada (`SUM` + `CASE`) via `rawQuery`.
- **Cadastro de lançamentos:** tipo (receita ou despesa), valor, descrição, categoria e data (com seletor de data).
- **Edição:** tocar num lançamento abre o mesmo formulário já preenchido.
- **Exclusão segura:** remoção com diálogo de confirmação e aviso de sucesso.
- **Filtro:** lista por Todos, Receitas ou Despesas.
- **Categorias com cor:** sete categorias padrão (Alimentação, Transporte, Moradia, Salário, Lazer, Saúde e Outros), criadas automaticamente na primeira execução; a cor de cada uma aparece na lista.
- **Atualização em tempo real:** a lista e o saldo reagem a qualquer mudança no banco por meio de `Stream`s do Floor.
- **Tema claro e escuro** alternado por um botão na tela inicial.
- **Validação do formulário:** valor numérico maior que zero, descrição e categoria obrigatórias.

## Telas

| Tela | O que tem |
| --- | --- |
| **Início** | Cartão de saldo (receitas e despesas), filtro por tipo, lista de lançamentos com categoria, data e valor (+/−), botão de tema e botão para novo lançamento |
| **Novo / Editar lançamento** | Seleção de tipo, valor, descrição, categoria e data |

## Modelagem do banco de dados

![Diagrama ER](diagrama_er.png)

Relacionamento **1:N** entre `Categoria` e `Lancamento`:

**Categoria**
- `id`: INTEGER, chave primária com autoincremento
- `nome`: TEXT, obrigatório
- `cor`: TEXT, obrigatório (código hexadecimal da cor)

**Lancamento**
- `id`: INTEGER, chave primária com autoincremento
- `descricao`: TEXT, obrigatório
- `valor`: REAL, obrigatório
- `tipo`: TEXT, obrigatório (`receita` ou `despesa`)
- `data`: TEXT, obrigatório (data no formato ISO-8601, `AAAA-MM-DD`)
- `categoria_id`: INTEGER, chave estrangeira para `Categoria(id)` com exclusão em cascata

Uma categoria pode ter vários lançamentos, e cada lançamento pertence a exatamente uma categoria. As chaves estrangeiras são ativadas com `PRAGMA foreign_keys = ON` na abertura do banco.

## Conceitos de Flutter praticados

- **Persistência local com SQLite** usando o Floor: entidades (`@Entity`), DAOs (`@dao` com `@Query`, `@insert`, `@update`, `@delete`) e geração de código com `build_runner`.
- **Consultas reativas:** DAOs que retornam `Stream<List<Lancamento>>`, consumidos com `StreamBuilder` e `StreamSubscription`.
- **Padrão Repository** (`LancamentoRepository`) separando a interface do acesso aos dados.
- **SQL direto** (`rawQuery`) para o cálculo do saldo.
- **Formulários** com `Form`, validação, `DropdownButtonFormField` e `showDatePicker`.
- **Navegação** com `Navigator.push` entre a lista e o formulário.
- **Estado** com `StatefulWidget`/`setState`, incluindo a troca de tema a partir do widget raiz.
- **Suporte à web:** no navegador o app usa um banco em memória (`inMemoryDatabaseBuilder`); nas demais plataformas, o arquivo `app_database.db`.

## Estrutura do projeto

```
lib/
├── main.dart                          # Abre o banco, cria as categorias padrão e define o tema
├── database/
│   ├── app_database.dart              # Definição do banco Floor
│   ├── app_database.g.dart            # Código gerado pelo floor_generator
│   ├── entities/
│   │   ├── categoria.dart
│   │   └── lancamento.dart
│   └── daos/
│       ├── categoria_dao.dart
│       └── lancamento_dao.dart
├── repositories/
│   └── lancamento_repository.dart     # Acesso aos dados, saldo e categorias padrão
└── screens/
    ├── home_screen.dart               # Saldo, filtro e lista
    └── lancamento_form.dart           # Cadastro e edição
```

## Tecnologias

- [Flutter](https://flutter.dev/) e Dart, Material 3
- [floor](https://pub.dev/packages/floor) e [sqflite](https://pub.dev/packages/sqflite)
- [sqflite_common_ffi_web](https://pub.dev/packages/sqflite_common_ffi_web) e [path](https://pub.dev/packages/path)
- [floor_generator](https://pub.dev/packages/floor_generator) e [build_runner](https://pub.dev/packages/build_runner) (geração de código)

## Como rodar

1. Instale o [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone o repositório e entre na pasta:
   ```bash
   git clone https://github.com/JhonathannHenrique/ControleFinanceiroPessoal.git
   cd ControleFinanceiroPessoal
   ```
3. Instale as dependências:
   ```bash
   flutter pub get
   ```
4. Se alterar entidades ou DAOs, gere de novo o `app_database.g.dart` (o arquivo gerado já está no repositório):
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```
5. Execute o app num emulador ou aparelho:
   ```bash
   flutter run
   ```

---

**Autor:** Jhonathan Henrique · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)

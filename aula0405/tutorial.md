## Tutorial: Diagrama Entidade-Relacionamento (DER) com Mermaid

O Mermaid.js utiliza uma sintaxe baseada em texto para renderizar diagramas automaticamente. Para iniciar qualquer Diagrama Entidade-Relacionamento, a primeira linha do seu código deve ser sempre a declaração do tipo de gráfico: `erDiagram`.

### 1. Criando Entidades
As entidades são declaradas simplesmente digitando o nome delas (recomenda-se usar letras maiúsculas, seguindo as boas práticas de modelagem).

```mermaid
erDiagram
    ALUNO
    DISCIPLINA
```

### 2. Definindo Relacionamentos e Cardinalidades
A mágica acontece quando conectamos as entidades. Em Banco de Dados 1, entender a cardinalidade (1:1, 1:N, N:M) é o ponto crítico. A sintaxe do Mermaid usa "desenhos" feitos com caracteres para representar os pés de galinha (crow's foot).

A estrutura do relacionamento é sempre:
`ENTIDADE_A [cardinalidade_A]--[linha]--[cardinalidade_B] ENTIDADE_B : "Verbo/Ação"`

**Guia de Cardinalidades:**
* `|o` ou `o|` : Zero ou Um
* `||` : Exatamente Um
* `}o` ou `o{` : Zero ou Muitos (N)
* `}|` ou `|{` : Um ou Muitos (N)

**Exemplo prático de relacionamento (1:N):**
Um `CURSO` pode ter muitas `DISCIPLINAS`, mas uma `DISCIPLINA` pertence a apenas um `CURSO`.

```mermaid
erDiagram
    CURSO ||--o{ DISCIPLINA : "possui"
```

### 3. Adicionando Atributos
Para adicionar colunas (atributos) às entidades, abrimos chaves `{}` logo após o nome da entidade. É possível especificar o tipo de dado e o nome do atributo, além de sinalizar chaves primárias (`PK`) e estrangeiras (`FK`).

```mermaid
erDiagram
    ALUNO {
        int id_aluno PK
        string nome
        string email
        date data_nascimento
    }
```

### 4. Exemplo Completo Prático: Sistema Acadêmico
Aqui está um modelo clássico de sala de aula, unindo Entidades, Relacionamentos, Cardinalidades e Atributos. Este exemplo demonstra um cenário onde Professores lecionam Disciplinas, e Alunos se matriculam nelas (gerando uma tabela associativa `MATRICULA` para resolver o N:M).

```mermaid
erDiagram
    PROFESSOR ||--o{ DISCIPLINA : "leciona"
    ALUNO ||--o{ MATRICULA : "realiza"
    DISCIPLINA ||--o{ MATRICULA : "contem"

    PROFESSOR {
        int id_professor PK
        string nome
        string especialidade
    }

    ALUNO {
        int id_aluno PK
        string ra
        string nome
    }

    DISCIPLINA {
        int id_disciplina PK
        string titulo
        int carga_horaria
        int id_professor FK
    }

    MATRICULA {
        int id_matricula PK
        int id_aluno FK
        int id_disciplina FK
        string semestre
    }
```

### Dicas para a Sala de Aula:
* **Teste em tempo real:** Peça para os alunos abrirem o [Mermaid Live Editor](https://mermaid.live/) no navegador. Eles podem digitar o código do lado esquerdo e ver o diagrama se formando instantaneamente do lado direito.
* **Comentários:** É possível adicionar comentários no código usando `%%`. Exemplo: `%% Isso é uma tabela associativa`.
* **Resolução de N:M:** O Mermaid permite fazer o relacionamento N:M direto (`}o--o{`), mas didaticamente, em Banco de Dados 1, é o momento perfeito para exigir que eles modelem a tabela associativa (como a tabela `MATRICULA` no exemplo acima) com suas respectivas Chaves Estrangeiras (`FK`).
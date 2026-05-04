# Sistema Escolar de Exemplo

## Exemplo de aula

Na aula do dia ***04/05/2026*** o professor da disciplina de Banco de Dados I apresentou a ferramenta de linha de código para gerar representações MER, chamada Mermaid

### Exemplo

Para utilizar o Mermaid, usamos inicial três crases seguido da palavra mermaid. Em seguida digitamos a palavra erDiagram para criar um diagrama de entidade e relacionamento.

Neste exemplo temos 04 classes chamadas:
* ALUNO,
* DISCIPLINA,
* CURSO e
* PROFESSOR

```mermaid
erDiagram
    ALUNO {
        int matricula PK
        string nome
        string email
        date data_nascimento
        int id_curso FK
    }
    CURSO {
        int id_curso PK
        string nome
        string descricao
    }
    DISCIPLINA {
        int id_disciplina PK
        string titulo
        int carga_horaria
        int id_curso FK
    }
    PROFESSOR {
        int id_professor PK
        string nome
        string especialidade
        int id_disciplina FK
    }

    CURSO ||--|{ DISCIPLINA : "posssui"
    ALUNO ||--|{ CURSO : "matricula"
    PROFESSOR ||--|{ DISCIPLINA : "leciona"
```
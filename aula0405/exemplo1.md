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
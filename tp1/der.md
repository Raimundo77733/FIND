```mermaid
  erDiagram
    CAMPUS ||..o{ BLOCO : possui
    CAMPUS ||..o{ LOCAL : abriga
    BLOCO ||--o{ ANDAR : tem
    ANDAR |o..o{ LOCAL : contem
    TIPO_LOCAL ||..o{ LOCAL : classifica

    LOCAL ||--o| ESPACO_ACADEMICO : especializa
    LOCAL ||--o| LOCAL_APOIO : especializa
    LOCAL ||--o| ESTACIONAMENTO : especializa

    UNIDADE ||..o{ CURSO : oferece
    CURSO ||--o{ CURSO_ESPACO_ACADEMICO : tem_aulas_em
    ESPACO_ACADEMICO ||--o{ CURSO_ESPACO_ACADEMICO : recebe
    LOCAL ||..o{ SETOR : sedia
    UNIDADE |o..o{ SETOR : agrupa

    CAMPUS {
      int id_campus PK
      string nome
      string endereco
    }
    BLOCO {
      int id_bloco PK
      char letra
      int id_campus FK
    }
    ANDAR {
      int id_bloco PK, FK
      int numero_andar PK "0 = térreo, negativo = subsolo"
    }
    TIPO_LOCAL {
      int id_tipo PK
      string nome
      string categoria "ESPACO_ACADEMICO, LOCAL_APOIO ou ESTACIONAMENTO"
    }
    LOCAL {
      int id_local PK
      string nome
      string codigo
      string status
      string nivel_acessibilidade
      int id_campus FK
      int id_tipo FK
      int id_bloco FK "nullable"
      int numero_andar FK "nullable"
    }
    ESPACO_ACADEMICO {
      int id_local PK, FK
      string descricao
    }
    LOCAL_APOIO {
      int id_local PK, FK
      string descricao
    }
    ESTACIONAMENTO {
      int id_local PK, FK
      int vagas_carro
      int vagas_moto
      int vagas_bicicleta
      int vagas_pcd
      int vagas_idoso
    }
    UNIDADE {
      int id_unidade PK
      string sigla
      string nome
    }
    CURSO {
      int id_curso PK
      string nome
      int id_unidade FK
    }
    CURSO_ESPACO_ACADEMICO {
      int id_curso PK, FK
      int id_espaco PK, FK "referencia ESPACO_ACADEMICO.id_local"
    }
    SETOR {
      int id_setor PK
      string sigla
      string nome_servico
      int id_local FK
      int id_unidade FK "nullable"
    }
```
```mermaid
erDiagram
  CAMPUS ||..o{ BLOCO : possui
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
    int id_bloco PK,FK
    int numero_andar PK
  }
  LOCAL {
    int id_local PK
    string nome
    string codigo
    string status
    string nivel_acessibilidade
    string fonte
    int id_tipo FK
    int id_bloco FK "nullable"
    string nome_andar FK "nullable"
  }
  TIPO_LOCAL {
    int id_tipo PK
    string nome
  }
  ESPACO_ACADEMICO {
    int id_local PK,FK
    string descricao
  }
  LOCAL_APOIO {
    int id_local PK
    string descricao
    int capacidade
  }
  ESTACIONAMENTO {
    int id_local PK
    int vagas_carros
    int vagas_motos
    int vagas_bicicletas
    int vagas_pcd
    int vagas_idosos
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
    int id_local PK, FK
  }
  SETOR {
    int id_setor PK
    string sigla
    string nome_servico
    int id_local FK
    int id_unidade FK "nullable"
  }
```

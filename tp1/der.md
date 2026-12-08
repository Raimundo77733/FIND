```mermaid
erDiagram
  CAMPUS ||..o{ BLOCO : possui
  BLOCO ||--o{ ANDAR : tem
  CAMPUS ||..o{ LOCAL : abriga
  ANDAR |o..o{ LOCAL : contem
  TIPO_LOCAL ||..o{ LOCAL : classifica
  LOCAL ||--o| ESPACO_ACADEMICO : especializa
  LOCAL ||--o| LOCAL_APOIO : especializa
  LOCAL ||--o| ESTACIONAMENTO : especializa
  LOCAL_APOIO }o..o{ BLOCO : ao_lado_de
  BLOCO }o..o{ UNIDADE : abriga
  CURSO }o..o{ UNIDADE : pertence
  LOCAL }o..o{ CURSO : atende
  SETOR }o..o{ BLOCO : funciona_em
  CAMPUS {
    int id_campus PK
    string nome
    string endereco
    string cep
    decimal area_terreno_ha
    decimal area_construida_m2
  }
  BLOCO {
    int id_bloco PK
    char letra
    int id_campus FK
  }
  ANDAR {
    int id_bloco PK
    string nome PK
  }
  LOCAL {
    int id_local PK
    string nome
    string cod_antigo
    string cod_novo
    string status
    string acessivel
    string fonte
    int id_campus FK
    int id_tipo FK
    int id_bloco FK
    string nome_andar FK
  }
  TIPO_LOCAL {
    int id_tipo PK
    string nome
  }
  ESPACO_ACADEMICO {
    int id_local PK
    decimal area
    int capacidade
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
  }
  SETOR {
    int id_setor PK
    string sigla
    string nome
  }
```
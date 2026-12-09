# FIND 
##### Extrair requisitos de informação de um contexto;
# Localização em Grandes Ambientes: Banco de Dados da UFCA (Campus Juazeiro do Norte)

Projeto de banco de dados da disciplina de Engenharia de Software. O banco guarda a organização física do campus de Juazeiro do Norte da UFCA (blocos, andares, salas, setores e estruturas de apoio) para responder, por consulta, **onde fica cada local**.

**Questão de pesquisa:** como um sistema poderia facilitar a orientação de usuários em ambientes de grande porte?

## Escopo

**Dentro do escopo**

- Campus de Juazeiro do Norte, somente.
- Blocos, andares, locais, tipos de local, unidades, cursos e setores administrativos (no nível do bloco).
- Estruturas de apoio: portaria, guarita, recepção, passarela, estacionamentos, quadras, residência acadêmica, refeitório, biblioteca, cantina, mirante e bicicletário.

## Usuários

Os perfis abaixo são atores externos, não entidades do banco.

| Ator | Pode fazer |
|---|---|
| Consulente (visitante, calouro, professor, servidor) | Consultar a localização e as características de um local |
| Responsável pelo cadastro (administração, DINFRA) | Inserir e atualizar blocos, andares, locais e status |

## Fontes de dados

| Fonte | Conteúdo |
|---|---|
| Anexo I, "Estudo Técnico Preliminar: Salas e Laboratórios" | 95 locais: bloco, andar, código, nova numeração, área, capacidade, uso e categoria |
| Mapa do campus (DINFRA) | Blocos A a N, passarelas, portaria, recepção e unidades por bloco |
| Apresentação dos Campi (DINFRA, outubro de 2026) | Endereço e áreas, unidades e setores por bloco, auditórios, estacionamentos e obras |

Observações: Em caso de divergência, a Apresentação da DINFRA vale para blocos, unidades, setores e estruturas. O Anexo I vale para código, considerando apenas os códigos novos que se tornam código no diagrama.

## Requisitos funcionais (consultas)

| Código | O banco deve permitir consultar... | Exemplo |
|---|---|---|
| RF001 | Bloco, andar e tipo de um local pelo nome | "Onde fica o refeitório?" |
| RF002 | Blocos onde ficam os locais de um curso | "Em que bloco ficam as salas de música?" |
| RF003 | Locais de um tipo em um bloco | "Onde fica o laboratório do bloco K?" |
| RF004 | Locais de um andar de um bloco | Subsolo do bloco K |
| RF005 | Locais marcados como acessíveis | Locais acessíveis do bloco K |
| RF006 | Locais interditados ou em obra | Bloco O, novo refeitório, Biblioteca Central |
| RF007 | Níveis de acessibilidade | Cada local tem um nível e pode ser calculado a média do bloco |
| RF008 | Unidades e cursos associados a um bloco | Unidades do bloco A |
| RF009 | Bloco de um setor administrativo e setores de um bloco | "Em que bloco fica a Reitoria?" |
| RF010 | Estacionamentos e suas vagas (carros, motos, bicicletas, pessoas com deficiência, idosos) | "Onde há vagas para pessoas com deficiência?" |

## Regras de negócio

| Código | Regra |
|---|---|
| RN001 | O banco abrange somente o campus de Juazeiro do Norte. |
| RN002 | Todo local pertence a um campus. |
| RN003 | Um bloco pertence a um campus e é identificado por uma letra (A a N, mais o Bloco O, em obra). |
| RN004 | Um bloco possui um ou mais andares (Subsolo, Térreo, 1º, 2º, 3º, Superior, Inferior). Um andar só existe dentro de um bloco. Se a fonte não informa o andar, usa-se "Não informado". |
| RN005 | Um local dentro de bloco pertence a exatamente um andar desse bloco. |
| RN006 | Um local fora de bloco (portaria, guarita, recepção, passarela, estacionamento, quadra, residência acadêmica, mirante, bicicletário e edifícios independentes) não pertence a andar e vincula-se ao campus. |
| RN007 | Um local fora de bloco pode estar "ao lado" de zero ou mais blocos, e um bloco pode ter vários locais ao lado dele. |
| RN008 | A passarela e a recepção estão associadas a todos os blocos que conectam. |
| RN009 | Todo local possui um tipo: sala de aula, laboratório acadêmico, laboratório de informática, auditório, portaria, guarita, recepção, passarela, estacionamento, biblioteca, restaurante universitário, cantina, quadra poliesportiva, residência acadêmica, mirante ou bicicletário. |
| RN010 | Área (m²) e capacidade só se aplicam a salas, laboratórios, auditórios e refeitório, e podem ficar vazias. |
| RN011 | Todo local tem exatamente um status atual: disponível, interditado ou em obra. Não há histórico. |
| RN013 | Todo local tem o atributo "acessível" (sim, não ou a levantar). O padrão é "a levantar", sem inventar dado. |
| RN014 | Um bloco pode abrigar zero ou mais unidades (CCT, IISCA, CCSA e Sede Administrativa), e uma unidade pode ocupar vários blocos. Os blocos F e L abrigam CCT e IISCA. O Bloco O fica sem unidade até a DINFRA informá-la. |
| RN015 | Um curso pode estar ligado a uma ou mais unidades, e uma unidade possui vários cursos. |
| RN016 | Um local pode atender zero ou mais cursos, e um curso pode usar vários locais. |
| RN017 | Um setor administrativo funciona em um ou mais blocos, e um bloco abriga vários setores (a PROAD, por exemplo, consta nos blocos I, J e K). |
| RN018 | Cada estacionamento (E1 a E7) registra as vagas de carros, motos e bicicletas e as vagas reservadas a pessoas com deficiência e a idosos, quando informadas. |

## Requisitos não funcionais

| Código | Requisito |
|---|---|
| RNF001 | O esquema relacional deve estar na 3FN, com demonstração de 1FN → 2FN → 3FN em ao menos uma tabela. |
| RNF002 | Toda tabela tem chave primária, e todo relacionamento usa chave estrangeira. |
| RNF003 | MER e DER devem ser coerentes entre si. |
| RNF004 | O projeto é documentado em repositório público no GitHub. |
| RNF005 | O projeto possui pelo menos 8 entidades. |

## Modelo conceitual proposto


| Entidade | Chave primária | Atributos | Relacionamentos |
|---|---|---|---|
| Campus | id | nome, endereço | possui Blocos (1:N); abriga Locais (1:N) |
| Bloco | id | letra | pertence a um Campus (N:1) |
| Andar | (bloco_id, numero_andar) | numero_andar | identificada pelo Bloco (fraca); 0 = térreo, negativo = subsolo |
| Tipo de Local | id | nome, categoria | classifica os Locais (1:N) |
| Local | id | nome, código, status, nivel_acessibilidade | pertence a um Campus (N:1, obrigatório); tem um Tipo de Local (N:1); pode estar em um Andar (N:1, opcional) |
| Espaço Acadêmico | local_id | descrição | subtipo de Local |
| Local de Apoio | local_id | descrição | subtipo de Local |
| Estacionamento | local_id | vagas_carro, vagas_moto, vagas_bicicleta, vagas_pcd, vagas_idoso | subtipo de Local |
| Unidade | id | sigla, nome | oferece Cursos (1:N); agrupa Setores (1:N) |
| Curso | id | nome | pertence a uma Unidade (N:1) |
| Curso × Espaço Acadêmico | (curso_id, espaco_id) | — | N:M, indica onde o curso tem aulas |
| Setor | id | sigla, nome_serviço | fica em um Local (N:1, obrigatório); pode pertencer a uma Unidade (N:1, opcional) |


## Diagrama Entidade Relacionamento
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
    CURSO ||--o{ CURSO_ESPACO_ACADEMICO : relaciona
    ESPACO_ACADEMICO ||--o{ CURSO_ESPACO_ACADEMICO : recebe
    LOCAL ||..o{ SETOR : pertence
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

## Esquema Relacional

**Legenda:**

- PK: Chave primária.
- FK: Chave estrangeira.
- PK/FK: Campo que exerce as duas funções.
- NN: Campo obrigatório.
- NULL: Campo que pode ficar vazio.


1. CAMPUS

| Atributo  | Tipo de dado | Restrição |
| --------- | ------------ | --------- |
| id_campus | INT          | PK        |
| nome      | VARCHAR(100) | NN        |
| endereco  | VARCHAR(200) |           |

2. BLOCO

| Atributo  | Tipo de dado | Restrição |
| --------- | ------------ | --------- |
| id_bloco  | INT          | PK        |
| letra     | CHAR(1)      | NN        |
| id_campus | INT          | FK, NN    |

3. ANDAR

Como ANDAR é uma entidade fraca, sua identificação depende do bloco ao qual pertence. Portanto, possui uma chave primária composta.

| Atributo     | Tipo de dado | Restrição |
| ------------ | ------------ | --------- |
| id_bloco     | INT          | PK, FK    |
| numero_andar | INT          | PK        |

OBS: `numero_andar` segue a convenção `0` = térreo e valores negativos = subsolo (ex.: `-1` = primeiro subsolo).


4. TIPO_LOCAL

| Atributo  | Tipo de dado | Restrição |
| --------- | ------------ | --------- |
| id_tipo   | INT          | PK        |
| nome      | VARCHAR(100) | NN        |
| categoria | VARCHAR(30)  | NN        |

OBS: `categoria` aceita apenas `ESPACO_ACADEMICO`, `LOCAL_APOIO` ou `ESTACIONAMENTO` e define em qual subtipo (tabelas 6, 7 e 8) o local deve ser especializado.

5. LOCAL


| Atributo             | Tipo de dado | Restrição |
| -------------------- | ------------ | --------- |
| id_local             | INT          | PK        |
| nome                 | VARCHAR(150) | NN        |
| codigo               | VARCHAR(30)  | NULL      |
| status               | VARCHAR(20)  | NN        |
| nivel_acessibilidade | VARCHAR(20)  | NN        |
| id_campus            | INT          | FK, NN    |
| id_tipo              | INT          | FK, NN    |
| id_bloco             | INT          | FK, NULL  |
| numero_andar         | INT          | FK, NULL  |

OBS: `id_bloco` e `numero_andar` são opcionais porque existem locais que ficam fora dos blocos, como estacionamentos, portarias e passarelas. Quando um local pertence a um bloco com andar conhecido, os dois campos devem ser preenchidos conjuntamente (FK composta para ANDAR). Se o bloco é conhecido, mas o andar não, preenche-se apenas `id_bloco` e `numero_andar` fica NULL; nesse caso, `id_bloco` precisa também ter uma FK simples para BLOCO. `numero_andar` nunca é preenchido sem `id_bloco`.

OBS: `codigo` guarda o código vigente do local (ex.: K02-s).



6. ESPACO_ACADEMICO

| Atributo  | Tipo de dado | Restrição |
| --------- | ------------ | --------- |
| id_local  | INT          | PK, FK    |
| descricao | VARCHAR(200) | NULL      |

7. LOCAL_APOIO

| Atributo  | Tipo de dado | Restrição |
| --------- | ------------ | --------- |
| id_local  | INT          | PK, FK    |
| descricao | VARCHAR(200) | NULL      |

8. ESTACIONAMENTO

| Atributo        | Tipo de dado | Restrição |
| --------------- | ------------ | --------- |
| id_local        | INT          | PK, FK    |
| vagas_carro     | INT          | NULL      |
| vagas_moto      | INT          | NULL      |
| vagas_bicicleta | INT          | NULL      |
| vagas_pcd       | INT          | NULL      |
| vagas_idoso     | INT          | NULL      |



9. UNIDADE

| Atributo   | Tipo de dado | Restrição |
| ---------- | ------------ | --------- |
| id_unidade | INT          | PK        |
| sigla      | VARCHAR(20)  |           |
| nome       | VARCHAR(100) | NN        |

10. CURSO

| Atributo   | Tipo de dado | Restrição |
| ---------- | ------------ | --------- |
| id_curso   | INT          | PK        |
| nome       | VARCHAR(100) | NN        |
| id_unidade | INT          | FK, NN    |

11. SETOR

| Atributo     | Tipo de dado | Restrição |
| ------------ | ------------ | --------- |
| id_setor     | INT          | PK        |
| sigla        | VARCHAR(20)  |           |
| nome_servico | VARCHAR(100) | NN        |
| id_local     | INT          | FK, NN    |
| id_unidade   | INT          | FK, NULL  |

OBS: cada linha de SETOR representa o setor/serviço em um local. Um setor que funciona em mais de um local aparece em uma linha por local. `id_unidade` é opcional porque nem todo setor está agrupado em uma unidade.

4. Tabelas associativas (relacionamentos N:M)


12. CURSO_ESPACO_ACADEMICO

Representa os espaços acadêmicos utilizados ou atendidos por determinados cursos.

| Atributo  | Tipo de dado | Restrição |
| --------- | ------------ | --------- |
| id_curso  | INT          | PK, FK    |
| id_espaco | INT          | PK, FK    |

OBS: `id_espaco` referencia `ESPACO_ACADEMICO.id_local`.

12. LOCAL_APOIO_BLOCO

Representa o relacionamento entre locais de apoio e blocos próximos ou conectados.

| Atributo | Tipo de dado | Restrição |
| -------- | ------------ | --------- |
| id_local | INT          | PK, FK    |
| id_bloco | INT          | PK, FK    |


13. BLOCO_UNIDADE

Representa quais unidades estão associadas a cada bloco.

| Atributo   | Tipo de dado | Restrição |
| ---------- | ------------ | --------- |
| id_bloco   | INT          | PK, FK    |
| id_unidade | INT          | PK, FK    |


14. CURSO_UNIDADE

Representa a associação entre cursos e unidades acadêmicas.

| Atributo   | Tipo de dado | Restrição |
| ---------- | ------------ | --------- |
| id_curso   | INT          | PK, FK    |
| id_unidade | INT          | PK, FK    |


15. LOCAL_CURSO

Representa os locais utilizados ou atendidos por determinados cursos.

| Atributo | Tipo de dado | Restrição |
| -------- | ------------ | --------- |
| id_local | INT          | PK, FK    |
| id_curso | INT          | PK, FK    |


16. SETOR_BLOCO

Representa os setores administrativos e os blocos onde funcionam.

| Atributo | Tipo de dado | Restrição |
| -------- | ------------ | --------- |
| id_setor | INT          | PK, FK    |
| id_bloco | INT          | PK, FK    |

## Normalização
1. CAMPUS

| <u>id_campus</u> | nome | id_endereco |
| ---------------- | ---- | ----------- |

2. ENDEREÇO

| <u>id</u> | id_cep | numero |
| --------- | ------ | ------ |

3. CEP

| <u>id_cep</u> | cep | logradouro | bairro | cidade |
| ------------- | --- | ---------- | ------ | ------ |

4. BLOCO

| <u>id_bloco</u> | letra | id_campus |
| --------------- | ----- | --------- |

5. ANDAR

| <u>id_bloco</u> | <u>numero_andar</u> |
| --------------- | ------------------- |

6. TIPO_LOCAL

| <u>id_tipo</u> | categoria |
| -------------- | --------- |

7. LOCAL

| <u>id_local</u> | nome | status | nivel_acessibilidade | id_tipo | id_bloco | numero_andar | codigo_qr |
| --------------- | ---- | ------ | -------------------- | ------- | -------- | ------------ | --------- |

8. ESPACO_ACADEMICO

| <u>id_local</u> | descricao |
| --------------- | --------- |

9. LOCAL_APOIO

| <u>id_local</u> | descricao |
| --------------- | --------- |

10. ESTACIONAMENTO

| <u>id_local</u> | vagas_carro | vagas_moto | vagas_bicicleta | vagas_pcd | vagas_idoso |
| --------------- | ----------- | ---------- | --------------- | --------- | ----------- |

11. UNIDADE

| <u>id_unidade</u> | sigla | nome |
| ----------------- | ----- | ---- |

12. CURSO

| <u>id_curso</u> | nome |
| --------------- | ---- |

13. SETOR

| <u>id_setor</u> | sigla | nome_servico |
| --------------- | ----- | ------------ |

14. CURSO_ESPACO_ACADEMICO

| <u>id_curso</u> | id_local |
| --------------- | -------- |

15. BLOCO_UNIDADE

| <u>id_bloco</u> | id_unidade |
| --------------- | ---------- |

16. CURSO_UNIDADE

| <u>id_curso</u> | id_unidade |
| --------------- | ---------- |

17. SETOR_LOCAL

| <u>id_local</u> | id_setor |
| --------------- | -------- |


##Justificativa da normalização

## Primeira forma normal (1FN)

Para estar na 1FN, a tabela não deve ter atributos compostos nem multivalorados, e cada linha precisa ser identificável. Sem chave primária, a tabela aceita linhas idênticas.

Duas correções foram feitas nesse ponto. `ENDEREÇO` (`id`) e `CEP` (`id_cep`) passaram a ter a chave sublinhada. A antiga tabela 23, `ESPACO_ACADEMICO_CURSO`, não tinha chave e aceitava duplicatas, e foi eliminada porque era a terceira tabela para o mesmo relacionamento.

## Segunda forma normal (2FN)

O modelo nunca teve violação de 2FN, então nenhuma mudança foi necessária para corrigi-la. As alterações apenas mantiveram a conformidade.

`LOCAL` tem chave simples (`id_local`). Ao receber `id_tipo`, `id_bloco`, `numero_andar` e `codigo_qr`, não surge dependência parcial, já que a chave tem uma só coluna. `SETOR_LOCAL`, com chave composta `(id_setor, id_local)`, não tem atributos fora da chave, então também não há o que depender parcialmente. O mesmo vale para `ANDAR` e para as demais tabelas associativas, que têm chave composta e apenas colunas de chave.

## Terceira forma normal (3FN)

Em `ENDEREÇO`, a dependência `id → id_cep → logradouro, bairro, cidade` era transitiva. Essas colunas foram para `CEP`, e `ENDEREÇO` ficou com `(id, id_cep, numero)`. Com `cep` declarado `UNIQUE`, ele se torna chave candidata, e a dependência `cep → logradouro, bairro, cidade` deixa de ser transitiva.

Em `TIPO_LOCAL`, havia dúvida sobre a dependência `nome → categoria`. Retirar `nome` removeu o risco.

O `id_campus` ficou em `BLOCO` e não em `LOCAL`. Em `LOCAL`, teríamos `id_local → id_bloco → id_campus`, que é transitiva. Em `BLOCO`, o campus depende apenas do bloco.

`LOCAL_CODIGO` tinha `id_tipo` e `id_bloco`. Com `id_local` na tabela, `codigo_qr → id_local → id_tipo, id_bloco` seria transitiva, e esses dados já existem em `LOCAL`. O `codigo_qr` foi incorporado a `LOCAL`, onde depende diretamente de `id_local`.

## Mudanças fora das formas normais

Algumas alterações tratam de redundância e integridade, não de normalização.

Três tabelas diziam a mesma coisa sobre curso e espaço acadêmico, e podiam divergir. Sobrou só `CURSO_ESPACO_ACADEMICO`, e `LOCAL_CURSO` e `ESPACO_ACADEMICO_CURSO` foram removidas. `LOCAL_APOIO_BLOCO` saiu porque `LOCAL` já tem `id_bloco`. `SETOR_BLOCO` saiu porque o bloco de um setor se obtém por `SETOR_LOCAL` e `LOCAL`. `BLOCO_CAMPUS` saiu porque `BLOCO` já tem `id_campus`.

Faltavam ligações entre as tabelas. `LOCAL` ganhou `id_tipo`, para se conectar a `TIPO_LOCAL`, e `id_bloco` e `numero_andar`, para indicar onde fica. O `id_bloco` é necessário porque a chave de `ANDAR` é composta e o "andar 2" existe em todo bloco. O código QR, que antes não apontava para nenhum local, passou a ser um atributo de `LOCAL`.

Dois problemas de cardinalidade foram corrigidos. A chave de `SETOR_LOCAL` era só `id_setor`, o que limitava cada setor a um local, e passou a ser composta. A chave de `LOCAL_CODIGO` era `(codigo_qr, id_local)`, o que permitia um QR

## Diagrama depois da normalização

```mermaid
    flowchart TB

    %% ENTIDADES
    CAMPUS[CAMPUS]
    ENDERECO[ENDEREÇO]
    CEP[CEP]
    BLOCO[BLOCO]
    ANDAR[ANDAR]
    TIPO[ TIPO_LOCAL ]
    LOCAL[LOCAL]
    ESPACO[ESPACO_ACADEMICO]
    APOIO[LOCAL_APOIO]
    ESTAC[ESTACIONAMENTO]
    UNIDADE[UNIDADE]
    CURSO[CURSO]
    SETOR[SETOR]

    %% ATRIBUTOS CAMPUS
    CAMPUS_ID(["id_campus (PK)"])
    CAMPUS_NOME(["nome"])
    CAMPUS_IDEND(["id_endereco (FK)"])
    CAMPUS --- CAMPUS_ID
    CAMPUS --- CAMPUS_NOME
    CAMPUS --- CAMPUS_IDEND

    %% ATRIBUTOS ENDERECO
    END_ID(["id (PK)"])
    END_CEP(["id_cep (FK)"])
    END_NUM(["numero"])
    ENDERECO --- END_ID
    ENDERECO --- END_CEP
    ENDERECO --- END_NUM

    %% ATRIBUTOS CEP
    CEP_ID(["id_cep (PK)"])
    CEP_COD(["cep"])
    CEP_LOG(["logradouro"])
    CEP_BAIRRO(["bairro"])
    CEP_CIDADE(["cidade"])
    CEP --- CEP_ID
    CEP --- CEP_COD
    CEP --- CEP_LOG
    CEP --- CEP_BAIRRO
    CEP --- CEP_CIDADE

    %% ATRIBUTOS BLOCO
    BLOCO_ID(["id_bloco (PK)"])
    BLOCO_LETRA(["letra"])
    BLOCO_CAMPUS(["id_campus (FK)"])
    BLOCO --- BLOCO_ID
    BLOCO --- BLOCO_LETRA
    BLOCO --- BLOCO_CAMPUS

    %% ATRIBUTOS ANDAR
    ANDAR_ID(["id_bloco (PK/FK)"])
    ANDAR_NUM(["numero_andar (PK)"])
    ANDAR --- ANDAR_ID
    ANDAR --- ANDAR_NUM

    %% ATRIBUTOS TIPO_LOCAL
    TIPO_ID(["id_tipo (PK)"])
    TIPO_CAT(["categoria"])
    TIPO --- TIPO_ID
    TIPO --- TIPO_CAT

    %% ATRIBUTOS LOCAL
    LOCAL_ID(["id_local (PK)"])
    LOCAL_NOME(["nome"])
    LOCAL_STATUS(["status"])
    LOCAL_ACESS(["nivel_acessibilidade"])
    LOCAL_TIPO(["id_tipo (FK)"])
    LOCAL_BLOCO(["id_bloco (FK)"])
    LOCAL_ANDAR(["numero_andar (FK)"])
    LOCAL_QR(["codigo_qr"])
    LOCAL --- LOCAL_ID
    LOCAL --- LOCAL_NOME
    LOCAL --- LOCAL_STATUS
    LOCAL --- LOCAL_ACESS
    LOCAL --- LOCAL_TIPO
    LOCAL --- LOCAL_BLOCO
    LOCAL --- LOCAL_ANDAR
    LOCAL --- LOCAL_QR

    %% ATRIBUTOS ESPACO
    ESP_ID(["id_local (PK/FK)"])
    ESP_DESC(["descricao"])
    ESPACO --- ESP_ID
    ESPACO --- ESP_DESC

    %% ATRIBUTOS APOIO
    APOIO_ID(["id_local (PK/FK)"])
    APOIO_DESC(["descricao"])
    APOIO --- APOIO_ID
    APOIO --- APOIO_DESC

    %% ATRIBUTOS ESTACIONAMENTO
    EST_ID(["id_local (PK/FK)"])
    EST_CARRO(["vagas_carro"])
    EST_MOTO(["vagas_moto"])
    EST_BIKE(["vagas_bicicleta"])
    EST_PCD(["vagas_pcd"])
    EST_IDOSO(["vagas_idoso"])
    ESTAC --- EST_ID
    ESTAC --- EST_CARRO
    ESTAC --- EST_MOTO
    ESTAC --- EST_BIKE
    ESTAC --- EST_PCD
    ESTAC --- EST_IDOSO

    %% ATRIBUTOS UNIDADE
    UNI_ID(["id_unidade (PK)"])
    UNI_SIGLA(["sigla"])
    UNI_NOME(["nome"])
    UNIDADE --- UNI_ID
    UNIDADE --- UNI_SIGLA
    UNIDADE --- UNI_NOME

    %% ATRIBUTOS CURSO
    CUR_ID(["id_curso (PK)"])
    CUR_NOME(["nome"])
    CURSO --- CUR_ID
    CURSO --- CUR_NOME

    %% ATRIBUTOS SETOR
    SET_ID(["id_setor (PK)"])
    SET_SIGLA(["sigla"])
    SET_NOME(["nome_servico"])
    SETOR --- SET_ID
    SETOR --- SET_SIGLA
    SETOR --- SET_NOME

    %% RELACIONAMENTOS CHEN
    R1{possui endereço}
    R2{localiza-se em}
    R3{possui CEP}
    R4{possui blocos}
    R5{possui andares}
    R6{contém}
    R7{classifica}
    R8{especialização}
    R9{associa curso}
    R10{vincula unidade}
    R11{oferece curso}
    R12{associa setor}

    %% LIGAÇÕES
    CAMPUS ---|1| R1
    R1 ---|N| ENDERECO

    ENDERECO ---|N| R3
    R3 ---|1| CEP

    CAMPUS ---|1| R4
    R4 ---|N| BLOCO

    BLOCO ---|1| R5
    R5 ---|N| ANDAR

    ANDAR ---|1| R6
    R6 ---|N| LOCAL

    TIPO ---|1| R7
    R7 ---|N| LOCAL

    LOCAL --- R8
    R8 --- ESPACO
    R8 --- APOIO
    R8 --- ESTAC

    CURSO ---|N| R9
    R9 ---|N| ESPACO

    BLOCO ---|N| R10
    R10 ---|N| UNIDADE

    CURSO ---|N| R11
    R11 ---|N| UNIDADE

    LOCAL ---|N| R12
    R12 ---|N| SETOR

    %% ESTILOS CHEN
    classDef entidade fill:#dae8fc,stroke:#3672a8,stroke-width:2px,color:#000
    classDef atributo fill:#fff2cc,stroke:#d6a500,stroke-width:1px,color:#000
    classDef relacionamento fill:#f8cecc,stroke:#b85450,stroke-width:2px,color:#000

    class CAMPUS,ENDERECO,CEP,BLOCO,ANDAR,TIPO,LOCAL,ESPACO,APOIO,ESTAC,UNIDADE,CURSO,SETOR entidade
    class CAMPUS_ID,CAMPUS_NOME,CAMPUS_IDEND,END_ID,END_CEP,END_NUM,CEP_ID,CEP_COD,CEP_LOG,CEP_BAIRRO,CEP_CIDADE,BLOCO_ID,BLOCO_LETRA,BLOCO_CAMPUS,ANDAR_ID,ANDAR_NUM,TIPO_ID,TIPO_CAT,LOCAL_ID,LOCAL_NOME,LOCAL_STATUS,LOCAL_ACESS,LOCAL_TIPO,LOCAL_BLOCO,LOCAL_ANDAR,LOCAL_QR,ESP_ID,ESP_DESC,APOIO_ID,APOIO_DESC,EST_ID,EST_CARRO,EST_MOTO,EST_BIKE,EST_PCD,EST_IDOSO,UNI_ID,UNI_SIGLA,UNI_NOME,CUR_ID,CUR_NOME,SET_ID,SET_SIGLA,SET_NOME atributo
    class R1,R2,R3,R4,R5,R6,R7,R8,R9,R10,R11,R12 relacionamento
```


## Amostra mínima de dados

Fontes: Anexo I (Salas e Laboratórios) e Apresentação dos Campi da DINFRA (out/2026). 
Planta Baixa UFCA
Documentos presentes na pasta docs


### Campus

| id_campus | nome | id_endereco |
|---|---|---|
| 1 | Juazeiro do Norte | 1 |

### ENDERECO
| id | id_cep | numero |
|---|---|---|
| 1 | 1 | 1639 |

### CEP
| id_cep | cep | logradouro | bairro | cidade |
|---|---|---|---|---|
| 1 | 63048-080 | Av. Tenente Raimundo Rocha | Cidade Universitária | Juazeiro do Norte |
### Bloco

| id_bloco | letra | id_campus |
|---|---|---|
| 1 | A | 1 |
| 2 | B | 1 |
| 6 | F | 1 |
| 7 | G | 1 |
| 8 | H | 1 |
| 9 | I | 1 |
| 10 | J | 1 |
| 11 | K | 1 |
| 12 | L | 1 |
| 15 | O | 1 |

### Andar (entidade fraca de Bloco)

`numero_andar`: 0 = térreo, negativo = subsolo.

| id_bloco | numero_andar |
|---|---|
| 7 | -1 |
| 9 | 1 |
| 11 | -1 |
| 11 | 0 |
| 11 | 3 |

### Tipo_Local

| id_tipo | nome | categoria |
|---|---|---|
| 1 | Sala de aula | ESPACO_ACADEMICO |
| 2 | Laboratório acadêmico | ESPACO_ACADEMICO |
| 3 | Laboratório de informática | ESPACO_ACADEMICO |
| 4 | Auditório | ESPACO_ACADEMICO |
| 5 | Recepção | LOCAL_APOIO |
| 6 | Passarela | LOCAL_APOIO |
| 7 | Estacionamento | ESTACIONAMENTO |
| 8 | Restaurante universitário | LOCAL_APOIO |
| 9 | Área administrativa | LOCAL_APOIO |

### Local

| id_local | nome | status | nivel_acessibilidade | id_tipo | id_campus | id_bloco | numero_andar | codigo_qr |
|---|---|---|---|---|---|---|---|---|
| 1 | Lab. de Informática K02-s | disponível | a levantar | 3 | 1 | 11 | -1 | NULL |
| 2 | Sala K03 | disponível | a levantar | 1 | 1 | 11 | 0 | NULL |
| 3 | Sala K301 (pós-graduação) | disponível | a levantar | 1 | 1 | 11 | 3 | NULL |
| 4 | Lab. de Ensino de Música | disponível | a levantar | 2 | 1 | 7 | -1 | NULL |
| 5 | Estúdio de TV | disponível | a levantar | 2 | 1 | 8 | NULL | NULL |
| 6 | Auditório Beata Maria de Araújo | disponível | a levantar | 4 | 1 | 8 | 0 | NULL |
| 7 | Recepção | disponível | a levantar | 5 | 1 | NULL | NULL | NULL |
| 8 | Passarela central | disponível | a levantar | 6 | 1 | NULL | NULL | NULL |
| 9 | Estacionamento E2 | disponível | a levantar | 7 | 1 | NULL | NULL | NULL |
| 10 | Refeitório (novo) | em obra | a levantar | 8 | 1 | NULL | NULL | NULL |
| 11 | Área administrativa - Bloco I | disponível | a levantar | 9 | 1 | 9 | 1 | NULL |
| 12 | Área administrativa - Bloco J | disponível | a levantar | 9 | 1 | 10 | NULL | NULL |
| 13 | Área administrativa - Bloco K | disponível | a levantar | 9 | 1 | 11 | NULL | NULL |
| 14 | Sala F01 | disponível | a levantar | 1 | 1 | 6 | NULL | NULL |
| 15 | Sala F02 | disponível | a levantar | 1 | 1 | 6 | NULL | NULL |


### Espaco_Academico (subtipo de Local)

| id_local | descricao |
|---|---|
| 1 | Laboratório de Informática K02-s |
| 2 | Sala K03 |
| 3 | Sala K301 (pós-graduação) |
| 4 | Laboratório de Ensino de Música |
| 5 | Estúdio de TV |
| 6 | Auditório Beata Maria de Araújo |
| 14 | Sala F01 |
| 15 | Sala F02 |

### Local_Apoio (subtipo de Local)

| id_local | descricao |
|---|---|
| 7 | Recepção de acesso ao campus, próxima aos blocos A e B |
| 8 | Passarela que liga os blocos F, G, I e K |
| 10 | Refeitório em construção |
| 11 | Área onde funcionam setores administrativos do Bloco I |
| 12 | Área onde funcionam setores administrativos do Bloco J |
| 13 | Área onde funcionam setores administrativos do Bloco K |

### Estacionamento (subtipo de Local)

| id_local | vagas_carro | vagas_moto | vagas_bicicleta | vagas_pcd | vagas_idoso |
|---|---|---|---|---|---|
| 9 | 67 | 52 | NULL | 5 | 8 |

### Unidade

| id_unidade | sigla | nome |
|---|---|---|
| 1 | CCT | Centro de Ciências e Tecnologia |
| 2 | IISCA | Instituto Interdisciplinar de Sociedade, Cultura e Artes |
| 3 | CCSA | Centro de Ciências Sociais Aplicadas |
| 4 | SEDE | Sede Administrativa |

### Curso (exemplos a confirmar com o catálogo de cursos)

| id_curso | nome |
|---|---|
| 1 | Música |
| 2 | Design |
| 3 | Jornalismo |
| 4 | Engenharia de Software |

### Setor
| id_setor | sigla | nome_servico |
|---|---|---|
| 1 | REITORIA | Reitoria |
| 2 | PROGRAD | Pró-Reitoria de Graduação |
| 3 | PROAD | Pró-Reitoria de Administração |
| 4 | DINFRA | Diretoria de Infraestrutura |

### Curso_Espaco_Academico (N:M, exemplos ilustrativos)

| id_curso | id_local |
|---|---|
| 1 | 4 |
| 3 | 5 |
| 4 | 1 |
| 4 | 14 |
| 2 | 15 |
### Bloco_Unidade (N:M)

| id_bloco | id_unidade |
|---|---|
| 6 | 1 |
| 6 | 2 |
| 12 | 1 |
| 12 | 2 |
| 7 | 2 |
| 9 | 4 |
| 11 | 4 |

### Curso_Unidade (N:M)

| id_curso | id_unidade |
|---|---|
| 1 | 2 |
| 2 | 2 |
| 3 | 2 |
| 4 | 1 |

### Local_Curso (N:M, exemplos ilustrativos)

| id_local | id_curso |
|---|---|
| 4 (Lab. de Ensino de Música) | 1 (Música) |
| 5 (Estúdio de TV) | 3 (Jornalismo) |
| 1 (Lab. K02-s) | 4 (Eng. de Software) |

### Setor_Bloco (N:M)

| id_setor | id_bloco |
|---|---|
| 3 | 9 |
| 3 | 10 |
| 3 | 11 |
| 1 | 11 |
| 2 | 9 |
| 4 | 9 |

### Local_Apoio_Bloco (N:M)

| id_local | id_bloco |
|---|---|
| 8 | 6 |
| 8 | 7 |
| 8 | 9 |
| 8 | 11 |
| 7 | 1 |
| 7 | 2 |

## Consultas em linguagem natural

| # | Pergunta | Resultado esperado com a amostra |
|---|---|---|
| 1 | Em que bloco e andar fica o laboratório K02-s? | Bloco K, Subsolo (`numero_andar` = -1) |
| 2 | Em que blocos funciona a PROAD? | I, J e K |
| 3 | Quais locais estão em obra? | Refeitório (novo) |
| 4 | Onde há vagas de estacionamento para pessoas com deficiência? | Estacionamento E2 (5 vagas) |
| 5 | Quais unidades ocupam o bloco F? | CCT e IISCA |


## Respostas em linguagem natural

### Usuário: Em que bloco e andar fica o laboratório K02-s?

Tabelas consultadas: LOCAL, BLOCO e ANDAR.

Resposta do sistema:

    O Laboratório de Informática K02-s está localizado no Bloco K, no subsolo (andar -1).

### Usuário: Em que blocos funciona a PROAD?

Tabelas consultadas: SETOR, SETOR_LOCAL, LOCAL e BLOCO.

Resposta do sistema:

    A Pró-Reitoria de Administração (PROAD) funciona nos blocos I, J e K do campus.

### Usuário: Quais locais estão em obra?

Tabela consultada: LOCAL.

Resposta do sistema:

    Atualmente, o Refeitório (novo) está em obra no campus.

### Usuário: Onde há vagas de estacionamento para pessoas com deficiência?

Tabelas consultadas: LOCAL e ESTACIONAMENTO.

Resposta do sistema:

    O Estacionamento E2 possui 5 vagas destinadas a pessoas com deficiência (PCD).

### Usuário: Quais unidades ocupam o bloco F?

Tabelas consultadas: BLOCO, BLOCO_UNIDADE e UNIDADE.
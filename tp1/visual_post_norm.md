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
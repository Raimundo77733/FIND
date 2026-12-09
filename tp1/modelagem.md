## Amostra mínima de dados

Fontes: Anexo I (Salas e Laboratórios) e Apresentação dos Campi da DINFRA (out/2026). Valores vazios = `NULL`.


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
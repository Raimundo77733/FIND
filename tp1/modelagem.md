## Amostra mínima de dados

Fontes: Anexo I (Salas e Laboratórios) e Apresentação dos Campi da DINFRA (out/2026). Valores vazios = `NULL`.


### Campus

| id_campus | nome | endereco |
|---|---|---|
| 1 | Juazeiro do Norte | Av. Tenente Raimundo Rocha, 1639 - Cidade Universitária, CEP 63048-080 |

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
| 7 (G) | -1 (Inferior) |
| 9 (I) | 1 (1º) |
| 11 (K) | -1 (Subsolo) |
| 11 (K) | 0 (Térreo) |
| 11 (K) | 3 (3º) |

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

| id_local | nome | codigo | status | nivel_acessibilidade | id_campus | id_tipo | id_bloco | numero_andar |
|---|---|---|---|---|---|---|---|---|
| 1 | Lab. de Informática K02-s | K02-s | disponível | a levantar | 1 | 3 | 11 | -1 |
| 2 | Sala K03 | K03 | disponível | a levantar | 1 | 1 | 11 | 0 |
| 3 | Sala K301 (pós-graduação) | K301 | disponível | a levantar | 1 | 1 | 11 | 3 |
| 4 | Lab. de Ensino de Música | G25 | disponível | a levantar | 1 | 2 | 7 | -1 |
| 5 | Estúdio de TV | H01 | disponível | a levantar | 1 | 2 | 8 | NULL |
| 6 | Auditório Beata Maria de Araújo | 0 | disponível | a levantar | 1 | 4 | 8 | 0 |
| 7 | Recepção | NULL | disponível | a levantar | 1 | 5 | NULL | NULL |
| 8 | Passarela central | NULL | disponível | a levantar | 1 | 6 | NULL | NULL |
| 9 | Estacionamento E2 | NULL | disponível | a levantar | 1 | 7 | NULL | NULL |
| 10 | Refeitório (novo) | NULL | em obra | a levantar | 1 | 8 | NULL | NULL |
| 11 | Área administrativa - Bloco I | NULL | disponível | a levantar | 1 | 9 | 9 | 1 |
| 12 | Área administrativa - Bloco J | NULL | disponível | a levantar | 1 | 9 | 10 | NULL |
| 13 | Área administrativa - Bloco K | NULL | disponível | a levantar | 1 | 9 | 11 | NULL |
| 14 | Sala F01 | F01 | disponível | a levantar | 1 | 1 | 6 | NULL |
| 15 | Sala F02 | F02 | disponível | a levantar | 1 | 1 | 6 | NULL |



### Espaco_Academico (subtipo de Local)

| id_local | descricao |
|---|---|
| 1 |Lab. de Informática K02-s |
| 2 | Sala K03 |
| 3 | Sala K301 (pós-graduação) |
| 4 | Lab. de Ensino de Música|
| 5 | Estúdio de TV |

### Local_Apoio (subtipo de Local)

| id_local | descricao |
|---|---|
| 7 | Recepção de acesso ao campus, próxima aos blocos A e B |
| 8 | Passarela que liga os blocos F, G, I e K |
| 10 | Refeitório em construção;|
| 11 | Área onde funcionam setores administrativos |
| 12 | Área onde funcionam setores administrativos |
| 13 | Área onde funcionam setores administrativos |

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

| id_curso | nome | id_unidade |
|---|---|---|
| 1 | Música | 2 (IISCA) |
| 2 | Design | 2 (IISCA) |
| 3 | Jornalismo | 2 (IISCA) |
| 4 | Engenharia de Software | 1 (CCT) |

### Setor

| id_setor | sigla | nome_servico | id_local | id_unidade |
|---|---|---|---|---|
| 1 | REITORIA | Reitoria | 13 (Área adm. K) | 4 (SEDE) |
| 2 | PROGRAD | Pró-Reitoria de Graduação | 11 (Área adm. I) | 4 (SEDE) |
| 3 | PROAD | Pró-Reitoria de Administração | 11 (Área adm. I) | 4 (SEDE) |
| 4 | PROAD | Pró-Reitoria de Administração | 12 (Área adm. J) | 4 (SEDE) |
| 5 | PROAD | Pró-Reitoria de Administração | 13 (Área adm. K) | 4 (SEDE) |
| 6 | DINFRA | Diretoria de Infraestrutura | 11 (Área adm. I) | 4 (SEDE) |

### Curso_Espaco_Academico (N:M, exemplos ilustrativos)

| id_curso | id_espaco |
|---|---|
| 1 (Música) | 4 (Lab. de Ensino de Música) |
| 3 (Jornalismo) | 5 (Estúdio de TV) |
| 4 (Eng. de Software) | 1 (Lab. K02-s) |
| 4 (Eng. de Software) | 14 (Sala F01) |
| 2 (Design) | 15 (Sala F02) |
### Bloco_Unidade (N:M)

| id_bloco | id_unidade |
|---|---|
| 6 (F) | 1 (CCT) |
| 6 (F) | 2 (IISCA) |
| 12 (L) | 1 (CCT) |
| 12 (L) | 2 (IISCA) |
| 7 (G) | 2 (IISCA) |
| 9 (I) | 4 (SEDE) |
| 11 (K) | 4 (SEDE) |

### Curso_Unidade (N:M)

| id_curso | id_unidade |
|---|---|
| 1 (Música) | 2 (IISCA) |
| 2 (Design) | 2 (IISCA) |
| 3 (Jornalismo) | 2 (IISCA) |
| 4 (Eng. de Software) | 1 (CCT) |

### Local_Curso (N:M, exemplos ilustrativos)

| id_local | id_curso |
|---|---|
| 4 (Lab. de Ensino de Música) | 1 (Música) |
| 5 (Estúdio de TV) | 3 (Jornalismo) |
| 1 (Lab. K02-s) | 4 (Eng. de Software) |

### Setor_Bloco (N:M)

| id_setor | id_bloco |
|---|---|
| 3 (PROAD) | 9 (I) |
| 3 (PROAD) | 10 (J) |
| 3 (PROAD) | 11 (K) |
| 1 (REITORIA) | 11 (K) |
| 2 (PROGRAD) | 9 (I) |
| 4 (DINFRA) | 9 (I) |

### Local_Apoio_Bloco (N:M)

| id_local | id_bloco |
|---|---|
| 8 (Passarela central) | 6 (F) |
| 8 (Passarela central) | 7 (G) |
| 8 (Passarela central) | 9 (I) |
| 8 (Passarela central) | 11 (K) |
| 7 (Recepção) | 1 (A) |
| 7 (Recepção) | 2 (B) |
## Consultas em linguagem natural

| # | Pergunta | Resultado esperado com a amostra |
|---|---|---|
| 1 | Em que bloco e andar fica o laboratório K02-s? | Bloco K, Subsolo (`numero_andar` = -1) |
| 2 | Em que blocos funciona a PROAD? | I, J e K |
| 3 | Quais locais estão em obra? | Refeitório (novo) |
| 4 | Onde há vagas de estacionamento para pessoas com deficiência? | Estacionamento E2 (5 vagas) |
| 5 | Quais unidades ocupam o bloco F? | CCT e IISCA |
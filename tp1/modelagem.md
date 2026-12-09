## Amostra mínima de dados

Fontes: Anexo I (Salas e Laboratórios) e Apresentação dos Campi da DINFRA (out/2026). Valores vazios = `NULL`.
`acessivel` fica como "a levantar" porque não há fonte oficial (RN013).

### Campus

| id_campus | nome | endereco | cep | area_terreno_ha | area_construida_m2 |
|---|---|---|---|---|---|
| 1 | Juazeiro do Norte | Av. Tenente Raimundo Rocha, 1639 - Cidade Universitária | 63048-080 | 36,32 | 34018,46 |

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

| id_bloco | nome |
|---|---|
| 7 | Inferior |
| 8 | Não informado |
| 9 | 1º |
| 11 | Subsolo |
| 11 | Térreo |
| 11 | 3º |

### Tipo_Local

| id_tipo | nome |
|---|---|
| 1 | Sala de aula |
| 2 | Laboratório acadêmico |
| 3 | Laboratório de informática |
| 4 | Auditório |
| 5 | Recepção |
| 6 | Passarela |
| 7 | Estacionamento |
| 8 | Restaurante universitário |

### Local

| id_local | nome | cod_antigo | cod_novo | status | acessivel | fonte | id_campus | id_tipo | id_bloco | nome_andar |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Lab. de Informática K02-s | NULL | K02-s | disponível | a levantar | Anexo I | 1 | 3 | 11 | Subsolo |
| 2 | Sala K03 | NULL | K03 | disponível | a levantar | Anexo I | 1 | 1 | 11 | Térreo |
| 3 | Sala K301 (pós-graduação) | NULL | K301 | disponível | a levantar | Anexo I | 1 | 1 | 11 | 3º |
| 4 | Lab. de Ensino de Música | G001 | G25 | disponível | a levantar | Anexo I | 1 | 2 | 7 | Inferior |
| 5 | Estúdio de TV | NULL | H01 | disponível | a levantar | DINFRA | 1 | 2 | 8 | Não informado |
| 6 | Auditório Beata Maria de Araújo | NULL | NULL | disponível | a levantar | DINFRA | 1 | 4 | 8 | Não informado |
| 7 | Recepção | NULL | NULL | disponível | a levantar | DINFRA | 1 | 5 | NULL | NULL |
| 8 | Passarela central | NULL | NULL | disponível | a levantar | DINFRA | 1 | 6 | NULL | NULL |
| 9 | Estacionamento E2 | NULL | NULL | disponível | a levantar | DINFRA | 1 | 7 | NULL | NULL |
| 10 | Refeitório (novo) | NULL | NULL | em obra | a levantar | DINFRA | 1 | 8 | NULL | NULL |

Observação: o Anexo I chama H01 de "Lab. de Telejornalismo". Pela regra RN019, vale o nome da DINFRA ("Estúdio de TV").

### Espaco_Academico (subtipo de Local)

| id_local | area | capacidade |
|---|---|---|
| 1 | 73,8 | 30 |
| 2 | 73,8 | 50 |
| 3 | NULL | 40 |
| 4 | NULL | NULL |
| 5 | NULL | NULL |
| 6 | NULL | 302 |

### Local_Apoio (subtipo de Local)

| id_local | descricao | capacidade |
|---|---|---|
| 7 | Recepção de acesso ao campus | NULL |
| 8 | Passarela que liga os blocos | NULL |
| 10 | Refeitório em construção | 486 |

### Estacionamento (subtipo de Local)

| id_local | vagas_carros | vagas_motos | vagas_bicicletas | vagas_pcd | vagas_idosos |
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

| id_setor | sigla | nome |
|---|---|---|
| 1 | REITORIA | Reitoria |
| 2 | PROGRAD | Pró-Reitoria de Graduação |
| 3 | PROAD | Pró-Reitoria de Administração |
| 4 | DINFRA | Diretoria de Infraestrutura |
| 5 | PROEX | Pró-Reitoria de Extensão |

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
| 1 | Em que bloco e andar fica o laboratório K02-s? | Bloco K, Subsolo |
| 2 | Em que blocos funciona a PROAD? | I, J e K |
| 3 | Quais locais estão em obra? | Refeitório (novo) |
| 4 | Onde há vagas de estacionamento para pessoas com deficiência? | Estacionamento E2 (5 vagas) |
| 5 | Quais unidades ocupam o bloco F? | CCT e IISCA |


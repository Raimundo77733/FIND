

**Legenda:**

- PK: Chave primária.
- FK: Chave estrangeira.
- PK/FK: Campo que exerce as duas funções.
- NN: Campo obrigatório.
- NULL: Campo que pode ficar vazio.


1. CAMPUS

| Atributo           | Tipo de dado  | Restrição |
| ------------------ | ------------- | --------- |
| id_campus          | INT           | PK        |
| nome               | VARCHAR(100)  | NN        |
| endereco           | VARCHAR(200)  |           |
| cep                | VARCHAR(10)   |           |
| area_terreno_ha    | DECIMAL(12,2) |           |
| area_construida_m2 | DECIMAL(12,2) |           |

2. BLOCO

| Atributo  | Tipo de dado | Restrição |
| --------- | ------------ | --------- |
| id_bloco  | INT          | PK        |
| letra     | CHAR(1)      | NN        |
| id_campus | INT          | FK, NN    |

3. ANDAR

Como ANDAR é uma entidade fraca, sua identificação depende do bloco ao qual pertence. Portanto, possui uma chave primária composta.

| Atributo | Tipo de dado | Restrição |
| -------- | ------------ | --------- |
| id_bloco | INT          | FK    |
| nome     | VARCHAR(30)  | PK        |


4. TIPO_LOCAL

| Atributo | Tipo de dado | Restrição |
| -------- | ------------ | --------- |
| id_tipo  | INT          | PK        |
| nome     | VARCHAR(100) | NN        |

5. LOCAL


| Atributo   | Tipo de dado | Restrição |
| ---------- | ------------ | --------- |
| id_local   | INT          | PK        |
| nome       | VARCHAR(150) | NN        |
| cod_antigo | VARCHAR(30)  | NULL      |
| cod_novo   | VARCHAR(30)  | NULL      |
| status     | VARCHAR(20)  | NN        |
| acessivel  | VARCHAR(20)  | NN        |
| fonte      | VARCHAR(50)  | NN        |
| id_campus  | INT          | FK, NN    |
| id_tipo    | INT          | FK, NN    |
| id_bloco   | INT          | FK, NULL  |
| nome_andar | VARCHAR(30)  | FK, NULL  |

OBS: `id_bloco` e `nome_andar` são opcionais porque existem locais que ficam fora dos blocos, como estacionamentos, portarias e passarelas. Quando um local pertence a um bloco, os dois campos devem ser preenchidos conjuntamente.



6. ESPACO_ACADEMICO

| Atributo   | Tipo de dado  | Restrição |
| ---------- | ------------- | --------- |
| id_local   | INT           | PK, FK    |
| area       | DECIMAL(10,2) | NULL      |
| capacidade | INT           | NULL      |

7. LOCAL_APOIO

| Atributo   | Tipo de dado | Restrição |
| ---------- | ------------ | --------- |
| id_local   | INT          | PK, FK    |
| descricao  | VARCHAR(200) | NULL      |
| capacidade | INT          | NULL      |

8. ESTACIONAMENTO

| Atributo         | Tipo de dado | Restrição |
| ---------------- | ------------ | --------- |
| id_local         | INT          | PK, FK    |
| vagas_carros     | INT          | NULL      |
| vagas_motos      | INT          | NULL      |
| vagas_bicicletas | INT          | NULL      |
| vagas_pcd        | INT          | NULL      |
| vagas_idosos     | INT          | NULL      |



9. UNIDADE

| Atributo   | Tipo de dado | Restrição |
| ---------- | ------------ | --------- |
| id_unidade | INT          | PK        |
| sigla      | VARCHAR(20)  |           |
| nome       | VARCHAR(100) | NN        |

10. CURSO

| Atributo | Tipo de dado | Restrição |
| -------- | ------------ | --------- |
| id_curso | INT          | PK        |
| nome     | VARCHAR(100) | NN        |

11. SETOR

| Atributo | Tipo de dado | Restrição |
| -------- | ------------ | --------- |
| id_setor | INT          | PK        |
| sigla    | VARCHAR(20)  |           |
| nome     | VARCHAR(100) | NN        |

4. Tabelas associativas (relacionamentos N:M)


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


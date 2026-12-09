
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


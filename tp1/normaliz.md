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

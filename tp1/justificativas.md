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
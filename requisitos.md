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

**Precedência (RN019):** em caso de divergência, a Apresentação da DINFRA vale para blocos, unidades, setores e estruturas. O Anexo I vale para código, área e capacidade da sala.

## Requisitos funcionais (consultas)

| Código | O banco deve permitir consultar... | Exemplo |
|---|---|---|
| RF001 | Bloco, andar e tipo de um local pelo nome | "Onde fica o refeitório?" |
| RF002 | Blocos onde ficam os locais de um curso | "Em que bloco ficam as salas de música?" |
| RF003 | Locais de um tipo em um bloco | "Onde fica o laboratório do bloco K?" |
| RF004 | Locais de um andar de um bloco | Subsolo do bloco K |
| RF005 | Locais marcados como acessíveis | Locais acessíveis do bloco K |
| RF006 | Locais interditados ou em obra | Bloco O, novo refeitório, Biblioteca Central |
| RF007 | Blocos conectados pela passarela e locais ao lado de um bloco | Estacionamentos ao lado de um bloco |
| RF008 | Unidades e cursos associados a um bloco | Unidades do bloco F |
| RF009 | Capacidade e área, quando informadas | Capacidade do Auditório Beata Maria de Araújo |
| RF010 | Bloco de um setor administrativo e setores de um bloco | "Em que bloco fica a Reitoria?" |
| RF011 | Estacionamentos e suas vagas (carros, motos, bicicletas, pessoas com deficiência, idosos) | "Onde há vagas para pessoas com deficiência?" |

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
| RN012 | Os códigos antigo e novo da sala são opcionais e não identificam o local. A identificação usa chave artificial (as obras podem mudar os códigos). |
| RN013 | Todo local tem o atributo "acessível" (sim, não ou a levantar). O padrão é "a levantar", sem inventar dado. |
| RN014 | Um bloco pode abrigar zero ou mais unidades (CCT, IISCA, CCSA e Sede Administrativa), e uma unidade pode ocupar vários blocos. Os blocos F e L abrigam CCT e IISCA. O Bloco O fica sem unidade até a DINFRA informá-la. |
| RN015 | Um curso pode estar ligado a uma ou mais unidades, e uma unidade possui vários cursos. |
| RN016 | Um local pode atender zero ou mais cursos, e um curso pode usar vários locais. |
| RN017 | Um setor administrativo funciona em um ou mais blocos, e um bloco abriga vários setores (a PROAD, por exemplo, consta nos blocos I, J e K). |
| RN018 | Cada estacionamento (E1 a E7) registra as vagas de carros, motos e bicicletas e as vagas reservadas a pessoas com deficiência e a idosos, quando informadas. |
| RN019 | Quando as fontes divergem, vale a precedência descrita em "Fontes de dados". |
| RN020 | Quando uma edificação é substituída por uma nova (refeitório e biblioteca, hoje no Bloco I), o edifício novo é cadastrado como um local novo, com status próprio. |

## Requisitos não funcionais

| Código | Requisito |
|---|---|
| RNF001 | O esquema relacional deve estar na 3FN, com demonstração de 1FN → 2FN → 3FN em ao menos uma tabela. |
| RNF002 | Toda tabela tem chave primária, e todo relacionamento usa chave estrangeira. |
| RNF003 | MER e DER devem ser coerentes entre si (matriz de rastreabilidade). |
| RNF004 | O projeto é documentado em repositório público no GitHub. |
| RNF005 | O banco não armazena dados pessoais, portanto a LGPD não se aplica nesta versão. |
| RNF006 | Atributos que as fontes não fornecem (área, capacidade) são opcionais no esquema. |
| RNF007 | Cada local registra a fonte do dado (Anexo I ou Apresentação da DINFRA). |

## Modelo conceitual proposto

| Entidade | Chave primária | Atributos | Relacionamentos |
|---|---|---|---|
| Campus | id | nome, endereço | — |
| Bloco | id | letra | pertence a um Campus (N:1) |
| Andar | (bloco_id, numero_andar) | numero_andar | identificada pelo Bloco (fraca) |
| Tipo de Local | id | nome | classifica os Locais (1:N) |
| Local | id | nome, código, status, nivel_acessibilidade | tem um Tipo de Local; pode estar em um Andar |
| Espaço Acadêmico | local_id | descrição | subtipo de Local |
| Local de Apoio | local_id | descrição | subtipo de Local |
| Estacionamento | local_id | vagas_carro, vagas_moto, vagas_bicicleta, vagas_pcd, vagas_idoso | subtipo de Local |
| Unidade | id | sigla, nome | — |
| Curso | id | nome | pertence a uma Unidade (N:1) |
| Curso × Espaço Acadêmico | (curso_id, espaco_id) | — | N:M, indica onde o curso tem aulas |
| Setor | id | sigla, nome_serviço | fica em um Local (N:1) e pode pertencer a uma Unidade (N:1) |

**Especialização:** disjunta e total (todo local é espaço acadêmico, local de apoio ou estacionamento). A estratégia de mapeamento para tabelas será justificada na conversão ER → relacional.

**Relacionamentos N:M:** Bloco ↔ Unidade, Curso ↔ Unidade, Local ↔ Curso, Local de Apoio ↔ Bloco, Setor ↔ Bloco.

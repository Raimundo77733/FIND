## ES0009 - Banco de Dados - Rafael Will Macedo de Araújo
- Projeto: Fast Indoor Navigation and Discovery - FIND

## Mobilidade – Localização em Grandes Ambientes - Grupo 9/Tema 10
Equipe composta por estudantes do curso de **Engenharia de Software - UFCA**
| Integrantes |Responsabilidades Atribuídas|
|---|---|
|Davi de Oliveira Araujo Gregorio|Diagramas |
|Francisco Kaue Alencar Sousa|Esquema Relacional |
|Maria Luiza Siqueira Gonçalves|Especificação dos Requisitos|
|Raimundo Gilmar Pereira Damaceno Junior|Normalização|


## Desafios

1. Visitantes de hospitais, universidades, centros administrativos e grandes eventos frequentemente têm dificuldade para localizar salas, setores e serviços. Essa dificuldade gera atrasos e aumenta a necessidade de atendimento presencial apenas para informar localizações.
   
2. O GPS não resolve esse problema em ambientes internos, pois o sinal de satélite é atenuado por paredes e lajes, e os reflexos nas superfícies geram erros de vários metros. Além disso, sua precisão vertical é baixa, o que dificulta distinguir andares.

3. A conceptualização dos banco de dados e diagramas idealiza um consulta local por QRcode que enviaria o "codigo" (Chave cantidata interna) para receber informações, ademais o banco poderia responder consultas mais elaboradas para alunos que buscam serviços relacionados ao curso.



## Objetivo

Este trabalho propõe a modelagem teórica de um banco de dados que permita consultas simples e acessíveis sobre a localização de prédios, andares, salas e serviços. O sistema deve representar o ambiente de forma estruturada, para que os usuários identifiquem rapidamente quais órgãos são úteis em cada situação. O campus de Juazeiro do Norte da UFCA será usado como estudo de caso, por ser um ambiente conhecido pela maioria dos estudantes.

## Consultas em linguagem natural

1. *"Quais serviços relcionados à esse curso?"*

2. *"Qual bloco existe esse serviço ou local?"*

3. *"Quais blocos existem no campus Juazeiro do Norte?"*

4. *"Quais são os serviços de apoio disponíveis*

5. *"Qual o nível de acessibilidade do bloco A"*
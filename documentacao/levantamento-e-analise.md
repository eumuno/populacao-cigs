# Levantamento e análise

Resumo do que foi levantado e do que a análise mostrou. Todos os números abaixo são **totais agregados**. Nenhum dado individual consta neste repositório.

## O que foi levantado

- **Fonte:** relatórios *Alunos por curso* do sistema acadêmico da UNIPAMPA, gerados em abril/2026.
- **Arquivos:** graduação, pós-graduação, graduação UAB e pós-graduação UAB.
- **Recorte:** apenas o Campus Alegrete. Os relatórios UAB não têm registros do campus.
- **Campos usados:** identificador da pessoa (somente para contar cada pessoa uma vez), sexo, campus, código do curso e modalidade.
- **Campos não usados:** cor/raça, deficiência e grupo de pertencimento.

## O que foi analisado

1. Proporção de mulheres e de homens no campus todo, na graduação e na pós-graduação.
2. Proporção de mulheres e de homens em cada curso de graduação.
3. Onde estão as mulheres: de todas as mulheres da graduação, que parte está em cada curso, e o mesmo para os homens.
4. Proporção de mulheres e de homens em cada nível e programa da pós-graduação.

## Resultados

### Visão geral

| Recorte | Mulheres | Homens | Pessoas | % de mulheres |
|---|---:|---:|---:|---:|
| Campus todo | 1.744 | 4.436 | 6.180 | 28,2% |
| Graduação | 1.607 | 4.196 | 5.803 | 27,7% |
| Pós-graduação | 224 | 455 | 679 | 33,0% |

302 pessoas têm registro na graduação e na pós-graduação. No total do campus, cada pessoa conta uma vez.

### Graduação

| Curso de graduação | Mulheres | Homens | Pessoas | % de mulheres |
|---|---:|---:|---:|---:|
| Engenharia Civil | 486 | 629 | 1.115 | 43,6% |
| Engenharia Agrícola | 318 | 415 | 733 | 43,4% |
| Engenharia de Telecomunicações | 181 | 450 | 631 | 28,7% |
| Engenharia de Software | 196 | 747 | 943 | 20,8% |
| Engenharia Elétrica | 191 | 755 | 946 | 20,2% |
| Ciência da Computação | 220 | 907 | 1.127 | 19,5% |
| Engenharia Mecânica | 153 | 721 | 874 | 17,5% |

- Nenhum curso chega à paridade (50%).
- A maior proporção de mulheres está em Engenharia Civil (43,6%) e a menor em Engenharia Mecânica (17,5%).
- 46% das mulheres da graduação estão em Engenharia Civil ou Engenharia Agrícola. Entre os homens, 23% estão nesses dois cursos.
- A soma dos cursos (6.369) é maior que o número de pessoas da graduação (5.803) porque quem passou por mais de um curso entra em cada um.

### Pós-graduação

| Nível da pós-graduação | Mulheres | Homens | Pessoas | % de mulheres |
|---|---:|---:|---:|---:|
| Especialização | 56 | 53 | 109 | 51,4% |
| Mestrado acadêmico | 133 | 252 | 385 | 34,5% |
| Mestrado profissional | 27 | 157 | 184 | 14,7% |
| Doutorado e pós-doutorado | 23 | 26 | 49 | 46,9% |

| Programa (código) | Nível | Mulheres | Homens | Pessoas | % de mulheres |
|---|---:|---:|---:|---:|---:|
| ALETM | Especialização | 15 | 5 | 20 | 75,0% |
| ALMEG | Mestrado acadêmico | 110 | 121 | 231 | 47,6% |
| ALDEG | Doutorado e pós-doutorado | 22 | 25 | 47 | 46,8% |
| ALEEE | Especialização | 41 | 48 | 89 | 46,1% |
| ALMEE | Mestrado acadêmico | 23 | 131 | 154 | 14,9% |
| ALMES | Mestrado profissional | 27 | 157 | 184 | 14,7% |

Os programas aparecem pelo código usado nos relatórios. Os códigos terminados em 2 foram somados ao código principal, e o pós-doutorado (2 pessoas) foi somado ao doutorado. Programas com menos de 5 pessoas não são mostrados separados.

## Limitações

- **Situação da matrícula:** os relatórios não informam se a matrícula está ativa, trancada, formada ou desligada. Pelo volume de registros, é provável que os números incluam pessoas que já se formaram ou saíram. Por isso, o painel fala em pessoas com matrícula registrada e não em estudantes atuais.
- **Sexo, não identidade de gênero:** no Campus Alegrete, os registros trazem apenas feminino e masculino. Não há informação sobre identidade de gênero nem orientação sexual, então estudantes trans, não binárias e LGBTQIAPN+ não podem ser identificadas.
- **Sem série histórica:** não há data de ingresso, então o painel mostra um retrato único de abril/2026.
- **Grupos pequenos:** grupos com menos de 30 pessoas pedem leitura com cautela, e o painel sinaliza esses casos.

## Pendências

- Confirmar os nomes dos cursos de graduação, que foram identificados a partir dos códigos dos relatórios.
- Obter os nomes completos dos programas de pós-graduação, que hoje aparecem só pelo código.
- Solicitar um relatório com a situação da matrícula, para separar quem está ativo.

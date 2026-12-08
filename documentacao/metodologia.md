# Metodologia

Como os números do painel foram produzidos.

## 1. Origem dos dados

Os relatórios *Alunos por curso* da UNIPAMPA, gerados em abril/2026, trazem uma linha por matrícula. Os arquivos têm extensão `.xls`, mas são páginas HTML com tabelas, então foram convertidos para uma forma tabular antes da análise. Os relatórios originais ficam apenas com quem os gerou e **não são versionados** neste repositório.

## 2. Seleção

- Foram mantidos apenas os registros do **Campus Alegrete**, com o campo de campus igual a "Campus Alegrete". Todos os códigos de curso desses registros começam com `AL`.
- As linhas de total no fim dos relatórios foram descartadas.
- Os relatórios UAB (graduação e pós-graduação a distância) não têm registros de Alegrete.

## 3. Unidade de contagem

- A unidade é a **pessoa**. Cada pessoa é contada uma vez em cada recorte (campus, nível, curso ou programa).
- Registros repetidos da mesma pessoa no mesmo curso valem como um.
- No campus todo, quem tem registro na graduação e na pós-graduação conta uma vez só.
- Nos recortes por curso ou programa, quem passou por mais de um curso aparece em cada um. Por isso a soma dos cursos é maior que o total de pessoas.
- Foi verificado que cada pessoa tem sempre o mesmo valor de sexo em todas as suas linhas.

## 4. Classificação

- **Mulheres e homens** seguem o campo **sexo** do cadastro (feminino e masculino). No Campus Alegrete não há outro valor nesse campo.
- **Cursos de graduação:** os nomes foram identificados a partir dos códigos dos relatórios (por exemplo, `ALCC` como Ciência da Computação). *Ainda a confirmar com o CIGS.*
- **Níveis da pós-graduação:** seguem a modalidade informada nos relatórios (especialização, mestrado acadêmico, mestrado profissional e doutorado).
- **Programas da pós-graduação:** aparecem pelo código. Os terminados em 2 (`ALMEE2` e `ALEEE2`) foram somados ao código principal. Não havia pessoas repetidas entre o código principal e o terminado em 2.

## 5. Proteção contra identificação

- Só são publicados totais agregados.
- O pós-doutorado (2 pessoas) foi somado ao doutorado, e programas com menos de 5 pessoas não aparecem separados.
- Grupos com menos de 30 pessoas recebem a marcação "grupo pequeno".
- Campos como cor/raça e deficiência não foram usados.

## 6. Cálculos

- **% de mulheres** = mulheres ÷ (mulheres + homens), no recorte considerado.
- **Onde estão** = mulheres de um curso ÷ todas as mulheres somadas nos cursos de graduação, e o mesmo para os homens.
- Os percentuais são mostrados com uma casa decimal.

## 7. Conferência

Os totais do campus, da graduação, da pós-graduação e de cada curso foram recontados por um segundo procedimento independente e batem com os valores do painel.

## 8. A página

- É um único arquivo HTML (`docs/index.html`), sem servidor e sem banco de dados, com os totais embutidos no próprio código.
- Os gráficos usam as cores violeta (mulheres) e laranja (homens), escolhidas para serem distinguíveis por pessoas com daltonismo, e cada gráfico tem uma tabela equivalente.
- Funciona em computador e celular, nos modos claro e escuro.
- A fonte usada é carregada do Google Fonts. Sem internet, a página usa uma fonte do sistema.

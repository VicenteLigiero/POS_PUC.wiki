<html>
<body>
<!--StartFragment--><p class="MsoNormal" times="" new="" roman",="" serif;"="" style="box-sizing: border-box; margin: 0cm 0cm 7.5pt; color: rgb(0, 0, 0); font-family: &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; font-size: 12pt;"><b style="box-sizing: border-box; font-weight: 700;"><span style="box-sizing: border-box; font-size: 14pt; font-family: Verdana, sans-serif;">ItemCompra</span></b><span open="" sans",="" sans-serif;"="" style="box-sizing: border-box; font-size: 10.5pt;"><o:p style="box-sizing: border-box;"></o:p></span></p>

COLUNA | DESCRIÇÃO | FORMATO | RESTRIÇÃO
-- | -- | -- | --
Número Contrato | Número que identifica o contrato no ComprasNet | NVARCHAR(MAX) | NULL
Código Órgão | Código do Órgão responsável pela licitação ÓRGÃO SUBORDINADO - Entidade supervisionada por um Órgão da Administração Direta.Fonte: Manual do SIAFI | NVARCHAR(MAX) | NULL
Nome Órgão | Nome do Órgão | NVARCHAR(MAX) | NULL
Código UG | Código da Unidade Gestora do contrato. UNIDADE GESTORA (UG) - Unidade Orçamentária ou Administrativa que realiza atos de gestão orçamentária, financeira e/ou patrimonial, cujo titular, em consequência, está sujeito a tomada de contas anual na conformidade do disposto nos artigos 81 e 82 do Decreto-lei nr. 200, de 25 de fevereiro de 1967.Fonte: Manual do SIAFI | NVARCHAR(MAX) | NULL
Nome UG | Nome da Unidade Gestora | NVARCHAR(MAX) | NULL
Código Item Compra | Código do item da compra no SIASG. O código do item é um número composto por 22 dígitos, formado através a seguinte lógica: 6 dígitos do código da Unidade Gestora + 2 dígitos da modalidade de compra + 5 dígitos do número da licitação no ano + 4 dígitos do ano da licitação + 5 dígitos do sequencial que identifica o item dentro da licitação.  | NVARCHAR(MAX) | NULL 
Códigos de modalidade de compra: | Código que identifica a modalidade de licitação  | NVARCHAR(MAX) | NULL | 01 | Convite | 02 | Tomada de Preços | 03 | Concorrência | 04 | Concorrência Internacional | 05 | Pregão | 06 | Dispensa de Licitação | 07 | Inexigibilidade de Licitação | 20 | Concurso | 22 | Tomada de Preços por Técnica e Preço | 33 | Concorrência por Técnica e Preço | 44 | Concorrência Internacional por Técnica e Preço | -99 | Pregão - Registro de Preços
01 | Convite
02 | Tomada de Preços
03 | Concorrência
04 | Concorrência Internacional
05 | Pregão
06 | Dispensa de Licitação
07 | Inexigibilidade de Licitação
20 | Concurso
22 | Tomada de Preços por Técnica e Preço
33 | Concorrência por Técnica e Preço
44 | Concorrência Internacional por Técnica e Preço
-99 | Pregão - Registro de Preços
Descrição Item Compra | Descrição do item | NVARCHAR(MAX) | NULL
Quantidade Item | Quantidade do item | NVARCHAR(MAX) | NULL
Valor Item | Valor unitário do item | NVARCHAR(MAX) | NULL

<!--EndFragment-->
</body>
</html>
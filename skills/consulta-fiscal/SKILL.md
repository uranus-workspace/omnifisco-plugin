---
name: consulta-fiscal
description: Consulta NCM, CEST, cClassTrib, regras do IBS e da CBS e atos oficiais do Brasil no Omnifisco. Use quando a pessoa perguntar sobre a classificação ou o imposto de um produto no Brasil, ou sobre um ato publicado em diário oficial.
---

# Consulta fiscal

## Produto

1. Sem o código, procure com `search_ncm`. A tabela usa termos técnicos: creme dental está como dentifrício. Se houver mais de um candidato, mostre os códigos e pergunte o que diferencia o produto.
2. Com o NCM de 8 dígitos, abra `get_ncm`. A resposta traz os CEST que podem servir e as regras do IBS e da CBS.
3. Se houver regra da reforma, abra o código em `get_tax_class` para ver a redução, o artigo e os documentos que o aceitam. Sem regra por produto, diga que a tabela não traz uma, e não que o produto não tem benefício.

Diga a data da carga da tabela. Um CEST é um candidato: a descrição do item também precisa combinar com o produto, e a cobrança depende da lei do estado.

## Ato oficial

1. Procure com `search_acts`, por palavras, número, CNPJ ou NCM.
2. Leia o texto com `get_act` antes de concluir. Cite o título e a data de publicação, e o endereço quando houver.
3. Se nada aparecer, veja em `list_coverage` se a fonte e o dia estão na base. Uma busca vazia não prova que o ato não existe.

A resposta ajuda na análise e não substitui o contador ou o advogado.

# RockFace Explorer: os furos

## Para que serve

O jeito de perguntar do Explorer — critérios, painéis, uma pergunta em palavras — voltado para os furos de uma obra
do Terra: "quais furos têm NSPT > 30 acima de 5 m?", "argila mole com NSPT < 4", "sondagens mistas com rocha abaixo
de 12 m", "nível d'água a menos de 2 m", "RQD < 50". A resposta são os furos, as linhas que atenderam à pergunta e
três painéis.

## Antes de começar

Uma obra do Terra no projeto, com seus furos, camadas, SPT, leituras de água ou manobras.

## Passo a passo

1. **Explorer → Furos**, e escolha a **Obra**.
2. Escreva uma pergunta e clique em **Perguntar** (português, inglês ou espanhol). A pergunta vira critérios na tabela
   logo abaixo, onde podem ser mudados; as palavras não usadas são listadas sob a tabela.
3. Ou monte os critérios à mão: **Adicionar um critério**, depois escolha *de* quê (o furo, uma camada, um SPT, uma
   leitura de água, uma manobra, uma amostra), o campo, o operador e o valor (e um segundo valor para *entre*; para
   *é um de*, valores separados por vírgulas). **Buscar**.
4. **Os grupos de critérios**: *todos* (o furo precisa atender a cada grupo) ou *qualquer um*.
5. A tabela lista, para cada furo encontrado, as linhas que atenderam à pergunta (o SPT, a camada, a leitura…) com a
   profundidade. Os painéis mostram o NSPT pela profundidade dos furos encontrados (marcados os ensaios que atenderam
   à pergunta), os tipos de furo e as profundidades finais.

## Como funciona

* **A mesma linha.** Os critérios de um mesmo tipo são atendidos por **uma** linha: "NSPT > 30 acima de 5 m" pede um
  SPT com N > 30 que esteja também acima de 5 m, não um furo com algum N > 30 e algum ensaio acima de 5 m. Na obra
  sintética ILUSTRATIVA, "NSPT > 15 acima de 5 m" encontra 4 furos; a leitura solta teria encontrado 26.
* **O que cada tipo de linha sabe**: o furo (tipo, profundidade final, cota do terreno, situação, a água mais rasa,
  seco quando todas as leituras foram secas, o maior N, o número de camadas); a camada (topo, base, espessura,
  material, origem, as duas texturas, cor, compacidade ou consistência, unidade, descrição); o SPT (profundidade, N,
  impenetrável, cota, e a origem, a textura, o estado e o material da camada em que foi cravado); a leitura de água
  (profundidade, seco, tipo, data, carga); a manobra (topo, base, recuperação, RQD); a amostra.
* **As palavras.** A pergunta é lida por regras, nas três línguas ao mesmo tempo: o N ("NSPT", "N", "golpes"),
  comprimentos em metros ("acima de 5 m" é mais raso que 5 m, "abaixo de 10 m" mais profundo), a água, o RQD e a
  recuperação, a profundidade final ("furos com mais de 15 m"), a cota, a espessura, os materiais e seus adjetivos
  ("argila", "argiloso"), as origens (solo residual, saprolito, aluvião, coluvião, aterro…), os estados (mole, rija,
  fofa, compacta…) e os tipos de furo (sondagens mistas, piezômetros, poços de monitoramento, CPT…). Materiais pedidos
  junto com um N vão para o SPT ("argila mole com NSPT < 4" é um SPT cravado numa argila mole); com uma profundidade,
  para a camada ("rocha abaixo de 12 m" é uma camada de rocha cuja base passa de 12 m). Nenhum modelo e nenhum
  serviço são usados.

## O que foi conferido

* 34 perguntas escritas junto com as regras (nas três línguas) foram todas lidas nos critérios esperados. Outras 20,
  escritas depois e mantidas à parte, foram lidas certo na primeira tentativa em 18 casos (90 %); as duas falhas
  ("passa de 25", "rocha com recuperação abaixo de 80 %") foram corrigidas, e os testes guardam os dois conjuntos.
* A regra da mesma linha e a junção dos grupos por *todos* ou *qualquer um* são conferidas contra as linhas da obra
  sintética.

## Por script

```python
s = prj.terra_example()
r = s.query_holes("quais furos têm NSPT > 15 acima de 5 m?")
print(r.count(), r.holes)
for code in r.holes:
    print(code, [(x["depth"], x["n"]) for x in r.rows[code]["spt"]])
q, sobras = s.ask_holes("argila mole com NSPT < 4")
import rockface.api as rf
q = rf.terra_query.Query([rf.terra_query.Criterion("run", "rqd", "<", 50),
                          rf.terra_query.Criterion("hole", "kind", "in", ["SM"])])
print(s.query_holes(q).holes, s.holes_dashboard(q)["rqd"])
```

## Limites e problemas comuns

* As regras conhecem as palavras usuais; uma pergunta que elas não conseguem ler deixa suas palavras listadas: mude os
  critérios à mão.
* "Acima" e "abaixo" com um comprimento são profundidades (acima = mais raso); com um número sozinho são maior e
  menor.
* Uma pergunta sobre quantidades de ensaios ("pelo menos três SPT com…") é lida como um ensaio com aqueles valores.

## Cobertura

Inovação TI6 do Terra — RockFace Explorer 1.23.0.

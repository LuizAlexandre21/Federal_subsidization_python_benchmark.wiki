# Pastas 
- **Benchmark Economy**: Contem arquivos necessários para a resolução do Benchmark de Economia para um dado limite de Medicaid 
- **Benchmark Results**: Contem resultados de um Benchmark de Economia e de um contrafactual de  *zero-FMAP* 
- **Capital_tax, Consumption_Tax,Income_Tax_Alternative**: Contem o codigo para solucionar o equilibrio parcial para taxas referentes a regimes alternativos para limites de Medicaid.
- **Alternative_Tax_Results**: contém os resultados dos regimes fiscais alternativos.
- **Parameter Files**: contém os dados codificados para as despesas médicas com salários e dados de seguro. 

# Arquivos 
## Benchmark Economy 
- **main_code.m**: inicia o equilíbrio competitivo para um determinado limite (definido como equilíbrio político-econômico relatado no benchmark)
- **main_code_params.m**: gera alguns parâmetros de economia federal para outras partes do código
- **transeqm.m**: (chamado main_code.m) resolve o estado estacionário inicial, então o caminho de transição após um desvio
- **sseqm1.m**: resolve o equilíbrio competitivo de estado estacionário, dado um limite do Medicaid
- **agent.m**: resolve o problema do agente em estado estacionário
- **agent_params.m**: produz parâmetros do agente para as funções de distribuição
- **distss_short.m**: versão curta da distribuição para estado estacionário
- **distss_long.m**: versão longa da distribuição para estado estacionário, fornece mais momentos
- **dist_short.m**: resolve a distribuição ao longo do caminho de transição, bem como regras de decisão individuais
- **dist_long.m**: resolve a distribuição ao longo do caminho de transição, fornece mais momentos
- **head.m**: resolve o problema do agente para recém-nascidos na transição
- **tail.m**: resolve o problema do agente para aqueles que vivem no início da transição
- **pol_eqm.m**: resolve a porcentagem de indivíduos que preferem o desvio no valor "yay". A porcentagem de indivíduos cobertos pelo Medicaid sob este limite é armazenada no primeiro elemento do vetor 1x2 "Mdist2" no arquivo "ssresults1_1.mat". (O segundo elemento é a porcentagem de indivíduos sem seguro.)
- **implied_param_estimation**: simula o processo de receitas / despesas médicas, fornece estimativas na Tabela 1
- **momentos.m**: fornece os resultados resumidos na Tabela 3
- **distss_moments**: executa a função de distribuição para gerar momentos correspondentes ao equilíbrio.
- **agent_moments**: otimização do agente chamada de distss_moments para gerar momentos


## Parameter Files:
- **insdata2.m**: dados de códigos rígidos para processo de seguro saúde patrocinado por funcionários
- **medparams.m**: dados fixos de salários, despesas médicas, seguros e probabilidade de sobrevivência

## Benchmark Results
- **results.m**: toma como valores y a porcentagem que prefere um pequeno aumento no limite do Medicaid, e valores x as porcentagens (definidas implicitamente) de indivíduos cobertos pelo Medicaid para resolver o equilíbrio político-econômico nos casos de referência e de FMAP zero; os valores são interpolados. Também plota valores na Figura 7.
- **eqmsolver.m**: função para resolver o ponto onde exatamente 50% das pessoas preferem um pequeno desvio

## Alternative Tax Results
- **results.m**: toma como valores y a porcentagem que prefere um pequeno aumento no limite do Medicaid, e valores x as porcentagens (definidas implicitamente) de indivíduos cobertos pelo Medicaid para resolver o equilíbrio político-econômico nos casos de referência e de FMAP zero; os valores são interpolados. Também plota valores na Figura 7.
- **eqmsolver.m**: função para resolver o ponto onde exatamente 50% das pessoas preferem um pequeno desvio
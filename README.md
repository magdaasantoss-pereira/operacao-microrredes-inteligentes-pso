# Operação de Microrredes Inteligentes (TCC - UFMA)

Modelo de otimização para o gerenciamento energético de microrredes inteligentes operando em **modo ilhado** (contingência/perda da rede principal), comparando operação individual (**SGM**) e colaborativa (**SGMM**) com foco na resiliência e na minimização do corte de cargas prioritárias.

## Contexto Acadêmico
- **Instituição:** Universidade Federal do Maranhão (UFMA) — INCT Energias Oceânicas e Fluviais (IN-OF)
- **Autora:** Magda dos Santos Pereira
- **Orientação:** Prof. Dr. Osvaldo Ronald Saavedra Mendez (Orientador) e Prof. Dr. Denisson Queiroz Oliveira (Coorientador)
- **Data da apresentação:** 17/12/2018

## Metodologia
- **Algoritmo:** *Particle Swarm Optimization* (PSO), formulado como problema de programação não linear com discretização horária (horizonte de 24h, passo de 1h).
- **Parâmetros do PSO:** `itermax = 1000`, `npop = 100`, `wmax = 0.9`, `wmin = 0.4`, `c1 = 2.0`, `c2 = 2.0`.
- **Recursos modelados:** geração fotovoltaica (PV), eólica (PW), gerador diesel (PG), banco de baterias (PB, com restrições de SOC) e intercâmbio de energia entre microrredes no SGMM.
- **Base de dados:** perfis solares da Ilha Grande (MA), eólicos da Ilha dos Lençóis (MA) e curvas típicas de carga alinhadas ao SIN.

### Priorização e Penalidades de Carga
| Classe | Prioridade | Exemplos de Unidades Consumidoras | Penalidade |
| :--- | :--- | :--- | :---: |
| Classe 1 | Alta | Hospitais, telecomunicações, transporte público, iluminação pública | 2,0 |
| Classe 2 | Média | Comercial e industrial | 1,5 |
| Classe 3 | Baixa | Residencial e rural | 1,1 |

## Estudos de Caso e Resultados
Comparação da demanda média atendida em contingência (modo isolado):

| Cenário | Microrrede 1 (C1 / C2 / C3) | Microrrede 2 (C1 / C2 / C3) |
| :--- | :---: | :---: |
| **Caso 1 — SGM (Individual)** | 100,00% / 96,91% / 56,91% | 100,00% / 93,04% / 45,64% |
| **Caso 2 — SGMM (Colaborativo)** | 100,00% / 99,26% / 82,95% | 100,00% / 94,61% / 63,37% |

A operação colaborativa (SGMM) manteve 100% de atendimento às cargas críticas (Classe 1) e elevou de forma expressiva o atendimento às Classes 2 e 3, aumentando a resiliência do sistema.

## Trabalhos Futuros Apontados
- Inclusão de novas microrredes para ampliar a flexibilidade operativa.
- Incorporação de novas fontes de geração.
- Desenvolvimento de módulos de controle inteligente distribuído mais aderentes a *Smart Grids*.

# Operação de Microrredes Inteligentes (TCC - UFMA)

Modelo de otimização para o gerenciamento energético de microrredes inteligentes operando em **modo ilhado** (contingência/perda da rede principal), comparando operação individual (**SGM**) e colaborativa (**SGMM**) com foco na resiliência e na minimização do corte de cargas prioritárias.

## Contexto Acadêmico
- **Instituição:** Universidade Federal do Maranhão (UFMA) — INCT Energias Oceânicas e Fluviais (IN-OF)
- **Autora:** Magda dos Santos Pereira
- **Orientação:** Prof. Dr. Osvaldo Ronald Saavedra Mendez (Orientador) e Prof. Dr. Denisson Queiroz Oliveira (Coorientador)
- **Data da apresentação:** 17/12/2018

## Metodologia
- **Algoritmo:** *Particle Swarm Optimization* (PSO), formulado como problema de programação não linear com discretização horária (horizonte de 24h, passo de 1h).
- **Parâmetros do PSO:** `itermax = 1000`, `npop = 100`, `wmax = 0.9`, `wmin = 0.4`, `c1 = 2.0`, `c2 = 2.0`.
- **Recursos modelados:** geração fotovoltaica (PV), eólica (PW), gerador diesel (PG), banco de baterias (PB, com restrições de SOC) e intercâmbio de energia entre microrredes no SGMM.
- **Base de dados:** perfis solares da Ilha Grande (MA), eólicos da Ilha dos Lençóis (MA) e curvas típicas de carga alinhadas ao SIN.

### Priorização e Penalidades de Carga
| Classe | Prioridade | Exemplos de Unidades Consumidoras | Penalidade |
| :--- | :--- | :--- | :---: |
| Classe 1 | Alta | Hospitais, telecomunicações, transporte público, iluminação pública | 2,0 |
| Classe 2 | Média | Comercial e industrial | 1,5 |
| Classe 3 | Baixa | Residencial e rural | 1,1 |

## Estudos de Caso e Resultados
<img width="811" height="378" alt="image" src="https://github.com/user-attachments/assets/78ef353c-1f88-4af2-b3aa-044e41b4880b" />

Comparação da demanda média atendida em contingência (modo isolado):

| Cenário | Microrrede 1 (C1 / C2 / C3) | Microrrede 2 (C1 / C2 / C3) |
| :--- | :---: | :---: |
| **Caso 1 — SGM (Individual)** | 100,00% / 96,91% / 56,91% | 100,00% / 93,04% / 45,64% |
| **Caso 2 — SGMM (Colaborativo)** | 100,00% / 99,26% / 82,95% | 100,00% / 94,61% / 63,37% |

<img width="840" height="413" alt="image" src="https://github.com/user-attachments/assets/ec177639-941c-466d-abea-dccdeb183002" />

<img width="840" height="421" alt="image" src="https://github.com/user-attachments/assets/b6a83db1-3ed4-4151-ad95-f13f153cb21e" />

<img width="854" height="405" alt="image" src="https://github.com/user-attachments/assets/26c98032-fb47-4c60-ab03-a047f5da4121" />

A operação colaborativa (SGMM) manteve 100% de atendimento às cargas críticas (Classe 1) e elevou de forma expressiva o atendimento às Classes 2 e 3, aumentando a resiliência do sistema.


## Trabalhos Futuros Apontados
- Inclusão de novas microrredes para ampliar a flexibilidade operativa.
- Incorporação de novas fontes de geração.
- Desenvolvimento de módulos de controle inteligente distribuído mais aderentes a *Smart Grids*.




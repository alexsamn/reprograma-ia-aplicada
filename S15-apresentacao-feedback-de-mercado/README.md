![Capa](capa.png)

## ElasMapeiam · Pré-projeto e feedback

Estruturei o ElasMapeiam como pré-projeto, do problema ao pitch, com dados da pesquisa. Depois testei com usuárias e mudei o app a partir do que elas disseram.

```
FICHA DO PROJETO ──────────────────────

Semana ...... 15
Módulo ...... Apresentação + Feedback de Mercado
Tipo ........ Individual
Meu papel ... Pesquisa, pré-projeto, testes e pitch
Ferramentas . Questionário · Social listening · Claude
Status ...... Concluído
```

🔗 **App no ar:** [elasmapeiam.vercel.app](https://elasmapeiam.vercel.app/) · **Código:** [alexsamn/elasmapeiam](https://github.com/alexsamn/elasmapeiam)

### 1. Problema
Ciclistas de São Paulo não sabem se um bicicletário ainda funciona antes de chegar até ele. A informação fica velha e se perde no WhatsApp.

| Dado | Fonte |
|---|---|
| 77 de 162 pessoas (48%) citaram "não sabia onde deixar a bike" como motivo para deixar de ir de bike. Empatou com o clima | Questionário, 15 e 16/11/2026 |
| 54 de 105 usuárias e usuários de bicicletário (51%) já encontraram um fechado, quebrado ou extinto | Questionário |
| 102 de 172 (59%) prenderam a bike onde acharam na hora | Questionário |
| 46 mensagens sobre bicicletário em 3,5 meses, com 11 perguntas e pelo menos 3 sem resposta | Social listening do grupo, 17/07 a 30/10/2026 |
| 7.309 vagas em 70 bicicletários integrados ao transporte | Prefeitura de SP, levantamento de 2024 |

> O questionário teve 172 respostas, mas é uma amostra de conveniência. Não representa todas as ciclistas de SP.

### 2. Objetivo
Responder uma pergunta só: **"Dá pra parar a bike aqui?"**
> Se uma ciclista vir o último relato de um bicicletário, com data, antes de sair de casa, então ela não perde a viagem nem prende a bike em qualquer lugar.

### 3. Processo
1. **Problema:** cruzei o questionário com as conversas do grupo e com o levantamento da Prefeitura.
2. **Benchmark:** analisei soluções que já existem. A mais útil foi o [CicloMapa](https://ciclomapa.app).
3. **Pré-projeto:** em 16/11, preenchi o modelo da Reprograma com 9 seções (proponentes, problema, projetos anteriores, pessoas, processos, plataforma, MVP, porquê e pitch), usando SWOT, Matriz GUT e matriz de riscos.
4. **Teste com usuárias:** 5 testadoras usaram o app em 18/11.
5. **Ajustes:** mudei o app a partir do que elas apontaram.

### 4. Decisões
| Decisão | Por quê |
|---|---|
| Mostrar o último relato com data, não só onde o bicicletário fica | O CicloMapa já mostra a infraestrutura com dados do OpenStreetMap. O que falta é saber se ela funciona hoje |
| Aceitar relato em texto livre e deixar a IA organizar | Diminui o esforço de quem contribui |
| Contribuir direto do card, com o lugar já escolhido (PR #9) | Várias testadoras não acharam o botão + |
| Lista mostra só a área visível do mapa (PR #11) | Escolher o lugar numa lista inteira, sem ordem, não escala |
| Avaliação estruturada: "Dá pra parar a bike aqui?" obrigatória, pílulas opcionais, sem estrelas (PR #12) | Uma pergunta direta é mais rápida de responder e de ler |

### 5. Resultado
**Feedback das 5 testadoras (18/11)**
- **Senti falta de:** contribuir direto do card do lugar; escolher o lugar sem rolar uma lista inteira
- **E se você tentasse:** ícones diferentes para paraciclo e bicicletário (foi para o backlog)

Os dois primeiros pontos viraram os PRs #9 e #11.

### 6. Aprendizados
- **O que funcionou:** definir o critério de corte do questionário antes da coleta. Os dados derrubaram duas hipóteses minhas, a de oficinas e a de que a dor seria maior entre mulheres, e o projeto mudou por isso.
- **O que eu faria diferente:** registrar o feedback no formato "Gostei de / Senti falta de / E se você tentasse" desde o primeiro teste.
- **O que levo para os próximos projetos:** a pesquisa só serve se eu aceitar que ela me contradiga.

### 7. Próximos passos
- [ ] Ícones diferentes para paraciclo e bicicletário
- [ ] Encontrar dado de tempo ou dinheiro perdido por ciclistas

---

← [Voltar para todos os projetos](../README.md) · [Portfólio](https://www.alexsandramoura.com.br) · [LinkedIn](https://www.linkedin.com/in/alexsandramoura)

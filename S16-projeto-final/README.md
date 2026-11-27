![Capa](capa.png)

## ElasMapeiam · Projeto final

Mapa colaborativo que responde "Dá pra parar a bike aqui?". Ciclistas de São Paulo contam como está um bicicletário, a IA organiza o relato e a próxima pessoa vê a informação com data.

```
FICHA DO PROJETO ──────────────────────

Semana ...... 16
Módulo ...... Projeto Final: IA no Dia a Dia de Trabalho
Tipo ........ Individual
Meu papel ... Pesquisa, produto, construção e validação
Ferramentas . Gemini API · Supabase · Vercel
Status ...... Concluído · entregue em 18/11/2026
```

🔗 **App no ar:** [elasmapeiam.vercel.app](https://elasmapeiam.vercel.app/) · **Código:** [alexsamn/elasmapeiam](https://github.com/alexsamn/elasmapeiam)

📂 **Nesta pasta:** [Proposta](proposta.pdf) · [Pitch](pitch.pdf) · [Diagrama](diagrama.png) · [Prompts v1 e v2](prompts.pdf) · [Validação humana](validacao-humana.pdf) · Custos: ver [S14](../S14-escala-e-otimizacao/plano-de-custo.pdf)

### 1. Problema
A informação sobre bicicletários desatualiza e fica perdida no WhatsApp. Na pesquisa, 51% de quem usa bicicletário já encontrou um fechado, quebrado ou extinto, e 59% acabaram prendendo a bike onde acharam na hora.
Detalhes da pesquisa: [S15](../S15-apresentacao-feedback-de-mercado/).

### 2. Objetivo
Entregar uma solução de IA individual, com as 4 peças obrigatórias do edital e um pitch de 5 minutos.
> Se uma ciclista vir o último relato de um bicicletário, com data, antes de sair de casa, então ela não perde a viagem nem prende a bike em qualquer lugar.

### 3. Processo
1. **Pesquisa:** questionário com 172 respostas e social listening do grupo Vespas ([S15](../S15-apresentacao-feedback-de-mercado/)).
2. **Construção:** app com relato em texto livre, organizado pela IA. Escrevi duas versões do prompt ([v1 e v2](prompts.pdf)).
3. **Validação humana:** 3 avaliadoras analisaram 20 casos reais em 2 rodadas, uma para cada versão do prompt.
4. **Escala e custo:** deploy, teste de pico e plano de custo ([S14](../S14-escala-e-otimizacao/)).
5. **Pitch:** 5 minutos de apresentação em 18/11.

### 4. Decisões
| Decisão | Por quê |
|---|---|
| Mostrar os dois números da validação, o bruto e o ajustado | Uma avaliadora mudou de critério no meio. Mostrar só o número melhor esconderia isso |
| Relato com data em vez de só localização | Saber onde fica o bicicletário não basta. É preciso saber se ele funciona hoje |
| Tentativa automática nas chamadas à IA | No teste de pico, muitas chamadas juntas derrubaram o serviço |

### 5. Resultado
![Fluxo do ElasMapeiam](diagrama.png)

**Validação humana (3 avaliadoras, 20 casos reais)** ([planilha](validacao-humana.pdf))

| | Prompt v1 | Prompt v2 |
|---|---|---|
| Resultado bruto | 86% | 82% |
| Sem a avaliadora que mudou de critério | 87% | 90% |

O projeto foi apresentado à banca e recebeu elogios.

### 6. Aprendizados
- **O que funcionou:** o critério de corte do questionário, definido antes da coleta. Ele derrubou duas hipóteses e mudou o rumo do projeto.
- **O que eu faria diferente:** na validação, dar às avaliadoras exemplos de Aprovado e Reprovado e calibrar o critério antes de cada rodada. Critério só em texto deixou uma delas mudar de interpretação no meio.
- **O que ficou faltando:** o edital pedia, no critério de Ética e LGPD, que os riscos fossem discutidos com quem sente o erro. Isso não foi feito.

### 7. Próximos passos
- [ ] Abrir para o grupo Vespas até 02/12
- [ ] Chegar a 30 ciclistas em 30 bicicletários até 18/12
- [ ] Discutir os riscos de erro da IA com as ciclistas

---

← [Voltar para todos os projetos](../README.md) · [Portfólio](https://www.alexsandramoura.com.br) · [LinkedIn](https://www.linkedin.com/in/alexsandramoura)

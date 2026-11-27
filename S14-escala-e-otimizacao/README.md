![Capa](capa.png)

## ElasMapeiam · Do protótipo para o mundo

Coloquei o ElasMapeiam no ar com as chaves protegidas. Depois medi onde ele quebra, calculei quanto custa e organizei as próximas entregas em um roadmap.

```
FICHA DO PROJETO ──────────────────────

Semana ...... 14
Módulo ...... Escala e Otimização
Tipo ........ Individual
Meu papel ... Deploy, segurança, custo e roadmap
Ferramentas . Vercel · Supabase · Gemini API · Google Cloud
Status ...... Concluído
```

🔗 **App no ar:** [elasmapeiam.vercel.app](https://elasmapeiam.vercel.app/) · **Código:** [alexsamn/elasmapeiam](https://github.com/alexsamn/elasmapeiam)

📂 **Nesta pasta:** [Plano de custo (PDF)](plano-de-custo.pdf) · [Planilha com as fórmulas (.xlsx)](plano-de-custo.xlsx)

### 1. Problema
Enquanto só roda no meu computador, o app não serve para nenhuma ciclista. Antes de abrir para o grupo, eu precisava responder três perguntas: ele aguenta uso de verdade? Quanto custa mantê-lo? O que vem primeiro?

### 2. Objetivo
Chegar ao pitch com quatro respostas:
1. **Está no ar:** o link funciona no celular de outra pessoa
2. **Está protegido:** as chaves ficam fora do código e as regras estão ligadas
3. **O que eu descobri:** os limites, os pontos críticos e os custos
4. **O que vem agora:** as 2 prioridades do backlog

### 3. Processo
1. **Publicar:** conectei o repositório à Vercel e cadastrei as chaves como variáveis de ambiente, fora do código.
2. **Acompanhar:** não montei ferramenta de monitoramento com alerta. O acompanhamento é feito por três coisas: a tabela `execucoes_ia`, que registra cada chamada à IA; a view `relatos_com_problema`; e um teto de gastos no Google Cloud.
3. **Testar o pico:** em 17/11, mandei 20 relatos ao mesmo tempo. O Gemini falhou com erro de cota (429), erro de alta demanda (503) e timeout.
4. **Calcular o custo:** levantei os custos fixos e variáveis e conferi os limites dos planos gratuitos nas páginas oficiais.
5. **Organizar o roadmap:** dividi o backlog em Agora, Próximo e Depois, sem pontuação formal.

### 4. Decisões
| Decisão | Por quê |
|---|---|
| Tentar de novo automaticamente, até 3 vezes, e repetir de hora em hora pelo banco | O teste de pico mostrou que muitas chamadas juntas derrubam a IA. Assim, nenhum relato se perde |
| Teto de gastos no Google Cloud | O custo variável é baixo, mas um erro de código pode disparar chamadas sem limite |
| Ficar nos planos gratuitos | Vercel Hobby e Supabase Free cobrem o volume previsto para o lançamento |

### 5. Resultado
**Pontos críticos de escala**
- **IA no pico de uso:** foi o que falhou no teste de 17/11. Corrigido com tentativas automáticas.
- **Moderação humana:** com 1.000 relatos por mês, a estimativa é de cerca de 8,3 h de moderação. Esse é o gargalo que a tecnologia não resolve.

**Custo** ([plano completo](plano-de-custo.pdf))

| Tipo | Valor | Base |
|---|---|---|
| Fixo | R$ 0/mês | Vercel Hobby e Supabase Free (páginas oficiais, 22/11/2026) |
| Variável | ≈ R$ 0,0055 por relato | 900 tokens de entrada e 500 de saída, preço da Gemini API em 17/11 (estimativa) |
| 100 relatos/mês | ≈ R$ 0,55 | volume hipotético |
| 1.000 relatos/mês | ≈ R$ 5,51 | estimativa |

**Roadmap**

| Agora | Próximo | Depois |
|---|---|---|
| Pôr no mapa os lugares que o grupo mais cita: Conjunto Nacional, CCSP, Ceasa, Paraíso, Memorial e Cinesesc | Abrir para o grupo Vespas até 02/12 | Importar bicicletários do OpenStreetMap |
| Fechar com as administradoras do grupo a mensagem de lançamento, a rotina de moderação e o texto de privacidade (LGPD) | Meta: 30 ciclistas em 30 bicicletários até 18/12 | Incluir segurança percebida (medo de assédio) |

### 6. Aprendizados
- **O que funcionou:** testar o pico antes de abrir para o grupo. A falha apareceu no teste, não com usuárias reais.
- **O que eu faria diferente:** colocar as tentativas automáticas desde a primeira versão. Mandar muitas chamadas de uma vez para a IA derruba o serviço.
- **O que levo para os próximos projetos:** custo de IA por uso pode ser quase zero e, mesmo assim, o tempo humano de moderação vira o custo principal.

### 7. Próximos passos
- [ ] Pôr no mapa os 6 lugares mais citados pelo grupo
- [ ] Fechar mensagem de lançamento, moderação e LGPD com as administradoras

---

← [Voltar para todos os projetos](../README.md) · [Portfólio](https://www.alexsandramoura.com.br) · [LinkedIn](https://www.linkedin.com/in/alexsandramoura)

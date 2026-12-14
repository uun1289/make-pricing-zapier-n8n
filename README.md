# Make.com vale a pena? Quanto custa por mês, quando supera Zapier e n8n e quem não deveria assinar (com tabela de planos e consumo real de créditos)

Make.com vale a pena quando a sua automação tem alguma complexidade de verdade: roteamento condicional, processamento de listas, três ou mais sistemas conectados no mesmo fluxo, alguém no time disposto a aprender e manter os cenários, e um volume que já faz a conta do Zapier doer no cartão. Se pelo menos três dessas cinco condições descrevem o seu caso, a resposta é sim. Se você só precisa mandar uma notificação no Slack quando chega um formulário, o Zapier resolve em vinte minutos e você economiza semanas de aprendizado.

Essa distinção importa porque o Make é, ao mesmo tempo, a plataforma de automação sem código mais poderosa da sua faixa de preço e a mais difícil de dominar. Neste artigo você encontra os preços atuais dos cinco planos, o consumo de créditos que ninguém calcula antes de assinar, a comparação honesta com Zapier e n8n, e o que esperar de suporte, confiabilidade e uso no Brasil.

> **Resumo rápido:** para quem tem fluxos complexos, o Make é uma das melhores relações poder/preço da categoria — o plano Core custa **US$ 10,59/mês na cobrança mensal** (10.000 créditos), e a versão gratuita traz 1.000 créditos por mês para testar antes de pagar qualquer coisa.
> 👉 [Ver o preço atual dos planos e criar uma conta grátis](https://www.make.com/en/pricing?pc=mation)

## Quanto custa o Make: Free, Core, Pro, Teams e Enterprise

O Make cobra em **créditos**: em regra, cada ação de módulo consome 1 crédito, incluindo gatilhos e checagens agendadas. Funções de IA são cobradas separadamente, por tokens. A tabela abaixo usa os preços de cobrança mensal, que apareceram de forma consistente em mais de uma fonte recente. Os valores anuais variam por região e por quando você consulta a página (relatos vão de US$ 9 a US$ 12 para o Core), então confirme no checkout antes de fechar — o anual costuma sair cerca de 15% mais barato.

| Plano | Cobrança mensal | Créditos/mês | Destaques | Link |
| --- | --- | --- | --- | --- |
| **Free** | US$ 0 | 1.000 | 2 cenários ativos, intervalo de 15 min, execução de 5 min | [Criar conta gratuita](https://www.make.com/en/register?pc=mation) |
| **Core** | US$ 10,59 | 10.000 | Cenários ilimitados, intervalo de 1 min | [Ver o Core na página oficial](https://www.make.com/en/pricing?pc=mation) |
| **Pro** | US$ 18,82 | 40.000 | Variáveis customizadas, suporte prioritário | [Comparar Core e Pro](https://www.make.com/en/pricing?pc=mation) |
| **Teams** | US$ 34,12 | 80.000 | Colaboração multiusuário | [Ver planos para equipes](https://www.make.com/en/pricing?pc=mation) |
| **Enterprise** | Sob consulta | Customizável | Proteção contra estouro de créditos, suporte 24/7 | [Falar com o time de vendas via página oficial](https://www.make.com/en/pricing?pc=mation) |

Antes de escolher o anual, um aviso que vale mais que qualquer desconto: a política oficial do Make é de **sem reembolso em dinheiro** ("no cash refund policy", no próprio site de ajuda). O plano anual é cobrado de uma vez, o ano inteiro, e não há garantia de devolução em nenhuma página oficial. O Código de Defesa do Consumidor prevê 7 dias de arrependimento para compras online (art. 49), mas aplicar isso contra uma empresa estrangeira não é garantido; trate como alerta, não como parecer jurídico. Se você ainda está testando, assine o mensal — dá para cancelar a qualquer momento, o plano pago vai até o fim do ciclo e a conta volta para o Free. Créditos extras, quando comprados, custam 25% mais caros que os do plano e expiram no fim do ciclo.

👉 [Conferir os preços com cobrança mensal e anual na página oficial](https://www.make.com/en/pricing?pc=mation)

## Quanto o Make custa de verdade: os créditos que ninguém conta

O preço do plano é só a entrada. O que estoura a fatura são três hábitos de construção que a maioria dos tutoriais ignora.

**Cenário parado consome crédito.** A documentação oficial de credits diz, textualmente, que mesmo quando o gatilho não encontra dado novo, a checagem custa 1 crédito. Um cenário agendado para rodar a cada 15 minutos faz 96 checagens por dia, cerca de **2.880 créditos por mês** antes de executar qualquer ação útil. Com 10.000 créditos do Core, quatro cenários assim já engolem a franquia fazendo nada. Prefira webhooks (gatilhos instantâneos) sempre que o aplicativo oferecer: eles não fazem polling.

**A cobrança é por item, e loops multiplicam.** Um gatilho que retorna 10 linhas para um cenário com 2 ações custa 1 + 20 = 21 créditos, e não 3. Um loop sobre 500 registros com 3 módulos cada são 1.500 créditos numa execução só. Faça a conta do total de módulos por item antes de montar o cenário, e coloque o **filtro no começo do fluxo**: roteadores e filtros não consomem crédito, então descartar o que não interessa logo no início é de graça.

**Passos de IA custam mais.** O AI Toolkit e os AI Agents do Make adicionam créditos com base no consumo de tokens, por cima do crédito base de cada operação. Para uso pesado de IA, vale conectar sua própria chave (OpenAI, Anthropic) — disponível nos planos pagos — e pagar os tokens direto ao provedor.

Com isso, três ajustes derrubam a conta sem perder função: estique o intervalo das checagens agendadas para o máximo que o processo tolera, mantenha filtros no primeiro bloco do cenário, e troque polling por webhook onde existir. A empresa nasceu em 2012 como Integromat, foi comprada pela Celonis em outubro de 2020 e rebatizada Make em fevereiro de 2022 — plataforma madura, com catálogo de mais de 3.500 integrações.

## Make vs Zapier vs n8n: qual encaixa no seu caso?

| Critério | Make | Zapier | n8n |
| --- | --- | --- | --- |
| Plano grátis | 1.000 créditos/mês | 100 tasks | Community Edition (self-hosted) |
| Entrada paga | US$ 10,59/mês (mensal), 10.000 créditos | Professional a US$ 19,99/mês (anual), 750 tasks | Cloud Starter €20/mês (anual), 2.500 execuções |
| Unidade de cobrança | Crédito por ação de módulo | Task | Execução de workflow |
| Self-hosted | Não | Não | Sim (Community Edition) |
| Melhor para | Fluxos complexos e visuais | Conexões simples e rápidas | Times técnicos com controle total |

Os números contam só parte da história. O Zapier não cobra pelos gatilhos, então automações curtas e pouco frequentes podem custar praticamente o mesmo nas duas plataformas — e nele uma pessoa sem perfil técnico entrega resultado no mesmo dia. Para fluxos com muitas etapas, o cálculo inverte: cada ação vira uma task cobrável no Zapier, enquanto 10.000 créditos do Make dão fôlego para bem mais. Quem já publicou comparações detalhadas estima o Make de 3 a 4 vezes mais barato em fluxos complexos; confira com o seu próprio cenário antes de decidir. O n8n entra na conta quando existe equipe técnica: self-hospedar elimina quase todo o custo por execução, em troca de assumir servidor, backup e atualizações — e vale ler a Sustainable Use License se a ideia for revender automação hospedada.

## Quem não deveria assinar o Make

Honestidade aqui economiza dinheiro de dois lados. Pense duas vezes antes de assinar se:

- **Suas automações são duas ou três tarefas triviais.** Formulário para planilha, aviso quando fecha um negócio. O Zapier entrega isso com menos atrito, e a pessoa que vem depois de você entende a ferramenta em uma tarde.
- **Ninguém no time pode ser o dono dos cenários.** O básico (um fluxo de dois passos) se aprende em uma tarde; routers, iteradores, agregadores e mapeamento de dados aninhados pedem semanas de prática real. Se o responsável troca a cada seis meses, cada troca recomeça a curva.
- **O processo não está documentado.** Times constroem cenários bonitos para fluxos que ninguém entende completamente, e descobrem no meio do caminho que duas áreas discordam sobre o que fazer num caso extremo. A tela visual do Make organiza o desenho; ela não organiza o processo.
- **Você é um time técnico obcecado por custo por execução.** O n8n self-hosted ganha dessa disputa.

## Make no Brasil: integrações, dólar e LGPD

Para o mercado brasileiro, o catálogo cobre o essencial: o **WhatsApp Business Cloud tem app oficial**, e há módulos para Hotmart, Pipedrive e RD Station (este com documentação limitada); o Bling existe como app da comunidade. Serviços sem módulo pronto entram por HTTP ou webhook, o que na prática conecta qualquer API REST.

Três ressalvas de quem paga em real. A cobrança é **em dólar, via Stripe**, com cartão e carteiras digitais; não há PayPal para assinatura e o Pix não aparece como opção, então o custo final oscila com o câmbio. A interface e a central de ajuda são em inglês, embora a Maia, a assistente de IA do Make, responda em português. E a declaração de privacidade menciona GDPR, sem menção à LGPD; os dados podem ficar em região europeia ou americana, mas as funções de IA da própria empresa são processadas nos EUA mesmo em contas europeias. Se automação crítica com suporte local contratual é requisito, valide esse ponto antes de fechar qualquer plano.

👉 [Criar uma conta grátis e testar a integração com o WhatsApp](https://www.make.com/en/register?pc=mation)

## O Make é confiável? O que as avaliações e o histórico dizem

A reputação do Make é polarizada, e os números mostram isso sem rodeio. No Trustpilot, lendo em novembro de 2026, a nota é **2,5 em 175 avaliações**, com 48% de cinco estrelas e 37% de uma estrela — distribuição típica de produto que divide opiniões sobre cobrança e suporte, embora as próprias avaliações devam ser lidas caso a caso. Médias em catálogos como FindSaaS ficam em torno de 4,6. Em segurança, o site declara auditorias SOC 2 Tipo II e SOC 3 e certificação ISO 27001.

O histórico público de status (que não cobre o ano inteiro) registra alguns sustos em 2026: uma queda via Cloudflare em dezembro passado com o site fora por minutos, cerca de 27 minutos de execuções paradas numa região dos EUA em março, um incidente no fim de julho com aproximadamente 250 cenários falhando e aberto por mais de um dia, e em agosto uma atualização desativou cenários enquanto alguns modelos da Anthropic e da OpenAI ficaram indisponíveis na IA própria por quase seis dias. Nada disso desqualifica a plataforma para trabalho com clientes, mas muda a forma de usá-la: adicione tratamento de erro e notificação de falha nos cenários (conexões que precisam de reautorização e colunas renomeadas em planilhas são causas clássicas de parada silenciosa) e ative a verificação em duas etapas na sua conta.

## Perguntas frequentes

**Preciso saber programar?** Não, mas precisa pensar em lógica: dado entra, é transformado, segue por caminhos. Uma automação de dois passos sai em uma tarde; dominar o resto leva semanas, e os cursos gratuitos da Make Academy com certificados ajudam bastante.

**O Make é mais barato que o Zapier?** Em fluxos de muitas etapas, sim, com folga. Em automações curtas com gatilhos raros, a diferença some, porque o Zapier não cobra gatilhos. Monte o mesmo fluxo nos dois e compare o número.

**Dá para cancelar e receber de volta?** Cancelar, a qualquer momento. Reembolso em dinheiro, não — a política oficial é clara. Por isso, teste no mensal e só migre para o anual quando o consumo estiver estável.

**O que é o Make AI Agent?** Um agente que decide quais ferramentas chamar dentro do cenário, lançado em open beta em 2 de fevereiro de 2026; funcionalidades e preços podem mudar. Todos os planos usam o provider de IA do Make (com custo extra por token); planos pagos aceitam providers próprios.

**Vale a pena começar pelo grátis?** Sim. Os 1.000 créditos mensais, 2 cenários ativos e o intervalo de 15 minutos bastam para montar e testar a primeira automação sem pagar nada.

## Qual plano escolher e o que fazer antes de pagar

A regra final, resumida: **comece no Free** e valide o fluxo com dados reais. Se o consumo ficar abaixo de 1.000 créditos, você provavelmente nem precisa do Make pago. Passou disso, o **Core a US$ 10,59/mês (mensal)** cobre a maioria dos usos sérios de pequeno negócio. O Pro só se justifica pelo suporte prioritário e pelas variáveis customizadas; o Teams entra quando há várias pessoas construindo juntos.

Antes de fechar, duas coisas: assine a **cobrança mensal** enquanto estiver testando (lembre do "no cash refund") e ative a **verificação em duas etapas** na conta. Com isso feito, é só medir os créditos do primeiro mês e ajustar.

👉 [Ver os planos do Make e começar pela versão gratuita](https://www.make.com/en/register?pc=mation)

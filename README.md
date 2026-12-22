# BovoTech Solutions

Empresa de desenvolvimento de software e sistemas sob medida. A BovoTech está começando e preparada para 2027, com foco em sites para negócios locais e em produtos digitais próprios.

## 📌 Para que serve este repositório

Este é o repositório central de **gestão da BovoTech**, organizado com o **GitHub Projects**.

Aqui ficam os quadros de trabalho, o acompanhamento de clientes, as tarefas dos produtos e as decisões da empresa. O código de cada projeto **não** fica aqui: cada site e cada produto tem o seu próprio repositório.

> Regra simples: gestão aqui, código no repositório do projeto.

## 🗂️ Estrutura de repositórios

| Repositório | Para que serve |
| --- | --- |
| `bovotech-gestao` | Este repositório: quadros, issues de gestão e decisões |
| `bovotech-site` | Site institucional da BovoTech |
| `cardapio-3d` | Produto fixo Cardápio 3D |
| `site-<cliente>` | Um repositório por site de cliente fechado |

Exemplos de repositórios de clientes: `site-ad10`, `site-agrobiga`.

A publicação dos sites é feita pela **Vercel**, conectada ao GitHub. Ao enviar uma alteração para a branch principal do repositório do cliente, a Vercel publica a nova versão automaticamente.

Enquanto um site ainda é só uma demonstração para prospecção, ele pode ficar como prévia. Quando o cliente fechar, o site ganha repositório próprio, domínio do cliente e entra no quadro de operação.

## 🎯 Quadro 1 — Prospecção e clientes

Acompanha cada oportunidade, do primeiro contato até o fechamento.

| Coluna | Significado |
| --- | --- |
| **A enviar** | Site demo pronto, mensagem ainda não enviada |
| **Enviado** | Mensagem enviada, aguardando resposta |
| **Respondeu** | Cliente respondeu; registrar o que ele disse |
| **Negociando** | Valor apresentado e conversa em andamento |
| **Fechado** | Cliente aceitou; criar repositório e iniciar a entrega |
| **Perdido** | Não fechou; registrar o motivo para aprender com ele |

### O que vai em cada card

Todo card de cliente deve ter:

- Nome da empresa e do contato
- Link do site demo ou do site publicado
- Valor proposto e condições de pagamento
- Última conversa, resumida em uma ou duas linhas
- **Próximo passo** e **data** para executá-lo

Sem próximo passo e data, o card está incompleto.

### Cards iniciais

| Cliente | Contato | Situação |
| --- | --- | --- |
| Studio AD10 | Almir | Site publicado em [ad10.vercel.app](https://ad10.vercel.app/) |
| ALPA Segurança do Trabalho | Almir | Site demo pronto para enviar |
| Estação Cerealista | Raul | Site demo pronto para enviar |
| Agrobiga | Gustavo Perim | Site demo pronto para enviar |
| Vital Fit Academia | Vasco | Respondeu pedindo o custo |
| Tendência Store | — | Prospecção presencial |

Valores já definidos para a **Vital Fit Academia**: R$ 890 no Pix, R$ 800 em dinheiro ou R$ 900 no cartão, com manutenção opcional de R$ 79/mês.

## 🍽️ Quadro 2 — Cardápio 3D

Produto fixo da BovoTech para restaurantes da região.

O cliente chega à mesa, escaneia o **QR Code** ou encosta o celular na tag **NFC**, abre o cardápio direto no navegador — sem baixar aplicativo — e, no prato que interessar, vê o prato em **3D e realidade aumentada sobre a própria mesa**, em tamanho real.

### Colunas por fase

| Coluna | Objetivo |
| --- | --- |
| **Fase 0 — Protótipo** | Protótipo demonstrável para mostrar ao dono do restaurante |
| **Fase 1 — MVP** | Primeira versão funcional do produto |
| **Fase 2 — Piloto** | Teste real com um restaurante parceiro |
| **Fase 3 — Produto** | Versão pronta para vender e escalar |

Cada tarefa do plano de desenvolvimento do Cardápio 3D vira uma **issue** neste quadro, na coluna da fase correspondente.

### Stack decidida

- **Backend:** Python + FastAPI
- **Cardápio do cliente:** HTML, CSS e JavaScript + `model-viewer` para o 3D/AR no navegador
- **Banco de dados:** SQLite no protótipo, PostgreSQL no produto
- **Arquivos 3D e fotos:** armazenamento em nuvem com CDN

O Python cuida do servidor: API do cardápio, cadastro de restaurantes, mesas e pratos, geração de QR Codes e automações. O que o cliente vê na mesa é sempre web, porque é o navegador do celular que faz a realidade aumentada.

## 🛠️ Quadro 3 — Operação e manutenção

Quadro sugerido para cuidar do que já está no ar depois da venda:

- Sites publicados e seus domínios
- Manutenções mensais ativas e data de cobrança
- Domínios e renovações, com vencimento registrado
- Pedidos de alteração de clientes
- Problemas e correções em sites no ar

Cada site no ar tem um card com cliente, domínio, repositório, valor da manutenção e próxima renovação.

## 🏷️ Convenções

### Labels sugeridas

| Label | Uso |
| --- | --- |
| `cliente` | Assunto ligado a um cliente ou prospecção |
| `produto` | Produto fixo, como o Cardápio 3D |
| `site` | Criação ou alteração de site |
| `bug` | Erro a corrigir |
| `melhoria` | Evolução do que já funciona |
| `comercial` | Preço, proposta, negociação e cobrança |
| `urgente` | Precisa de atenção imediata |

### Issues

- **Uma issue por tarefa.** Se a tarefa tem duas entregas, são duas issues.
- Padrão de nome: `[Cliente ou produto] ação clara` — por exemplo: `[Vital Fit] Enviar proposta com valores`, `[Cardápio 3D] Protótipo com prato em AR`.
- A issue descreve o que será feito e como saber que ficou pronto.
- **Fechar a issue só com a entrega verificada**: site aberto e conferido, mensagem enviada, valor recebido. Não fechar por intenção.

### Commits

Mensagens de commit claras e no imperativo, dizendo o que mudou:

```text
Adiciona seção de serviços no site da ALPA
Corrige link do WhatsApp no site do AD10
Atualiza preços do cardápio
```

## 📅 Fluxo de trabalho semanal

1. **Revisar os quadros** no começo da semana: o que está parado, o que vence e o que é prioridade.
2. **Mover os cards** conforme o andamento real, não conforme o plano.
3. **Registrar respostas de clientes no mesmo dia** em que chegarem, com o próximo passo e a data.
4. Fazer follow-up de quem não respondeu, respeitando feriados e fins de semana.
5. Fechar a semana conferindo entregas, cobranças e renovações próximas.

## 💰 Preços de referência

> [!WARNING]
> Valores **em validação**. Servem como referência interna e podem mudar conforme os primeiros fechamentos e a medição de custos reais.

### Sites

| Item | Valor |
| --- | ---: |
| Site one page — amigos e lançamento | R$ 790 |
| Site one page — padrão | R$ 990 |
| Manutenção mensal (opcional) | R$ 79/mês |

A manutenção cobre hospedagem, pequenas alterações e suporte, para o cliente não se preocupar com a parte técnica.

### Cardápio 3D

| Item | Valor |
| --- | ---: |
| Implantação | R$ 990 |
| Mensalidade | R$ 149/mês |
| Prato 3D extra | R$ 79 |

Os valores do Cardápio 3D são uma hipótese até medir o tempo e o custo reais de produção de cada prato em 3D no protótipo.

## ⭐ Regras de ouro

1. **Nunca inventar dado de cliente no site demo.** Sem preço, horário, telefone ou depoimento que não seja real. O que não foi confirmado, não entra.
2. **Confirmar WhatsApp e horários antes de publicar.** Número errado no site é cliente perdido para o negócio.
3. **Não cobrar follow-up em feriado.** Mensagem comercial espera o próximo dia útil.
4. **Silêncio não é consentimento.** Sem resposta do cliente, nada é publicado, cobrado ou alterado em nome dele.
5. Registrar tudo no quadro: conversa que só está no WhatsApp se perde; conversa registrada vira histórico da empresa.

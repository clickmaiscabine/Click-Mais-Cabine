# Registro de Decisões — Click Mais OS

Status: homologated  
Atualizado em: 2026-12-21

Este arquivo registra decisões humanas funcionais e arquiteturais em linguagem curta. ADRs detalham decisões arquiteturais quando necessário.

| ID | Decisão | Status | Substitui/impacta |
|---|---|---|---|
| DEC-001 | GitHub é a fonte canônica dos artefatos versionáveis do projeto. | homologated | fundação |
| DEC-002 | Supabase é a fonte canônica do estado operacional; Trello é projeção/cockpit humano. | homologated | fundação |
| DEC-003 | Chatwoot fica fora do projeto V1; Trello + Supabase assumem acompanhamento e registro de estado. | homologated | atualiza ADR-0005/arquitetura anterior |
| DEC-004 | A principal entrada comercial prevista são anúncios → landing pages → WhatsApp. | homologated | nova |
| DEC-005 | As landing pages iniciais são Cabine de Fotos, Plataforma 360 e Totem de Fotos. | homologated | nova |
| DEC-006 | A mensagem predefinida/tagueada do botão “Quero orçamento” deve servir como sinal de origem e produto de interesse. | homologated | nova |
| DEC-007 | Um contato se torna lead qualificado quando um orçamento é efetivamente enviado. | homologated | redefine criação de lead operacional |
| DEC-008 | O card do Trello Comercial nasce em ORÇAMENTO, após `ORCAMENTO_ENVIADO`, e não na primeira mensagem. | homologated | substitui projeção “novo customer_event → criar cartão” |
| DEC-009 | Ordem do Trello Comercial: ORÇAMENTO → RESPOSTA → FAC/DÚVIDAS → NEGOCIAÇÃO BOT/HUMANO → FECHAMENTO → GANHO/PERDIDO. | homologated | substitui desenho preliminar anterior |
| DEC-010 | Orçamento vem antes do processo de venda; “venda” designa explicações, diferenciais, dúvidas, objeções, negociação autorizada e condução ao fechamento. | homologated | esclarece terminologia |
| DEC-011 | Mover o card não apaga histórico: coortes e campanhas consultam dados canônicos no Supabase. | homologated | nova |
| DEC-012 | Leads PERDIDOS permanecem na base histórica e podem pertencer a coortes; elegibilidade de campanha é decidida por regra própria. | homologated | nova |
| DEC-013 | Trello Comercial e Trello Logística são quadros com responsabilidades diferentes; operação logística não deve ser duplicada no funil comercial. | homologated | consolida arquitetura |
| DEC-014 | O Projeto Executivo pode detalhar decisões homologadas, mas qualquer mudança exige registro explícito e, quando arquitetural, ADR. | homologated | governança |
| DEC-015 | Para eventos com data registrada, programar a entrega do link OneDrive para 12h do dia calendário seguinte à data da festa, no fuso America/Sao_Paulo; executar o envio quando a pasta estiver pronta e vinculada ao evento. | homologated | detalha ADR-0004; workflow CM-WF-140 |
| DEC-016 | Entregar ao cliente um link OneDrive padrão “Anyone/qualquer pessoa com o link”, somente para visualização, com download permitido; não exigir autenticação ou identidade do destinatário. O cliente recebe o link pelo WhatsApp e pode repassá-lo; qualquer pessoa que o obtenha poderá acessar as fotos. | homologated | detalha ADR-0004; workflow CM-WF-140 |
| DEC-017 | Para eventos com data registrada, o marco de entrega passa a ser a virada da meia-noite do dia seguinte à festa, e o envio só ocorre na janela 08:00–09:59 America/Sao_Paulo. Fora da janela nada é enviado e o lote não se perde. Substitui a hora fixa de 12h de DEC-015. | homologated | substitui DEC-015 |
| DEC-018 | O link da pasta do evento é obtido sem credencial própria do fluxo, pelo verbo “Copiar Link” do cliente do OneDrive já autenticado na máquina; não há login, OAuth nem app registrado. O escopo do link permanece o de DEC-016. Ver ADR-0007. | homologated | detalha DEC-016; ADR-0007 |
| DEC-019 | A entrega pós-evento é considerada concluída somente com as duas condições no board 3.1: etiqueta `link one - ok` no card e card na coluna CONCLUIDOS. Etiqueta sem envio comprovado no ledger é divergência reportada, nunca reenvio ao cliente. | homologated | detalha ADR-0004; DEC-015 substituída por DEC-017 |
| DEC-020 | O livro financeiro só é confirmado por extrato bancário. A notificação financeira diária de fonte externa (protocolo CMC-FIN-INGESTAO-V1) é evidência documental complementar: tem ledger próprio, validação de integridade, quarentena e idempotência, não lança no livro e não concilia sozinha. Remetentes autorizados, endereços e detalhes operacionais ficam somente no ambiente privado. | homologated | nova; ADR-0008 |

## Regra de alteração

Nunca editar uma decisão antiga para esconder mudança histórica.

Quando uma decisão mudar:
- criar nova DEC;
- indicar qual decisão foi substituída;
- atualizar changelog;
- criar/atualizar ADR quando houver impacto arquitetural.

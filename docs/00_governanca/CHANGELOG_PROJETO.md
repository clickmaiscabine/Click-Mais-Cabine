# Changelog do Projeto — Click Mais OS

## 2026-12-22 — Atlas v1.11.0: regra da ausência de valor (reg/21) — linha sem valor não bloqueia o lote e vira tarefa no Painel da Vida; lote QTFIN-20261221-003 reprocessado

- Atlas Operacional atualizado para a edição **v1.11.0** (snapshot `CM-ATLAS-adf2450e9a4b`, 357 componentes · 70 fluxos · 116 lacunas · 21 regras): decisão do dono (22/12/2026) — **ausência de valor (`amount_cents` vazio) ou de hora em linha única não bloqueia o lote**; o lote é processado normalmente, o registro entra com `amount_cents` NULL (desconhecido, não zero) e `estado_financeiro = revisao_manual`, e o conteúdo da linha vai ao **Painel da Vida** como tarefa para decidir (pagar, contestar ou cancelar) e registrar a evidência. Implementado em `quati_ingestao.py` (divergência `valor_ausente`, tarefa via API do Painel, 39 testes); o lote `QTFIN-20261221-003` (1 registro, Guia DAS 11/2026 agendado 21/12) saiu da quarentena por `--reprocessar` — `l/financeiro/quati_003` resolvida. As etiquetas `Cabine AI` e `Set Fotografico` foram habilitadas no board 3.1 - LOGISTICA (card modelo `2030 - ETIQUETAS UTILIZADAS`) — `l/operacao/etiquetas_logistica` resolvida.
- Nenhuma mudança de fluxo de cliente; pacotes de BI e CO regerados na edição privada (os da v1.10.0 arquivados).

## 2026-12-22 — Atlas v1.10.0: etiquetas Cabine AI e Set Fotografico no 4 - ARTE; sequência homologada do LumaBooth (skill lumabooth-360-configuracao, dash.lumabooth.com) entregue ao cm-operacao

- Atlas Operacional atualizado para a edição **v1.10.0** (snapshot `CM-ATLAS-baa5d54355d8`, 357 componentes · 70 fluxos · 116 lacunas · 20 regras): conferido pela API do Trello que o board `4 - ARTE` já tem as etiquetas `Cabine AI` e `Set Fotografico` (além de CABINE DE FOTOS, Totem de Fotos, Plataforma 360, VIDEO - PLATAFORMA 360); no board `1 - LOGISTICA` (e `3.1`) as duas ainda não aparecem — lacuna nova `l/operacao/etiquetas_logistica`. A sequência homologada da Plataforma 360 foi localizada na skill **`lumabooth-360-configuracao`** (20/12/2026, perfil cm-co), com o painel `https://dash.lumabooth.com` e o documento-base `procedimento-configuracao-lumabooth-fotoshare.md`; em 22/12/2026 foi copiada para o default e para o `cm-operacao`, com descrição ajustada ("Use ao configurar o 360 no LumaBooth (template e áudio).") e link cruzado na skill `carregamento-artes-evento`. Lacunas `l/operacao/lumabooth_seq` e `l/operacao/etiquetas_board` resolvidas; `c/operacao/lumabooth` e `f/operacao/carregamento_festa` passam a verde.
- Nenhuma mudança de fluxo de cliente; pacotes de BI e CO regerados na edição privada (os da v1.9.0 arquivados).

## 2026-12-21 — Atlas v1.9.0: carregamento das artes no dia da festa por etiqueta do cartão (Breeze, Cabine IA, LumaBooth); cadeia links → site → QR → bio

- Atlas Operacional atualizado para a edição **v1.9.0** (snapshot `CM-ATLAS-287e2a0f98fd`, 357 componentes · 70 fluxos · 115 lacunas · 16 conciliações · 20 regras): o **carregamento das artes nos softwares no dia da festa** é do **cm-operacao** — o mesmo responsável por carregar a arte da cabine de fotos no DSLR Remote Pro (Breeze) — e é determinado pela **etiqueta do cartão** no Trello `4 - ARTE`: Tótem (arte no Breeze); CABINE DE FOTOS (Breeze do operador indicado); Set fotográfico (Breeze do operador indicado); **Cabine IA** (preset de layout de 1 foto no Breeze + painel Eventos do software Cabine IA: opção A — 3 variações do mesmo estilo, B — 3 estilos diferentes, C — 3 enquadramentos; e Temas — 1, 2 ou 3 imagens, 1 container por tema); **Plataforma 360** via LumaBooth (template e áudio).
- Registradas a regra **`reg/20`**, o fluxo **`f/operacao/carregamento_festa`** (etiqueta → arte → Breeze → Cabine IA → LumaBooth → links da festa → botões encadeados do site no GitHub → QR → link da bio do Instagram via e-mail ao Quati), os componentes `c/operacao/carregamento_artes`, `c/operacao/cabine_ia` e `c/operacao/lumabooth`, as relações `r/44`–`r/45` e as lacunas `l/operacao/etiquetas_board` (etiquetas CABINE IA e SET FOTOGRÁFICO ainda não existem no board 4 - ARTE) e `l/operacao/lumabooth_seq` (sequência homologada do LumaBooth não documentada). Skill **`carregamento-artes-evento`** entregue ao perfil cm-operacao.
- Nenhuma mudança de fluxo de cliente; pacotes de BI e CO regerados na edição privada (os da v1.8.0 arquivados).

## 2026-12-21 — Atlas v1.8.0: bp-infra v1.0.1 homologado pelo CO incorporado ao ORIGINAL_DOCS

- Atlas Operacional atualizado para a edição **v1.8.0** (snapshot `CM-ATLAS-71336d0858c7`, 354 componentes · 69 fluxos · 113 lacunas · 16 conciliações · 19 regras): o **bp-infra v1.0.1** (16.360 B · sha256 `6660aee3…45b0`) foi **homologado pelo CO em 21/12/2026** (cartão `t_464a196b`; parecer da v1.0.0 em `t_6dfa7138`) e incorporado ao `ORIGINAL_DOCS` (agora 11 documentos originais); a fonte `bp-infra` passa a apontar a v1.0.1 e a lacuna `l/infra/02` (pendência de homologação) fica **resolvida**.
- A observação do monitor do Canal Condutor (`j/infra/01`, cron `14bce2884a96`) foi corrigida: é **script-gate** (`no_agent=false`, `canal_condutor_check.py` devolve `wakeAgent=false` sem envelope e só acorda o agente com envelope pendente) — não um job `no_agent; sem LLM`.
- Nenhuma mudança de fluxo de cliente; pacotes de BI e CO regerados na edição privada (os da v1.7.0 ficaram arquivados).

## 2026-12-21 — Atlas v1.6.0: distribuição de frentes, linha 09 Infraestrutura e Quati (Muse); DEC-020 e ADR-0008

- Atlas Operacional atualizado para a edição **v1.6.0** (snapshot `CM-ATLAS-0ce014b0a62d`, 354 componentes · 69 fluxos · 111 lacunas · 16 conciliações · 16 regras · 10 grupos · 11 perfis): nova linha **09 Infraestrutura** (Hermes default como responsável técnico; CO como supervisor), **Quati (Muse)** registrado como agente externo declarado (estado cinza: declarado não é verificado) com interfaces em financeiro, pós-venda, operação, marketing e CO, e a **distribuição de donos das frentes novas** de 21/12 (arte/vídeo, layout da cabine, aplicação no Breeze, estoque e custo, sites de entrega, GIE, canal WhatsApp e departamento 06). Regras `reg/10`–`reg/16`; conciliações `x/14`–`x/16`; lacunas `l/infra/01`, `l/infra/02`, `l/financeiro/quati_horario`, `l/operacao/estoque`, `l/marketing/video_custo`; lacunas `l/arte/L7` e `l/co/L-CEO-05` e conciliação `x/01` encerradas pela decisão de 21/12/2026.
- Registrada a **DEC-020** (política de recebimento: extrato confirma; notificação financeira externa é evidência documental complementar — não lança no livro e não concilia sozinha) e criada a **ADR-0008** para o mecanismo (protocolo versionado, validação bloqueante com quarentena, ledger próprio, idempotência por chaves, leitura somente-leitura do e-mail). Motivo medido: lote de 21/12/2026 validado (42 registros, SHA-256 conferido, 10/10 passos) sem tocar no livro. Remetentes autorizados, endereços e listas permanecem exclusivamente no ambiente privado.
- Pacotes de BI e CO regerados na edição privada a partir da própria ferramenta (7 e 9 focos); os da v1.1.0 ficaram arquivados. Nenhuma mudança de fluxo de cliente.

## 2026-12-21 — Atlas v1.7.0: segunda rodada da decisão de 21/12 (aceite CO/BI, Canal Condutor, Quati, estoque, teto de vídeo, bp-infra v1.0.0)

- Atlas Operacional atualizado para a edição **v1.7.0** (snapshot `CM-ATLAS-9f22f22bf419`, 354 componentes · 69 fluxos · 113 lacunas · 16 conciliações · 19 regras): **aceite formal** do `cm-bi` e do `cm-co` aos pacotes v1.6.0 (cartões `t_d219ca81` e `t_269837fa`, aceito sem ressalva); **Canal Condutor** — 0002 e 0004 encerradas administrativamente e aberta a homologação do gatilho nativo de PR na thread `0005` (a decisão registra estado e preserva histórico; não comprova homologação nem conclusão — `reg/19`); **Quati** — confirmação da rotina das 07:00 e do encaminhamento (interfaces financeiras em verde; demais em cinza; declarado ≠ verificado) e lote `QTFIN-20261221-004` processado (64 registros, 0 duplicados; lote 003 não localizado — lacuna); **estoque** — mínimos provisórios (papel, tinta e manutenção) registrados (`reg/18`), sem novas funcionalidades; **teto de custo de vídeo** — US$ 3 por vídeo de 20–30 s e US$ 12/mês (`reg/17`); **bp-infra v1.0.0** formalizado e encaminhado ao CO para revisão (ORIGINAL_DOCS só após homologação).
- Nenhuma mudança de fluxo de cliente; pacotes de BI e CO regerados na edição privada; os da v1.6.0 ficaram arquivados.

## 2026-12-21 — Atlas v1.5.0: CMC-GIE e as edições do dia

- Atlas Operacional atualizado para a edição **v1.5.0** (snapshot `CM-ATLAS-bf6b72cb197a`, 323 componentes · 63 fluxos · 106 lacunas · 13 conciliações · 9 regras): registro do **CMC-GIE — Gestão Integrada de Evidências** (captura de mídia do WhatsApp em chat de contrato ativo, extração com OCR local, associação sinal/saldo/parcela N, evidência imutável `ev:<sha256>`, estados de pagamento com histórico, estorno bancário, quitação derivada e E15 no OCCV, cobranças registradas, cron de 15 min).
- Regra `reg/09` (comprovante documenta, livro concilia); conciliação `x/13` (P1); lacunas `l/financeiro/g22`–`g25` (whitelist 6/7 contratos; sessão Baileys é ponto único; crons do cm-financeiro com falha de entrega; estorno sem caso real).
- Esta publicação cobre também as edições **v1.3.0** (ingestão financeira Quati, CMC-FIN-INGESTAO-V1; `reg/07`) e **v1.4.0** (política de dois remetentes, antispam, duas fontes; `reg/08`; `g18`–`g21`; `g17` encerrada), de 21/12/2026, ainda não refletidas neste ponteiro.
- Nenhuma mudança de fluxo de cliente; os pacotes de BI/CO seguem os da entrega v1.1.0 (06/12/2026).

## 2026-12-16 — Atlas v1.2.0: fluxo de troca de arte do Print Layout e pendência de dono

- Atlas Operacional atualizado para a edição **v1.2.0** (snapshot `CM-ATLAS-0c54b88720c0`, 318 componentes · 61 fluxos · 97 lacunas): novo fluxo `f/arte/troca-arte-print-layout` registra o procedimento de troca de arte do Print Layout do DSLR Remote Pro (pipeline `breeze_pipeline.py`: cartão do Trello 4 - ARTE → capa/prints → leitura → registro do Breeze + overlay.png → verificação, ~15 s).
- Nova lacuna `l/arte/L7` (P1, pendência de decisão): o pipeline roda no perfil default do Hermes; falta decidir o departamento dono (cm-arte, cm-operacao ou novo departamento/agente) e levar a skill `photobooth-software-integration` para o perfil eleito.
- Nenhuma mudança de fluxo de cliente; os pacotes de BI/CO seguem os da entrega v1.1.0 (06/12/2026).

## 2026-12-06 — Entrega pós-evento automática e Atlas v1.1.0

- Registradas **DEC-017** (marco na virada da meia-noite do dia seguinte e envio restrito à janela 08:00–09:59), **DEC-018** (link obtido sem credencial própria do fluxo) e **DEC-019** (conclusão da entrega exige etiqueta `link one - ok` **e** card em CONCLUIDOS). DEC-017 substitui a hora fixa de 12h de DEC-015, que permanece no registro como histórico.
- Criada a **ADR-0007** para o mecanismo de obtenção do link: verbo “Copiar Link” do cliente do OneDrive já autenticado na máquina, sem login, OAuth ou app registrado; escopo do link inalterado em relação a DEC-016.
- Motivo medido: o resolvedor por navegador exigia login manual e acumulou **21 rodadas sem nenhum link criado e sem nenhum envio**; a correção do fluxo dependia de pessoa física, o que anulava a automação.
- O álbum do Facebook deixou de fazer parte da mensagem de entrega; a avaliação Google passou a ter redação única para todos os serviços.
- A pasta do evento é entregue sem os sidecars `.xml` (o cliente os confundia com foto corrompida).
- Atlas Operacional atualizado para a edição **v1.1.0** (snapshot `CM-ATLAS-1aab9835e943`, 318 componentes): jobs 08:05/09:45, marco 00:00, resolvedor sem credencial, limpeza de XML e marcador final; a lacuna de login no OneDrive (PV-GRAPH) passa a **resolvida**. Pacotes de `cm-bi` e `cm-co` regerados a partir da própria ferramenta.
- Nenhuma mensagem de cliente foi disparada por esta mudança de governança; o primeiro ciclo na janela nova é 06/12/2026 08:05.

## 2026-11-26 — Atlas Operacional registrado para rastreabilidade

- Registrado o Atlas Operacional Click Mais v1.0 (snapshot `CM-ATLAS-812448a3834c`), ferramenta local que consolida os dez blueprints de departamento em mapa navegável de exploração, análise e desenho.
- Os artefatos (ferramenta HTML, base estruturada, manual, provas de homologação, registro de entregas e pacotes de trabalho) ficam no repositório privado `clickmaiscabine/atlas-operacional`; o repositório público mantém apenas este registro, sem valores financeiros, lacunas ou responsabilidades por setor.
- O Atlas é retrato documental da edição de 21–24/11/2026, não monitoramento ao vivo, e não aciona sistema, mensagem, pagamento ou job.
- Entregas aos perfis `cm-bi` e `cm-co` seguem o fluxo: pacote gerado pelo dono → leitura pela ordem do pacote → devolução com fonte, cobertura, prova, decisão, responsável e prazo.
- Regra de manutenção: base nova só por edição documental gerada pelo dono; arquivos do pacote não são editados à mão.

## 2026-10-10 — Permissão do link OneDrive de entrega

- Registrada a decisão DEC-016: usar link padrão OneDrive “Anyone/qualquer pessoa com o link”, somente para visualização e com download permitido.
- O link será enviado ao cliente contratado pelo WhatsApp, sem exigir autenticação ou identificação por e-mail; o cliente pode repassá-lo, e qualquer pessoa que obtenha o link poderá acessar as fotos.
- A política de compartilhamento depende de a opção “Anyone” estar habilitada na conta OneDrive; o fluxo deverá reportar bloqueio de configuração, sem gerar um link com escopo diferente em silêncio.

## 2026-10-10 — Prazo da entrega pós-evento

- Registrada a decisão DEC-015: programar o envio do link canônico da pasta OneDrive para 12h do dia calendário seguinte à data da festa, no fuso America/Sao_Paulo.
- O envio depende de a pasta estar pronta e vinculada ao evento; publicação social permanece separada da entrega do cliente.
- A decisão detalha a ADR-0004 e deverá ser incorporada à especificação do CM-WF-140; ainda não representa workflow n8n executável.

## 2026-10-10 — Ambiente Meta / WhatsApp de teste

- Registrada configuração concluída conforme declaração de Regis e documento de 09/10/2026.
- Adicionados inventário, evidências relatadas, referência visual sanitizada e handoff seguro do token com Hermes.
- Atualizadas referências antigas de standby em README, PROJECT, ARCHITECTURE, manifesto e status das integrações.
- Sinalizadas divergência do Business Portfolio ID e contagem incompatível de destinatários/vagas.
- Nenhum segredo versionado; nenhuma mudança em Meta, n8n, Supabase ou número real; produção não homologada.

## 2026-10-05 — Baseline Funcional v1.1

### Adicionado
- estrutura documental numerada para a fase de Projeto Executivo;
- baseline funcional homologada;
- registro numerado de decisões;
- formalização da origem por landing pages;
- marco de qualificação do lead em orçamento enviado;
- novo pipeline Trello Comercial;
- separação explícita entre estado atual e coorte histórica;
- regra de remarketing baseada no Supabase;
- ADR-0006.

### Alterado
- Chatwoot deixa de ser opcional no caminho V1 e passa a ficar fora do projeto V1;
- criação de card Trello deixa de ocorrer no primeiro customer_event e passa a ocorrer após orçamento enviado;
- ordem comercial passa a ser:
  ORÇAMENTO → RESPOSTA → FAC/DÚVIDAS → NEGOCIAÇÃO BOT/HUMANO → FECHAMENTO → GANHO/PERDIDO;
- definição de “venda” é deslocada para o processo comercial posterior ao orçamento.

### Preservado
- Supabase como fonte de verdade;
- n8n como orquestrador/executor;
- Trello como cockpit humano;
- JEV limitado a choices autorizadas;
- regras determinísticas para preço e políticas;
- human lock/handoff;
- auditoria;
- separação Trello Comercial × Trello Logística.

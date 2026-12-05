# Programas de faturação certificados pela AT para motorista TVDE (Moloni, InvoiceXpress, Vendus)

> Estado: verificado (parecer do verificador incorporado em 2026-12-05).

## 1. Resumo executivo

- **[Facto]** Os 3 programas estão na lista oficial de programas certificados da AT (Moloni nº 2860, InvoiceXpress nº 192, Vendus nº 2230).
- **Integração Uber/Bolt: não encontrada** em nenhum dos 3 programas, nem nas páginas oficiais da Uber e da Bolt que abri.
- **[Facto]** A Uber diz que a Fonoa cria as faturas em PDF e partilha os dados com a AT. A Bolt tem uma ligação para o "Sistema de faturação Fonoa", sem detalhe na página que abri.
- **[Inferência]** Se a Fonoa já trata das faturas das plataformas, o programa próprio serve para o resto (clientes diretos, outras receitas). Nesse caso pesam mais o preço e o limite de documentos do que a integração. Um contabilista deve confirmar se o seu caso precisa de programa próprio.
- **[Inferência]** Recomendação provisória: **Vendus Base** (75 €/ano s/IVA, sem limite de faturas) como opção de custo baixo e previsível. **InvoiceXpress X3/X10** se emitir poucos documentos por mês. **Moloni** só se o plano "gestão simplificada" (3,50 €/mês) cobrir as suas necessidades, o que a página não esclarece.

## 2. Pergunta e interpretação

Comparar 3 programas de faturação certificados pela AT para um motorista TVDE em Portugal (independente ou pequena empresa): preços, integrações (Uber, Bolt, e-Fatura/SAF-T) e limitações. Mercado: Portugal, EUR. Escolhi Moloni, InvoiceXpress e Vendus porque têm preços públicos e sites acessíveis nesta sessão. Não comparei toda a oferta do mercado (por exemplo, TOConline), por isso a escolha dos 3 é minha.

## 3. Critérios de escolha

1. Certificação AT confirmada na lista oficial.
2. Preço anual para uso baixo (sem IVA e com IVA a 23%).
3. Limite de documentos.
4. Comunicação à AT e SAF-T.
5. Integração Uber/Bolt.
6. Trial gratuito.

## 4. Achados

Preços consultados em 2026-12-05, em EUR, sem IVA. Os valores com IVA a 23% são cálculo meu **[Inferência]**.

| Critério | Moloni | InvoiceXpress | Vendus |
|---|---|---|---|
| Nº certificado AT (lista oficial) **[Facto]** | 2860 (v2.0, 2020-09-18) | 192 (v1.0, 2010-11-09) | 2230 (v1.0, 2014-10-27) |
| Plano de entrada anual **[Facto]** | "Gestão simplificada": desde 3,50/mês, 1 utilizador, "+20 tipos de documento" (limites não explicados). Base: 8,33/mês = 99,96/ano | X3: 3/mês, 3 docs/mês (só anual/bienal). X10: 7/mês, 10 docs/mês | Base: 6,25/mês = 75/ano |
| Preço mensal sem compromisso **[Facto]** | Flex 24,99; Pro 30,99 (Base só anual) | X10: 9; X20: 14; X30: 18 | Base: 9 |
| Com IVA 23%, anual, entrada **[Inferência]** | Base ≈ 122,95/ano; "simplificada" 3,50×12×1,23 ≈ 51,66/ano | X10 ≈ 103,32/ano; X3 ≈ 44,28/ano | Base ≈ 92,25/ano |
| Limite de documentos **[Facto]** | A página lista tipos de documento, não quantidade; limite de quantidade não indicado | 3 a 500 docs/mês, conforme o plano | "Nenhum plano limita o número de faturas" |
| Comunicação à AT / SAF-T **[Facto]** | Webservice à AT; exportação SAF-T(PT) 1.04_01 | Comunicação automática + SAF-T | Tempo real + SAF-T (páginas de ajuda de 2018 e 2020) |
| Integração Uber/Bolt | Não encontrada | Não encontrada (lista de 8 integrações sem Uber/Bolt) | Não encontrada |
| API **[Facto]** | Flex ou superior | Todos os planos | Flex ou superior |
| Trial **[Facto]** | 30 dias | 30 dias | 30 dias (plano Pro) |

**Contexto Uber/Bolt.**
- **[Facto]** Uber: a Fonoa cria as faturas em PDF e partilha os dados com a AT. A página diz que o parceiro "pode não precisar" de entregar o SAF-T. O parceiro tem de criar um utilizador no Portal das Finanças com as operações WFA e WSE, selecionar a Fonoa em supplier.uber.com e registar-se na Fonoa com essas credenciais.
- **[Facto]** Bolt: bónus e descontos são abatidos à comissão. Nos meses em que os abatimentos excedem a comissão não é emitida fatura de comissão. A página diz que o motorista "pode continuar a usar transações SAF-T para fins contabilísticos e fiscais" e tem uma ligação para o "Sistema de faturação Fonoa", sem detalhe.
- **[Inferência]** O que a Fonoa faz na Bolt é provavelmente semelhante ao da Uber, mas a página da Bolt que abri não o diz.

**Limitações [Facto].**
- Moloni: plano Base só em pagamento anual; taxa de reativação de 24 € + IVA após 90 dias de inatividade; subscrições não renovam automaticamente.
- InvoiceXpress: limite mensal de documentos; configuração da comunicação à AT indisponível durante o trial.
- Vendus: SAF-T indisponível durante o trial; as páginas de ajuda sobre AT/SAF-T são de 2018 e 2020.

## 5. Evidências (afirmação → fonte → data)

Todas consultadas em 2026-12-05. "s/d" = sem data de publicação visível.

| Afirmação | Fonte | Data da fonte |
|---|---|---|
| Lista oficial: InvoiceXpress nº 192; Moloni nº 2860 (e nº 1455, entrada antiga); Vendus nº 2230 | [Portal das Finanças, programas certificados](https://www.portaldasfinancas.gov.pt/pt/consultaProgCertificadosM24.action) | Datas por entrada: 2010-11-09; 2020-09-18 (1455: 2012-03-16); 2014-10-27 |
| Moloni: Base 8,33/mês (99,96/ano), Flex 13,49, Pro 19,99, s/IVA; plano de 3,50/mês; trial de 30 dias | [moloni.pt/planos](https://www.moloni.pt/planos/) | s/d (© 2026) |
| Moloni: pré-pago, sem renovação automática, reativação 24 € | [moloni.pt/planos/condicoes](https://www.moloni.pt/planos/condicoes/?idioma=en) | s/d |
| Moloni: API no Flex | [plans-features](https://www.moloni.pt/campanhas/plans-features/) | s/d |
| Moloni: comunicação por webservice à AT | [requisitos fiscais](https://www.moloni.pt/carateristicas/requisitos-fiscais/) | s/d |
| Moloni: SAF-T(PT) 1.04_01 (Portaria 302/2016) | [exportar SAF-T](https://www.moloni.pt/suporte/como-exportar-um-ficheiro-saf-t-pt) | s/d |
| InvoiceXpress: planos X3 a X500, limites de documentos, preços s/IVA, trial 30 dias, API | [planos-precos](https://invoicexpress.com/planos-precos/) | s/d (PDF "Nov26") |
| InvoiceXpress: lista de integrações sem Uber/Bolt | [blog, área de integrações](https://invoicexpress.com/blog/nova-area-de-integracoes-invoicexpress) | Publicada 2024-03-26; atualizada 2026-11-19 |
| Vendus: Base 9/mês, 8,33 trimestral, 6,25 anual; sem limite de faturas; trial Pro 30 dias | [vendus.pt/planos-precos](https://www.vendus.pt/planos-precos/) | s/d |
| Vendus: 75 €/ano Base | [vendus.pt/ajuda/preco-vendus](https://www.vendus.pt/ajuda/preco-vendus) | 2018-01-19 |
| Vendus: comunicação em tempo real; envio direto de SAF-T | [tempo real](https://www.vendus.pt/ajuda/comunicacao-documentos-tempo-real/), [SAF-T direto](https://www.vendus.pt/ajuda/enviar-o-saf-t-diretamente-para-a-autoridade-tributaria/) | 2018-02-13; 2020-05-12 |
| Uber: Fonoa, credenciais AT (WFA/WSE), SAF-T | [uber.com, informação fiscal](https://www.uber.com/pt/pt-pt/drive/tax-information/invoice) | s/d |
| Bolt: faturação, ligação ao Fonoa, SAF-T | [bolt.eu, faturação](https://bolt.eu/pt-pt/driver/guide/fatura%C3%A7%C3%A3o) | s/d |

## 6. Divergências

- **Moloni, nº de certificado:** a lista da AT tem o nº 2860 (v2.0, 2020) e também o nº 1455 (v1.0, 2012, produtor DATA SOURCE - WEB SOLUTIONS, LDA). Não verifiquei se a 1455 é o mesmo produto de um produtor anterior. A frente de pesquisa também leu o nº 2860 em páginas do Moloni, mas o verificador não o reconfirmou nelas.
- **Moloni, trial:** a página de planos diz 30 dias em todos; a de campanha só o mostra no Pro. As condições têm redação inconsistente (primeiro mês gratuito, 30 dias, 14 dias).
- **Moloni, utilizadores:** a página de planos dá 4 (Flex) e 7 (Pro); a de campanha dá "+2" e "+3" sobre o Base.
- **InvoiceXpress, descontos:** o slider de ciclos da página de planos mostra "0% desconto" nos ciclos semestral, anual e bienal, mas a tabela tem preços mais baixos por mês nesses ciclos.
- **InvoiceXpress, plano gratuito:** um artigo de 2025 anuncia o plano gratuito X1 ([blog](https://invoicexpress.com/blog/plano-gratisinvoicexpress-novos-planos/)). A página de planos atual não o lista. O verificador não reabriu este artigo.
- **InvoiceXpress, funcionalidades:** os cartões de plano e as secções "O Seu Plano" são inconsistentes quanto aos relatórios nos planos pequenos (reportado pela frente de pesquisa; não reconfirmado).
- **Vendus, SAF-T no Base:** a página [Pequenos negócios](https://www.vendus.pt/software-faturacao-pequenos-negocios/) diz que o Base inclui SAF-T com um asterisco sem explicação; a de planos diz que o trial não o tem. Não reconfirmado pelo verificador.

## 7. Afirmações sem sustentação (apontadas pelo verificador)

- **Retiradas:** "A Bolt emite as faturas através da Fonoa e comunica-as à AT". A página da Bolt que abri não o diz. Só a Uber está sustentada.
- **Retiradas:** "O motorista não precisa de importar as faturas" e "o motorista escolhe a Fonoa". Eram interpretação minha. A página da Uber só descreve os passos de registo e não diz se a Fonoa é obrigatória.
- **Reformulada:** "Uber e Bolt não têm integração" passou a "não encontrada". Só verifiquei a lista de integrações do InvoiceXpress, por isso a ausência não é prova.
- **Não incluída:** a pesquisa trouxe um resumo que diz que os termos da Bolt para operadores TVDE a autorizam a emitir faturas aos passageiros em nome dos operadores. Não abri essa página ([T&C TVDE](https://bolt.eu/pt-pt/legal/rides/tnc-tvde-operators/)), por isso não a uso como facto.
- **Não verificado:** as entradas da lista da AT depois dos primeiros 300 000 caracteres (os últimos 20 000 não foram lidos).
- **Não verificado:** a página [InvoiceXpress blog sobre o X1](https://invoicexpress.com/blog/plano-gratisinvoicexpress-novos-planos/) e o asterisco do SAF-T no Vendus Base (ver Divergências).

## 8. Próximos passos

1. Perguntar ao suporte dos 3 programas se existe importação ou integração Uber/Bolt.
2. Confirmar com um contabilista se o seu regime exige programa próprio, dado o papel da Fonoa, e o que (se algo) deve faturar às plataformas.
3. Moloni: perguntar o que inclui o plano "gestão simplificada" a 3,50/mês e os seus limites.
4. Vendus: perguntar o que significa o asterisco do SAF-T no Base e se o preço da página de planos é o do checkout.
5. InvoiceXpress: estimar quantos documentos por mês emite, para escolher entre X3, X10 e X20. Confirmar se o X1 gratuito ainda existe.
6. Usar o trial de 30 dias, sabendo que SAF-T e comunicação à AT não estão disponíveis em alguns trials.
7. Opcional: incluir outros programas (por exemplo, TOConline) numa segunda ronda.

## 9. Data da pesquisa

2026-12-05. Preços consultados em 2026-12-05.

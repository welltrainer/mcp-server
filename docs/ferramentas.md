# Ferramentas do servidor MCP da Welltrainer

Lista gerada da documentação pública (https://api.welltrainer.com.br/mcp/docs.json) em 22/12/2026: 694 ferramentas em 26 áreas, 262 que só consultam e 432 que alteram. A lista do servidor é a fonte: ferramenta nova aparece lá primeiro.

*Tool list generated from the public documentation on 2026-12-22. Tool names and descriptions are in Portuguese (Brazil).*

## Portas do endereço padrão

No `https://api.welltrainer.com.br/mcp`, as ferramentas mais usadas aparecem direto, e o resto se alcança por três portas:

| Ferramenta | O que faz |
|---|---|
| `welltrainer_buscar_ferramentas` | Achar ferramenta da Welltrainer |
| `welltrainer_consultar` | Consultar na Welltrainer |
| `welltrainer_executar` | Fazer na Welltrainer |

## Por área

| Área | Ferramentas |
|---|---|
| Treinos (Workouts) | 63 |
| Financeiro (Billing) | 63 |
| Alunos (Clients) | 50 |
| Avaliações (Assessments) | 45 |
| Corrida (Running) | 43 |
| Dieta (Nutrition) | 40 |
| Produtos (Products) | 37 |
| Aulas (Classes) | 30 |
| Desafios (Challenges) | 29 |
| Exercícios (Exercises) | 28 |
| Mensagens (Messages) | 27 |
| Comunidade (Community) | 27 |
| Contratos (Contracts) | 23 |
| Formulários (Forms) | 22 |
| Página (Public page) | 22 |
| Posts (Posts) | 19 |
| Conta (Account) | 18 |
| Leads (Leads) | 17 |
| Arquivos (Files) | 17 |
| Agenda (Calendar) | 16 |
| Anotações (Notes) | 16 |
| Agentes (Agents) | 14 |
| Métricas (Metrics) | 11 |
| Automações (Automations) | 7 |
| Avisos (Announcements) | 6 |
| Academy (Academy) | 4 |

## Treinos (Workouts)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `carga_referencia_definir` | Definir carga de referência | altera |  |
| `carga_referencia_listar` | Cargas de referência do aluno | consulta |  |
| `carga_referencia_remover` | Apagar carga de referência | altera (sensível) |  |
| `cargas_do_aluno_evolucao` | Evolução de carga do aluno | consulta |  |
| `exercicio_historico_do_aluno` | Histórico de um exercício do aluno | consulta |  |
| `modelo_mover_para_pasta` | Mover modelo ou sessão salva de pasta | altera |  |
| `modelo_pasta_criar` | Criar pasta em Meus treinos | altera |  |
| `modelo_pasta_editar` | Editar pasta de Meus treinos | altera |  |
| `modelo_pasta_excluir` | Excluir pasta de Meus treinos | altera (sensível) |  |
| `modelo_pasta_listar` | Listar pastas de Meus treinos | consulta |  |
| `modelo_treino_atualizacao_andamento` | Andamento da atualização do modelo | consulta |  |
| `modelo_treino_atualizar_quem_recebeu` | Atualizar o treino de quem já recebeu o modelo | altera (sensível) | pede o ok no app |
| `modelo_treino_buscar` | Abrir um modelo de treino | consulta |  |
| `modelo_treino_criar` | Criar modelo de treino | altera |  |
| `modelo_treino_dar_a_alunos` | Dar modelo de treino a alunos | altera |  |
| `modelo_treino_duplicar` | Duplicar modelo de treino | altera |  |
| `modelo_treino_editar` | Editar modelo de treino | altera |  |
| `modelo_treino_entrega_andamento` | Andamento da entrega de um modelo | consulta |  |
| `modelo_treino_excluir` | Excluir modelo de treino | altera (sensível) |  |
| `modelo_treino_listar` | Listar modelos de treino | consulta |  |
| `modelo_treino_ordem_ver` | Ver a ordem de Meus treinos | consulta |  |
| `modelo_treino_ordenar` | Mudar a ordem de Meus treinos | altera |  |
| `modelo_treino_quem_ja_tem` | Quem já tem o modelo | consulta |  |
| `modelo_treino_quem_vai_atualizar` | Quem tem a versão antiga do modelo | consulta |  |
| `sessao_salva_buscar` | Abrir uma sessão salva | consulta |  |
| `sessao_salva_criar` | Salvar sessão avulsa | altera |  |
| `sessao_salva_duplicar` | Duplicar sessão salva | altera |  |
| `sessao_salva_editar` | Editar sessão salva | altera |  |
| `sessao_salva_excluir` | Excluir sessão salva | altera (sensível) |  |
| `sessao_salva_listar` | Listar sessões salvas | consulta |  |
| `treino_alterar_status` | Desativar ou reativar treino | altera |  |
| `treino_buscar` | Abrir um treino | consulta |  |
| `treino_copiar_para_aluno` | Copiar treino para um aluno | altera |  |
| `treino_criar` | Criar treino | altera |  |
| `treino_descanso_padrao_definir` | Definir o descanso dos exercícios novos | altera |  |
| `treino_descanso_padrao_ver` | Ver o descanso dos exercícios novos | consulta |  |
| `treino_duplicar` | Duplicar treino no mesmo aluno | altera |  |
| `treino_editar` | Editar treino | altera (sensível) |  |
| `treino_estatisticas_do_aluno` | Números de treino do aluno | consulta |  |
| `treino_estender` | Acrescentar semanas ao treino | altera |  |
| `treino_excluir` | Excluir treino | altera (sensível) |  |
| `treino_exemplo_criar` | Criar um treino de exemplo | altera |  |
| `treino_exercicio_trocar` | Trocar um exercício do treino | altera |  |
| `treino_fase_analisar` | Ver se o aluno segue para a próxima fase | consulta |  |
| `treino_fase_liberar` | Liberar a próxima fase do treino | altera |  |
| `treino_feito_buscar` | Abrir um treino que o aluno fez | consulta |  |
| `treino_feito_corrigir_series` | Corrigir séries de um treino feito | altera |  |
| `treino_feito_excluir` | Excluir um treino feito | altera (sensível) |  |
| `treino_feito_lancar` | Lançar um treino que o aluno fez | altera |  |
| `treino_feito_listar` | Treinos que o aluno fez | consulta |  |
| `treino_feito_sessoes_para_lancar` | Ver as sessões para lançar um treino | consulta |  |
| `treino_jeito_de_montar_definir` | Guardar o jeito de montar treino | altera (sensível) | pede o ok no app |
| `treino_jeito_de_montar_ver` | Ver o jeito de montar treino | consulta |  |
| `treino_listar` | Listar treinos | consulta |  |
| `treino_montar_metodo_escrito` | Montar um método escrito com a IA da Welltrainer | altera |  |
| `treino_periodizar_com_ia` | Periodizar um treino com a IA da Welltrainer | altera |  |
| `treino_procurar` | Procurar um treino pelo aluno ou pelo nome | consulta |  |
| `treino_quando_a_fase_muda` | Escolher quando a fase do treino muda | altera |  |
| `treino_sessao_gerar_com_ia` | Gerar sessão com a IA da Welltrainer | altera |  |
| `treino_versao_buscar` | Abrir versão antiga de um treino | consulta |  |
| `treino_versao_listar` | Versões de um treino | consulta |  |
| `treino_versao_restaurar` | Restaurar versão de um treino | altera |  |
| `treinos_remover_dos_alunos` | Tirar todos os treinos de vários alunos | altera (sensível) | pede o ok no app |

## Financeiro (Billing)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `acesso_a_vencer_listar` | Ver quem está com o acesso vencendo | consulta |  |
| `bloqueio_inadimplencia_definir` | Bloqueio por atraso de um aluno e a carência dele | altera |  |
| `cartao_automatico_parar` | Parar o cartão automático de um aluno | altera (sensível) | pede o ok no app |
| `carteira_ver` | Ver saldo e extrato da carteira | consulta |  |
| `categorias_que_nao_cobra_definir` | Escolher as categorias que não são cobradas | altera |  |
| `cobranca_cancelar` | Parar de cobrar um aluno (tirar do plano) | altera (sensível) | pede o ok no app |
| `cobranca_criar` | Cobrar um aluno (pôr num plano) | altera (sensível) | pede o ok no app |
| `cobranca_do_mes_desligar` | Voltar a cobrar um aluno sozinho, com o valor do plano | altera (sensível) |  |
| `cobranca_do_mes_gerar` | Gerar a cobrança do mês de um aluno, com o valor do mês | altera (sensível) | pede o ok no app |
| `cobranca_do_mes_ligar` | Fazer a cobrança de um aluno sair só quando o personal gera | altera (sensível) | pede o ok no app |
| `cobranca_do_mes_ver` | Ver se a cobrança de um aluno sai só quando o personal gera | consulta |  |
| `cobranca_lote_previa` | Ver quantos alunos a cobrança em lote pegaria | consulta |  |
| `cobranca_pausa_ver` | Ver as opções para pausar a cobrança de um aluno | consulta |  |
| `cobranca_pausar` | Pausar a cobrança de um aluno até um mês | altera |  |
| `cobranca_pelo_link_definir` | Escolher o plano de quem se cadastra pelo link | altera |  |
| `cobranca_pelo_link_parar` | Parar de pôr no plano quem se cadastra pelo link | altera (sensível) | pede o ok no app |
| `cobranca_pelo_link_ver` | Ver em que plano entra quem se cadastra pelo link | consulta |  |
| `cobranca_por_fora_desligar` | Voltar a receber de um aluno pelo app | altera (sensível) |  |
| `cobranca_por_fora_ligar` | Fazer um aluno pagar por fora do app | altera (sensível) |  |
| `cobranca_por_fora_ver` | Ver se um aluno paga pelo app ou por fora dele | consulta |  |
| `cobranca_retomar` | Retomar a cobrança de um aluno pausado | altera (sensível) |  |
| `cobrancas_criar_em_lote` | Cobrar vários alunos de uma vez | altera (sensível) | pede o ok no app |
| `cobrancas_listar` | Listar quem eu cobro | consulta |  |
| `cpf_obrigatorio_definir` | Ligar ou desligar o pedido de CPF no app | altera |  |
| `cpf_obrigatorio_ver` | Ver se o app pede o CPF aos alunos | consulta |  |
| `cupom_mensalidade_apagar` | Apagar cupom de desconto da mensalidade | altera (sensível) |  |
| `cupom_mensalidade_criar` | Criar cupom de desconto da mensalidade | altera |  |
| `cupom_mensalidade_editar` | Editar cupom de desconto da mensalidade | altera |  |
| `cupom_mensalidade_listar` | Listar cupons de desconto da mensalidade | consulta |  |
| `cupom_mensalidade_por_no_aluno` | Pôr cupom de desconto num aluno | altera (sensível) | pede o ok no app |
| `cupom_mensalidade_tirar_do_aluno` | Tirar o cupom de desconto de um aluno | altera (sensível) | pede o ok no app |
| `dia_da_cobranca_mudar` | Mudar o dia da cobrança de um aluno | altera |  |
| `dia_da_cobranca_ver` | Ver o que muda ao trocar o dia da cobrança de um aluno | consulta |  |
| `financeiro_do_aluno_ver` | Ver o financeiro de um aluno | consulta |  |
| `link_de_cadastro_criar` | Criar outro link de cadastro | altera |  |
| `link_de_cadastro_editar` | Mudar um dos outros links de cadastro | altera |  |
| `link_de_cadastro_excluir` | Apagar um dos outros links de cadastro | altera (sensível) |  |
| `link_pagamento_criar` | Criar link de pagamento | altera (sensível) | pede o ok no app |
| `link_pagamento_listar` | Listar links de pagamento | consulta |  |
| `link_principal_definir` | Mudar o link de cadastro principal | altera |  |
| `links_de_cadastro_listar` | Listar os links de cadastro (o principal e os outros) | consulta |  |
| `mensalidade_buscar` | Ver uma mensalidade | consulta |  |
| `mensalidade_cancelar` | Cancelar uma mensalidade em aberto | altera (sensível) | pede o ok no app |
| `mensalidade_gerar` | Gerar a próxima mensalidade de um aluno | altera (sensível) | pede o ok no app |
| `mensalidade_marcar_paga` | Marcar mensalidade como paga (recebi por fora) | altera (sensível) | pede o ok no app |
| `mensalidades_listar` | Ver as mensalidades de uma cobrança | consulta |  |
| `mensalidades_vencidas_listar` | Ver quem está devendo | consulta |  |
| `meta_de_receita_definir` | Definir a meta de receita do mês | altera |  |
| `plano_cobranca_buscar` | Ver um plano de cobrança e quem paga | consulta |  |
| `plano_cobranca_criar` | Criar plano de cobrança | altera |  |
| `plano_cobranca_desativar` | Desativar plano de cobrança | altera (sensível) | pede o ok no app |
| `plano_cobranca_editar` | Editar plano de cobrança | altera (sensível) | pede o ok no app |
| `plano_cobranca_excluir` | Excluir plano de cobrança | altera (sensível) | pede o ok no app |
| `plano_cobranca_listar` | Listar planos de cobrança | consulta |  |
| `primeiras_cobrancas_esperando_decidir` | Decidir quando cobrar quem terminou o teste | altera (sensível) |  |
| `primeiras_cobrancas_esperando_ver` | Ver quem terminou o teste e espera a 1ª cobrança | consulta |  |
| `recebimento_cadastro_ver` | Ver o cadastro de recebimento | consulta |  |
| `recebimentos_informe_ver` | Ver o recebido por titular no ano | consulta |  |
| `recebimentos_ver` | Ver o saldo de recebimento | consulta |  |
| `receita_por_mes_ver` | Ver a receita de cada mês e a meta | consulta |  |
| `rendimentos_ver` | Ver quanto recebi no ano, mês a mês | consulta |  |
| `saques_listar` | Ver os saques feitos | consulta |  |
| `taxas_de_pagamento_ver` | Ver as taxas de Pix e cartão | consulta |  |

## Alunos (Clients)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `aluno_alterar_acesso` | Tirar ou devolver o acesso de um aluno | altera |  |
| `aluno_alterar_validade` | Mudar até quando o aluno usa o app | altera |  |
| `aluno_atualizar` | Editar os dados do aluno | altera |  |
| `aluno_buscar` | Ver a ficha do aluno | consulta |  |
| `aluno_criar` | Cadastrar aluno | altera (sensível) |  |
| `aluno_exame_excluir` | Excluir um exame do aluno | altera (sensível) |  |
| `aluno_exame_ler` | Ler um exame com a IA | altera |  |
| `aluno_exame_ler_da_resposta` | Ler com a IA o exame da anamnese | altera |  |
| `aluno_exame_link` | Link para abrir um exame | consulta |  |
| `aluno_exame_salvar` | Salvar o que a IA leva em conta | altera |  |
| `aluno_exames_listar` | Ver os exames do aluno | consulta |  |
| `aluno_exames_pedido_excluir` | Excluir um pedido de exames | altera (sensível) |  |
| `aluno_exames_pedir` | Pedir exames ao aluno | altera |  |
| `aluno_excluir` | Excluir aluno | altera (sensível) | pede o ok no app |
| `aluno_foto_remover` | Remover a foto do aluno | altera (sensível) |  |
| `aluno_fotos_listar` | Ver as fotos do aluno | consulta |  |
| `aluno_listar` | Listar alunos | consulta |  |
| `aluno_pontos_de_atencao_ver` | Ver os cuidados antes de montar o treino | consulta |  |
| `aluno_por_contato` | Achar um aluno pelo e-mail ou celular | consulta |  |
| `aluno_reenviar_convite` | Reenviar o convite do app | altera (sensível) | conta no teto de avisos |
| `aluno_relatorio_ver` | Ver o relatório de evolução do aluno | consulta |  |
| `aluno_retrospectiva_ver` | Ver a retrospectiva do ano do aluno | consulta |  |
| `aluno_saude_para_preencher` | Números do relógio para a avaliação e o ritmo | consulta |  |
| `aluno_saude_ver` | Ver a saúde do celular do aluno | consulta |  |
| `aluno_teste_criar` | Criar um aluno de teste | altera |  |
| `alunos_alterar_acesso` | Tirar ou devolver o acesso ao app | altera (sensível) | pede o ok no app conforme o pedido |
| `alunos_alterar_validade` | Mudar a validade do acesso de vários alunos | altera (sensível) | pede o ok no app conforme o pedido |
| `alunos_excluir` | Excluir vários alunos | altera (sensível) | pede o ok no app |
| `alunos_ids_listar` | Listar os ids de um recorte da carteira | consulta |  |
| `alunos_retrospectiva_listar` | Listar os alunos com retrospectiva do ano | consulta |  |
| `aniversario_pedir_data_definir` | Ligar ou desligar o pedido da data de nascimento no app | altera |  |
| `aniversario_pedir_data_ver` | Ver se o app pede a data de nascimento aos alunos | consulta |  |
| `atividade_extra_excluir` | Apagar uma atividade do aluno | altera (sensível) |  |
| `atividade_extra_listar` | Listar as outras atividades do aluno | consulta |  |
| `atividade_extra_ver` | Ver uma atividade do aluno | consulta |  |
| `categoria_adicionar_alunos` | Pôr alunos numa categoria | altera |  |
| `categoria_criar` | Criar categoria de alunos | altera |  |
| `categoria_editar` | Editar categoria de alunos | altera |  |
| `categoria_excluir` | Excluir categoria de alunos | altera (sensível) |  |
| `categoria_listar` | Listar categorias de alunos | consulta |  |
| `categoria_tirar_alunos` | Tirar alunos de uma categoria | altera (sensível) |  |
| `perfil_de_treino_abrir` | Abrir o perfil de treino do personal | altera |  |
| `perfil_de_treino_ver` | Ver o perfil de treino do personal | consulta |  |
| `rotina_atencao_dispensar` | Dispensar um aluno da atenção | altera (sensível) |  |
| `rotina_atencao_listar` | Ver quem precisa de você | consulta |  |
| `rotina_aviso_mudar` | Ligar ou desligar um aviso da Rotina | altera |  |
| `rotina_avisos_ver` | Ver os avisos da Rotina | consulta |  |
| `rotina_evento_tirar` | Tirar um item da Rotina | altera (sensível) |  |
| `rotina_listar` | Ver a Rotina dos alunos | consulta |  |
| `rotina_treinando_agora` | Ver quem está treinando agora | consulta |  |

## Avaliações (Assessments)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `avaliacao_alunos_listar` | Ver a situação das avaliações por aluno | consulta |  |
| `avaliacao_analise_comparativa_ler` | Ler a análise da IA de uma comparação | consulta |  |
| `avaliacao_analise_ler` | Ler a análise da IA da avaliação | consulta |  |
| `avaliacao_anterior_buscar` | Abrir a avaliação anterior | consulta |  |
| `avaliacao_assumir_preenchimento` | Eu preencho | altera |  |
| `avaliacao_banco_wells_salvar` | Salvar teste de flexibilidade (Wells) | altera |  |
| `avaliacao_buscar` | Abrir uma avaliação física | consulta |  |
| `avaliacao_composicao_salvar` | Salvar composição corporal | altera |  |
| `avaliacao_criar` | Criar avaliação física | altera |  |
| `avaliacao_da_resposta_criar` | Criar a avaliação a partir de um check-in | altera |  |
| `avaliacao_da_resposta_ver` | Ver o que um check-in leva para a avaliação | consulta |  |
| `avaliacao_diametro_osseo_salvar` | Salvar diâmetros ósseos | altera |  |
| `avaliacao_dinamometria_salvar` | Salvar dinamometria | altera |  |
| `avaliacao_editar` | Mudar data ou recado da avaliação | altera |  |
| `avaliacao_excluir` | Excluir avaliação física | altera (sensível) |  |
| `avaliacao_foto_analise_pela_ia` | Marcar a análise postural de uma foto com a IA | altera |  |
| `avaliacao_foto_analise_salvar` | Salvar a análise postural de uma foto da avaliação | altera |  |
| `avaliacao_foto_analise_sugestoes` | Nível do desvio e o que trabalhar na postura | altera |  |
| `avaliacao_foto_excluir` | Apagar uma foto da avaliação | altera (sensível) |  |
| `avaliacao_foto_renomear` | Mudar o nome de uma outra foto da avaliação | altera |  |
| `avaliacao_foto_usar_ja_enviada` | Usar na avaliação uma foto que o aluno já mandou | altera |  |
| `avaliacao_link_publico_desativar` | Desativar o link da avaliação | altera (sensível) |  |
| `avaliacao_link_publico_gerar` | Gerar link da avaliação para o aluno | altera (sensível) | pede o ok no app |
| `avaliacao_link_publico_ver` | Ver o link da avaliação | consulta |  |
| `avaliacao_listar` | Listar as avaliações de um aluno | consulta |  |
| `avaliacao_modelo_alterar` | Mudar modelo de avaliação | altera |  |
| `avaliacao_modelo_criar` | Criar modelo de avaliação | altera |  |
| `avaliacao_modelo_excluir` | Excluir modelo de avaliação | altera (sensível) |  |
| `avaliacao_modelos_listar` | Ver os modelos de avaliação e os testes | consulta |  |
| `avaliacao_neuromotor_salvar` | Salvar testes neuromotores | altera |  |
| `avaliacao_pedido_automatico_alterar` | Mudar pedido automático de avaliação | altera (sensível) |  |
| `avaliacao_pedido_automatico_desligar` | Desligar pedido automático de avaliação | altera (sensível) |  |
| `avaliacao_pedido_automatico_ligar` | Ligar pedido automático de avaliação | altera (sensível) | pede o ok no app |
| `avaliacao_pedido_automatico_listar` | Ver os pedidos automáticos de avaliação | consulta |  |
| `avaliacao_pedir_ao_aluno` | Pedir para o aluno | altera (sensível) | conta no teto de avisos |
| `avaliacao_perimetros_salvar` | Salvar perímetros | altera |  |
| `avaliacao_postural_salvar` | Salvar avaliação postural | altera |  |
| `avaliacao_secao_remover` | Apagar uma parte da avaliação | altera (sensível) |  |
| `avaliacao_teste_alterar` | Mudar teste do personal | altera |  |
| `avaliacao_teste_criar` | Criar teste na avaliação | altera |  |
| `avaliacao_teste_excluir` | Excluir teste do personal | altera (sensível) |  |
| `avaliacao_teste_proprio_tirar` | Tirar um teste do personal da avaliação | altera (sensível) |  |
| `avaliacao_teste_rm_salvar` | Salvar teste de RM | altera |  |
| `avaliacao_testes_proprios_salvar` | Salvar os testes do personal na avaliação | altera |  |
| `avaliacao_vo2max_salvar` | Salvar teste de VO2máx | altera |  |

## Corrida (Running)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `corrida_ajuste_aplicar` | Aplicar o ajuste da semana de corrida | altera |  |
| `corrida_ajuste_deixar` | Deixar o plano de corrida como está | altera |  |
| `corrida_carga_ver` | Ver a carga de corrida do aluno | consulta |  |
| `corrida_executada_buscar` | Abrir uma corrida feita pelo aluno | consulta |  |
| `corrida_executada_excluir` | Excluir uma corrida feita | altera (sensível) |  |
| `corrida_executada_listar` | Listar corridas feitas pelo aluno | consulta |  |
| `corrida_executada_responder` | Responder na corrida do aluno | altera (sensível) |  |
| `corrida_executada_tirar_resposta` | Apagar a resposta numa corrida | altera (sensível) |  |
| `corrida_modelo_aplicar` | Dar um modelo de corrida ao aluno | altera |  |
| `corrida_modelo_atualizacao_andamento` | Andamento da atualização do modelo de corrida | consulta |  |
| `corrida_modelo_atualizar_quem_recebeu` | Atualizar a corrida de quem já recebeu o modelo | altera (sensível) | pede o ok no app |
| `corrida_modelo_buscar` | Abrir um modelo de corrida | consulta |  |
| `corrida_modelo_criar` | Criar modelo de corrida | altera |  |
| `corrida_modelo_editar` | Mudar modelo de corrida | altera |  |
| `corrida_modelo_excluir` | Excluir modelo de corrida | altera (sensível) |  |
| `corrida_modelo_listar` | Listar modelos de corrida | consulta |  |
| `corrida_modelo_quem_ja_tem` | Ver quem já tem o modelo | consulta |  |
| `corrida_modelo_quem_vai_atualizar` | Quem tem a versão antiga do modelo de corrida | consulta |  |
| `corrida_plano_alterar_situacao` | Desativar ou ativar plano de corrida | altera |  |
| `corrida_plano_buscar` | Abrir um plano de corrida | consulta |  |
| `corrida_plano_criar` | Montar plano de corrida para o aluno | altera |  |
| `corrida_plano_editar` | Mudar plano de corrida do aluno | altera |  |
| `corrida_plano_excluir` | Excluir plano de corrida | altera (sensível) |  |
| `corrida_plano_listar` | Listar planos de corrida | consulta |  |
| `corrida_preventivo_listar` | Listar treinos preventivos feitos | consulta |  |
| `corrida_previsao_de_prova_ver` | Ver a previsão de tempo de prova do aluno | consulta |  |
| `corrida_prova_criar` | Lançar uma prova do aluno | altera |  |
| `corrida_prova_editar` | Mudar uma prova do aluno | altera |  |
| `corrida_prova_excluir` | Excluir uma prova do aluno | altera (sensível) |  |
| `corrida_prova_informar_resultado` | Informar o resultado de uma prova | altera |  |
| `corrida_prova_listar` | Ver as provas do aluno | consulta |  |
| `corrida_ritmo_buscar` | Ver o ritmo de corrida do aluno | consulta |  |
| `corrida_ritmo_guardar` | Guardar o ritmo de corrida do aluno | altera |  |
| `corrida_ritmo_tirar` | Tirar o ritmo de corrida da ficha | altera (sensível) |  |
| `corrida_semanas_ver` | Ver o planejado e o feito da corrida | consulta |  |
| `corrida_sessao_salva_buscar` | Abrir uma sessão de corrida salva | consulta |  |
| `corrida_sessao_salva_criar` | Salvar sessão de corrida para reusar | altera |  |
| `corrida_sessao_salva_editar` | Mudar sessão de corrida salva | altera |  |
| `corrida_sessao_salva_excluir` | Excluir sessão de corrida salva | altera (sensível) |  |
| `corrida_sessao_salva_listar` | Listar sessões de corrida salvas | consulta |  |
| `corrida_teste_informar_resultado` | Informar o número que faltou no teste | altera |  |
| `corrida_teste_manter_ritmo` | Manter o ritmo atual depois do teste | altera |  |
| `corrida_teste_usar_ritmo_novo` | Usar o ritmo do teste de corrida | altera |  |

## Dieta (Nutrition)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `alimento_buscar_por_codigo_de_barras` | Achar alimento pelo código de barras | consulta |  |
| `alimento_criar` | Criar um alimento novo | altera |  |
| `alimento_editar` | Corrigir este alimento | altera |  |
| `alimento_excluir` | Excluir este alimento | altera (sensível) |  |
| `alimento_listar` | Buscar alimentos na tabela | consulta |  |
| `dieta_adicionar_substitutos` | Acrescentar trocas à dieta | altera |  |
| `dieta_alterar_permissoes_de_todos` | Liberar ou bloquear dieta própria, PDF e calorias de todos | altera (sensível) |  |
| `dieta_alterar_permissoes_do_aluno` | Liberar ou bloquear dieta própria e PDF | altera |  |
| `dieta_ativar` | Deixar só esta dieta ativa | altera |  |
| `dieta_buscar` | Ver uma dieta | consulta |  |
| `dieta_buscar_ativa` | Ver a dieta ativa do aluno | consulta |  |
| `dieta_calcular_metas` | Calcular as metas de dieta do aluno | consulta |  |
| `dieta_criar` | Criar dieta para um aluno | altera |  |
| `dieta_editar` | Editar dieta | altera |  |
| `dieta_excluir` | Excluir dieta | altera (sensível) |  |
| `dieta_ler_de_arquivo` | Ler uma dieta pronta de um arquivo | altera |  |
| `dieta_listar_alunos` | Ver a dieta de cada aluno | consulta |  |
| `dieta_listar_do_aluno` | Listar as dietas de um aluno | consulta |  |
| `dieta_modelo_buscar` | Ver um modelo de dieta | consulta |  |
| `dieta_modelo_criar` | Criar um modelo de dieta | altera |  |
| `dieta_modelo_dar_a_alunos` | Dar um modelo de dieta a alunos | altera |  |
| `dieta_modelo_duplicar` | Duplicar um modelo de dieta | altera |  |
| `dieta_modelo_editar` | Editar um modelo de dieta | altera |  |
| `dieta_modelo_excluir` | Excluir um modelo de dieta | altera (sensível) |  |
| `dieta_modelo_listar` | Ver os modelos de dieta | consulta |  |
| `dieta_modelo_salvar_da_dieta` | Salvar a dieta de um aluno como modelo | altera |  |
| `dieta_montar_com_o_catalogo` | Trocar as refeições escritas por alimentos | altera |  |
| `dieta_receita_salva_criar` | Salvar uma receita para reusar | altera |  |
| `dieta_receita_salva_editar` | Editar uma receita salva | altera |  |
| `dieta_receita_salva_excluir` | Excluir uma receita salva | altera (sensível) |  |
| `dieta_receita_salva_listar` | Ver as receitas salvas | consulta |  |
| `dieta_refeicao_salva_buscar` | Ver uma refeição salva | consulta |  |
| `dieta_refeicao_salva_criar` | Salvar uma refeição para reusar | altera |  |
| `dieta_refeicao_salva_editar` | Editar uma refeição salva | altera |  |
| `dieta_refeicao_salva_excluir` | Excluir uma refeição salva | altera (sensível) |  |
| `dieta_refeicao_salva_listar` | Ver as refeições salvas | consulta |  |
| `dieta_ver_adesao` | Ver se o aluno está seguindo a dieta | consulta |  |
| `dieta_ver_permissoes_de_todos` | Ver o que todos os alunos podem fazer na dieta | consulta |  |
| `dieta_ver_permissoes_do_aluno` | Ver o que o aluno pode fazer na dieta | consulta |  |
| `dieta_ver_restricoes` | Ver restrições alimentares do aluno | consulta |  |

## Produtos (Products)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `produto_aluno_cobrar` | Dar acesso ao produto cobrando | altera (sensível) | pede o ok no app |
| `produto_aluno_parar_de_cobrar` | Parar de cobrar a renovação de um aluno | altera (sensível) | pede o ok no app |
| `produto_aluno_tirar_acesso` | Tirar o acesso de um aluno ao produto | altera (sensível) | pede o ok no app |
| `produto_alunos_dar_acesso` | Dar acesso ao produto de graça | altera |  |
| `produto_aula_anexar_arquivo` | Anexar arquivo de Meus arquivos a uma aula | altera |  |
| `produto_aula_criar` | Criar aula no módulo | altera |  |
| `produto_aula_editar` | Editar aula do produto | altera |  |
| `produto_aula_excluir` | Excluir aula do produto | altera (sensível) |  |
| `produto_aula_remover_arquivo` | Tirar um anexo da aula | altera (sensível) |  |
| `produto_buscar` | Ver um produto por dentro | consulta |  |
| `produto_criar` | Criar produto | altera |  |
| `produto_cupom_apagar` | Apagar cupom de desconto do produto | altera (sensível) |  |
| `produto_cupom_criar` | Criar cupom de desconto do produto | altera |  |
| `produto_cupom_editar` | Editar cupom de desconto do produto | altera |  |
| `produto_cupom_listar` | Listar os cupons de desconto do produto | consulta |  |
| `produto_editar` | Editar produto | altera |  |
| `produto_excluir` | Excluir produto | altera (sensível) | pede o ok no app |
| `produto_funil_do_quiz_ver` | Ver o funil do quiz da página de venda | consulta |  |
| `produto_listar` | Listar produtos | consulta |  |
| `produto_metricas_ver` | Ver as métricas da página de venda | consulta |  |
| `produto_modulo_criar` | Criar módulo do produto | altera |  |
| `produto_modulo_editar` | Editar módulo do produto | altera |  |
| `produto_modulo_excluir` | Excluir módulo do produto | altera (sensível) |  |
| `produto_oferta_apagar` | Apagar oferta na compra do produto | altera (sensível) | pede o ok no app |
| `produto_oferta_criar` | Criar oferta na compra do produto | altera (sensível) | pede o ok no app |
| `produto_oferta_editar` | Editar oferta na compra do produto | altera (sensível) | pede o ok no app |
| `produto_oferta_listar` | Ver as ofertas na compra do produto | consulta |  |
| `produto_pagina_salvar` | Salvar a página de venda do produto | altera (sensível) | pede o ok no app |
| `produto_pagina_ver` | Ver a página de venda do produto | consulta |  |
| `produto_preco_criar` | Criar preço do produto | altera |  |
| `produto_preco_editar` | Editar preço do produto | altera |  |
| `produto_preco_excluir` | Excluir preço do produto | altera (sensível) |  |
| `produto_preco_listar` | Listar os preços do produto | consulta |  |
| `produto_treino_desvincular` | Tirar um treino do produto | altera (sensível) |  |
| `produto_treino_mover` | Mudar o treino de módulo | altera |  |
| `produto_treino_vincular` | Pôr um treino no produto | altera |  |
| `produto_vendas_listar` | Listar as vendas do produto | consulta |  |

## Aulas (Classes)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `aula_buscar` | Ver uma aula | consulta |  |
| `aula_cancelar_dia` | Cancelar só um dia da aula | altera (sensível) |  |
| `aula_criar` | Criar aula em grupo | altera (sensível) |  |
| `aula_definir_convidados` | Definir os convidados da aula particular | altera (sensível) |  |
| `aula_editar` | Mudar aula em grupo | altera (sensível) |  |
| `aula_encerrar` | Encerrar aula | altera (sensível) | pede o ok no app |
| `aula_excluir` | Excluir aula | altera (sensível) | pede o ok no app |
| `aula_experimental_incluir` | Incluir uma pessoa na aula experimental | altera |  |
| `aula_experimental_presenca` | Marcar se a pessoa da aula experimental veio | altera |  |
| `aula_experimental_tirar` | Tirar uma pessoa da aula experimental | altera (sensível) |  |
| `aula_fixar_alunos` | Fixar alunos no horário de uma aula | altera |  |
| `aula_fixo_tirar` | Tirar o horário fixo de um aluno numa aula | altera (sensível) |  |
| `aula_fixos_ver` | Ver quem tem horário fixo numa aula | consulta |  |
| `aula_foto_tirar` | Tirar a foto da aula | altera (sensível) |  |
| `aula_incluir_alunos` | Incluir alunos num dia da aula | altera |  |
| `aula_listar` | Listar aulas em grupo | consulta |  |
| `aula_listar_dias` | Ver os próximos dias de uma aula | consulta |  |
| `aula_marcar_presenca` | Marcar quem veio e quem faltou na aula | altera |  |
| `aula_pacote_criar` | Criar o pacote de aulas de um aluno | altera |  |
| `aula_pacote_mudar` | Mudar o pacote de aulas de um aluno | altera |  |
| `aula_pacote_tirar` | Tirar o pacote de aulas de um aluno | altera (sensível) |  |
| `aula_pacote_ver` | Ver o pacote de aulas de um aluno | consulta |  |
| `aula_regra_do_aluno_remover` | Tirar a regra própria de um aluno nas aulas | altera (sensível) |  |
| `aula_regra_do_aluno_salvar` | Dar uma regra própria a um aluno nas aulas | altera |  |
| `aula_regra_dos_alunos_salvar` | Dar a mesma regra própria a vários alunos nas aulas | altera |  |
| `aula_regras_salvar` | Mudar as regras de marcação das aulas | altera |  |
| `aula_regras_ver` | Ver as regras de marcação das aulas | consulta |  |
| `aula_tirar_aluno_do_dia` | Tirar um aluno de um dia da aula | altera (sensível) |  |
| `aula_ver_presencas` | Ver quem vem à aula num dia | consulta |  |
| `aula_voltar_dia` | Voltar a ter aula num dia cancelado | altera (sensível) |  |

## Desafios (Challenges)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `desafio_banner_do_arquivo` | Pôr banner no desafio | altera |  |
| `desafio_buscar` | Ver o ranking de um desafio | consulta |  |
| `desafio_criar` | Criar desafio | altera |  |
| `desafio_desclassificar` | Desclassificar aluno do desafio | altera |  |
| `desafio_editar` | Editar desafio | altera |  |
| `desafio_encerrar` | Encerrar desafio | altera (sensível) |  |
| `desafio_excluir` | Excluir desafio | altera (sensível) |  |
| `desafio_listar` | Listar desafios | consulta |  |
| `desafio_participantes_definir` | Trocar quem disputa o desafio | altera |  |
| `desafio_participantes_listar` | Ver quem disputa o desafio | consulta |  |
| `desafio_pontos_dar` | Dar ou tirar pontos no desafio | altera |  |
| `desafio_pontos_desfazer` | Desfazer pontos dados à mão | altera (sensível) |  |
| `desafio_pontos_listar` | Ver os pontos dados à mão no desafio | consulta |  |
| `desafio_premio_tirar_foto` | Tirar a foto do prêmio do desafio | altera (sensível) |  |
| `desafio_reclassificar` | Voltar aluno para a disputa | altera |  |
| `liga_aluno_buscar` | Ver um aluno na liga do app | consulta |  |
| `liga_aluno_grupo` | Ver o grupo do aluno na liga | consulta |  |
| `liga_divisoes_listar` | Ver a divisão de vários alunos na liga | consulta |  |
| `recompensa_criar` | Pôr recompensa na loja de pontos | altera |  |
| `recompensa_editar` | Editar recompensa da loja de pontos | altera |  |
| `recompensa_listar` | Ver a loja de pontos | consulta |  |
| `recompensa_loja_ligar` | Ligar ou desligar a loja de pontos | altera |  |
| `recompensa_saldo_do_aluno` | Ver o saldo de pontos de um aluno | consulta |  |
| `recompensa_tirar_da_loja` | Tirar recompensa da loja de pontos | altera (sensível) |  |
| `recompensa_troca_entregar` | Marcar troca de pontos como entregue | altera |  |
| `recompensa_troca_reabrir` | Desfazer a entrega de uma troca | altera |  |
| `recompensa_troca_recusar` | Recusar troca de pontos | altera (sensível) |  |
| `recompensa_trocas_listar` | Ver os pedidos de troca de pontos | consulta |  |
| `recompensa_voltar_para_a_loja` | Voltar recompensa para a loja de pontos | altera |  |

## Exercícios (Exercises)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `exercicio_alternativas` | Exercícios parecidos | consulta |  |
| `exercicio_buscar` | Ver um exercício | consulta |  |
| `exercicio_criar` | Cadastrar exercício | altera |  |
| `exercicio_desfavoritar` | Tirar exercício dos favoritos | altera (sensível) |  |
| `exercicio_duplicar` | Duplicar exercício | altera |  |
| `exercicio_editar` | Editar exercício próprio | altera |  |
| `exercicio_equipamento_criar` | Criar equipamento | altera |  |
| `exercicio_excluir` | Excluir exercício próprio | altera (sensível) |  |
| `exercicio_favoritar` | Pôr exercício nos favoritos | altera |  |
| `exercicio_filtros` | Grupos musculares, equipamentos e objetivos | consulta |  |
| `exercicio_grupo_muscular_criar` | Criar grupo muscular | altera |  |
| `exercicio_listar` | Procurar exercícios no catálogo | consulta |  |
| `exercicio_objetivo_criar` | Criar objetivo de exercício | altera |  |
| `exercicio_uso` | Onde o exercício está sendo usado | consulta |  |
| `exercicio_video_procurar_no_youtube` | Procurar vídeo no YouTube | consulta |  |
| `exercicio_video_restaurar` | Voltar ao vídeo original | altera (sensível) |  |
| `exercicio_video_trocar` | Pôr vídeo próprio no exercício | altera |  |
| `exercicios_achar_pelo_nome` | Achar exercícios pelo nome | consulta |  |
| `exercicios_buscar_varios` | Ver vários exercícios pelos ids | altera |  |
| `exercicios_excluir` | Excluir vários exercícios próprios | altera (sensível) | pede o ok no app |
| `serie_salva_criar` | Criar pré-set | altera |  |
| `serie_salva_editar` | Editar pré-set | altera |  |
| `serie_salva_excluir` | Excluir pré-set | altera (sensível) |  |
| `serie_salva_listar` | Listar pré-sets | consulta |  |
| `tipo_de_serie_criar` | Criar tipo de série | altera |  |
| `tipo_de_serie_editar` | Editar tipo de série | altera |  |
| `tipo_de_serie_excluir` | Tirar tipo de série da lista | altera (sensível) |  |
| `tipo_de_serie_listar` | Listar os tipos de série do personal | consulta |  |

## Mensagens (Messages)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `chat_alterar_permissoes_de_todos` | Escolher o que todos os alunos podem no chat | altera (sensível) |  |
| `chat_alterar_permissoes_do_aluno` | Escolher o que um aluno manda no chat | altera |  |
| `chat_ver_permissoes_de_todos` | Ver o que todos os alunos podem no chat | consulta |  |
| `chat_ver_permissoes_do_aluno` | Ver o que um aluno manda no chat | consulta |  |
| `conversa_ler` | Ler a conversa com um aluno | consulta |  |
| `conversa_listar` | Listar conversas do chat | consulta |  |
| `grupo_chat_adicionar_alunos` | Pôr alunos num grupo do chat | altera |  |
| `grupo_chat_alterar_permissoes` | Escolher o que os alunos podem num grupo | altera |  |
| `grupo_chat_buscar` | Ver um grupo do chat | consulta |  |
| `grupo_chat_criar` | Criar grupo no chat | altera |  |
| `grupo_chat_enviar_mensagem` | Mandar mensagem num grupo do chat | altera (sensível) | pede o ok no app |
| `grupo_chat_excluir` | Excluir grupo do chat | altera (sensível) |  |
| `grupo_chat_ler` | Ler as mensagens de um grupo do chat | consulta |  |
| `grupo_chat_listar` | Listar grupos do chat | consulta |  |
| `grupo_chat_remover_aluno` | Tirar um aluno do grupo do chat | altera (sensível) |  |
| `grupo_chat_renomear` | Renomear grupo do chat | altera |  |
| `mensagem_apagar` | Apagar uma mensagem enviada | altera (sensível) |  |
| `mensagem_desafixar` | Tirar a mensagem fixada da conversa | altera (sensível) |  |
| `mensagem_editar` | Corrigir uma mensagem enviada | altera |  |
| `mensagem_enviar` | Mandar mensagem para um aluno | altera (sensível) | conta no teto de avisos |
| `mensagem_fixar` | Fixar uma mensagem no topo da conversa | altera |  |
| `mensagem_reagir` | Reagir a uma mensagem | altera |  |
| `mensagens_contar_situacao` | Contar quantos alunos recebem a mensagem de um grupo | consulta |  |
| `mensagens_enviar_para_varios` | Mandar a mesma mensagem a vários alunos | altera (sensível) | pede o ok no app |
| `mensagens_enviar_por_situacao` | Mandar mensagem a um grupo de alunos | altera (sensível) | pede o ok no app |
| `mensagens_ver_envio` | Ver o andamento de um envio para vários alunos | consulta |  |
| `rotina_reagir_ao_treino` | Reagir a um treino do aluno | altera (sensível) | conta no teto de avisos |

## Comunidade (Community)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `comunidade_alterar_automaticas` | Escolher o que o app publica sozinho na comunidade | altera |  |
| `comunidade_alterar_notificacoes` | Ligar ou desligar as notificações de uma comunidade | altera |  |
| `comunidade_alterar_permissoes` | Escolher o que os alunos fazem numa comunidade | altera |  |
| `comunidade_alterar_permissoes_de_todas` | Escolher o que os alunos fazem na comunidade | altera (sensível) |  |
| `comunidade_buscar` | Ver como uma comunidade está configurada | consulta |  |
| `comunidade_comentar` | Comentar numa publicação | altera (sensível) | conta no teto de avisos |
| `comunidade_comentario_apagar` | Apagar um comentário | altera (sensível) |  |
| `comunidade_comentario_editar` | Editar um comentário do personal | altera |  |
| `comunidade_comentarios_listar` | Ler os comentários de uma publicação | consulta |  |
| `comunidade_criar` | Criar comunidade | altera |  |
| `comunidade_de_todos_criar` | Criar de novo a comunidade de todos | altera |  |
| `comunidade_editar` | Renomear comunidade | altera |  |
| `comunidade_enquete_encerrar` | Encerrar uma enquete | altera |  |
| `comunidade_enquete_votar` | Votar numa enquete | altera |  |
| `comunidade_enquete_votos` | Ver quem votou numa enquete | consulta |  |
| `comunidade_excluir` | Excluir comunidade | altera (sensível) | pede o ok no app |
| `comunidade_listar` | Listar comunidades | consulta |  |
| `comunidade_membros_alterar` | Pôr e tirar alunos da comunidade | altera |  |
| `comunidade_membros_listar` | Ver quem participa da comunidade | consulta |  |
| `comunidade_publicacao_apagar` | Apagar uma publicação da comunidade | altera (sensível) |  |
| `comunidade_publicacao_buscar` | Ver uma publicação da comunidade | consulta |  |
| `comunidade_publicacao_editar` | Editar uma publicação do personal | altera (sensível) |  |
| `comunidade_publicacao_fixar` | Fixar uma publicação no topo | altera |  |
| `comunidade_publicacao_reagir` | Reagir a uma publicação | altera |  |
| `comunidade_publicacoes_listar` | Ler o mural da comunidade | consulta |  |
| `comunidade_publicar` | Publicar na comunidade | altera (sensível) | pede o ok no app |
| `comunidade_ver_permissoes_de_todas` | Ver o que os alunos fazem na comunidade | consulta |  |

## Contratos (Contracts)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `contrato_aluno_por_no_plano` | Pôr no plano o aluno que assinou | altera (sensível) | pede o ok no app |
| `contrato_buscar` | Ver um contrato | consulta |  |
| `contrato_encerramento_previa_ver` | Ver o que acontece se encerrar o contrato hoje | consulta |  |
| `contrato_encerrar` | Encerrar contrato | altera (sensível) | pede o ok no app |
| `contrato_enviar` | Assinar e mandar um contrato ao aluno | altera (sensível) | pede o ok no app |
| `contrato_envio_preparar` | Ver o que é preciso para mandar um contrato | consulta |  |
| `contrato_excluir` | Excluir contrato que o aluno não assinou | altera (sensível) | pede o ok no app |
| `contrato_listar` | Listar contratos | consulta |  |
| `contrato_lote_situacao_ver` | Ver quem já tem um contrato, antes do lote | consulta |  |
| `contrato_modelo_buscar` | Ver um modelo de contrato | consulta |  |
| `contrato_modelo_criar` | Criar modelo de contrato | altera |  |
| `contrato_modelo_editar` | Editar modelo de contrato | altera |  |
| `contrato_modelo_excluir` | Excluir modelo de contrato | altera (sensível) |  |
| `contrato_modelo_importar` | Transformar um contrato em PDF num modelo | altera |  |
| `contrato_modelo_listar` | Listar modelos de contrato | consulta |  |
| `contrato_multa_cancelar` | Desistir da multa do contrato | altera (sensível) | pede o ok no app |
| `contrato_multa_cobrar` | Cobrar a multa por quebra do contrato | altera (sensível) | pede o ok no app |
| `contrato_previa_ver` | Ver o texto do contrato antes de enviar | altera |  |
| `contratos_enviar_em_lote` | Assinar e mandar o mesmo contrato a vários alunos | altera (sensível) | pede o ok no app |
| `plano_cobranca_contratos_ver` | Ver o que os contratos dizem sobre mudar o valor de um plano | consulta |  |
| `plano_contrato_reajuste_agendar` | Agendar o reajuste de um plano de contrato | altera (sensível) | pede o ok no app |
| `plano_contrato_reajuste_cancelar` | Cancelar o reajuste agendado | altera (sensível) |  |
| `plano_contrato_reajuste_ver` | Ver o reajuste de um plano de contrato | consulta |  |

## Formulários (Forms)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `anamnese_antiga_ver` | Ver a anamnese antiga do aluno | consulta |  |
| `anamnese_definir_quem_responde` | Escolher quem responde a anamnese | altera |  |
| `anamnese_padrao_ver` | Ver qual anamnese o aluno responde | consulta |  |
| `formulario_agendamento_alterar` | Mudar o envio automático | altera (sensível) | pede o ok no app conforme o pedido |
| `formulario_agendamento_cancelar` | Excluir o envio automático | altera (sensível) |  |
| `formulario_agendamento_ligar_ou_desligar` | Ligar de novo ou desligar o envio automático | altera (sensível) | pede o ok no app conforme o pedido |
| `formulario_agendar` | Ligar o envio automático | altera (sensível) | pede o ok no app |
| `formulario_comparar` | Comparar duas respostas de um aluno | consulta |  |
| `formulario_comparar_alunos` | Ver quem dá para comparar num formulário | consulta |  |
| `formulario_criar` | Criar formulário ou anamnese | altera |  |
| `formulario_duplicar` | Duplicar formulário ou anamnese | altera |  |
| `formulario_editar` | Editar formulário ou anamnese | altera (sensível) |  |
| `formulario_enviar` | Mandar formulário ou anamnese aos alunos | altera (sensível) | pede o ok no app conforme o pedido |
| `formulario_envio_cancelar` | Cancelar um formulário pendente | altera (sensível) |  |
| `formulario_envios_do_aluno` | Ver os formulários de um aluno | consulta |  |
| `formulario_evolucao_ver` | Ver a evolução das respostas de um aluno | consulta |  |
| `formulario_excluir` | Excluir formulário ou anamnese | altera (sensível) |  |
| `formulario_listar` | Listar formulários e anamneses | consulta |  |
| `formulario_resposta_ver` | Ver o que um aluno respondeu | consulta |  |
| `formulario_respostas_listar` | Ver quem respondeu um formulário | consulta |  |
| `formulario_semana_pelo_app` | Ver a semana do aluno pelo app | consulta |  |
| `formulario_ver` | Ver as perguntas de um formulário | consulta |  |

## Página (Public page)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `app_do_aluno_marca_alterar` | Alterar a marca do app do aluno | altera (sensível) |  |
| `app_do_aluno_menu_alterar` | Mudar o menu e os atalhos do app do aluno | altera (sensível) |  |
| `app_do_aluno_ver` | Ver a marca e o menu do app do aluno | consulta |  |
| `pagina_a_mais_criar` | Criar outra página | altera |  |
| `pagina_a_mais_excluir` | Excluir uma das outras páginas | altera (sensível) |  |
| `pagina_a_mais_salvar` | Salvar uma das outras páginas | altera (sensível) | pede o ok no app |
| `pagina_a_mais_ver` | Ver uma das outras páginas | consulta |  |
| `pagina_endereco_conferir` | Conferir se um endereço novo da página serve | consulta |  |
| `pagina_endereco_trocar` | Trocar o endereço da página | altera (sensível) | pede o ok no app |
| `pagina_endereco_ver` | Ver o endereço e os links da página | consulta |  |
| `pagina_modelo_excluir` | Excluir um modelo de página | altera (sensível) |  |
| `pagina_modelo_salvar` | Guardar um modelo de página | altera |  |
| `pagina_modelos_listar` | Listar os modelos de página | consulta |  |
| `pagina_salvar` | Salvar e publicar a página pública | altera (sensível) | pede o ok no app |
| `pagina_ver` | Ver a página pública | consulta |  |
| `paginas_a_mais_listar` | Listar as outras páginas | consulta |  |
| `quiz_criar` | Criar um quiz | altera |  |
| `quiz_excluir` | Excluir um quiz | altera (sensível) |  |
| `quiz_listar` | Listar os quizzes | consulta |  |
| `quiz_resultados` | Ver os resultados de um quiz | consulta |  |
| `quiz_salvar` | Salvar um quiz | altera (sensível) | pede o ok no app |
| `quiz_ver` | Ver um quiz | consulta |  |

## Posts (Posts)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `post_alterar` | Alterar nome, legenda ou aparência do post | altera |  |
| `post_aprovar` | Aprovar um post | altera |  |
| `post_buscar` | Ver um post | consulta |  |
| `post_criar` | Criar um post com a IA | altera |  |
| `post_excluir` | Excluir um post | altera (sensível) |  |
| `post_foto_de_fundo_tirar` | Tirar a foto de fundo do post | altera (sensível) |  |
| `post_ideias_do_dia` | Ver as ideias de post de hoje | consulta |  |
| `post_listar` | Listar os posts do Instagram | consulta |  |
| `post_marca_logo_tirar` | Tirar o logo dos posts | altera (sensível) |  |
| `post_marca_salvar` | Salvar a marca dos posts | altera |  |
| `post_marca_ver` | Ver a marca dos posts | consulta |  |
| `post_reabrir` | Voltar a editar um post | altera |  |
| `post_refazer` | Refazer o post inteiro com a IA | altera |  |
| `post_slide_editar` | Editar o texto de uma imagem do post | altera |  |
| `post_slide_foto_tirar` | Tirar a foto de uma imagem do post | altera (sensível) |  |
| `post_slide_fundo` | Mudar o fundo de uma imagem do post | altera |  |
| `post_slide_refazer` | Refazer uma imagem do post com a IA | altera |  |
| `post_slide_tirar` | Tirar uma imagem do post | altera (sensível) |  |
| `post_slides_reordenar` | Mudar a ordem das imagens do post | altera |  |

## Conta (Account)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `aviso_listar` | Ver os avisos da Welltrainer | consulta |  |
| `conta_assinatura_ver` | Ver a assinatura da Welltrainer | consulta |  |
| `conta_faturas_listar` | Listar as faturas da assinatura | consulta |  |
| `conta_notas_fiscais_listar` | Listar as notas fiscais da Welltrainer | consulta |  |
| `conta_plano_troca_simular` | Simular a troca de plano | consulta |  |
| `conta_plano_uso_ver` | Ver o que o personal usa de cada plano | consulta |  |
| `conta_planos_listar` | Listar os planos da Welltrainer | consulta |  |
| `lixeira_aluno_por_contato` | Achar um aluno na lixeira pelo e-mail | consulta |  |
| `lixeira_restaurar` | Restaurar da lixeira | altera |  |
| `lixeira_restaurar_varios` | Restaurar vários itens da lixeira | altera |  |
| `lixeira_ver` | Ver a lixeira | consulta |  |
| `notificacao_apagar` | Apagar uma notificação | altera (sensível) |  |
| `notificacao_listar` | Listar as notificações | consulta |  |
| `notificacao_marcar_lida` | Marcar uma notificação como lida | altera |  |
| `notificacoes_apagar` | Apagar todas as notificações | altera (sensível) |  |
| `notificacoes_marcar_lidas` | Marcar todas as notificações como lidas | altera |  |
| `painel_contadores_ver` | Ver os números dos selos do painel | consulta |  |
| `tutorial_listar` | Listar os vídeos tutoriais do app | consulta |  |

## Leads (Leads)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `encontre_avaliacao_denunciar` | Denunciar uma avaliação do Encontre | altera |  |
| `encontre_avaliacao_responder` | Responder uma avaliação no Encontre | altera (sensível) |  |
| `encontre_avaliacoes_ver` | Ver as avaliações dos alunos no Encontre | consulta |  |
| `encontre_bairro_pedir` | Pedir um bairro que falta na lista | altera |  |
| `encontre_bairros_buscar` | Buscar bairros de uma cidade do Encontre | consulta |  |
| `encontre_cidades_buscar` | Buscar cidades do Encontre | consulta |  |
| `encontre_ficha_salvar` | Atualizar o perfil no Encontre | altera (sensível) |  |
| `encontre_ficha_ver` | Ver o perfil no Encontre | consulta |  |
| `encontre_foto_tirar` | Tirar a foto só do Encontre | altera (sensível) |  |
| `encontre_galeria_legenda` | Mudar a legenda de uma foto ou vídeo da galeria | altera (sensível) |  |
| `encontre_galeria_ordenar` | Mudar a ordem da galeria | altera (sensível) |  |
| `encontre_galeria_tirar` | Tirar uma foto ou vídeo da galeria | altera (sensível) |  |
| `encontre_galeria_ver` | Ver a galeria do perfil no Encontre | consulta |  |
| `lead_excluir` | Excluir um interessado | altera (sensível) |  |
| `lead_listar` | Listar interessados da página | consulta |  |
| `lead_metricas_ver` | Ver como a página está captando | consulta |  |
| `leads_excluir` | Excluir vários interessados | altera (sensível) | pede o ok no app |

## Arquivos (Files)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `arquivo_compartilhamento_remover` | Tirar o acesso de alunos a um arquivo | altera (sensível) |  |
| `arquivo_compartilhamentos_listar` | Ver com quem um arquivo está compartilhado | consulta |  |
| `arquivo_compartilhar` | Compartilhar um arquivo com alunos | altera (sensível) | pede o ok no app |
| `arquivo_do_aluno_listar` | Ver os arquivos enviados a um aluno | consulta |  |
| `arquivo_espaco_ver` | Ver o espaço do drive | consulta |  |
| `arquivo_excluir` | Excluir um arquivo | altera (sensível) |  |
| `arquivo_listar` | Listar o início do drive | consulta |  |
| `arquivo_pasta_abrir` | Abrir uma pasta do drive | consulta |  |
| `arquivo_pasta_criar` | Criar uma pasta no drive | altera |  |
| `arquivo_pasta_excluir` | Excluir uma pasta do drive | altera (sensível) |  |
| `arquivo_pasta_renomear` | Renomear ou mudar a cor de uma pasta | altera |  |
| `arquivo_pastas_listar` | Listar todas as pastas | consulta |  |
| `arquivo_procurar` | Procurar no drive pelo nome | consulta |  |
| `arquivo_renomear` | Renomear um arquivo | altera |  |
| `arquivo_video_para_exercicio` | Preparar um vídeo ou uma imagem do drive para um exercício | altera |  |
| `arquivo_videos_listar` | Listar os vídeos e as imagens do drive | consulta |  |
| `arquivos_mover` | Mover arquivos e pastas | altera |  |

## Agenda (Calendar)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `agenda_fechada_listar` | Ver os dias em que a agenda está fechada | consulta |  |
| `agenda_fechada_mudar` | Mudar os dias da agenda fechada | altera (sensível) | pede o ok no app |
| `agenda_fechada_previa` | Ver o que acontece se fechar a agenda | consulta |  |
| `agenda_fechar` | Fechar a agenda de um dia até outro | altera (sensível) | pede o ok no app |
| `agenda_horarios_de_atendimento_salvar` | Mudar os horários de atendimento | altera (sensível) | pede o ok no app conforme o pedido |
| `agenda_horarios_de_atendimento_ver` | Ver os horários de atendimento | consulta |  |
| `agenda_listar_automaticos` | Ver aulas, cobranças e aniversários da agenda | consulta |  |
| `agenda_reabrir` | Reabrir a agenda | altera (sensível) | pede o ok no app |
| `aluno_faltas_e_reposicoes` | Ver as faltas e as reposições de um aluno | consulta |  |
| `compromisso_buscar` | Ver um compromisso | consulta |  |
| `compromisso_criar` | Marcar compromisso na agenda | altera (sensível) |  |
| `compromisso_editar` | Mudar compromisso da agenda | altera (sensível) |  |
| `compromisso_excluir` | Excluir compromisso da agenda | altera (sensível) |  |
| `compromisso_excluir_dia` | Excluir só um dia de um compromisso que se repete | altera (sensível) |  |
| `compromisso_listar` | Ver os compromissos da agenda | consulta |  |
| `compromisso_marcar_como_foi` | Marcar como foi um dia de compromisso com aluno | altera |  |

## Anotações (Notes)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `anotacao_compartilhar` | Mostrar anotação aos alunos | altera (sensível) | pede o ok no app |
| `anotacao_criar` | Criar anotação | altera |  |
| `anotacao_editar` | Editar anotação | altera |  |
| `anotacao_excluir` | Excluir anotação | altera (sensível) |  |
| `anotacao_listar` | Listar anotações | consulta |  |
| `anotacao_listar_do_aluno` | Listar as anotações de um aluno | consulta |  |
| `anotacao_mover` | Mover anotação de pasta | altera |  |
| `anotacao_parar_de_compartilhar` | Esconder anotação dos alunos | altera (sensível) |  |
| `anotacao_pasta_criar` | Criar pasta de anotações | altera |  |
| `anotacao_pasta_editar` | Renomear pasta de anotações | altera |  |
| `anotacao_pasta_excluir` | Excluir pasta de anotações | altera (sensível) |  |
| `anotacao_tarefa_adicionar` | Adicionar tarefa à lista | altera |  |
| `anotacao_tarefa_editar` | Editar ou marcar tarefa | altera |  |
| `anotacao_tarefa_excluir` | Apagar tarefa da lista | altera (sensível) |  |
| `anotacao_tarefas_ordenar` | Mudar a ordem das tarefas | altera |  |
| `anotacao_ver` | Ver uma anotação | consulta |  |

## Agentes (Agents)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `agente_arquivo_tirar` | Tirar um arquivo do agente | altera (sensível) |  |
| `agente_buscar` | Ver um agente de IA | consulta |  |
| `agente_conversa_excluir` | Excluir uma conversa com um agente | altera (sensível) |  |
| `agente_conversa_ler` | Ler uma conversa com um agente | consulta |  |
| `agente_conversas_listar` | Conversas com um agente | consulta |  |
| `agente_criar` | Criar agente de IA | altera |  |
| `agente_editar` | Editar agente de IA | altera |  |
| `agente_excluir` | Excluir agente de IA | altera (sensível) |  |
| `agente_exemplo_de_mensagem` | Ver como o agente escreveria a mensagem | altera |  |
| `agente_foto_tirar` | Tirar a foto do agente | altera (sensível) |  |
| `agente_listar` | Listar agentes de IA | consulta |  |
| `agente_no_chat_mudar` | Ligar ou ajustar o agente que responde no chat | altera (sensível) | pede o ok no app conforme o pedido |
| `agente_no_chat_ver` | Ver o agente que responde os alunos no chat | consulta |  |
| `agentes_conversas_listar` | Conversas recentes com os agentes | consulta |  |

## Métricas (Metrics)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `engajamento_alunos_listar` | Listar quem sumiu e quem entrou no app | consulta |  |
| `engajamento_ver` | Ver o engajamento da semana | consulta |  |
| `frequencia_aluno_ver` | Ver os treinos de um aluno no período | consulta |  |
| `frequencia_listar` | Ver quantos treinos cada aluno fez | consulta |  |
| `ia_cota_ver` | Ver a cota de IA | consulta |  |
| `indicacao_premio_resgatar` | Resgatar o prêmio de indicação | altera (sensível) | pede o ok no app |
| `indicacao_ver` | Ver o Indique e ganhe | consulta |  |
| `metricas_ver` | Ver os números da conta | consulta |  |
| `painel_resumo_ver` | Ver o resumo do painel | consulta |  |
| `primeiros_passos_ver` | Ver os primeiros passos da conta | consulta |  |
| `treinos_a_renovar_listar` | Listar treinos a renovar | consulta |  |

## Automações (Automations)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `automacao_buscar` | Ver uma automação | consulta |  |
| `automacao_criar` | Criar automação | altera (sensível) | pede o ok no app |
| `automacao_editar` | Editar automação | altera |  |
| `automacao_excluir` | Excluir automação | altera (sensível) |  |
| `automacao_execucoes_listar` | Ver o histórico de uma automação | consulta |  |
| `automacao_ligar_ou_pausar` | Ligar ou pausar automação | altera |  |
| `automacao_listar` | Listar automações | consulta |  |

## Avisos (Announcements)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `aviso_no_app_criar` | Publicar banner no app | altera |  |
| `aviso_no_app_editar` | Editar banner no app | altera |  |
| `aviso_no_app_encerrar` | Encerrar banner no app | altera (sensível) |  |
| `aviso_no_app_excluir` | Excluir banner no app | altera (sensível) |  |
| `aviso_no_app_foto_do_arquivo` | Pôr foto no banner do app | altera |  |
| `aviso_no_app_listar` | Listar banners no app | consulta |  |

## Academy (Academy)

| Ferramenta | O que faz | Tipo | Aprovação |
|---|---|---|---|
| `academy_aula_desmarcar_concluida` | Desmarcar aula da Academy | altera (sensível) |  |
| `academy_aula_marcar_concluida` | Marcar aula da Academy como concluída | altera |  |
| `academy_curso_ver` | Ver um curso da Welltrainer Academy | consulta |  |
| `academy_cursos_listar` | Listar os cursos da Welltrainer Academy | consulta |  |

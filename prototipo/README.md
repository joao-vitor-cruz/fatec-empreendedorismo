# Protótipo: Portal de Serviços de TI (Hospital Vida Saúde)

Protótipo navegável da solução proposta no projeto **Catálogo de Serviços de TI** (Projeto Empreendedorismo · Fatec).

Basta abrir `index.html` no navegador. Não precisa de servidor nem de instalação. Os dados ficam salvos no próprio navegador (localStorage), e o botão **Restaurar demonstração** no Painel de SLA volta tudo ao estado inicial.

## O que cada tela demonstra

| Tela | Perfil | O que mostra (ligação com os slides) |
|---|---|---|
| **Catálogo** | Colaborador | Portal único com os 6 serviços, criticidade e SLAs (slide 13). Abertura de chamado com sugestão de artigos da base de conhecimento. QR code por setor. |
| **Meus chamados** | Colaborador | Acompanhamento do chamado, validação da solução e pesquisa de satisfação de 1 a 5 (etapas 6 e 7 do fluxograma). |
| **Base de conhecimento** | Colaborador | Busca de soluções. Cada chamado resolvido pode virar artigo (etapa 8). |
| **Fila de atendimento** | Equipe de TI | Fila priorizada por criticidade e SLA restante, com contagem regressiva, assumir, escalar N1→N2→N3, resolver e registrar chamado vindo do ramal 24h (etapas 3 a 5, matriz GUT). |
| **Monitoramento 24h** | Equipe de TI | Saúde de PEP, rede, firewall e backup. "Simular falha" abre automaticamente um chamado crítico e mostra um aviso no portal. |
| **Painel de SLA** | Diretoria | As 4 metas do slide 16 (100% registrados, ≥ 90% de SLA, 99,5% de disponibilidade, −40% no tempo médio), volume por serviço, SLA por serviço, origem dos chamados e a ficha de cada serviço (slide 19). |

## Roteiro sugerido para apresentar (cerca de 3 min)

1. **Catálogo** → clique em *Prontuário eletrônico (PEP)* e abra um chamado. Mostre que ele é crítico e já recebe os prazos.
2. **Fila de atendimento** → o chamado novo aparece no topo, à frente dos de criticidade média. Clique em *Assumir* e depois em *Resolver* (com "publicar na base" marcado).
3. **Meus chamados** → *Validar solução* e dar nota.
4. **Monitoramento 24h** → *Simular falha* no link de internet: o chamado abre sozinho. Volte ao Catálogo para ver o aviso de instabilidade.
5. **Painel de SLA** → indicadores para a diretoria.

## Limitações (é um protótipo)

- Não há backend nem login real. Na solução final, o papel do portal é feito pelo **GLPI**, com login via Active Directory.
- Os chamados históricos e os gráficos de monitoramento são dados simulados.
- O QR code e a fonte Inter são carregados de CDN. Sem internet, a página funciona normalmente, mas sem o QR code.

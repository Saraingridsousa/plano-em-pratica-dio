# Plano em Prática
Assistente de planejamento com Notion e ChatGPT · Desafio Santander + DIO

## O problema
Metas como “quero melhorar meu inglês” costumam ficar vagas. O assistente ajuda a definir o resultado, quebrar a meta em tarefas, encaixar o plano na rotina e ajustar a semana com base no que aconteceu. O diferencial é que cada recomendação precisa respeitar o tempo disponível e indicar como verificar se a ação foi concluída.

## Como funciona
1. Registre o objetivo e seu critério de sucesso no Planner.
2. Use uma das cinco habilidades conforme a etapa em que estiver.
3. Confira o resultado antes de atualizar o Planner.
4. Na revisão semanal, compare o previsto com os registros reais.

O **Notion** organiza objetivos, sessões e evidências. O **ChatGPT** interpreta os dados fornecidos e sugere ações seguindo as instruções de cada habilidade. Nesta versão, a passagem de dados é manual: copie somente o contexto necessário. Não há integração automática, execução agendada nem escrita automática no Planner.

## Estrutura do Planner
| Área | Estrutura | Como ajuda |
| --- | --- | --- |
| Objetivo | Base **Objetivos**: título, evidência de sucesso, estado | Define a entrega que orienta o plano |
| Plano de ação | Tabela por semana com ação e evidência | Divide a meta em etapas verificáveis |
| Rotina | Três blocos de 20 min e um dia de reserva | Acomoda imprevistos sem aumentar o tempo total |
| Obstáculos | Tabela com sinal e alternativa | Define o que fazer se o plano travar |
| Acompanhamento | Base **Sessões e progresso**: título, semana, minutos previstos, minutos feitos, estado, evidência, relação **Meta** | Liga cada sessão a um item de **Objetivos** e separa o feito do planejado |

O Planner contém 12 sessões distribuídas em quatro semanas. Cada sessão está ligada ao mesmo objetivo. O arquivo [Planner de estudos](planner.md) permite consultar o plano sem abrir a versão privada do Notion.

## Instruções gerais para o assistente
Trabalhe com os dados fornecidos. Não invente disponibilidade, resultados ou recursos. Se houver informações insuficientes, peça o dado mais útil para continuar. Não publique, agende ou edite registros sem autorização. Entregue sugestões claras que a pessoa possa revisar.

## Habilidades reutilizáveis
### Esclarecer o objetivo
Use ao receber uma intenção vaga. Receba intenção, prazo, disponibilidade e ponto de partida. Se faltar prazo ou tempo disponível, faça até duas perguntas antes de fechar a meta. Entregue uma meta, um indicador de sucesso e a evidência esperada. Não registre uma meta definitiva nem invente restrições.

### Montar o plano de ação
Use quando a meta já tiver prazo e evidência. Divida em poucas etapas. Para cada etapa, liste ação, duração, dependência e evidência observável. Respeite o tempo informado e marque estimativas como estimativas. Se o plano não couber, ofereça uma versão reduzida em vez de extrapolar a disponibilidade.

### Encaixar o plano na rotina
Receba as ações, a duração e os blocos livres. Organize os blocos por semana, reserve alternativa e calcule o total. Não agende nem faça alterações no calendário. Se não houver janelas livres, peça disponibilidade. Entregue dia, duração, ação e alternativa.

### Antecipar obstáculos
Receba a meta, a rotina e os pontos de risco que já são conhecidos. Para cada risco, mostre sinal de alerta, prevenção e alternativa que preserva a meta. Separe riscos observados de hipóteses. Não promete recursos que não foram informados.

### Revisar o progresso
Compare o que estava previsto com o realizado usando apenas os registros fornecidos. Mostre avanço, desvio e até três próximos passos com evidência esperada. Diferencie falta de registro de atividade não feita. Se dados faltarem, diga o que precisa ser confirmado e não use números inventados.

## Demonstração
O objetivo do plano de estudos é se apresentar em inglês em quatro semanas, com 60 minutos de prática por semana. O critério de conclusão é falar por dois minutos sem ler e responder a três perguntas. Os [testes com entradas e respostas](demonstracao.md) mostram o funcionamento das cinco habilidades, inclusive o que acontece quando falta uma informação.

## Limites e próximos passos
As sugestões não comprovam aprendizado e precisam ser revistas por quem estuda. A integração direta entre Notion e ChatGPT e a revisão agendada seriam evoluções, não condições para usar esta primeira versão.


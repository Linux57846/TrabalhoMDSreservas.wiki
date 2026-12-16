<h2>⚙️ Requisitos de Sistema</h2>
<p>
  Este documento especifica os <strong>Requisitos de Sistema</strong> do <strong>reservas@UÉvora</strong>, divididos em <strong>Requisitos Funcionais (RF)</strong> e <strong>Requisitos Não Funcionais (RNF)</strong>. Cada requisito traduz os Requisitos de Utilizador (<code>RU01</code>–<code>RU23</code>) e as decisões de projeto (<code>AMB-01</code>–<code>AMB-19</code>) em especificações técnicas verificáveis.
</p>

<h2>A. Requisitos Funcionais (RF)</h2>

<h3>1. Autenticação, Perfis e Estrutura Organizacional</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF01</strong></td>
      <td><strong>GESTÃO DE DEPARTAMENTOS E SERVIÇOS.</strong><br>O sistema deve permitir ao administrador criar, editar e listar departamentos e serviços da Universidade de Évora.</td>
      <td align="center"><code>RU22</code>, <code>AMB-11</code></td>
    </tr>
    <tr>
      <td><strong>RF02</strong></td>
      <td><strong>REGISTO E ASSOCIAÇÃO DE GESTORES.</strong><br>O sistema deve permitir ao administrador registar contas de gestores e associá-los a um ou mais departamentos ou serviços pelos quais ficam responsáveis.</td>
      <td align="center"><code>RU23</code>, <code>AMB-11</code></td>
    </tr>
    <tr>
      <td><strong>RF03</strong></td>
      <td><strong>REGISTO DE UTILIZADORES INSTITUCIONAIS.</strong><br>O sistema deve permitir o registo de alunos, docentes e funcionários mediante validação do email institucional, associação do respetivo perfil e definição de palavra-passe.</td>
      <td align="center"><code>RU01</code>, <code>AMB-11</code></td>
    </tr>
    <tr>
      <td><strong>RF04</strong></td>
      <td><strong>AUTENTICAÇÃO E CONTROLO DE ACESSO.</strong><br>O sistema deve autenticar os utilizadores através de email institucional e palavra-passe, aplicando controlo de acesso baseado no perfil (<em>Aluno</em>, <em>Docente</em>, <em>Funcionário</em>, <em>Gestor</em>, <em>Administrador</em>) e no departamento associado.</td>
      <td align="center"><code>RU01</code>, <code>RU15</code>, <code>AMB-11</code>, <code>AMB-12</code></td>
    </tr>
  </tbody>
</table>

<h3>2. Gestão de Espaços e Inventário de Equipamentos</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF05</strong></td>
      <td><strong>CRIAÇÃO E EDIÇÃO DE ESPAÇOS.</strong><br>O sistema deve permitir ao gestor criar e editar espaços pertencentes ao seu departamento, registando nome, edifício, tipo de espaço, lotação máxima, equipamento fixo, horário de funcionamento e indicação se é reservável por alunos.</td>
      <td align="center"><code>RU16</code>, <code>AMB-07</code></td>
    </tr>
    <tr>
      <td><strong>RF06</strong></td>
      <td><strong>REMOÇÃO LÓGICA DE ESPAÇOS E EQUIPAMENTOS.</strong><br>O sistema deve implementar remoção lógica de espaços e tipos de equipamento, alterando o respetivo estado para <em>Inativo</em>, ocultando-os das pesquisas e preservando o histórico de reservas e requisições.</td>
      <td align="center"><code>RU16</code>, <code>RU17</code>, <code>AMB-01</code>, <code>AMB-02</code></td>
    </tr>
    <tr>
      <td><strong>RF07</strong></td>
      <td><strong>BLOQUEIO DE DESATIVAÇÃO COM RESERVAS OU REQUISIÇÕES FUTURAS.</strong><br>O sistema deve impedir a desativação de um espaço ou tipo de equipamento caso existam reservas ou requisições futuras nos estados <em>Pendente</em> ou <em>Aprovada</em>, exigindo que o gestor as trate previamente.</td>
      <td align="center"><code>RU16</code>, <code>RU17</code>, <code>AMB-01</code>, <code>AMB-17</code></td>
    </tr>
    <tr>
      <td><strong>RF08</strong></td>
      <td><strong>GESTÃO DE TIPOS DE EQUIPAMENTO.</strong><br>O sistema deve permitir ao gestor criar, editar e gerir tipos de equipamento requisitável associados ao seu departamento, registando designação, categoria e quantidade total em stock.</td>
      <td align="center"><code>RU17</code>, <code>AMB-02</code>, <code>AMB-03</code></td>
    </tr>
    <tr>
      <td><strong>RF09</strong></td>
      <td><strong>CONTROLO DE STOCK E UNIDADES DANIFICADAS.</strong><br>O sistema deve manter um controlo separado entre a quantidade total de um tipo de equipamento e a quantidade disponível para requisição, deduzindo automaticamente unidades marcadas como danificadas até que o gestor registe a sua reparação.</td>
      <td align="center"><code>RU17</code>, <code>RU19</code>, <code>AMB-02</code></td>
    </tr>
  </tbody>
</table>

<h3>3. Pesquisa de Disponibilidade</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF10</strong></td>
      <td><strong>PESQUISA DE ESPAÇOS COM FILTROS.</strong><br>O sistema deve disponibilizar pesquisa de espaços ativos disponíveis para uma data e intervalo horário específicos, suportando filtros combinados por edifício, tipo de espaço, lotação mínima e equipamento fixo existente.</td>
      <td align="center"><code>RU02</code>, <code>AMB-01</code></td>
    </tr>
    <tr>
      <td><strong>RF11</strong></td>
      <td><strong>PESQUISA DE EQUIPAMENTOS DISPONÍVEIS.</strong><br>O sistema deve disponibilizar pesquisa de tipos de equipamento requisitáveis disponíveis para uma data e intervalo horário específicos, exibindo a quantidade disponível nesse período e suportando filtros por categoria e departamento.</td>
      <td align="center"><code>RU03</code>, <code>AMB-03</code>, <code>AMB-04</code></td>
    </tr>
  </tbody>
</table>

<h3>4. Submissão, Validação e Recorrência de Reservas</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF12</strong></td>
      <td><strong>SUBMISSÃO DE RESERVA PONTUAL.</strong><br>O sistema deve permitir a submissão de pedidos de reserva de espaço contendo espaço, data, hora de início, hora de fim, finalidade e número previsto de participantes.</td>
      <td align="center"><code>RU04</code>, <code>AMB-06</code></td>
    </tr>
    <tr>
      <td><strong>RF13</strong></td>
      <td><strong>VALIDAÇÃO DE LOTAÇÃO, HORÁRIO E BLOQUEIOS.</strong><br>O sistema deve rejeitar automaticamente qualquer pedido de reserva cujo número previsto de participantes exceda a lotação máxima do espaço, que ocorra fora do horário de funcionamento, durante um período de indisponibilidade ou enquanto o utilizador possuir um bloqueio ativo de reservas.</td>
      <td align="center"><code>RU04</code>, <code>RU08</code>, <code>AMB-06</code>, <code>AMB-15</code>, <code>AMB-17</code></td>
    </tr>
    <tr>
      <td><strong>RF14</strong></td>
      <td><strong>RESTRIÇÕES DE RESERVA PARA ALUNOS.</strong><br>Para utilizadores com perfil <em>Aluno</em>, o sistema deve validar que o espaço selecionado é autorizado a alunos, verificar o cumprimento do limite máximo de horas semanais de reserva e impedir requisições isoladas de equipamento.</td>
      <td align="center"><code>RU11</code>, <code>RU12</code>, <code>AMB-07</code></td>
    </tr>
    <tr>
      <td><strong>RF15</strong></td>
      <td><strong>RESERVAS RECORRENTES SEMANAIS.</strong><br>O sistema deve suportar a submissão de reservas recorrentes semanais até uma data limite, gerando uma reserva individual por cada ocorrência livre e rejeitando apenas as ocorrências que apresentem conflito.</td>
      <td align="center"><code>RU05</code>, <code>AMB-05</code></td>
    </tr>
    <tr>
      <td><strong>RF16</strong></td>
      <td><strong>PREVALÊNCIA DE EXAMES EM FIM DE SEMESTRE.</strong><br>O sistema deve assegurar que, no período de fim de semestre, as reservas associadas a exames prevalecem sobre as restantes reservas e ocorrências recorrentes.</td>
      <td align="center"><code>RU05</code>, <code>AMB-05</code></td>
    </tr>
    <tr>
      <td><strong>RF17</strong></td>
      <td><strong>REQUISIÇÃO DE EQUIPAMENTOS ISOLADA OU ASSOCIADA.</strong><br>O sistema deve permitir a submissão de requisições de equipamento isoladas (para docentes, funcionários e gestores) ou associadas a uma reserva de espaço, validando a disponibilidade de unidades no intervalo solicitado e a ausência de bloqueios por atraso de devolução.</td>
      <td align="center"><code>RU06</code>, <code>RU12</code>, <code>AMB-07</code>, <code>AMB-08</code>, <code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RF18</strong></td>
      <td><strong>CONSULTA DE RESERVAS E HISTÓRICO PESSOAL.</strong><br>O sistema deve permitir ao utilizador consultar a lista das suas reservas e requisições (ativas e históricas), apresentando o respetivo estado atual (<em>Pendente</em>, <em>Aprovada</em>, <em>Rejeitada</em>, <em>Confirmada</em>, <em>Cancelada</em>, <em>Não comparência</em>, <em>Levantado</em>, <em>Devolvido</em>).</td>
      <td align="center"><code>RU09</code></td>
    </tr>
  </tbody>
</table>

<h3>5. Aprovação, Conflitos e Prioridades</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF19</strong></td>
      <td><strong>REGRAS DE APROVAÇÃO AUTOMÁTICA E PENDENTE.</strong><br>O sistema deve aplicar regras de aprovação automática para: (a) reservas de docentes, funcionários e gestores em salas de reuniões disponíveis; (b) reservas de gestores em espaços do seu próprio departamento; e (c) equipamentos associados a uma reserva aprovada automaticamente, caso existam unidades disponíveis. Todas as restantes reservas (incluindo todas as reservas de alunos e todas as requisições isoladas de equipamento) devem iniciar no estado <em>Pendente</em>.</td>
      <td align="center"><code>RU06</code>, <code>RU11</code>, <code>RU13</code>, <code>RU15</code>, <code>AMB-07</code>, <code>AMB-08</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RF20</strong></td>
      <td><strong>COEXISTÊNCIA DE PEDIDOS PENDENTES E EXCLUSÃO DE CONFLITOS.</strong><br>O sistema deve permitir a coexistência de múltiplos pedidos no estado <em>Pendente</em> para o mesmo espaço e horário, mas impedir a existência simultânea de duas reservas no estado <em>Aprovada</em> sobrepostas no mesmo espaço.</td>
      <td align="center"><code>RU04</code>, <code>RU18</code>, <code>AMB-09</code></td>
    </tr>
    <tr>
      <td><strong>RF21</strong></td>
      <td><strong>APROVAÇÃO, REJEIÇÃO E SINCRONIZAÇÃO PELO GESTOR.</strong><br>O sistema deve permitir ao gestor aprovar ou rejeitar pedidos <em>Pendentes</em> dos espaços e equipamentos do seu departamento (exigindo justificação obrigatória na rejeição). Ao aprovar um pedido de espaço, o sistema deve rejeitar automaticamente todos os restantes pedidos <em>Pendentes</em> sobrepostos e sincronizar o estado das requisições de equipamento associadas.</td>
      <td align="center"><code>RU18</code>, <code>AMB-08</code>, <code>AMB-09</code></td>
    </tr>
    <tr>
      <td><strong>RF22</strong></td>
      <td><strong>PRIORIDADE DE ATIVIDADES LETIVAS.</strong><br>O sistema deve permitir a docentes marcar um pedido de reserva como <em>Atividade Letiva</em>; após aprovação pelo gestor, caso exista sobreposição com reservas não letivas já aprovadas, o sistema deve cancelar automaticamente essas reservas não letivas e notificar os respetivos utilizadores.</td>
      <td align="center"><code>RU14</code>, <code>RU10</code>, <code>AMB-10</code></td>
    </tr>
  </tbody>
</table>

<h3>6. Cancelamento, Confirmação (Check-in) e Penalizações</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF23</strong></td>
      <td><strong>CANCELAMENTO COM ANTECEDÊNCIA DE 24 HORAS.</strong><br>O sistema deve permitir ao utilizador cancelar as suas reservas ou requisições desde que o pedido seja efetuado com pelo menos 24 horas de antecedência em relação à hora de início, libertando de imediato o espaço e/ou equipamento associado.</td>
      <td align="center"><code>RU07</code>, <code>AMB-13</code></td>
    </tr>
    <tr>
      <td><strong>RF24</strong></td>
      <td><strong>CONFIRMAÇÃO DE UTILIZAÇÃO (CHECK-IN).</strong><br>O sistema deve permitir ao utilizador confirmar a utilização do espaço (<em>check-in</em>) desde 45 minutos antes até à hora de início da reserva, transitando o estado da reserva de <em>Aprovada</em> para <em>Confirmada</em>.</td>
      <td align="center"><code>RU08</code>, <code>AMB-14</code></td>
    </tr>
    <tr>
      <td><strong>RF25</strong></td>
      <td><strong>LIBERTAÇÃO AUTOMÁTICA POR FALTA DE CHECK-IN.</strong><br>O sistema deve executar um processo automático que, ultrapassada a hora de início da reserva sem registo de <em>check-in</em>, liberta o espaço reservado e altera o estado da reserva para <em>Não comparência</em>.</td>
      <td align="center"><code>RU08</code>, <code>AMB-14</code></td>
    </tr>
    <tr>
      <td><strong>RF26</strong></td>
      <td><strong>BLOQUEIO PROGRESSIVO POR NÃO COMPARÊNCIAS.</strong><br>O sistema deve contabilizar as não comparências não justificadas por utilizador: ao atingir 2 não comparências consecutivas não justificadas, o sistema deve bloquear o utilizador de efetuar novas reservas durante 30 dias, duplicando a duração do bloqueio a cada nova não comparência não justificada reincidente.</td>
      <td align="center"><code>RU08</code>, <code>AMB-15</code></td>
    </tr>
  </tbody>
</table>

<h3>7. Levantamento, Devolução e Penalizações de Equipamentos</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF27</strong></td>
      <td><strong>REGISTO DE LEVANTAMENTO, DEVOLUÇÃO E DANOS.</strong><br>O sistema deve permitir ao gestor do departamento titular registar o levantamento e a devolução de equipamentos requisitados, registando data/hora efetiva, estado de conservação e eventuais danos na devolução.</td>
      <td align="center"><code>RU19</code>, <code>AMB-02</code>, <code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RF28</strong></td>
      <td><strong>BLOQUEIO POR ATRASO NA DEVOLUÇÃO.</strong><br>O sistema deve detetar automaticamente requisições de equipamento não devolvidas dentro do prazo previsto e aplicar ao utilizador um bloqueio de 30 dias para novas requisições de equipamento, sem restringir a realização de reservas de espaços.</td>
      <td align="center"><code>RU19</code>, <code>AMB-16</code></td>
    </tr>
  </tbody>
</table>

<h3>8. Indisponibilidades, Notificações e Relatórios</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito Funcional</th>
      <th align="center">Rastreabilidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF29</strong></td>
      <td><strong>REGISTO DE INDISPONIBILIDADES E CANCELAMENTO AUTOMÁTICO.</strong><br>O sistema deve permitir ao gestor registar períodos de indisponibilidade (manutenção ou obras) para espaços ou equipamentos do seu departamento, alterando automaticamente todas as reservas ou requisições afetadas para o estado <em>Cancelada</em> com o motivo <em>"indisponibilidade"</em>.</td>
      <td align="center"><code>RU20</code>, <code>AMB-17</code></td>
    </tr>
    <tr>
      <td><strong>RF30</strong></td>
      <td><strong>SERVIDOR DE NOTIFICAÇÕES INTERNAS E ENVIO POR EMAIL.</strong><br>O sistema deve integrar um serviço próprio de notificações que persiste cada notificação (destinatário, mensagem, data/hora e estado de leitura) para consulta interna e desencadeia o respetivo envio por email sempre que ocorra aprovação, rejeição (com motivo), cancelamento por prioridade letiva ou cancelamento por indisponibilidade (incluindo indicação para efetuar nova reserva).</td>
      <td align="center"><code>RU10</code>, <code>RU20</code>, <code>AMB-10</code>, <code>AMB-17</code>, <code>AMB-18</code></td>
    </tr>
    <tr>
      <td><strong>RF31</strong></td>
      <td><strong>LISTAGEM DE RESERVAS POR DEPARTAMENTO.</strong><br>O sistema deve permitir ao gestor listar todas as reservas (ativas e históricas) dos espaços sob a sua responsabilidade, com filtros por estado, data e espaço.</td>
      <td align="center"><code>RU21</code></td>
    </tr>
    <tr>
      <td><strong>RF32</strong></td>
      <td><strong>CÁLCULO DA TAXA DE OCUPAÇÃO POR DIA ÚTIL.</strong><br>O sistema deve calcular e apresentar ao gestor a taxa de ocupação por dia útil de cada espaço, utilizando a fórmula <code>taxa = horas_reservadas / horas_disponíveis</code>, onde <code>horas_reservadas</code> corresponde à soma das reservas nos estados <em>Aprovada</em> e <em>Confirmada</em> (excluindo <em>Cancelada</em> e <em>Não comparência</em>) e <code>horas_disponíveis</code> corresponde ao intervalo de funcionamento (08:00–20:00) deduzido de eventuais períodos de indisponibilidade.</td>
      <td align="center"><code>RU21</code>, <code>AMB-19</code></td>
    </tr>
  </tbody>
</table>

<h2>B. Requisitos Não Funcionais (RNF)</h2>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Categoria</th>
      <th align="left">Descrição do Requisito Não Funcional</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RNF01</strong></td>
      <td><strong>Arquitetura</strong></td>
      <td><strong>API REST DOCUMENTADA.</strong><br>O sistema deve ser desenvolvido como uma aplicação de <em>backend</em> expondo uma API REST bem documentada (ex.: OpenAPI/Swagger) com comunicação em formato JSON, permitindo integração futura com clientes web ou móveis.</td>
    </tr>
    <tr>
      <td><strong>RNF02</strong></td>
      <td><strong>Segurança e Autenticação</strong></td>
      <td><strong>PROTEÇÃO DE CREDENCIAIS E AUTORIZAÇÃO.</strong><br>As palavras-passe devem ser armazenadas exclusivamente sob a forma de <em>hash</em> criptográfico seguro (ex.: <em>bcrypt</em> ou <em>Argon2</em>), e todas as rotas protegidas devem validar tokens de autenticação e permissões de perfil/departamento no servidor.</td>
    </tr>
    <tr>
      <td><strong>RNF03</strong></td>
      <td><strong>Concorrência e Integridade</strong></td>
      <td><strong>TRANSAÇÕES ATÓMICAS EM RESERVAS E STOCK.</strong><br>As operações de aprovação de reservas e alocação de stock de equipamentos devem ser executadas em transações atómicas na base de dados, garantindo a impossibilidade de reservas sobrepostas ou quantidades negativas em cenários de pedidos simultâneos.</td>
    </tr>
    <tr>
      <td><strong>RNF04</strong></td>
      <td><strong>Persistência e Auditoria</strong></td>
      <td><strong>BASE DE DADOS RELACIONAL E PRESERVAÇÃO DE HISTÓRICO.</strong><br>Todos os dados de reservas, devoluções, danos, penalizações e notificações devem ser armazenados de forma persistente numa base de dados relacional, preservando integralmente o histórico mesmo após desativação lógica de espaços e equipamentos.</td>
    </tr>
    <tr>
      <td><strong>RNF05</strong></td>
      <td><strong>Fiabilidade Temporal</strong></td>
      <td><strong>PRECISÃO DE PROCESSOS AGENDADOS.</strong><br>Os processos automáticos agendados (libertação de reservas sem <em>check-in</em>, deteção de atrasos na devolução e expiração de bloqueios) devem operar com precisão mínima ao minuto e tolerância a reinícios do servidor.</td>
    </tr>
    <tr>
      <td><strong>RNF06</strong></td>
      <td><strong>Desempenho</strong></td>
      <td><strong>TEMPO DE RESPOSTA INFERIOR A 1 SEGUNDO.</strong><br>As pesquisas de disponibilidade de espaços e equipamentos e o cálculo da taxa de ocupação devem responder em menos de 1 segundo em condições normais de utilização simultânea pela comunidade académica.</td>
    </tr>
    <tr>
      <td><strong>RNF07</strong></td>
      <td><strong>Desacoplamento de Notificações</strong></td>
      <td><strong>ENVIO ASSÍNCRONO E TOLERÂNCIA A FALHAS.</strong><br>O servidor próprio de notificações e o envio de emails devem operar de forma assíncrona face às operações principais de reserva, garantindo que eventuais falhas temporárias no serviço de email não bloqueiam nem revertem reservas ou cancelamentos.</td>
    </tr>
    <tr>
      <td><strong>RNF08</strong></td>
      <td><strong>Manutenibilidade e Configurabilidade</strong></td>
      <td><strong>PARÂMETROS DE NEGÓCIO CONFIGURÁVEIS.</strong><br>Os parâmetros de negócio sujeitos a revisão institucional (como limite semanal de horas dos alunos, janela de 45 minutos de <em>check-in</em>, prazo de 24 horas de cancelamento, duração de 30 dias de bloqueio e horário 08:00–20:00) devem ser configuráveis sem necessidade de alterar o código-fonte.</td>
    </tr>
  </tbody>
</table>
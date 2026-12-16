<h2>🔍 Análise de Ambiguidades e Decisões de Projeto</h2>
<p>
  A tabela seguinte apresenta os excertos do enunciado do sistema <strong>reservas@UÉvora</strong> onde foram identificadas ambiguidades ou pontos em aberto, acompanhados da respetiva questão e da decisão adotada pela equipa. É assinalado um ID para cada uma, de modo a cruzar esta informação com os restantes capítulos do trabalho.
</p>
<blockquote>
  No contexto deste trabalho de MDS, uma ambiguidade ocorre sempre que um enunciado escrito em linguagem natural admite mais do que uma interpretação válida, ou deixa regras de negócio incompletas ou omissas, impedindo que o sistema seja implementado de forma inequívoca sem que o engenheiro de software tome uma decisão.
</blockquote>

<h3>1. Gestão de Espaços e Equipamentos</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Excerto do Enunciado</th>
      <th align="left">Ambiguidade / Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-01</strong></td>
      <td><em>"O sistema deve permitir aos gestores criar, editar e remover espaços..."</em></td>
      <td><strong>Remoção de espaços:</strong> O que acontece se um gestor remover um espaço que já tem reservas futuras ou histórico?</td>
      <td>Remoção lógica: o espaço passa a Inativo e deixa de aparecer nas pesquisas. Só pode ser removido se não tiver reservas futuras Pendentes/Aprovadas; caso tenha, o gestor tem de as tratar primeiro (como em AMB-17). O histórico é sempre preservado.</td>
    </tr>
    <tr>
      <td><strong>AMB-02</strong></td>
      <td><em>"Para cada tipo de equipamento deve ser indicada a quantidade existente."</em> / <em>"Na devolução, deve ser possível registar o estado do equipamento e eventuais danos."</em></td>
      <td><strong>Quantidade vs. unidade:</strong> Como controlar unidades individuais danificadas se o registo inicial é feito apenas por quantidade total do tipo de equipamento?</td>
      <td>Separa-se o tipo de equipamento (catálogo) das suas unidades físicas individuais. Sempre que uma unidade fica danificada ou em manutenção, é retirada automaticamente do stock operacional disponível até ser reparada.</td>
    </tr>
    <tr>
      <td><strong>AMB-03</strong></td>
      <td><em>"Cada espaço pertence a um departamento ou serviço, que é responsável pela sua gestão. Para além dos espaços, o sistema deve também gerir equipamento que pode ser requisitado..."</em></td>
      <td><strong>Tutela dos equipamentos:</strong> A que departamento/serviço pertencem os equipamentos e quem é responsável por os criar, editar e aprovar?</td>
      <td>Cada tipo de equipamento pertence a um departamento ou serviço. Os gestores desse departamento criam, editam e aprovam as requisições.</td>
    </tr>
    <tr>
      <td><strong>AMB-04</strong></td>
      <td><em>"Os utilizadores devem conseguir pesquisar espaços disponíveis num determinado dia e hora, podendo filtrar por edifício, tipo de espaço, lotação mínima e equipamento existente."</em></td>
      <td><strong>Pesquisa de equipamento:</strong> O enunciado apenas menciona pesquisa de espaços; como pesquisar a disponibilidade de equipamento requisitável?</td>
      <td>Permitir também pesquisar equipamento disponível da mesma forma que a pesquisa de espaços (por data, intervalo horário, categoria e departamento).</td>
    </tr>
  </tbody>
</table>

<h3>2. Regras de Reserva e Recorrência</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Excerto do Enunciado</th>
      <th align="left">Ambiguidade / Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-05</strong></td>
      <td><em>"Deve também ser possível fazer reservas recorrentes, por exemplo todas as semanas no mesmo dia e hora, até uma determinada data."</em></td>
      <td><strong>Reservas recorrentes:</strong> Que periodicidades são suportadas, qual o limite máximo e como agir se uma das datas tiver conflito?</td>
      <td>Apenas periodicidade semanal, até uma data limite dentro do semestre. Cada ocorrência é uma reserva individual; as ocorrências em conflito são rejeitadas e as restantes criadas. No fim do semestre, os exames prevalecem nas reservas.</td>
    </tr>
    <tr>
      <td><strong>AMB-06</strong></td>
      <td><em>"...indicando a data, a hora de início e de fim, a finalidade da reserva e o número previsto de participantes."</em></td>
      <td><strong>Validação da lotação:</strong> O sistema impede a reserva caso o número previsto de participantes exceda a lotação máxima do espaço?</td>
      <td>Sim, o sistema impede a reserva se o número de participantes exceder a lotação máxima do espaço.</td>
    </tr>
    <tr>
      <td><strong>AMB-07</strong></td>
      <td><em>"Os alunos apenas podem reservar alguns espaços e têm um limite de horas de reserva por semana."</em></td>
      <td><strong>Restrições dos alunos:</strong> Qual o critério que define os espaços acessíveis a alunos, qual o limite semanal de horas e se podem requisitar equipamento?</td>
      <td>Cada espaço indica se é reservável por alunos (definido pelo gestor) e o limite semanal de horas é parametrizável. As reservas de alunos exigem sempre aprovação do gestor, e só requisitam equipamento associado a uma reserva de espaço.</td>
    </tr>
    <tr>
      <td><strong>AMB-08</strong></td>
      <td><em>"O equipamento pode ser requisitado de forma isolada ou associado à reserva de um espaço."</em> / <em>"As reservas feitas por docentes e funcionários em salas de reuniões são aprovadas automaticamente..."</em></td>
      <td><strong>Equipamento isolado vs. associado:</strong> A requisição isolada de equipamento requer sempre aprovação? E quando associado a uma reserva automática de sala de reuniões?</td>
      <td>O utilizador escolhe se o equipamento fica associado à reserva do espaço ou se é requisitado isoladamente. Isolada: fica sempre Pendente (decide o gestor). Associada: acompanha o estado da reserva e é aprovada automaticamente se esta o for e houver unidades; se não houver, o equipamento é recusado com notificação e a reserva mantém-se.</td>
    </tr>
  </tbody>
</table>

<h3>3. Conflitos, Prioridades e Perfis</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Excerto do Enunciado</th>
      <th align="left">Ambiguidade / Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-09</strong></td>
      <td><em>"Não podem existir duas reservas aprovadas para o mesmo espaço em períodos sobrepostos."</em></td>
      <td><strong>Pedidos pendentes sobrepostos:</strong> Podem coexistir vários pedidos <em>pendentes</em> para o mesmo horário até um ser aprovado?</td>
      <td>Sim, podem coexistir vários pedidos Pendentes no mesmo horário. Ao aprovar um, os restantes sobrepostos são rejeitados automaticamente.</td>
    </tr>
    <tr>
      <td><strong>AMB-10</strong></td>
      <td><em>"As atividades letivas têm prioridade sobre as restantes reservas."</em></td>
      <td><strong>Prioridade de atividades letivas:</strong> Como atua o sistema na prática quando é pedida uma atividade letiva para um horário já ocupado por outra reserva?</td>
      <td>Uma reserva de atividade letiva (feita por docentes, aprovada pelo gestor) que colide com reservas não letivas cancela-as automaticamente.</td>
    </tr>
    <tr>
      <td><strong>AMB-11</strong></td>
      <td><em>"Existem diferentes tipos de utilizadores, nomeadamente alunos, docentes, funcionários e gestores."</em> / <em>"Os administradores do sistema são responsáveis por registar os gestores e por associá-los aos respetivos departamentos."</em></td>
      <td><strong>Registo e autenticação de utilizadores:</strong> Quem cria os departamentos e como são registados/autenticados os restantes utilizadores (alunos, docentes e funcionários)?</td>
      <td>Os administradores criam os departamentos e registam os gestores (associando-os aos departamentos). Alunos, docentes e funcionários registam-se com email institucional e perfil; autenticação por email e palavra-passe.</td>
    </tr>
    <tr>
      <td><strong>AMB-12</strong></td>
      <td><em>"As reservas feitas por docentes e funcionários em salas de reuniões são aprovadas automaticamente, desde que o espaço esteja disponível. As restantes reservas devem ser aprovadas pelo gestor..."</em></td>
      <td><strong>Gestor a fazer reservas:</strong> Um gestor pode também efetuar reservas em nome próprio (como docente ou funcionário)?</td>
      <td>Sim, o gestor tem também as permissões de docente/funcionário. Reservas em salas de reuniões seguem a regra automática; nas restantes, se o espaço for do seu departamento, a aprovação é automática; caso contrário, aprova o gestor responsável.</td>
    </tr>
  </tbody>
</table>

<h3>4. Cancelamento, Confirmação (Check-in), Penalizações e Manutenção</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Excerto do Enunciado</th>
      <th align="left">Ambiguidade / Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-13</strong></td>
      <td><em>"Os utilizadores podem cancelar as suas reservas até um determinado período antes do início."</em></td>
      <td><strong>Prazo de cancelamento:</strong> Qual é a antecedência mínima exigida para que o utilizador possa cancelar uma reserva?</td>
      <td>Cancelamento permitido até 24 horas antes do início.</td>
    </tr>
    <tr>
      <td><strong>AMB-14</strong></td>
      <td><em>"No início de cada reserva, o utilizador deve confirmar a utilização do espaço. As reservas que não sejam confirmadas são libertadas de forma automática e ficam registadas como não comparência."</em></td>
      <td><strong>Janela de confirmação (<em>check-in</em>):</strong> Qual é a janela temporal de tolerância para confirmar a utilização antes de ser registada não comparência?</td>
      <td>Confirmação possível a partir de 45 minutos antes até à hora de início da reserva. Passada a janela sem confirmação, a reserva é libertada automaticamente e registada como <em>Não comparência</em>.</td>
    </tr>
    <tr>
      <td><strong>AMB-15</strong></td>
      <td><em>"Utilizadores com várias não comparências ficam impedidos de fazer novas reservas durante algum tempo."</em></td>
      <td><strong>Penalização por não comparências:</strong> Quantas não comparências desencadeiam o bloqueio, em que janela temporal e qual a duração da penalização?</td>
      <td>Duas não comparências consecutivas não justificadas (sendo eventuais justificações validadas administrativamente pelo gestor) bloqueiam novas reservas durante 30 dias; cada nova reincidência não justificada duplica a duração do bloqueio.</td>
    </tr>
    <tr>
      <td><strong>AMB-16</strong></td>
      <td><em>"No caso do equipamento, deve ser registado o levantamento e a devolução. (...) Os utilizadores com equipamento por devolver fora do prazo não podem fazer novas requisições."</em></td>
      <td><strong>Levantamento e devolução de equipamento:</strong> Quem regista estes eventos no sistema? O bloqueio por atraso impede também a reserva de espaços?</td>
      <td>O levantamento e a devolução são registados por um gestor do departamento titular do equipamento. O bloqueio por atraso impede novas requisições de equipamento por 30 dias, mas não a reserva de espaços.</td>
    </tr>
    <tr>
      <td><strong>AMB-17</strong></td>
      <td><em>"Os gestores devem conseguir marcar um espaço ou equipamento como indisponível durante um período, por exemplo para manutenção ou obras. As reservas já existentes nesse período devem ser tratadas e os utilizadores afetados notificados."</em></td>
      <td><strong>Tratamento de reservas em manutenção:</strong> Que ação concreta ("tratadas") é aplicada às reservas já existentes quando surge um período de indisponibilidade?</td>
      <td>As reservas ou requisições afetadas passam a Canceladas (motivo "indisponibilidade") e os utilizadores são notificados com pedido de realizar uma nova reserva de espaço ou equipamento.</td>
    </tr>
    <tr>
      <td><strong>AMB-18</strong></td>
      <td><em>"Pretende-se criar um sistema de backend..."</em> / <em>"...e os utilizadores afetados notificados."</em></td>
      <td><strong>Mecanismo de notificações:</strong> Sendo um sistema de <em>backend</em>, como são armazenadas e enviadas as notificações aos utilizadores?</td>
      <td>As notificações são guardadas num serviço próprio (destinatário, mensagem, data e estado de leitura) para consulta interna e enviadas também por e-mail.</td>
    </tr>
    <tr>
      <td><strong>AMB-19</strong></td>
      <td><em>"Os gestores devem conseguir listar todas as reservas dos espaços pelos quais são responsáveis, bem como consultar o histórico e a taxa de ocupação de cada espaço."</em></td>
      <td><strong>Cálculo da taxa de ocupação:</strong> Qual é a fórmula exata utilizada para calcular a taxa de ocupação de um espaço num determinado período?</td>
      <td>Por dia útil, em que <code>taxa = horas reservadas / horas disponíveis</code>, onde <code>horas reservadas</code> corresponde às reservas Aprovadas e Confirmadas (excluindo Canceladas e Não comparência) e <code>horas disponíveis</code> corresponde ao horário de funcionamento (08:00–20:00) deduzido dos períodos de indisponibilidade.</td>
    </tr>
  </tbody>
</table>

<p>
  A resolução destas ambiguidades permite fixar critérios objetivos para pontos que estavam omissos ou pouco claros no enunciado inicial. As decisões aqui tomadas servem de base direta para os próximos capítulos — nomeadamente a especificação de <strong>Requisitos de Utilizador</strong> e de <strong>Requisitos de Sistema</strong> —, onde estas regras de negócio (como prazos de confirmação e cancelamento, limites semanais, prioridades letivas e penalizações) passam a ser formalizadas. Desta forma, garante-se que toda a especificação, incluindo a modelação posterior em UML (Diagrama de Casos de Uso e Diagrama de Classes), mantém coerência e rastreabilidade do início ao fim.
</p>

<h2>Conclusão</h2>
<p>
  O desenvolvimento deste trabalho permitiu especificar o sistema <strong>reservas@UÉvora</strong>, definindo os requisitos necessários para a gestão de reservas de espaços e equipamentos da Universidade de Évora. Ao longo do projeto, foram identificadas e analisadas as principais funcionalidades, os diferentes perfis de utilizadores e as regras de negócio do sistema.
</p>
<p>
  A identificação e resolução das ambiguidades do enunciado permitiu tomar decisões importantes e garantir a coerência entre os requisitos, os diagramas e as descrições dos casos de uso. Desta forma, foi construída uma especificação que servirá de base para uma futura implementação do sistema.
</p>
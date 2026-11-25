<h2>🔍 Análise de Ambiguidades e Decisões de Projeto</h2>
<p>
  A tabela seguinte identifica os pontos pouco claros, mal definidos ou em aberto no enunciado do sistema <strong>reservas@UÉvora</strong>, bem como a decisão adotada pela equipa para cada caso.
</p>

<h3>1. Gestão de Espaços e Equipamentos</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Ambiguidade no Enunciado</th>
      <th align="left">Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-01</strong></td>
      <td>Remoção de espaços</td>
      <td>O que acontece se um gestor remover um espaço que já tem reservas futuras ou histórico?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-02</strong></td>
      <td>Gestão de equipamento por quantidade vs. unidade</td>
      <td>O enunciado pede a <em>quantidade existente</em> por tipo, mas na devolução pede o <em>estado e eventuais danos</em>. Como controlar unidades danificadas?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-03</strong></td>
      <td>Tutela dos equipamentos</td>
      <td>Os espaços pertencem a um departamento/serviço, mas o enunciado não indica a quem pertencem os equipamentos nem quem os cria/edita.</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-04</strong></td>
      <td>Pesquisa de equipamento</td>
      <td>A pesquisa menciona apenas espaços com filtro por equipamento existente (fixo). Como pesquisar disponibilidade de equipamento requisitável?</td>
      <td></td>
    </tr>
  </tbody>
</table>

<h3>2. Regras de Reserva e Recorrência</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Ambiguidade no Enunciado</th>
      <th align="left">Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-05</strong></td>
      <td>Reservas recorrentes</td>
      <td>Apenas é dado o exemplo "todas as semanas". Que periodicidades existem, qual o limite máximo e o que fazer se uma das datas tiver conflito?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-06</strong></td>
      <td>Validação da lotação</td>
      <td>O utilizador indica o <em>número previsto de participantes</em>, mas não é referido se pode exceder a lotação máxima do espaço.</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-07</strong></td>
      <td>Restrições dos alunos</td>
      <td>"Apenas podem reservar alguns espaços e têm um limite de horas por semana." Quais os critérios de acesso aos espaços e qual o limite semanal exato?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-08</strong></td>
      <td>Equipamento isolado vs. associado</td>
      <td>Não é definido se a requisição isolada de equipamento precisa sempre de aprovação ou se acompanha a aprovação automática de salas de reuniões.</td>
      <td></td>
    </tr>
  </tbody>
</table>

<h3>3. Conflitos, Prioridades e Perfis</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Ambiguidade no Enunciado</th>
      <th align="left">Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-09</strong></td>
      <td>Pedidos pendentes sobrepostos</td>
      <td>Não podem existir duas reservas aprovadas sobrepostas, mas podem existir vários pedidos <em>pendentes</em> para o mesmo horário?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-10</strong></td>
      <td>Prioridade de atividades letivas</td>
      <td>"As atividades letivas têm prioridade sobre as restantes reservas." Como atua o sistema na prática quando já existe outra reserva?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-11</strong></td>
      <td>Registo e autenticação de utilizadores</td>
      <td>O administrador regista e associa gestores aos departamentos, mas não é referido quem cria departamentos nem como entram alunos, docentes e funcionários.</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-12</strong></td>
      <td>Gestor a fazer reservas</td>
      <td>Um gestor pode também efetuar reservas em nome próprio (como docente/funcionário)?</td>
      <td></td>
    </tr>
  </tbody>
</table>

<h3>4. Cancelamento, Confirmação (Check-in), Penalizações e Manutenção</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Ambiguidade no Enunciado</th>
      <th align="left">Questão em Aberto</th>
      <th align="left">Decisão Adotada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AMB-13</strong></td>
      <td>Prazo de cancelamento</td>
      <td>"Até um determinado período antes do início." Qual é o prazo mínimo exigido?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-14</strong></td>
      <td>Janela de confirmação (<em>check-in</em>)</td>
      <td>"No início de cada reserva, o utilizador deve confirmar..." Qual é a tolerância de tempo antes de ser marcada não comparência?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-15</strong></td>
      <td>Penalização por não comparências</td>
      <td>"Várias não comparências" e "impedidos durante algum tempo". Quais os limites exatos de faltas e duração do bloqueio?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-16</strong></td>
      <td>Levantamento e devolução de equipamento</td>
      <td>Quem regista estes eventos no sistema? O bloqueio por devolução fora de prazo afeta também a reserva de espaços?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-17</strong></td>
      <td>Tratamento de reservas em manutenção</td>
      <td>"As reservas já existentes nesse período devem ser tratadas e os utilizadores afetados notificados." Que ação concreta é aplicada às reservas afetadas?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-18</strong></td>
      <td>Mecanismo de notificações</td>
      <td>Tratando-se de um sistema de <em>backend</em>, como são geridas e enviadas as notificações aos utilizadores?</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>AMB-19</strong></td>
      <td>Cálculo da taxa de ocupação</td>
      <td>Qual é a fórmula exata utilizada para calcular a taxa de ocupação de cada espaço?</td>
      <td></td>
    </tr>
  </tbody>
</table>
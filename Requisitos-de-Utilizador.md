<h2>👤 Requisitos de Utilizador</h2>
<p>
  Este documento especifica os <strong>Requisitos de Utilizador (RU)</strong> do sistema <strong>reservas@UÉvora</strong>, refletindo as funcionalidades e restrições esperadas por cada perfil da comunidade académica, já alinhadas com as decisões de projeto adotadas (<code>AMB-XX</code>).
</p>

<h3>1. Utilizador (Geral: Alunos, Docentes, Funcionários e Gestores)</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU01</strong></td>
      <td><strong>REGISTO E AUTENTICAÇÃO</strong> - O utilizador (aluno, docente ou funcionário) deve poder registar-se com o seu email institucional e respetivo perfil, e autenticar-se através de email e palavra-passe para aceder às funcionalidades permitidas.</td>
      <td align="center"><code>AMB-11</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RU02</strong></td>
      <td><strong>PESQUISA DE ESPAÇOS COM FILTRO</strong> - O utilizador deve poder pesquisar espaços ativos e disponíveis num determinado dia e intervalo horário, aplicando filtros por edifício, tipo de espaço, lotação mínima e equipamento fixo existente.</td>
      <td align="center"><code>AMB-01</code></td>
    </tr>
    <tr>
      <td><strong>RU03</strong></td>
      <td><strong>PESQUISA DE EQUIPAMENTOS</strong> - O utilizador deve poder pesquisar a disponibilidade de equipamentos requisitáveis num determinado dia e intervalo horário, de forma análoga à pesquisa de espaços.</td>
      <td align="center"><code>AMB-04</code></td>
    </tr>
    <tr>
      <td><strong>RU04</strong></td>
      <td><strong>RESERVAS PONTUAIS</strong> - O utilizador deve poder submeter pedidos de reserva pontuais para um espaço, indicando data, hora de início e de fim, finalidade e número previsto de participantes (que não pode exceder a lotação máxima do espaço), podendo submeter pedidos mesmo existindo outros pedidos pendentes para o mesmo horário.</td>
      <td align="center"><code>AMB-06</code>, <code>AMB-09</code></td>
    </tr>
    <tr>
      <td><strong>RU05</strong></td>
      <td><strong>RESERVAS RECORRENTES</strong> - O utilizador deve poder submeter pedidos de reserva recorrentes semanais até uma data limite, sendo criada uma reserva individual para cada ocorrência livre e rejeitadas apenas as ocorrências em conflito, prevalecendo os exames no final do semestre.</td>
      <td align="center"><code>AMB-05</code></td>
    </tr>
    <tr>
      <td><strong>RU06</strong></td>
      <td><strong>REQUISIÇÃO DE EQUIPAMENTOS</strong> - O utilizador deve poder requisitar equipamentos de forma isolada (sujeito a aprovação do gestor do departamento) ou associados à reserva de um espaço (acompanhando o estado da reserva associada).</td>
      <td align="center"><code>AMB-08</code></td>
    </tr>
    <tr>
      <td><strong>RU07</strong></td>
      <td><strong>CANCELAMENTO DE RESERVAS</strong> - O utilizador deve poder cancelar as suas reservas ou requisições até 24 horas antes da hora de início prevista.</td>
      <td align="center"><code>AMB-13</code></td>
    </tr>
    <tr>
      <td><strong>RU08</strong></td>
      <td><strong>CONFIRMAÇÃO DE UTILIZAÇÃO</strong> - O utilizador deve poder confirmar a utilização do espaço (<em>check-in</em>) desde 45 minutos antes até à hora de início da reserva, evitando a libertação automática e o registo de não comparência (sendo que duas não comparências consecutivas não justificadas bloqueiam novas reservas durante 30 dias, duplicando esse prazo em reincidências).</td>
      <td align="center"><code>AMB-14</code>, <code>AMB-15</code></td>
    </tr>
    <tr>
      <td><strong>RU09</strong></td>
      <td><strong>CONSULTA DE RESERVAS</strong> - O utilizador deve poder consultar, a qualquer momento, a lista das suas reservas e requisições, o respetivo estado atual e o histórico.</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RU10</strong></td>
      <td><strong>NOTIFICAÇÕES DE ALTERAÇÕES</strong> - O utilizador deve poder consultar notificações internas no sistema e recebê-las por email sempre que ocorra uma alteração relevante nas suas reservas (aprovação, rejeição com motivo, cancelamento por indisponibilidade com pedido de nova reserva, ou cancelamento por prioridade de atividade letiva).</td>
      <td align="center"><code>AMB-10</code>, <code>AMB-17</code>, <code>AMB-18</code></td>
    </tr>
  </tbody>
</table>

<h3>2. Aluno</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU11</strong></td>
      <td><strong>RESERVAS DE ALUNOS</strong> - O aluno deve poder efetuar pedidos de reserva apenas para os espaços autorizados a estudantes e dentro do limite máximo de horas semanais definido, ficando todas as suas reservas sujeitas a aprovação do gestor.</td>
      <td align="center"><code>AMB-07</code></td>
    </tr>
    <tr>
      <td><strong>RU12</strong></td>
      <td><strong>EQUIPAMENTOS ASSOCIADOS</strong> - O aluno deve poder requisitar equipamentos apenas quando associados a uma reserva de espaço, não podendo efetuar requisições isoladas.</td>
      <td align="center"><code>AMB-07</code></td>
    </tr>
  </tbody>
</table>

<h3>3. Docente e Funcionário</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU13</strong></td>
      <td><strong>APROVAÇÃO AUTOMÁTICA</strong> - O docente ou funcionário deve obter aprovação automática ao reservar salas de reuniões disponíveis, bem como aprovação automática para o equipamento associado a essa reserva caso existam unidades disponíveis.</td>
      <td align="center"><code>AMB-08</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RU14</strong></td>
      <td><strong>PRIORIDADE LETIVA</strong> - O docente deve poder submeter pedidos de reserva classificados como atividade letiva, os quais, após aprovação do gestor, têm prioridade e cancelam automaticamente eventuais reservas não letivas sobrepostas.</td>
      <td align="center"><code>AMB-10</code></td>
    </tr>
  </tbody>
</table>

<h3>4. Gestor (Departamento ou Serviço)</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU15</strong></td>
      <td><strong>RESERVAS DO GESTOR</strong> - O gestor deve poder efetuar reservas em nome próprio com as mesmas permissões de docente/funcionário, obtendo aprovação automática em salas de reuniões e nos restantes espaços pertencentes ao seu próprio departamento (e aguardando aprovação do gestor responsável nos restantes departamentos).</td>
      <td align="center"><code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RU16</strong></td>
      <td><strong>GESTÃO DE ESPAÇOS</strong> - O gestor deve poder criar, editar e desativar logicamente (passando ao estado <em>Inativo</em>, preservando o histórico) os espaços do seu departamento ou serviço, especificando edifício, tipo, lotação máxima, equipamento fixo e horário, desde que quaisquer reservas futuras pendentes ou aprovadas sejam previamente tratadas.</td>
      <td align="center"><code>AMB-01</code></td>
    </tr>
    <tr>
      <td><strong>RU17</strong></td>
      <td><strong>GESTÃO DE EQUIPAMENTOS</strong> - O gestor deve poder criar, editar, desativar logicamente (quando sem requisições futuras) e gerir o inventário de tipos de equipamento requisitável pertencentes ao seu departamento ou serviço, retirando do stock disponível as unidades danificadas até que sejam reparadas.</td>
      <td align="center"><code>AMB-02</code>, <code>AMB-03</code></td>
    </tr>
    <tr>
      <td><strong>RU18</strong></td>
      <td><strong>APROVAÇÃO DE PEDIDOS</strong> - O gestor deve poder aprovar ou rejeitar pedidos pendentes de espaços e equipamentos do seu departamento (indicando obrigatoriamente o motivo em caso de rejeição), fazendo com que a aprovação de um pedido rejeite automaticamente os restantes pedidos pendentes sobrepostos.</td>
      <td align="center"><code>AMB-08</code>, <code>AMB-09</code>, <code>AMB-10</code></td>
    </tr>
    <tr>
      <td><strong>RU19</strong></td>
      <td><strong>LEVANTAMENTO E DEVOLUÇÃO</strong> - O gestor deve poder registar o levantamento e a devolução de equipamentos pertencentes ao seu departamento, registando o estado e eventuais danos na devolução; devoluções fora do prazo impedem o utilizador de fazer novas requisições de equipamento durante 30 dias (sem afetar a reserva de espaços).</td>
      <td align="center"><code>AMB-02</code>, <code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RU20</strong></td>
      <td><strong>GESTÃO DE INDISPONIBILIDADE</strong> - O gestor deve poder marcar espaços ou equipamentos do seu departamento como indisponíveis durante um período (manutenção ou obras), passando as reservas ou requisições afetadas ao estado <em>Cancelada</em> com o motivo "indisponibilidade" e notificando os utilizadores afetados.</td>
      <td align="center"><code>AMB-17</code>, <code>AMB-18</code></td>
    </tr>
    <tr>
      <td><strong>RU21</strong></td>
      <td><strong>CONSULTA E OCUPAÇÃO</strong> - O gestor deve poder listar todas as reservas associadas aos espaços sob a sua responsabilidade, consultar o histórico completo e visualizar a taxa de ocupação por dia útil (relação entre horas aprovadas/confirmadas e horas disponíveis entre as 08:00 e as 20:00, deduzidos períodos de indisponibilidade).</td>
      <td align="center"><code>AMB-19</code></td>
    </tr>
  </tbody>
</table>

<h3>5. Administrador do Sistema</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU22</strong></td>
      <td><strong>GESTÃO DE DEPARTAMENTOS</strong> - O administrador deve poder criar e gerir os departamentos e serviços da Universidade de Évora no sistema.</td>
      <td align="center"><code>AMB-11</code></td>
    </tr>
    <tr>
      <td><strong>RU23</strong></td>
      <td><strong>GESTÃO DE GESTORES</strong> - O administrador deve poder registar contas de gestores e associá-los aos respetivos departamentos ou serviços pelos quais ficam responsáveis.</td>
      <td align="center"><code>AMB-11</code></td>
    </tr>
  </tbody>
</table>



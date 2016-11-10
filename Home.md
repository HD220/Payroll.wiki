Bem-Vindo ao Wiki do sistema Payroll!

<object data="https://raw.githubusercontent.com/HD220/Folha-Pagamento/942fd76c743eac71bcd234847d51147dd06cd890/Payroll.pdf" type="application/pdf">
  Mockup: <a href="https://github.com/HD220/Folha-Pagamento/blob/master/Payroll.pdf">Aqui</a>
</object>

**Deve conter:**

Usuários do sistema
   - Nome
   - Login
   - Senha
   - Nível de acesso(A/F)

Empresa
   - Nome
   - Nome curto
  
Parâmetro
   - Nome
   - Descrição

Valor parâmetro
   - Empresa
   - Valor

Cargo de funcionários.
   - Empresa
   - Nome do cargo
   - Descrição
   - Salario adicional

Turnos
   - Nome
   - Hora um
   - Hora dois
   - Hora tres
   - Hora quatro
   - Pico (S/N)

Funcionários
   - Empresa
   - Nome
   - Cargo
   - Turno
   - Nº Dependentes
   - Data contrato
   - Data nascimento
   - Data treinamento
   - Data demissão
   - Data venc carteira saúde
   - Dados de contato(Telefones, E-mails, Skype)
   - Dias preferencia de folga(Dom, Seg, Ter, Qua, Qui, Sex, Sab)(S/N; S/N; S/N; S/N; S/N; S/N; S/N)
   - Folguista (S/N)
   - Adicional( Dado em valor, Somado ao salario base do cargo)
   - Endereço

Contatos
   - Descrição
   - Tipo(Telefone, E-mail, Skype, Face, etc)
   - Valor

Endereços
   - CEP
   - Logradouro
   - Complemento
   - Numero
   - Bairro
   - Cidade
   - Estado

Produtos
   - Nome
   - Valor custo

Lançamento(consumo, vale, quebra de produto).
   - Qual funcionário
   - Receita/Despesa
   - Desconta(S/N)
   - Índice( Ou quantidade)
   - Descrição( Pode receber o nome do produto)
   - Valor
   - Data

Escala de folgas
   - Funcionário folgante
   - Funcionário cobridor da folga
   - Data
   - Hora um
   - Hora dois
   - Hora três
   - Hora quatro

Sistema deve gerar a folha de pagamento do funcionário.
  - Inserir as horas extras / Horas faltas
  - Gerar o salario liquido especificando os créditos e dos débitos


Sistema deve permitir o cadastro escala de folgas.


No dashboard(Pagina inicial), exibir informações generalizadas.
   - Pagamentos por mês
   - Consumos do mês
   - Horas extras e valor
   - Valor calculado do total para pagamento
   - Funcionários que devem pegar ferias
   - Aniversariantes do mês
   - Carteira de saúde que vencem no mês

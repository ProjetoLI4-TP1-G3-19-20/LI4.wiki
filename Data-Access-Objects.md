# Introdução

Esta secção é dedicada à explicação do funcionamento dos _Data Access Objects_. 

No projeto em questão, os _Data Access Objects_, ou DAO's, serão utilizados para aceder à Base de Dados em SQL cuja _schema_ encontramos [aqui](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/blob/master/BD/trabalholi4.mwb). Para aceder às respetivas tabelas na BD, utilizam-se os seguintes objetos:

* [VisitanteDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/VisitanteDAO.cs)
* [VisitasDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/VisitasDAO.cs)
* [PedidoVisitaDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/PedidoVisitaDAO.cs)
* [InstituicaoDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/InstituicaoDAO.cs)
* [DepartamentoDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/DepartamentoDAO.cs)
* [ColaboradorDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/ColaboradorDAO.cs)
* [AdministradorDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/AdministradorDAO.cs)
* [PessoaDeInteresseDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/PessoaDeInteresseDAO.cs)

# API
Cada um dos objetos listados implementa um conjunto de funcionalidades semelhante, as quais passamos a esclarecer.

Todos os construtores de classe são parametrizados e o único parâmetro que recebem trata-se de uma _string_ que representa a conexão à base de dados em questão. Para além disto, escusado será dizer, mas todos os métodos aqui descritos são públicos.

## VisitanteDAO
* **_void put(Visitante v)_**: Guardar o objeto v na Base de Dados;
* **_boolean emailExiste(string emailEntrada)_**: Verificar a existência do emailEntrada na Base de Dados, na tabela _Visitante_;
* **_void Update(Visitante visit)_**: _update_ da tabela de _visit_;
* **_Visitante Get(string email)_**: Devolve um objeto _Visitante_ cuja entrada _email_ na tabela é a mesma que a passada como input;
* **_Visitante Get(int id)_**: Devolve um objeto _Visitante_ cuja entrada _id_ na tabela é a mesma que a passada como input;
* **_ICollection\<Visitante\> getAll()_**: Devolve uma coleção com todos os objetos _Visitante_ guardados na BD.
* **_string getNome(int id)_**: Dado um ID, devolve o nome do Visitante com esse ID.

## VisitasDAO

De notar que este DAO vai aceder não só à sua tabela, como também às entradas da tabela _pessoadeinteresse_has_vagas_

* **_void Put(Visita visit)_**: Guardar o objeto visita na BD;
* **_Visita Get(int id_visit, int id_inst, DateTime data_inicio)_**: Devolve o objeto _Visita_ cujo ID é o _id_visit_, cuja instituição tem o ID _id_inst_ e que começa ou começou em _data_inicio_;
* **_void finishVisita(string user, DateTime begin, string aval)_**: Marcar a visita do utilizador _user_ que começou em _begin_ como terminada, com a avaliação _aval_;
* **_void initVisita(string user, DateTime begin)_**: Marcar a visita do utilizador _user_ na data _begin_ como terminada;
* **_public void Update(Visita visit, int id_inst,int iduser)_**: _update_ da tabela da visita _visit_, do utilizador _iduser_, na instituição com ID _id_inst_;
* **_List\<Visita\> GetAllByUser(int id_user)_**: Obter uma lista com todas as visitas de um Utilizador dado o seu ID;
* **_List\<Vaga\> getVagas(string nome)_**: Obter as vagas da PessoaDeInteresse com o nome _nome_;
* **_void deleteVaga(string nome, DateTime inicio)_**: Apagar a vaga da data _inicio_ da PessoaDeInteresse com o nome _nome_;
* **_void putVaga(DateTime inicio, DateTime fim, string nome)_**: Adicionar uma vaga com início em _inicio_ e fim em _fim_ à PessoaDeInteresse de nome _nome_;
* **_List\<Visita\> getFutureVisits(String visitado)_**: Obter uma lista com as visitas futuras da PessoaDeInteresse com o nome _visitado_.

## PedidoVisitaDAO

* **_void Put(PedidoVisita visit)_**: Guarda o objeto _visit_ na BD;
* **_PedidoVisita Get(int idVisit)_**: Devolve o um objeto _PedidoVisita_ com o ID _idVisit_;
* **_void deletePedido(int id)_**: Apaga o pedido com o ID _id_ da BD;
* **_List\<PedidoVisita\> getAllPedidos(String nome)_** Obtém todos os pedidos de visita com o campo _visitado_ igual a _nome_;

## InstituicaoDAO

* **_bool Put(Instituicao inst)_**: Guarda o objeto _inst_ na BD, devolvendo _true_ se a inserção tiver sido feita com sucesso e _false_ caso contrário;
* **_Instituicao Get(int id_inst)_**: Devolve um objeto _Instituicao_ com o ID _id_inst_;
* **_void Update(Instituicao inst)_**: _update_ do objeto _inst_ na BD;
* **_ICollection\<Instituicao\> GetAll()_**: Obtém todas os objetos _Instituicao_ guardados na BD, devolvendo-os numa coleção;
* **_List<String> getAllNames()_**: Devolve uma lista de _strings_ com todos os nomes das Instituições guardadas na BD;
* **_int getIdByName(string nome)_**: Devolve o ID da Instituição com o nome _nome_;
* **_string getNamebyId(int id)_**: Devolve o nome da Instituição com o ID _id_;

## DepartamentoDAO

* **_bool Put(Departamento dep, int id_inst)_**: Guarda o objeto _dep_na BD, associado à Instituição de ID _inst_, devolvendo _true_ se a inserção tiver sido bem sucedida e _false_ caso contrário;
* **_Departamento Get(int id)_**: Devolve um objeto Departamento com o ID _id_;
* **_void Update(Departamento dep, int id_inst)_**: _update_ do objeto _dep_ guardado na BD, associado à Instituição de ID _id_inst_;
* **_ICollection\<Departamento\> GetAll()_**: Devolve uma coleção com todos os objetos Departamento na BD;
* **_string getNameById(int id_inst, int id_dep)_**: Devolve o nome do Departamento com o ID _id_dep_ e que está associado à Instituição com ID _id_inst_;
* **_int getIdByName(string name, int id_inst)_**: Devolve o ID do Departamento com o nome _name_ e que está associado à Instituição com ID _id_inst_;
* **_List\<string\> DepByInst(string inst)_**: Devolve uma coleção com todos os nomes dos departamentos da Instituição de nome _inst_;
* **_List\<String\> getPessoasByDepartamento(string inst, string dep)_**: Devolve uma lista com os nomes das PessoasDeInteresse associadas ao Departamento de nome _dep_ da Instituição de nome _inst_;
* **_bool existeNome(string nome, int inst)_**: Averigua a existência de um Departamento de nome _nome_ na Instituição com o ID _inst_;

## ColaboradorDAO

* **_void Put(Colaborador col, int id_inst, int admin)_**: Adiciona um objeto Colaborador _col_ à BD, associado à Instituição de ID _id_inst_, e ao Administrador de ID _admin_;
* **_Boolean emailExiste(string emailEntrada)_**: Verificar a existência de um Colaborador de email _emailEntrada_;
* **_Colaborador Get(int id_inst, int id_col)_**: Devolve um objeto Colaborador com ID _id_col_, associado à Instituição _id_inst_;
* **_void Update(Colaborador col, int id_inst, int admin)_**: _update_ do Colaborador _col_ na BD, associado à Instituição de ID _id_inst_ e ao Administrador de ID _admin_;
* **_ICollection\<Colaborador\> GetAll(int id_inst, int id_col, int admin)_**: Devolve uma coleção com todos os Colaboradores associados à instituição de ID _id_inst_ e ao Administrador _admin_.

## AdministradorDAO

* **_bool Put(Administrador ad, int id_inst, int admin)_**: Adiciona à BD um objeto Administrador, com ID _admin_ e associado à Instituição com ID _id_inst_;
* **_Boolean emailExiste(string emailEntrada)_**: Verifica se existe um Administrador com o email _emailEntrada_;
* **_Administrador Get(int id_col)_**: Devolve um objeto Administrador com ID _id_col_;
* **_Administrador Get(string email)_**: Devolve um objeto Administrador com email _email_;
* **_void Update(Administrador ad, int id_inst, int admin)_**: _Update_ do objeto Administrador _ad_ guardado na BD com ID _admin_ e associado à Instituição _id_inst_;
* **_ICollection\<Administrador\> GetAll(int id_inst, int id_col, int admin)_**: Devolve uma coleção de objetos Administrador que estão associados a trabalhadores.

## PessoaDeInteresseDAO

* **_bool Put(PessoaDeInteresse pdi)_**: Guardar o objeto _pdi_, do tipo PessoaDeInteresse, na BD;
* **_PessoaDeInteresse GetByEmail(string email)_**: _Getter_ de um objeto PessoaDeInteresse com base no seu email;
* **_Boolean emailExiste(string emailEntrada)_**: Verificar se existe uma Pessoa de Interesse na BD cujo email seja _emailEntrada_.


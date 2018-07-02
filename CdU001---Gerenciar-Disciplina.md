# CdU001 - Gerenciar Disciplina


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
28/04/2018|1.0|CdU001 |Karen
08/06/2018|1.0|Correções caso de uso Gerenciar Disciplina|Karen

<img src="http://yuml.me/ifdog/diagram/usecase/[Professor]-(Gerenciar Disciplina)"/>

**Resumo**: Gerenciar Disciplina, Cadastrar, Editar, Excluir.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Professor  

## Fluxo Principal de Eventos:
P1. O professor solicita visualizar lista de disciplinas.  
P2. O sistema apresenta lista com as disciplinas cadastradas. ([IV002](http://karenramires.herokuapp.com/discipline/list) )   
P3. O professor solicita cadastrar nova disciplina.  
P4. O sistema apresenta formulário para inserção de disciplina. ([IV003](http://karenramires.herokuapp.com/discipline/new) )   
P5. O professor preenche os campos do formulário.   
P6. O professor seleciona salvar.   
P7. O sistema salva atividades.   
P8. O sistema retorna para lista de disciplinas cadastradas. ([IV002](http://karenramires.herokuapp.com/discipline/list) )   


## Fluxos Alternativos:  

<a name="Editar"/>    

### A1 Editar Disciplina  
A1.1.  O professor solicita visualizar lista de disciplinas.  ([IV002](http://karenramires.herokuapp.com/discipline/list) )   
A1.2. O professor solicita editar disciplina.    
A1.3. o sistema apresenta o formulário já preenchido com a disciplina para correção.  ([IV004](http://karenramires.herokuapp.com/discipline/edit/201) )
A1.5. O professor faz a correção dos atributos no formulário.    
A1.6. O professor solicita salvar.    
A1.7. O sistema salva a disciplina.    
A1.8. O sistema retorna para lista de disciplina cadastradas. ([IV002](http://karenramires.herokuapp.com/discipline/list) )   


<a name="Excluir"/>    

### A2 Excluir Disciplina  
A2.1. o professor visualiza lista de disciplinas cadastradas. ([IV002](http://karenramires.herokuapp.com/discipline/list) )   
A2.2. o professor clica no botão para excluir disciplina.    
A2.3. O sistema retorna para lista de disciplinas cadastradas sem constar a disciplina que foi excluída. ([IV002](http://karenramires.herokuapp.com/discipline/list) )   


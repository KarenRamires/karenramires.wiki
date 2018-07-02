# CdU004 - Gerenciar Plano de Aula


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
03/05/2018|1.0|descrição caso de uso Gerenciar Plano de Aula|Karen
08/06/2018|1.0|Correções caso de uso Gerenciar Plano de Aula|Karen

<img src="http://yuml.me/ifdog/diagram/usecase/[Professor-(Gerenciar Plano de Aula)"/>

**Resumo**: Gerenciar Plano de Aula, Cadastrar, Editar, Excluir.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Professor  

## Fluxo Principal de Eventos:
P1. O Professor solicita visualizar lista de Planos de Aula.  
P2. O sistema apresenta lista com os Planos de Aula cadastrados. ([IV011](http://karenramires.herokuapp.com/classPlan/list) )   
P3. O Professor solicita adicionar novo Plano de Aula.  
P4. O sistema apresenta formulário para inserção de Plano de Aula. ([IV012](http://karenramires.herokuapp.com/classPlan/new) )   
P5. O professor preenche os atributos solicitados.   
P6. O professor seleciona salvar.   
P7. O sistema salva Plano de Aula.   
P4. O sistema retorna para lista de Planos de Aula cadastrados. ([IV011](http://karenramires.herokuapp.com/classPlan/list) )   


## Fluxos Alternativos:  

<a name="Editar"/>    

### A1 Editar Plano de Aula  
A1.1. O professor solicita visualizar lista de Planos de Aula.  
A1.2. O sistema apresenta lista com os Planos de Aula cadastrados. ([IV011](http://karenramires.herokuapp.com/classPlan/list) )   
A1.3. O professor solicita editar um dia do Plano de Aula.  
A1.4. O sistema apresenta o formulário já preenchido com o Plano de Aula para correção. ([IV011](http://karenramires.herokuapp.com/classPlan//edit/701) )   
A1.5. O professor faz a correção dos atributos.    
A1.6. O professor solicita salvar.    
A1.7. O sistema salva o Plano de Aula.    
A1.8. O sistema retorna para lista de  Plano de Aula. ([IV011](http://karenramires.herokuapp.com/classPlan/list) )   
  


<a name="Excluir"/>    

### A2 Excluir Plano de Aula  
A2.1. O professor solicita visualizar lista de Planos de Aula cadastrados.   
A2.2. O sistema apresenta a lista de Planos de Aula cadastrados. ([IV011](http://karenramires.herokuapp.com/classPlan/list) )  
A2.3. O professor clica no botão para excluir Plano de Aula.  
A2.3. O sistema retorna para lista de Planos de Aula cadastrados sem constar o que foi excluído. ([IV011](http://karenramires.herokuapp.com/classPlan/list) )  

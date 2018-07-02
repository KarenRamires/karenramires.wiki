# CdU002 - Gerenciar Rotina 


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
3/05/2018|1.0|CdU002 |Karen
08/06/2018|1.0|Correções caso de uso Gerenciar Rotina|Karen

<img src="http://yuml.me/ifdog/diagram/usecase/[Professor]-(Gerenciar Rotina), (Gerenciar Rotina)>(Cadastrar Rotina), (Gerenciar Rotina)>(Editar Rotina), (Gerenciar Rotina)>(Excluir Rotina)"/>

**Resumo**: Gerenciar Rotina, Cadastrar, Editar, Excluir.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Professor  

## Fluxo Principal de Eventos:
P1. O Professor solicita visualizar lista de rotinas. 
P2. O sistema apresenta lista com as rotinas cadastradas. ([IV014](http://karenramires.herokuapp.com/routine/list) )      
P3. O Professor solicita cadastrar nova rotina.    
P4. O sistema apresenta formulário para inserção de rotina. ([IV015](http://karenramires.herokuapp.com/routine/new) )    
P5. O Professor faz a correção dos atributos.    
P6. O Professor solicita salvar.    
P7. O sistema salva a rotina.       
P8. O sistema apresenta a lista de rotinas cadastradas. ([IV014](http://karenramires.herokuapp.com/routine/list) )      


## Fluxos Alternativos:  

<a name="Editar"/>    

### A1 Editar Rotina  
A1.1. O professor visualiza lista de rotinas cadastradas.    
A1.1. O sistema apresenta a lista de rotinas cadastradas. ([IV014](http://karenramires.herokuapp.com/routine/list) )      
A1.2. O professor clica no link para editar.    
A1.3. O sistema apresenta o formulário já preenchido com a rotina para correção.  ([IV016](http://karenramires.herokuapp.com/routine/edit/401) )
A1.4. O professor faz a correção dos atributos.    
A1.5. O professor solicita salvar.    
A1.6. O sistema salvar rotina.    
A1.7. O sistema apresenta o formulário já preenchido com a rotina para correção. ([IV014](http://karenramires.herokuapp.com/routine/list) )      
    


<a name="Excluir"/>    

### A2 Excluir Rotina  
A2.1. O professor visualiza lista de rotinas cadastradas. ([IV014](http://karenramires.herokuapp.com/routine/list) )      
A2.2. O professor clica no botão para excluir rotina.    
A1.4. O sistema exclui a rotina.    
A2.3. O sistema retorna para lista de rotinas cadastradas sem constar a rotina que foi excluída. ([IV014](http://karenramires.herokuapp.com/routine/list) )      
        


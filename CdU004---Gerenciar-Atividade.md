# CdU004 - Gerenciar Atividade


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
27/04/2018|1.0|descrição caso de uso Gerenciar Atividade|Karen
08/06/2018|1.0|Correções caso de uso Gerenciar Atividade|Karen

<img src="http://yuml.me/ifdog/diagram/usecase/[Professor-(Gerenciar Atividade)"/>

**Resumo**: Gerenciar Atividade, Cadastrar, Editar, Excluir.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Professor  

## Fluxo Principal de Eventos:
P1. O professor solicita visualizar lista de atividades.  
P2. O sistema apresenta lista com as atividades cadastradas. ([IV008](http://karenramires.herokuapp.com/activity/list) )   
P3. O professor solicita cadastrar nova atividade.  
P4. O sistema apresenta formulário para inserção de atividade. ([IV009](http://karenramires.herokuapp.com/activity/new), [RNG014](./regras-mensagens#rng014), [MSG001](./regras_mensagens#msg001) )   
P5. O professor preenche os campos do formulário. ([IV009](http://karenramires.herokuapp.com/activity/new), [RNG014](./regras-mensagens#rng014), [MSG001](./regras_mensagens#msg001) )      
P6. O professor seleciona salvar.   
P7. O sistema salva atividades.   
P8. O sistema retorna para lista de atividades cadastradas. ([IV008](http://karenramires.herokuapp.com/activity/list) )   
   


## Fluxos Alternativos:  

<a name="Editar"/>    

### A1 Editar Atividade  
A1.1. O professor solicita visualizar lista de atividades cadastradas.    
A1.2. O sistema apresenta a lista de atividades cadastradas. ([IV008](http://karenramires.herokuapp.com/activity/list) )       
A1.3. O professor clica no botão para editar atividade.    
A1.4. O sistema apresenta o formulário já preenchido com a disciplina para correção.  ([IV010](http://karenramires.herokuapp.com/activity/edit/501) )  
A1.5. O professor faz a correção dos atributos no formulário.    
A1.6. O professor solicita salvar.    
A1.7. O sistema salva a atividade.    
A1.8. O sistema retorna para lista de atividades cadastradas.  ([IV008](http://karenramires.herokuapp.com/activity/list) )       


<a name="Excluir"/>    

### A2 Excluir Atividade  
A2.1. O professor solicita visualizar lista de atividades cadastradas.   
A2.2. O sistema apresenta a lista de atividades cadastradas. ([IV008](http://karenramires.herokuapp.com/activity/list) )       
A2.3. O professor clica no botão para excluir atividade.  
A2.4. O sistema retorna para lista de atividades cadastradas sem constar a atividade que foi excluída. ([IV008](http://karenramires.herokuapp.com/activity/list) )       



## Fluxos de Exceção:  

<a name="e1"/>

### E1. Título do fluxo.  
E1.1. Passo do fluxo.  
E1.2. Passo do fluxo.  
E1.3. Passo do fluxo.  
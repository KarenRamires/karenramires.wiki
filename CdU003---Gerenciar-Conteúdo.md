# CdU003 - Gerenciar Conteúdo


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
3/05/2018|1.0|CdU001 |Karen
08/06/2018|1.0|Correções caso de uso Gerenciar Conteúdo|Karen

<img src="http://yuml.me/ifdog/diagram/usecase/[Professor]-(Gerenciar Conteúdo)"/>

**Resumo**: Gerenciar Conteúdo, Cadastrar, Editar, Excluir.     
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Professor  

## Fluxo Principal de Eventos:
P1. O professor solicita visualizar lista de conteúdos.  
P2. O sistema apresenta lista com os conteúdos cadastradas. ([IV005](http://karenramires.herokuapp.com/content/list) )   
P3. O professor solicita adicionar novo conteúdo.  
P4. O sistema apresenta formulário para inserção de conteúdo. ([IV006](http://karenramires.herokuapp.com/content/new) )   
P5. O professor preenche os campos do formulário.   
P6. O professor seleciona salvar.   
P7. O sistema salva o conteúdo.   
P8. O sistema retorna para lista de conteúdos cadastrados. ([IV005](http://karenramires.herokuapp.com/content/list) )   


## Fluxos Alternativos:  

<a name="Editar"/>    

### A1 Editar Conteúdo  
A1.1. O professor solicita visualizar lista de conteúdos.  
A1.2. O sistema apresenta a lista de conteúdos cadastrados. ([IV005](http://karenramires.herokuapp.com/content/list) )   
A1.3. O professor clica no link para editar conteúdo.   
A1.4. O sistema apresenta o formulário já preenchido com o conteúdo para correção. ([IV007](http://karenramires.herokuapp.com/content/edit/301) )   
A1.5. O professor faz a correção dos atributos no formulário.    
A1.6. O professor solicita salvar.    
A1.7. O sistema salva a atividade.    
A1.8. O sistema retorna para lista de conteúdos cadastrados. ([IV005](http://karenramires.herokuapp.com/content/list) )   
   



<a name="Excluir"/>    

### A2 Excluir Conteúdo  
A2.1. O professor solicita visualizar lista de conteúdos.    
A2.2. O sistema apresenta a lista de conteúdos cadastrados. ([IV005](http://karenramires.herokuapp.com/content/list) )   
A2.2. O professor clica no botão para excluir conteúdo.    
A2.2. O sistema exclui conteúdo.    
A2.3. O sistema retorna para lista de conteúdos cadastrados sem constar o conteúdo que foi excluído. ([IV005](http://karenramires.herokuapp.com/content/list) )   


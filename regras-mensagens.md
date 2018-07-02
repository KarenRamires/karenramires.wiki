# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
09/05/2018|1.0|Regras de Negócio e Mensagens do Sistema|Karen

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  


### RNG001 - Listar Disciplinas [CdU001](./CdU001---Gerenciar-Disciplina)  
Ao apresentar a lista de Conteúdos cadastrados o sistema deverá apresentar o nome da disciplina e descrição, e botões para editar, excluir e adicionar nova disciplina.   
### RNG002 - Cadastrar Disciplinas [CdU001](./CdU001---Gerenciar-Disciplina)  
Ao cadastrar uma disciplina o sistema deverá apresentar para preenchimento os campos nome e descrição.  
### RNG003 - Editar Disciplinas [CdU001](./CdU001---Gerenciar-Disciplina)  
Após o usuário editar uma disciplina o sistema deverá apresentar a lista de disciplinas cadastradas, com a alterações efetuadas.  
### RNG004 - Excluir Disciplinas [CdU001](./CdU001---Gerenciar-Disciplina)  
Ao excluir uma disciplina o sistema deverá apresentar novamente a lista de disciplinas cadastradas, sem constar a disciplina excluída.  
### RNG005 - Listar Rotinas [CdU002](./CdU002---Gerenciar-Rotina)
O sistema deverá apresentar a lista de Rotinas cadastradas.   
### RNG006 - Cadastrar Rotinas [CdU002](./CdU002---Gerenciar-Rotina)  
Ao cadastrar uma rotina o sistema deverá apresentar para preenchimento os campos nome e descrição.   
### RNG007 - Editar Rotinas [CdU002](./CdU002---Gerenciar-Rotina)  
Após o usuário editar uma rotina o sistema deverá apresentar a lista de rotinas cadastradas, com a alterações efetuadas.   
### RNG008 - Excluir Rotinas [CdU002](./CdU002---Gerenciar-Rotina)  
Ao excluir uma rotina o sistema deverá apresentar a lista de rotinas cadastradas, sem constar a rotina excluída.    
### RNG009 - Listar Conteúdos - D3 [CdU003](./CdU003---Gerenciar-Conteúdo)
Ao apresentar a lista de Conteúdos cadastrados o sistema deverá apresentar o nome do Conteúdo, Objetivos e Disciplina e botões para editar, excluir e adicionar novo conteúdo.   
### RNG010 - Cadastrar Conteúdos - D3 [CdU003](./CdU003---Gerenciar-Conteúdo)  
Ao cadastrar um conteúdo o sistema deverá apresentar formulário com campos para ser preenchido os campos nome objetivo e a disciplina.     
### RNG011 - Editar Conteúdos - D3 [CdU003](./CdU003---Gerenciar-Conteúdo)  
Após o usuário editar um conteúdo o sistema deverá apresentar a lista de conteúdos cadastrados, com a alterações efetuadas.     
### RNG012 - Excluir Conteúdos - D3 [CdU003](./CdU003---Gerenciar-Conteúdo)  
Ao excluir um conteúdo o sistema deverá apresentar a lista de conteúdos cadastradas, sem constar o conteúdo excluída.    
### RNG013 - Listar Atividades - D2 [CdU004](./CdU004---Gerenciar-Atividade)
O sistema deverá apresentar a lista de Atividades cadastradas. 
### RNG014 - Cadastrar Atividades - D2 [CdU004](./CdU004---Gerenciar-Atividade)  
Ao cadastrar uma atividades o sistema deverá apresentar para preenchimento os campos nome e descrição. 
### RNG015 - Editar Atividades - D2 [CdU004](./CdU004---Gerenciar-Atividade)  
Após o usuário editar uma atividade o sistema deverá apresentar a lista de atividades cadastradas, com a alterações efetuadas. 
### RNG016 - Excluir Atividades - D2 [CdU004](./CdU004---Gerenciar-Atividade)  
Ao excluir uma atividade o sistema deverá apresentar a lista de atividades cadastradas, sem constar a atividade excluída.
### RNG017 - Listar Aulas [CdU005](./CdU005---Gerenciar-Plano-de-Aula)
O sistema deverá apresentar a lista de aulas cadastradas. 
### RNG018 - Cadastrar Aulas [CdU005](./CdU005---Gerenciar-Plano-de-Aula)  
Ao cadastrar uma aulas o sistema deverá apresentar para preenchimento os campos nome e descrição. 
### RNG019 - Editar Aulas [CdU005](./CdU005---Gerenciar-Plano-de-Aula)  
Após o usuário editar uma aula o sistema deverá apresentar a lista de aulas cadastradas, com a alterações efetuadas. 
### RNG020 - Excluir Aulas [CdU005](./CdU005---Gerenciar-Plano-de-Aula)  
Ao excluir uma aula o sistema deverá apresentar a lista de aulas cadastradas, sem constar a aula excluída.
### RNG021 - Vincular Disciplina - D3 [CdU003](./CdU003---Gerenciar-Conteúdo)
Ao se cadastrar um Conteúdo o sistema deverá apresentar uma lista de disciplinas para ser vinculada.   
### RNG022 - Vincular Conteúdo - D2 [CdU004](./CdU004---Gerenciar-Atividade)
Ao se cadastrar uma atividade o sistema deverá apresentar uma lista de Conteúdos para ser adicionado.   
### RNG023 - Vincular rotina [CdU005](./CdU005---Gerenciar-Plano-de-Aula)
Ao se cadastrar uma aula o sistema deverá apresentar uma lista de rotinas para ser adicionadas.  
### RNG024 - Vincular atividade [CdU005](./CdU005---Gerenciar-Plano-de-Aula)
Ao se cadastrar uma aula o sistema deverá apresentar uma lista de atividades para ser vinculada.  


***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
Erro a o salvar os dados! (**Erro**)  

### MSG002:   - D2
Dados salvos com sucesso! (**Alerta.**)  

### MSG003:  - D2 
A Atividade informada já existe no sistema. (**Notificação**)  

### MSG004:  - D2 
Tem certeza que deseja excluir esse Atividade? (**Confirmação**)  

### MSG005:  - D2
Atividade Excluída (**Alerta.**)  

### MSG006:   - D3 
O conteúdo informado já existe no sistema. (**Notificação**)  

### MSG007:   - D3 
Tem certeza que deseja excluir esse Conteúdo? (**Confirmação**)  

### MSG008:   - D3 
Conteúdo Excluído (**Alerta.**)  

### MSG009:  - D3  
Selecione uma disciplina (**Alerta.**)  

### MSG010:   - Recuperação 
A disciplina informada já existe no sistema. (**Notificação**)  

### MSG011:   - Recuperação
Tem certeza que deseja excluir essa Disciplina? (**Confirmação**)  

### MSG012:   - Recuperação
Disciplina Excluída (**Alerta.**)
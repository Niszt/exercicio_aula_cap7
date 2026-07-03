# exercicio_aula_cap7

**Nome:** Nicolas de Mello Freitas  
**RA:** 163960
### 1) 
* **a)** **Monolítica ou standalone.** O programa roda inteiro direto no seu pc, processando a interface e os dados tudo localmente.
* **b)** **Cliente-servidor.** O app no celular é só o cliente que fica consumindo as APIs do servidor do banco pra carregar e atualizar suas informações.
* **c)** **SPA (Single Page Application).** A interface roda no navegador e atualiza as coisas dinamicamente com JavaScript, sem ficar recarregando a página inteira toda hora.
* **d)** **SPA ou cliente rico.** O navegador faz o processamento pesado de renderizar e editar os slides localmente e só fica sincronizando o estado com o servidor em background.
* **e)** **Microsserviços.** Como tem um volume bizarro de acessos, as funções (timeline, dms, perfil) são separadas em serviços menores e independentes pra escalar e dar manutenção mais fácil.
* **f)** **Monolítica (MVC).** É um sistema web mais tradicional, onde o código da tela, as regras e a comunicação com o banco rodam todos juntos no mesmo servidor.

### 2)
* **a)** Porque cada microsserviço funciona como uma aplicação independente. Assim, um time pode alterar, testar e fazer o deploy apenas daquele serviço específico que é responsável, sem precisar compilar ou interferir no resto do sistema, o que agiliza bastante as entregas.
* **b)** Porque no monolito a base de código é única e tudo roda junto. Se um time sobe uma alteração direto para produção, qualquer errinho pode quebrar a aplicação inteira e afetar o trabalho dos outros times. É necessário coordenar os deploys e testar o sistema todo para garantir que a mudança em uma parte não gerou um efeito colateral em outra.
* **c)** Porque compartilhar o banco de dados cria um acoplamento forte entre eles, o que tira justamente a independência que a arquitetura propõe. Se um serviço altera a estrutura de uma tabela, pode quebrar outros serviços que dependem dela. Além disso, o banco vira um ponto único de falha e um gargalo de performance; se ele cair ou ficar lento, derruba todos os microsserviços de uma vez.

### 3)
A **arquitetura 2 (monolito)** é a mais escalável considerando o contexto de manter os custos sob controle.

Na arquitetura 1 (microsserviços), como cada detector funciona de forma independente, o sistema teria que baixar o mesmo arquivo de vídeo pesado do storage várias vezes (uma vez para cada microsserviço). Em uma escala de milhões de clientes, isso gera um tráfego de rede absurdo e custos altíssimos de leitura e transferência de dados (I/O).

Na arquitetura 2, o vídeo é carregado do storage para a memória principal apenas uma vez, e todos os módulos analisam essa mesma cópia local. Como o grande gargalo na análise de vídeo é ficar movendo arquivos gigantes de um lado pro outro, consolidar tudo em um monolito elimina esse trabalho redundante.

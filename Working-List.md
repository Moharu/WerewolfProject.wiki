**Legenda:**  
To do     //  
Done      !!  
Failed    XX  
   
  
**LIST**  
---------------------------------------------------------------------------------------------------- 
// Criar botão de "Start Game" no lobby (somente para o Host?). Ao clicar, criar X personagens, sendo X o número de jogadores já conectados. Sugiro outra cena para organização.

// Ajeitar o lobby para exibir o nome de cada jogador  
  
!! Fazer logo / start screen  
  
!! Ao criar/entrar um servidor, deve aparecer uma tela básica com 6(a ser alterado posteriormente) slots para jogadores, cada conexão deve ocupar um espaço e o nome deve ser preenchido. Habilitar um botão Start Game para o host.  
  
!! Fazer UI de configuração pré-jogo, tela inicial deve ter Start Server, Connect Server e espaço para inserir o nome.  
  
!! Portar a multiplayer connectivity para a MainScene, spawnando um prefab de jogador em posição específica para cada conexão.
  
!! Criar MainScene com câmera vertical, iluminação, floor(plano) e PREFAB dos jogadores.  
  
!! [Pesquisar e testar Multiplayer Connectivity](https://github.com/Moharu/WerewolfProject/wiki/Pesquisar-e-testar-multiplayer-connectivity)
 
# BUGs
// Achar BUGs  
!! Contagem de players está problemática.  
!! Quando um CLIENT conecta, disconecta e conecta denovo, CLIENT-SIDE aparecem 2 prefabs na mesma posição. 
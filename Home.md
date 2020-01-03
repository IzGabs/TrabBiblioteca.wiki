Welcome to the TrabBiblioteca wiki!

Alguns bugs aconteceram as vezes sim e não, caso aconteça, vou deixar aqui a resolução.

 #### Caso ocorra Bugs e como corrigi-los 
  1. Sem a pasta App Data: 
   -  *Para resolver esse problema é bem simples, é só criar uma pasta chamada App_data no mesmo lugar que estiver a App_Start *
  2. Não consegue encontrar o caminho *.mdf
   - *Para resolver, você precisa seguir o passo 1. Então mudar o nome do banco em ../Anime/Model/BibliotecaContext*
     ```
     public BibliotecaContext() : base("AnimeBancoM") { }
     ```
     *Mudar o nome do banco ali em 'AnimeBanco'*
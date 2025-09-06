# Singletons
Um padrão de design que garante que uma classe tenha apenas uma instância, enquanto provê um ponto de acesso global para essa instância. Útil para sistemas globais e (ou), muito importantes para o jogo. <br>
No nosso jogo, foi utilizado nas classes GameManager, TimeManager, InputManager, AudioManager, DialogueManager e Player. Assim permitindo que sistemas importantes sejam facilmente acessáveis quando necessários.

# Herança
Permite que subclasses que herdam de uma superclasse compartilhem métodos e propriedades. <br>
No nosso jogo foi utilizado nas classes Health, PlayerState e EnemyState. Essas classes servem como base para outras, PlayerHealth e EnemyHealth ambos herdam de Health e podem ou não sobrescrever métodos virtuais. Todos os estados do jogador e do inimigo derivam de PlayerState e EnemyState.

# Corrotinas
Corrotinas são uma forma de executar uma operação ao longo do tempo, em vez de instantaneamente. <br>
No nosso jogo foi utilizado na classe PlayerHealth, pois o jogador tem um certo delay antes de tomar dano, então utilizamos a corrotina para atrasar o dano do jogador a partir de um certo tempo.

# Interfaces
Contém um grupo de métodos e propriedades abstratos que uma classe ou struct podem herdar. <br>
No nosso jogo, foi utilizado por meio do IFacingFlippable, e IAnimationPlayer. Nesses casos, utilizamos de uma função nova do C#, esta sendo que agora interfaces podem ter implementações base para métodos, diferentemente de versões antigas, cujos métodos eram obrigatoriamente abstratos.

# Eventos
Permitem que uma classe notifique outras classes quando algo de interesse ocorrer. <br>
No nosso jogo foi utilizado no sistema de Parry, vida e input. A classe PlayerHealth dispara um evento quando o jogador morre, forçando a máquina de estados do jogador a trocar o estado atual para o estado de morte. Também foi usado no sistema de parry, eventos são disparados quando ocorre um parry perfeito ou imperfeito, nesse caso, a classe ParryBinding inscreve nesse evento e causa o inimigo ficar atordoado ao aparar.

# Scriptable Objects
É um contêiner que permite salvar grandes quantidades de dados, independente de instâncias de classes. <br>
No nosso jogo, foi utilizado no SO_Dialogue e em LevelConnection. SO_Dialogue armazena uma lista de falas de diálogos, utilizada pelo DialogueManager para mostrar o diálogo. E LevelConnection é usada para armazenar conexões de níveis, carregando suavemente entre cenas.

# Eventos de Animação
Permitem que funções sejam chamadas a partir de certo momento dentro de uma animação. <br>
No nosso jogo foram usados para checar se animações acabaram ou se o inimigo pode virar nos scripts EnemyAnimationEvents e PlayerAnimationEvents.

# Enums
Permitem que o programador crie um conjunto de valores predefinidos que são legíveis por humanos e fáceis de entender. <br>
No nosso jogo foram utilizados para definir direção com Facings, os estados do jogador e do inimigo através do PlayerStateType e EnemyStateType e eventos de animação através do PlayerAnimationEvents e EnemyAnimationEvents.

# Máquina de Estados
É um padrão de design utilizado para definir comportamentos complexos. Ela consiste de um número finito de estados e transições entre esses estados. FSMs são usadas para definir os estados de objetos, personagens, ou sistemas dentro de um jogo. <br>
No nosso jogo, foi usada para controlar o comportamento do jogador e do inimigo. Suas máquinas de estados são encontradas nas classes PlayerFSMController e EnemyFSMController, cada estado é seu próprio componente e as entidades só podem estar em um estado por vez, permitindo melhor controle sobre o jogador e os inimigos.

# Layers de Física
Permite controle sobre que objetos em certas Layers podem colidir com outros objetos em outras Layers. <br>
No nosso jogo, foi usado para bloquear contato entre o jogador e o inimigo.

# Layers de Ordenação
Customiza a ordem em que a Unity desenha sprites na tela. <br>
Existem 5 layers diferentes no nosso jogo: Background, Foreground, Ground, Enemies e Player. Assim podendo ajustar o que o jogador consegue ver no jogo e como ele vê.

# Abstração
Faz com que classes não interajam com uma classe concreta, mais sim com uma abstrata, permitindo diferentes comportamentos dependendo de qual implementação da abstração é usada. <br>
Foi usada no nosso jogo em DamageDealer. A classe DamageDealer apenas procura por um objeto Health e dá dano, para ele, não importa se é um inimigo ou jogador. Isso faz com que esse único script funcione para multiplas entidades danificáveis.

# Structs
Structs são como versões "light", porém é definido como sendo um tipo de valor, diferentemente de classes, que são um tipo de referência.
No nosso jogo, foram usados em CharacterDialogue e PlayerCheckPoint. Para armazenar dados em um tipo de contêiner que não sejam importantes o suficiente para serem em uma classe própria.

# Prefabs
É uma forma de criar um preset de um GameObject, com todos os seus componentes e configurações já feitas, podendo ser adicionado em qualquer cena e funcionar da mesma forma. <br>
No nosso jogo, foi utilizado para os inimigos, câmeras e o GameManager, um prefab grande que contém tudo que o jogo precisa para funcionar, como o AudioManager e o Player.

# Timeline
É uma forma de criar cutscenes na Unity. <br>
No nosso jogo foi utilizado para criar as cenas pré-chefes e a inicialização do jogo (com tela do BG e transição pra Menu).

# Sistema de Partículas
É uma forma de criar efeitos de partícula na Unity. <br>
No nosso jogo, foi utilizado para criar os efeitos de dano e morte dos inimigos.
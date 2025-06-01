# Documentação do Projeto: Caos IFinito em Python com Pygame
## 1. Visão Geral
**Tecnologia Utilizada:** Python (3.12) + Pygame (2.6.0)                                                   
**Descrição:** Implementação de um jogo de plataforma utilizando a biblioteca Pygame para renderização gráfica e lógica de jogo.             
**Objetivo:** Criar um jogo funcional e modular com recursos básicos (controle de peças, desafios, níveis) e extensível para futuras melhorias.

## 2. Descrição prévia do Projeto
### O que é Caos IFinito?
Caos IFinito é um jogo de mistérios e desafios em um ambiente escolar no Instituto Federal do Rio Grande do Norte, no qual, está enfrentando sua maior crise. Um renomado professor do curso de Informática, conhecido por sua genialidade e dedicação, sofreu um colapso emocional após um código malsucedido em seu laboratório. Desde então, sua sanidade foi comprometida, ele passou a interferir no funcionamento do sistema, corrompendo acessos digitais e espalhando obstáculos físicos por todo o campus. Como consequência, o IFRN mergulhou no caos: aulas foram interrompidas, servidores pararam de funcionar e o ambiente escolar tornou-se instável. Em meio a todo esse caos que parece ser para sempre, existem três alunos veteranos do curso de Informática que estão em pontos estratégicos do mapa na esperança de um héroi aparecer, eles explicarão a situação e fornecerão dicas cruciais para superar as dificuldades e entender melhor o que levou o professor àquele estado. Cabe agora ao protagonista, um estudante comum, porém destemido, embarcar nessa jornada de caos pelos diversos setores do instituto com o objetivo de restaurar-lo. Esse jogo foi criado em 2025 pelos alunos do IFRN no Campus Caicó, turma 2024 (2V), Isaac da Costa, Mateus Felipe e Valessia Juliany. 

**Curiosidade:** (easter egg)

### 2.1 Funcionalidades Principais
 * **Motor do Jogo:**   
    - Geração estimada de peças (Tetrominós).
    - Movimentação (esquerda, direita, rotação, queda rápida).
    - Detecção de colisões e linhas completas.
    - Sistema de pontuação e aumento de dificuldade por nível.

* **Interface Gráfica:**   
    - Renderização do grid (10x20) e peças.
    - Exibição de pontuação, próximo bloco e nível.
    - Telas de início/pausa/game over.

* **Extras:**   
    - Efeitos sonoros (linha completada, game over).
    - Persistência de pontuação alta (arquivo JSON ou SQLite).

### 2.2 Arquitetura do Código
jogo.if/
├── game.py               # Loop principal e controle geral
├── level.py              # Carregamento e gerenciamento das fases
├── player.py             # Lógica do jogador (movimento, física, colisões)
├── enemies/              # Inimigos e IA básica
│   ├── _init_.py
│   ├── enemy_base.py     # Classe base de inimigo
│   └── slime.py          # Exemplo de inimigo específico
├── platforms.py          # Lógica das plataformas (fixas, móveis, etc)
├── items.py              # Itens coletáveis (moedas, vida, power-ups)
├── physics.py            # Regras físicas (gravidade, colisão, pulo)
├── ui/                   # Interface do usuário
│   ├── render.py         # Renderização gráfica (sprites, HUD)
│   ├── hud.py            # Heads-Up Display (vidas, pontuação)
│   └── sounds.py         # Efeitos sonoros e música
├── utils/                # Utilitários e constantes
│   ├── config.py         # Cores, dimensões, FPS, etc
│   └── helpers.py        # Funções auxiliares
└── assets/               # Recursos do jogo
    ├── images/           # Sprites e tilesets
    ├── sounds/           # Sons e músicas
    └── levels/           # Mapas e arquivos de fases

## 3. Etapas de Entrega (Cronograma Detalhado)

Cronograma de Desenvolvimento do Jogo (até outubro)
Maio (4 semanas)
Semana 1-3: Estudo de POO e lógica de programação
Semana 4: Planejamento do jogo e definição de objetivos

Junho (4 semanas)
Semana 1: Implementação de comandos básicos (movimentação, ações, etc.)
Semana 2-4: Desenvolvimento da Fase 1

Julho (4 semanas)
Semana 1-2: Desenvolvimento da Fase 2
Semana 3-4: Desenvolvimento da Fase 3

Agosto (2 semanas)
Semana 1: Implementação de comandos de voz
Semana 2: Integração dos comandos de voz com as ações do jogo

Setembro (3 semanas)
Semana 1: Produção do Easter Egg
Semana 2-3: Conclusão e revisão do projeto

Outubro (1 semana)
Semana 1: Finalização e entrega do projeto


### Etapa 1: Protótipo Básico (Semana 1-2)


### Etapa 2: Lógica do Jogo (Semana 3-4)


### Etapa 3: Polimento (Semana 5) 


### Etapa 4: Testes e Entrega Final (Semana 6)


## 4. Requisitos técnicos
### 4.1 Exemplo de dependências (requirements.txt)
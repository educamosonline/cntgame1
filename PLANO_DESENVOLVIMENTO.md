# Plano de Desenvolvimento: Labirinto dos Doces
## Assessment Game - P1 (6 anos)

---

## 1. VISAO GERAL DO PROJETO

### 1.1 Objetivo
Desenvolver um jogo web educacional que avalia competencias socioemocionais de criancas de 6 anos atraves de cenarios interativos em um labirinto magico de doces.

### 1.2 Competencias Avaliadas
- **Empatia** (5 aspectos): E1-E5
- **Confianca** (4 aspectos): C1-C4
- **Cooperacao** (5 aspectos): Co1-Co5

### 1.3 Publico-Alvo
- Criancas de 6 anos (Pilar 1)
- Neurodivergentes em diferentes espectros
- Requer narracao completa e acessibilidade

---

## 2. ARQUITETURA TECNICA

### 2.1 Stack Tecnologico Recomendado

```
Frontend:
├── Framework: React 18+ ou Vue 3
├── Game Engine: Phaser.js 3.x (2D game engine)
├── Animacoes: GSAP + Lottie
├── Audio: Howler.js
├── State Management: Zustand ou Pinia
└── Estilizacao: Tailwind CSS + CSS Modules

Backend (Opcional):
├── Runtime: Node.js + Express ou Fastify
├── Database: PostgreSQL ou MongoDB
├── ORM: Prisma
└── API: REST ou GraphQL

Hospedagem:
├── Frontend: Vercel, Netlify ou Cloudflare Pages
├── Assets: Cloudflare R2 ou AWS S3
└── CDN: Cloudflare
```

### 2.2 Estrutura de Pastas do Projeto

```
labirinto-dos-doces/
├── public/
│   ├── assets/
│   │   ├── backgrounds/        # Cenarios
│   │   ├── characters/         # Personagens
│   │   ├── items/              # Frutas, doces, objetos
│   │   ├── ui/                 # Interface
│   │   ├── audio/
│   │   │   ├── music/          # Trilhas sonoras
│   │   │   ├── sfx/            # Efeitos sonoros
│   │   │   └── narration/      # Narracao (Lumina)
│   │   └── animations/         # Sprites e Lottie
│   └── fonts/
├── src/
│   ├── components/
│   │   ├── game/               # Componentes do jogo
│   │   ├── ui/                 # Interface do usuario
│   │   └── narration/          # Sistema de narracao
│   ├── scenes/                 # Cenas do Phaser
│   │   ├── MainMenu.js
│   │   ├── GameScene.js
│   │   └── scenarios/          # Cenarios por aspecto
│   ├── systems/
│   │   ├── DialogSystem.js     # Sistema de dialogos
│   │   ├── ChoiceSystem.js     # Sistema de escolhas
│   │   ├── AssessmentSystem.js # Sistema de avaliacao
│   │   ├── PointsSystem.js     # Coleta de frutas
│   │   └── NarrationSystem.js  # Narracao automatica
│   ├── data/
│   │   ├── scenarios/          # JSONs dos cenarios
│   │   ├── characters.js       # Dados dos personagens
│   │   └── dialogues/          # Dialogos por cenario
│   ├── stores/                 # Estado global
│   ├── utils/
│   └── config/
├── scripts/
│   └── asset-generator/        # Scripts para gerar assets
└── docs/
    ├── art-style-guide.md
    └── ai-prompts/             # Prompts para geracao de arte
```

### 2.3 Fluxo do Jogo

```
[Tela Inicial]
     │
     ▼
[Introducao - Anciã Lumina narra]
     │
     ▼
[Loop Principal do Jogo]
     │
     ├─► [Cenario Principal]
     │        │
     │        ├─► [Acao Ativa - Narracao + Exploracao]
     │        │        └─► Coletar frutas (pontos)
     │        │
     │        ├─► [Acao Automatica - Encontro com personagem]
     │        │
     │        └─► [Escolha A ou B]
     │                 │
     │                 ├─► [Cenario A]
     │                 │      └─► [Opcao A ou B]
     │                 │
     │                 └─► [Cenario B]
     │                        └─► [Opcao A ou B]
     │
     ├─► [Proximo Aspecto]
     │
     └─► [Cena Final - Porta Magica]
              │
              ▼
         [Relatorio de Avaliacao]
```

---

## 3. DESIGN VISUAL E ESTILO ARTISTICO

### 3.1 Estilo Visual Definido

**Estilo Principal:** Cartoon 2D whimsical com influencias de:
- Candy Crush (cores vibrantes)
- Studio Ghibli (expressividade)
- Adventure Time (formas organicas)
- Ori and the Blind Forest (iluminacao magica)

**Paleta de Cores Principal:**
```
Cores Quentes (Doces):
- Rosa Algodao-doce: #FFB6C1, #FF69B4
- Laranja Caramelo: #FFB347, #FF8C00
- Amarelo Baunilha: #FFFACD, #FFE4B5

Cores Frias (Ambiente):
- Azul Hortelã: #98FB98, #00FA9A
- Roxo Uva: #9370DB, #8A2BE2
- Turquesa Menta: #40E0D0, #48D1CC

Cores Neutras:
- Marrom Chocolate: #8B4513, #D2691E
- Bege Biscoito: #F5DEB3, #DEB887
- Branco Creme: #FFFAF0, #FFF8DC

Cores de Destaque:
- Dourado Magico: #FFD700 (itens especiais)
- Brilho Cristal: #E0FFFF (efeitos magicos)
```

### 3.2 Especificacoes de Assets

#### Resolucoes Base
```
Backgrounds (Cenarios): 1920x1080px (16:9)
Personagens: 512x512px a 1024x1024px
Sprites de animacao: 256x256px por frame
Itens (frutas): 128x128px
UI Elements: Vetorial (SVG) ou 2x para retina
```

#### Personagens - Especificacoes

| Personagem | Descricao Visual | Expressoes Necessarias |
|------------|------------------|------------------------|
| **Jogador** | Crianca generica, roupas de doce | Neutro, Feliz, Pensativo, Preocupado |
| **Anciã Lumina** | Senhora idosa luminosa, manto dourado | Sorridente, Sabia, Acolhedora |
| **Lia** | Menina, vestido de papel de bala | Sorriso forcado, Triste, Aliviada, Feliz |
| **Tico** | Menino, chapeu de cone de sorvete | Nervoso, Hesitante, Animado, Aliviado |
| **Breno** | Menino, capa de papel chocolate | Irritado, Desconfiado, Envergonhado, Feliz |
| **Mia** | Menina, roupa colorida | Impaciente, Insegura, Grata, Determinada |
| **Monstro** | Grande, olhos de mel, chapeu pirulito | Triste, Irritado, Grato, Amigavel |
| **Criatura Magica** | Coelho-brigadeiro | Fraco, Desesperado, Grato |
| **Lorde Sombria** | Figura misteriosa, sombrio | Misterioso, Ameacador |
| **Morvens** | Criaturas pequenas com trapos | Travessos, Assustadores |

---

## 4. GUIA DE CRIACAO DE ASSETS COM IA (Nano Banana Pro)

### 4.1 Configuracoes Recomendadas

```
Modelo: Nano Banana Pro
Estilo Base: Cartoon, Whimsical, Children's Book Illustration
Aspect Ratio: 16:9 (cenarios), 1:1 (personagens)
Qualidade: Alta
Seed: Manter consistente para estilo uniforme
```

### 4.2 Prompts Base para Cenarios

#### Template de Prompt para Cenarios:
```
[ESTILO]: cute whimsical cartoon style, children's game art,
soft lighting, magical atmosphere, candy wonderland aesthetic,
Studio Ghibli inspired, vibrant colors, detailed background,
2D game background, no characters

[CENARIO ESPECIFICO]

Negative prompt: realistic, photo, 3D render, dark, scary,
violence, text, watermark, signature
```

#### Prompts Especificos por Cenario:

**1. Corredor de Pirulitos Coloridos (E1 Principal)**
```
cute whimsical cartoon candy maze corridor, giant colorful
lollipops lining the path, marshmallow floor with pink and
white swirls, buttery cookie walls decorated with gumdrops,
caramel sun shining warmly, fresh strawberries and apples
scattered on path, vanilla scented atmosphere visual effect,
magical sparkles, soft pastel colors, children's game
background, 16:9 aspect ratio, highly detailed
```

**2. Praca dos Cupcakes (E1-A)**
```
cute cartoon cupcake plaza in candy world, benches made of
soft cake dough, chocolate fountains bubbling, warm cozy
atmosphere, cupcake buildings with frosting roofs, candy
flowers in garden, soft golden lighting, magical ambiance,
children's game art style, whimsical, 16:9
```

**3. Montanha de Marshmallow (E1-B)**
```
giant fluffy marshmallow mountain in candy land, cookie
staircase climbing up the side, cotton candy clouds floating,
dreamy pastel sky, soft white and pink colors, magical
sparkles, children's game background, cute cartoon style,
whimsical adventure setting, 16:9
```

**4. Caminho dos Pirulitos Torcidos (E2 Principal)**
```
twisted lollipop path in magical candy forest, colorful
spiral lollipops growing like trees, crunchy cookie ground,
baskets with grapes and watermelon slices, cinnamon scented
wind visual swirls, warning signs "no candy eating", magical
atmosphere, children's cartoon style, 16:9
```

**5. Corredor de Chocolate Amargo (E3 Principal)**
```
dark chocolate corridor in candy maze, mint leaves covering
the floor with fresh green glow, blueberries and pineapple
in small baskets, mysterious but not scary atmosphere,
magical shadows, children's game art, cartoon style, hint
of warmth, 16:9
```

**6. Rio de Creme de Morango (E4 Principal)**
```
strawberry cream river in candy land, thin candy bridge
crossing over, gentle pink current flowing, cookie banks
on both sides, sweet wind effect, magical reflections on
water, whimsical cartoon style, children's game background,
soft lighting, 16:9
```

**7. Clareira dos Cristais de Acucar (E5 Principal)**
```
sugar crystal clearing in magical candy forest, glowing
crystals illuminating the scene, soft cake floor, golden
magical trap in center with glowing threads, kiwi and
strawberry fruits scattered, magical cozy atmosphere,
children's cartoon game art, 16:9
```

**8. Caverna de Acucar Mascavo (C1 Principal)**
```
brown sugar cave entrance in candy world, caramel scented
atmosphere, cookie floor path leading inside, apples and
orange slices for collecting, mysterious but inviting
entrance, warm brown tones with golden highlights,
children's game cartoon style, 16:9
```

**9. Jardim Magico de Amendoim (C4 Principal)**
```
magical peanut butter flower garden, leaves made of crystal
sugar shining, golden egg thread vines, orange slices and
blueberries on ground, enchanted atmosphere, bright lighting,
whimsical children's game art, cartoon style, 16:9
```

**10. Rio de Calda de Framboesa (Co1 Principal)**
```
raspberry syrup river with strong current, cookie pathway
alongside, melon slices and fresh strawberries on banks,
group gathering spot, materials for building raft scattered,
adventure atmosphere, children's cartoon game style, 16:9
```

**11. Porta Magica de Acucar (Cena Final)**
```
magnificent rainbow sugar crystal door, all colors of rainbow
glowing, magical portal effect, celebration atmosphere,
candy flowers surrounding, open field with fruit trees
visible through door, triumphant magical scene, children's
game finale, cartoon style, 16:9
```

### 4.3 Prompts para Personagens

#### Template Base para Personagens:
```
[PERSONAGEM], cute cartoon character design, children's game
art style, full body, simple clean lines, expressive face,
[ROUPA/CARACTERISTICAS], candy themed, whimsical, multiple
expressions sheet, transparent background, vector style

Negative: realistic, photo, scary, dark, complex background
```

#### Prompts Especificos:

**Anciã Lumina (Narradora)**
```
wise elderly grandmother character, glowing golden aura,
warm smile, kind eyes, flowing luminous robes in gold and
cream colors, gentle magical sparkles around her, holding
a candy cane staff, peaceful expression, children's game
character design, cute cartoon style, expression sheet
showing: smiling, wise, welcoming, speaking
```

**Lia (Menina)**
```
young girl character age 6, dress made of colorful candy
wrapper paper, short hair with candy ribbon, sweet shy
personality, children's cartoon game style, expression
sheet: forced smile with tears, genuine sad, relieved,
happy, shy, transparent background
```

**Tico (Menino)**
```
young boy character age 6, ice cream cone hat on head,
casual candy-themed clothes, energetic but sometimes
nervous personality, children's cartoon style, expression
sheet: nervous, excited, scared, confident, grateful,
transparent background
```

**Breno (Menino)**
```
young boy character age 6, cape made of chocolate wrapper
paper, determined expression, can be stubborn, children's
cartoon game style, expression sheet: angry, suspicious,
embarrassed, apologetic, happy, transparent background
```

**Mia (Menina)**
```
young girl character age 6, colorful candy-themed outfit,
impatient but caring personality, children's cartoon style,
expression sheet: impatient, worried, grateful, determined,
insecure, helpful, transparent background
```

**Monstro Amigavel**
```
large friendly monster character, lollipop paper hat,
honey-colored glowing eyes, soft appearance despite size,
misunderstood gentle giant, children's cartoon style, NOT
scary, expression sheet: sad, frustrated, grateful, happy,
lonely, hopeful, transparent background
```

**Criatura Coelho-Brigadeiro**
```
magical creature half bunny half chocolate brigadeiro truffle,
small and cute, big expressive eyes, fluffy chocolate fur
mixed with bunny features, magical sparkles, children's
cartoon style, expression sheet: weak, desperate, grateful,
happy, magical, transparent background
```

**Lorde Sombria (Vilao)**
```
mysterious villain character, shadowy cloak, NOT too scary
for children, more mischievous than evil, uses tricks and
illusions, purple and dark blue colors, hint of candy motifs,
children's game villain design, cartoon style
```

**Morvens (Comparsas)**
```
small mischievous creature minions, wearing ragged clothes,
playful troublemakers, can transform objects, NOT scary,
more silly than threatening, group of 3 different designs,
children's cartoon game style
```

### 4.4 Prompts para Itens Coletaveis

**Frutas (Pontuacao)**
```
cute cartoon fruit icons set for children's game, includes:
apple, strawberry, orange slice, grape bunch, banana,
watermelon slice, blueberries, mango slice, kiwi slice,
pineapple slice, melon slice, raspberry, simple clean
design, shiny glossy appearance, game collectible style,
transparent background, icon sheet
```

**Itens Especiais**
```
magical game items set, candy themed: golden lollipop key,
magic blue flame candle, purple potion bottle, chocolate
treasure chest, sugar crystal gem, golden thread trap,
glowing map piece, magical backpack, children's cartoon
style, game icons, transparent background
```

### 4.5 Prompts para UI Elements

**Interface do Jogo**
```
candy themed game UI elements set, includes: dialogue box
with cookie border, choice buttons A and B with candy
decoration, health/energy bar with fruit filling, score
display with star decoration, narrator portrait frame with
golden glow, menu buttons in lollipop style, children's
game interface, cute cartoon design, pastel colors
```

---

## 5. SISTEMA DE DIALOGO E NARRACAO

### 5.1 Estrutura do Sistema de Dialogo

```javascript
// Exemplo de estrutura de cenario (JSON)
{
  "id": "E1_PRINCIPAL",
  "title": "O Sorriso com Lagrimas",
  "aspect": "E1",
  "type": "principal",

  "narration": {
    "active": {
      "text": "O sol de caramelo brilha sobre o Corredor de Pirulitos...",
      "audio": "narration/e1_principal_active.mp3",
      "duration": 15000
    },
    "automatic": {
      "text": "Voce ve Lia, uma menina com vestido de papel de bala...",
      "audio": "narration/e1_principal_auto.mp3"
    }
  },

  "characters": [
    {
      "id": "lia",
      "position": "center",
      "expression": "sad_smile",
      "animations": ["idle", "crying"]
    }
  ],

  "collectibles": {
    "fruits": ["apple", "strawberry"],
    "positions": [[100, 400], [300, 350], [500, 420]]
  },

  "dialogue": [
    {
      "speaker": "player",
      "text": "Oi, Lia... esta tudo bem?",
      "emotion": "gentle"
    },
    {
      "speaker": "lia",
      "text": "Ah... tudo bem...",
      "emotion": "looking_down",
      "voice": "soft"
    }
  ],

  "choice": {
    "question": "Sera que eu fico para entender o que acontece?",
    "optionA": {
      "text": "Ficar e perguntar mais",
      "nextScene": "E1_A"
    },
    "optionB": {
      "text": "Seguir em frente",
      "nextScene": "E1_B"
    }
  }
}
```

### 5.2 Sistema de Narracao (Anciã Lumina)

A narradora Lumina aparece em:
- Introducao de cada cenario principal
- Momentos de complexidade de leitura
- Transicoes entre cenas
- Explicacoes de mecanicas

```javascript
// NarrationSystem.js
class NarrationSystem {
  constructor() {
    this.narrator = 'lumina';
    this.audioQueue = [];
    this.isNarrating = false;
  }

  async narrate(text, audioFile, options = {}) {
    // Mostrar retrato da Lumina
    this.showNarratorPortrait();

    // Destacar texto com animacao
    await this.displayText(text, {
      speed: options.speed || 'normal',
      highlight: true
    });

    // Reproduzir audio
    if (audioFile) {
      await this.playAudio(audioFile);
    }

    // Aguardar interacao ou tempo
    await this.waitForContinue();
  }
}
```

---

## 6. SISTEMA DE AVALIACAO

### 6.1 Estrutura de Pontuacao

```javascript
const assessmentStructure = {
  empathy: {
    E1: { name: "Percepcao Emocional Precisa", scenarios: 2 },
    E2: { name: "Equilibrio Afetivo Construtivo", scenarios: 2 },
    E3: { name: "Compreensao Profunda do Outro", scenarios: 2 },
    E4: { name: "Comunicacao Emocional Efetiva", scenarios: 2 },
    E5: { name: "Engajamento Empatico Transformador", scenarios: 2 }
  },
  trust: {
    C1: { name: "Seguranca Emocional", scenarios: 2 },
    C2: { name: "Conexoes Interpessoais", scenarios: 2 },
    C3: { name: "Flexibilidade Emocional", scenarios: 2 },
    C4: { name: "Humildade Relacional", scenarios: 2 }
  },
  cooperation: {
    Co1: { name: "Comunicacao Colaborativa", scenarios: 2 },
    Co2: { name: "Sensibilidade Social", scenarios: 2 },
    Co3: { name: "Resolucao Construtiva de Conflitos", scenarios: 2 },
    Co4: { name: "Responsabilidade Social e Coletiva", scenarios: 2 }
  }
};
```

### 6.2 Registro de Escolhas

```javascript
// AssessmentSystem.js
class AssessmentSystem {
  constructor() {
    this.choices = [];
    this.scores = {};
  }

  recordChoice(aspectId, scenarioType, choice, subChoice) {
    this.choices.push({
      timestamp: Date.now(),
      aspect: aspectId,
      scenario: scenarioType,      // 'principal', 'A', 'B'
      mainChoice: choice,          // 'A' ou 'B'
      subChoice: subChoice,        // 'A' ou 'B' (dentro do cenario)
      context: this.getCurrentContext()
    });
  }

  generateReport() {
    return {
      empathy: this.calculateDimensionScore('empathy'),
      trust: this.calculateDimensionScore('trust'),
      cooperation: this.calculateDimensionScore('cooperation'),
      detailedChoices: this.choices,
      patterns: this.identifyPatterns()
    };
  }
}
```

---

## 7. CRONOGRAMA DE DESENVOLVIMENTO

### Fase 1: Fundacao (Semanas 1-2)
- [ ] Configurar projeto (React + Phaser.js)
- [ ] Implementar estrutura base de cenas
- [ ] Criar sistema de dialogo basico
- [ ] Desenvolver navegacao entre cenarios

### Fase 2: Sistemas Core (Semanas 3-4)
- [ ] Sistema de escolhas A/B
- [ ] Sistema de narracao (Lumina)
- [ ] Sistema de coleta de frutas
- [ ] Sistema de avaliacao/registro

### Fase 3: Geracao de Assets (Semanas 3-5)
- [ ] Gerar todos os cenarios com IA
- [ ] Criar personagens e expressoes
- [ ] Desenvolver itens e UI
- [ ] Produzir/gravar narracao em audio

### Fase 4: Implementacao de Cenarios (Semanas 5-8)
- [ ] Implementar cenarios de Empatia (E1-E5)
- [ ] Implementar cenarios de Confianca (C1-C4)
- [ ] Implementar cenarios de Cooperacao (Co1-Co4)
- [ ] Implementar cena final

### Fase 5: Polish e Testes (Semanas 9-10)
- [ ] Animacoes e efeitos visuais
- [ ] Trilha sonora e efeitos sonoros
- [ ] Testes com publico-alvo
- [ ] Ajustes de acessibilidade

### Fase 6: Lancamento (Semana 11)
- [ ] Deploy em producao
- [ ] Documentacao final
- [ ] Treinamento de uso

---

## 8. PROXIMOS PASSOS IMEDIATOS

1. **Criar projeto base**
   ```bash
   npx create-react-app labirinto-dos-doces
   npm install phaser howler gsap
   ```

2. **Gerar primeiros assets de teste**
   - 1 cenario (Corredor de Pirulitos)
   - 2 personagens (Jogador, Lia)
   - Set de frutas

3. **Implementar prototipo jogavel**
   - Cenario E1 completo
   - Sistema de dialogo funcionando
   - Escolha A/B operacional

---

## 9. RECURSOS ADICIONAIS NECESSARIOS

### Audio
- [ ] Narracao profissional (voz feminina acolhedora para Lumina)
- [ ] Vozes para personagens (opcional, pode ser apenas texto)
- [ ] Trilha sonora magica e alegre
- [ ] Efeitos sonoros (coleta de frutas, transicoes, escolhas)

### Acessibilidade
- [ ] Suporte a leitores de tela
- [ ] Alto contraste (opcional)
- [ ] Velocidade de narracao ajustavel
- [ ] Tamanho de texto configuravel

---

*Documento criado para guiar o desenvolvimento do Labirinto dos Doces*
*Versao 1.0*

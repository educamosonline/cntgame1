# Labirinto dos Doces
## Assessment Game - P1 (6 anos)

Um jogo web educacional que avalia competencias socioemocionais de criancas
atraves de um labirinto magico de doces.

---

## Documentacao do Projeto

| Documento | Descricao |
|-----------|-----------|
| [PLANO_DESENVOLVIMENTO.md](./PLANO_DESENVOLVIMENTO.md) | Plano completo de arquitetura, design e cronograma |
| [GUIA_NANO_BANANA_PRO.md](./GUIA_NANO_BANANA_PRO.md) | Guia detalhado para criacao de assets com IA |

---

## Estrutura do Projeto

```
labirinto-dos-doces/
├── public/
│   └── assets/
│       ├── backgrounds/    # 15 cenarios
│       ├── characters/     # 10 personagens
│       ├── items/          # Frutas e itens especiais
│       ├── ui/             # Interface do usuario
│       └── audio/          # Musica, efeitos, narracao
├── src/
│   ├── components/         # Componentes React
│   ├── scenes/             # Cenas Phaser.js
│   ├── systems/            # Sistemas do jogo
│   └── data/               # Dados dos cenarios
├── scripts/                # Scripts auxiliares
└── docs/                   # Documentacao adicional
```

---

## Inicio Rapido

### 1. Criar o Projeto React
```bash
cd /opt/labirinto-dos-doces
npx create-react-app . --template typescript
npm install phaser howler gsap zustand
```

### 2. Gerar Assets
Siga o guia em `GUIA_NANO_BANANA_PRO.md` para criar:
1. Primeiro os cenarios principais
2. Depois os personagens
3. Por fim itens e UI

### 3. Implementar Prototipo
Comece pelo cenario E1 completo como prova de conceito.

---

## Competencias Avaliadas

### Empatia (5 aspectos)
- E1: Percepcao Emocional Precisa
- E2: Equilibrio Afetivo Construtivo
- E3: Compreensao Profunda do Outro
- E4: Comunicacao Emocional Efetiva
- E5: Engajamento Empatico Transformador

### Confianca (4 aspectos)
- C1: Seguranca Emocional
- C2: Conexoes Interpessoais
- C3: Flexibilidade Emocional
- C4: Humildade Relacional

### Cooperacao (5 aspectos)
- Co1: Comunicacao Colaborativa
- Co2: Sensibilidade Social
- Co3: Resolucao Construtiva de Conflitos
- Co4: Responsabilidade Social e Coletiva
- Final: Celebracao das Relacoes

---

## Personagens Principais

| Personagem | Papel |
|------------|-------|
| Jogador | Protagonista controlado pela crianca |
| Anciã Lumina | Narradora e guia (voz do jogo) |
| Lia | Menina timida, cenarios de empatia |
| Tico | Menino nervoso, cenarios de confianca |
| Breno | Menino determinado, conflitos |
| Mia | Menina impaciente, cooperacao |
| Monstro | Criatura incompreendida |
| Criatura Magica | Coelho-brigadeiro |
| Lorde Sombria | Vilao misterioso |
| Morvens | Comparsas travessos |

---

## Proximos Passos

1. [ ] Configurar ambiente de desenvolvimento
2. [ ] Gerar primeiros assets de teste com Nano Banana Pro
3. [ ] Implementar sistema de dialogo basico
4. [ ] Criar prototipo do cenario E1
5. [ ] Testar com publico-alvo

---

*Projeto Labirinto dos Doces - Educacao Socioemocional*

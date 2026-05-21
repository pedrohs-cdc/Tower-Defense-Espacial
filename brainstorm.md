# 🚀 OMEGA-7 — Tower Defense Espacial

> **Brainstorm completo + Plano de Implementação**  
> Projeto: jogo Tower Defense Espacial em **HTML5 + Canvas 2D + JavaScript puro**  
> Versão do documento: **v1.0 consolidada**  
> Autor do projeto: **Pedro Sigismundo**  
> Data: **21/05/2026**

---

## 1. Conceito Central

**Omega-7** é um jogo de Tower Defense espacial ambientado no ano de 2387.

> “Ano 2387. A Estação Omega-7 é o último bastião humano na borda da galáxia. Forças alienígenas avançam em ondas — sua missão é defender a estação a qualquer custo.”

O jogador deve posicionar torres defensivas ao redor de rotas espaciais para impedir que naves, meteoros e bosses alienígenas cheguem até a base.

O jogo foi pensado para ser um projeto acadêmico/técnico com foco em:

- gameplay simples de entender;
- progressão por mapas;
- torres com upgrade e sinergia;
- feedback visual satisfatório;
- ranking local;
- código organizado em um único `index.html`;
- sem necessidade de build, framework ou backend.

---

## 2. Objetivo do Projeto

Criar um jogo Tower Defense completo, jogável diretamente no navegador, usando apenas tecnologias web fundamentais.

### Objetivos principais

- Desenvolver um jogo funcional em Canvas 2D.
- Criar sistemas de ondas, inimigos, torres, projéteis e economia.
- Implementar mapas progressivos com dificuldade crescente.
- Adicionar UI moderna com motions e identidade visual própria.
- Aplicar boas práticas de organização de código.
- Manter o projeto acessível para estudo, apresentação e evolução futura.

---

## 3. Stack Técnica

### Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura principal |
| CSS3 | Layout, responsividade, motion visual do container |
| Canvas 2D | Renderização do jogo |
| JavaScript ES6+ | Lógica, sistemas, estados e gameplay |
| Web Audio API | Sons procedurais |
| localStorage | Ranking, progresso e conquistas |
| Google Fonts | Fonte Orbitron |
| Sem frameworks | Projeto autocontido |

### Princípios técnicos

- Abrir o `index.html` e jogar.
- Sem dependência de servidor.
- Sem React, Vite, Webpack ou Tailwind real.
- Visual inspirado em shadcn/ui e Tailwind, mas implementado manualmente.
- Código em arquivo único para facilitar entrega e apresentação.
- Game loop com `requestAnimationFrame`.
- Delta time para controlar movimento e tempo.
- Persistência local com `localStorage`.

---

## 4. Identidade Visual

### Tema

- Sci-fi
- Neon
- Interface futurista
- HUD estilo nave espacial
- Glassmorphism
- Motion UI
- Visual de terminal militar/espacial

### Paleta de cores

| Cor | Hex | Uso |
|---|---|---|
| Azul primário | `#00BFFF` | UI principal, Laser, HUD |
| Roxo secundário | `#8A2BE2` | Plasma, botões secundários |
| Verde neon | `#39FF14` | Créditos, sucesso, progresso |
| Laranja alerta | `#FF4500` | Boss, perigo, dano |
| Vermelho | `#ff3333` | Vida baixa, dano crítico |
| Ciano | `#00FFFF` | Freezer |
| Amarelo | `#FFD700` | EMP, ranking, destaque |
| Fundo escuro | `#030307` | Base visual |

### Fonte

- Fonte principal: **Orbitron**
- Fallback: `monospace`

### Motion UI

A interface deve usar movimentos leves e elegantes:

- fade in;
- escala em hover;
- glow pulsante;
- cards animados;
- botões com transição;
- cooldown circular;
- textos com entrada suave;
- suporte a `prefers-reduced-motion`.

---

## 5. Mapas

O jogo possui três mapas principais e modos extras.

| Mapa | Nome | Caminho | Dificuldade | Visual | Ondas | Bosses |
|---|---|---|---|---|---|---|
| 1 | Cinturão de Asteroides | Poucas curvas | Fácil | Cinza/marrom | 15 | 5, 10, 15 |
| 2 | Nebulosa Vermelha | Sinuoso | Médio | Vermelho/roxo | 20 | 5, 10, 15, 20 |
| 3 | Vazio Profundo | Espiral | Difícil | Preto denso | 25 | 5, 10, 15, 20, 25 |

### Briefings

#### Mapa 1 — Cinturão de Asteroides

> “Primeiro contato detectado no cinturão. Defesas básicas em posição.”

#### Mapa 2 — Nebulosa Vermelha

> “Eles aprenderam. A segunda frota vem mais preparada.”

#### Mapa 3 — Vazio Profundo

> “Não há mais onde recuar. Esta é a batalha final.”

### Regras de progressão

- Mapa 1 começa desbloqueado.
- Mapa 2 desbloqueia ao completar o Mapa 1.
- Mapa 3 desbloqueia ao completar o Mapa 2.
- Após completar um mapa, aparece o botão **Próxima Fase**.
- Ao completar o Mapa 3, o jogo pode levar para o **Endless Mode**.
- Cada mapa possui ranking separado.

---

## 6. Inimigos

| Inimigo | Vida | Velocidade | Aparece | Dano à base | Créditos | Comportamento |
|---|---:|---|---|---:|---:|---|
| Drone Básico | 50 | Lenta | Onda 1 | 1 | 10 | Nenhum |
| Caça Alienígena | 30 | Rápida | Onda 3 | 1 | 15 | Acelera ao ser atingido |
| Meteoro | 120 | Lenta | Onda 5 | 2 | 25 | Resistente/imune a Laser |
| Cruzador | 200 | Muito lenta | Onda 7 | 2 | 30 | Libera 2 drones ao morrer |
| Divisor | 80 | Média | Onda 9 | 1 | 20 | Divide-se em 2 inimigos menores |
| Curador | 100 | Média | Onda 12 | 2 | 35 | Regenera aliados próximos |
| Boss | 1000+ | Lenta | Ondas especiais | 5 | 150 | Escudo e mecânicas únicas |

### Escalonamento por mapa

| Mapa | Vida dos inimigos | Velocidade |
|---|---:|---:|
| Mapa 1 | Normal | Normal |
| Mapa 2 | +50% | Normal |
| Mapa 3 | +100% | +25% |

### UX de inimigos

- Ícone acima indicando habilidade especial.
- Primeira aparição mostra mensagem explicativa.
- Boss possui nome próprio.
- Boss possui fala de entrada.
- Boss possui fala de derrota.
- Barra de vida acima de cada inimigo.
- Flash visual ao tomar dano.

---

## 7. Bosses Únicos

| Boss | Mecânica | Ideia |
|---|---|---|
| O Devorador | Destrói/absorve torres | Ganha vida ao consumir defesa |
| O Multiplicador | Divide-se em partes menores | Ao chegar em 50% de vida, gera cópias |
| A Fênix | Revive uma vez | Volta com parte da vida |
| A Sombra | Fica invisível periodicamente | Dificulta mira das torres |
| O Imperador | Invoca tropas | Chama caças durante a batalha |

### Regras de boss

- Aparecem em ondas múltiplas de 5.
- Podem ter escudo contra um tipo de dano.
- Devem gerar screen shake ao morrer.
- Devem render bônus de pontuação.
- Devem mostrar aviso de aproximação.

---

## 8. Torres

| Torre | Custo | Upgrade Nv2 | Upgrade Nv3 | Venda 50% | Função | Cor |
|---|---:|---:|---:|---:|---|---|
| Canhão Laser | 100 | 75 | 100 | 50/88/138 | Dano alto, tiro único, longo alcance | Azul |
| Torre de Plasma | 150 | 100 | 125 | 75/125/188 | Dano em área contra grupos | Roxo |
| Freezer | 80 | 60 | 80 | 40/70/110 | Reduz velocidade | Ciano |
| Míssil Teleguiado | 200 | 150 | 175 | 100/175/263 | Persegue o inimigo mais forte | Verde |
| Torre EMP | 120 | 90 | 110 | 60/105/160 | Paralisa inimigos | Amarelo |

### Regras de posicionamento

- A torre pode ser colocada livremente onde o jogador clicar.
- Não precisa seguir grid.
- Pode ficar bem próxima de outras torres.
- Não pode ficar exatamente em cima de outra torre.
- Não pode ser colocada na estrada por onde passam as naves.
- Caso inválido, exibir aviso amigável.

### Regras de upgrade

- Toda torre começa no nível 1.
- Pode evoluir até nível 3.
- Upgrade melhora dano, alcance, cooldown e efeitos.
- Ao selecionar uma torre, aparecem opções de upgrade e venda.
- Venda devolve 50% do valor investido.

---

## 9. Sinergias

Sinergias são bônus ativados quando determinados tipos de torres estão próximos.

| Combo | Efeito |
|---|---|
| Freezer + Laser | Laser causa 2x dano em inimigos congelados/lentos |
| EMP + Míssil | Inimigos paralisados viram prioridade do míssil |
| Plasma + Freezer | Plasma causa mais dano em inimigos lentos |
| Laser + Laser | Feixe duplo ou dano combinado |
| EMP + Plasma | Dano de área dobrado em inimigos paralisados |
| Míssil + Laser | Laser causa +50% em alvo marcado |
| EMP + Freezer | Congelamento automático após paralisia |
| Míssil + Plasma | Explosão deixa nuvem de plasma por 2s |

### UX de sinergia

- Linha visual entre torres conectadas.
- Marcador especial na torre com sinergia ativa.
- Tooltip explicando o bônus.
- Brilho nas torres sinergizadas.
- Efeito visual diferente no tiro.

---

## 10. Economia

| Item | Valor |
|---|---:|
| Créditos iniciais | 200 |
| Venda de torre | 50% do investido |
| Bônus por onda completa | Variável |
| Bônus por iniciar onda cedo | +20% |
| Créditos por inimigo | Dependem do tipo |
| Pontuação por créditos restantes | 1 ponto por crédito |

### Regras

- O jogador compra torres com créditos.
- O jogador ganha créditos ao matar inimigos.
- Ondas especiais podem dar recompensa aumentada.
- Upgrade consome créditos.
- Venda reembolsa parte do investimento.

---

## 11. Ondas

### Regras gerais

- O jogador decide quando iniciar a onda.
- Há tempo de preparação entre ondas.
- Botão de velocidade 1x / 2x.
- Cada onda possui composição definida.
- Bosses aparecem em ondas específicas.
- Ondas especiais têm nome temático e bônus.

### Ondas especiais

| Nome | Quando | Regras | Recompensa |
|---|---|---|---|
| Chuva de Meteoros | Ondas 8, 16, 22 | Muitos meteoros em sequência | +50% |
| Invasão em Massa | Ondas 6, 13, 19 | Muitos drones e caças | +50% |
| Frota de Suporte | Ondas 11, 18 | Curadores + caças de escolta | +50% |
| Tempestade Divisora | Ondas 9, 17 | Vários divisores simultâneos | +50% |

### Distribuição por mapa

| Mapa | Ondas especiais |
|---|---|
| Cinturão de Asteroides | Invasão em Massa, Chuva de Meteoros |
| Nebulosa Vermelha | Todas exceto Tempestade Divisora |
| Vazio Profundo | Todas |

---

## 12. Habilidades Ativas

O jogador possui habilidades globais ativadas por teclado.

| Tecla | Habilidade | Efeito |
|---|---|---|
| Q | Bombardeio Orbital | Dano em área no ponto selecionado |
| W | Pulso EMP Global | Paralisa todos os inimigos na tela |
| E | Escudo de Emergência | Base fica imune por alguns segundos |

### Regras

- Cada habilidade possui custo.
- Cada habilidade possui cooldown.
- HUD mostra disponibilidade.
- Cooldown aparece com indicador circular.
- Se faltar crédito, exibir aviso.

---

## 13. Eventos Aleatórios

Entre ondas, o jogo pode sortear eventos especiais.

| Evento | Efeito |
|---|---|
| Tempestade Solar | Laser e EMP causam mais dano |
| Anomalia Gravitacional | Área aleatória desacelera inimigos |
| Mercado Negro | Torres custam menos temporariamente |
| Surto de Energia | Créditos por kill aumentam |

### Regras

- Chance base de 30% após uma onda.
- Evento dura tempo limitado.
- Deve aparecer banner no HUD.
- Deve alterar a estratégia momentaneamente.

---

## 14. Sistema de Ranking

### Fórmula

```txt
Pontuação =
(Ondas completadas × 100)
+ (Inimigos derrotados × 10)
+ (Créditos restantes × 1)
+ Bônus especiais
```

### Bônus

| Condição | Bônus |
|---|---:|
| Completar mapa sem perder vida | +2000 |
| Derrotar boss sem perder vida na onda | +500 |
| Usar todas as torres pelo menos uma vez | +300 |
| Onda especial perfeita | +400 |
| Completar mapa no tempo mínimo usando 2x | +1000 |
| Não vender torres | +1000 |
| Construir no máximo 10 torres | +800 |

### UX

- Ranking Top 10 por mapa.
- Nome, pontuação e data.
- Destaque quando entrar no Top 10.
- Pontuação acumulando no HUD.
- Breakdown no final da partida.

---

## 15. Feedback Satisfatório

### Visual

- Screen shake ao boss morrer.
- Screen shake quando a base toma dano.
- Explosões com partículas coloridas.
- Dano flutuante acima dos inimigos.
- Combo counter.
- Glow nas torres.
- Glow nas sinergias.
- Animação de entrada de onda.
- Alerta “Base sob ataque”.
- Alerta “Sinergia ativada”.
- Balão de fala do boss.

### Sonoro

Usar Web Audio API, sem arquivos externos.

| Som | Quando toca |
|---|---|
| Tiro Laser | Laser dispara |
| Tiro Plasma | Plasma dispara |
| Congelamento | Freezer acerta |
| Explosão | Inimigo morre |
| Alerta | Base recebe dano |
| Boss | Boss aparece ou morre |
| UI | Clique em botão |
| Música | Loop procedural chiptune |

---

## 16. Responsividade

| Dispositivo | Comportamento |
|---|---|
| Desktop 1920x1080+ | Canvas centralizado com bordas escuras |
| Notebook 1366x768 | Canvas escala para largura disponível |
| Tablet | Canvas escala e aceita controles touch básicos |
| Mobile | Mostrar aviso “Recomendado jogar no desktop” |

### Regras

- Canvas base: 1280x720.
- Manter proporção 16:9.
- Respeitar `devicePixelRatio`.
- Evitar UI muito pequena.
- Manter leitura clara em notebook.

---

## 17. Performance

### Metas

- Manter 60 FPS.
- Evitar travamentos em ondas grandes.
- Reduzir criação desnecessária de objetos.
- Usar pooling para partículas e projéteis.
- Desenhar apenas o necessário.

### Técnicas

- `requestAnimationFrame`.
- Delta time.
- `Math.min(dt, limite)` para evitar saltos.
- Reutilizar arrays quando possível.
- Evitar excesso de gradientes por frame.
- Object pooling para:
  - projéteis;
  - partículas;
  - textos flutuantes.

---

## 18. Arquitetura do Código

A versão atual prioriza arquivo único, mas segue estrutura lógica interna.

### Sistemas principais

| Sistema | Responsabilidade |
|---|---|
| StateMachine | Controlar MENU, PLAYING, PAUSED, GAME_OVER |
| PathSystem | Calcular posição no caminho |
| SpawnSystem | Gerar inimigos na hora certa |
| WaveManager | Controlar ondas |
| CombatSystem | Torres, mira, dano e projéteis |
| EconomySystem | Créditos, compra, venda e upgrade |
| SynergyDetector | Detectar combinações de torres |
| AbilitySystem | Q/W/E |
| EventSystem | Eventos aleatórios |
| ComboSystem | Sequência de kills |
| AudioSystem | Sons procedurais |
| SaveSystem | Ranking, progresso e conquistas |
| UISystem | HUD, botões, tooltips e menus |

---

## 19. Estados do Jogo

| Estado | Função |
|---|---|
| MENU | Tela inicial e seleção de mapa |
| PLAYING | Partida ativa |
| PAUSED | Jogo pausado |
| GAME_OVER | Vitória ou derrota |
| SETTINGS | Configurações futuras |
| TUTORIAL | Tutorial futuro |
| WAVE_TRANSITION | Preparação entre ondas |

### Fluxo básico

```txt
MENU
  ↓
PLAYING
  ↓
PAUSED ↔ PLAYING
  ↓
GAME_OVER
  ↓
PRÓXIMA FASE / RECOMEÇAR / MENU
```

---

## 20. Estruturas de Dados

### Tower

```javascript
{
  type: 'laser',
  x: 100,
  y: 100,
  level: 1,
  damage: 25,
  range: 200,
  cooldown: 1.0,
  cooldownRemaining: 0,
  totalInvested: 100,
  activeSynergies: [],
  target: null
}
```

### Enemy

```javascript
{
  type: 'drone',
  hp: 50,
  maxHp: 50,
  speed: 60,
  currentSpeed: 60,
  reward: 10,
  damageToBase: 1,
  dist: 0,
  x: 0,
  y: 0,
  statusEffects: [],
  alive: true
}
```

### Projectile

```javascript
{
  type: 'laser',
  x: 100,
  y: 100,
  target: enemy,
  speed: 400,
  damage: 25,
  splashRadius: 0,
  alive: true
}
```

### GameState

```javascript
{
  map: 1,
  wave: 1,
  lives: 20,
  credits: 200,
  score: 0,
  towers: [],
  enemies: [],
  projectiles: [],
  particles: [],
  selectedTower: null,
  selectedTowerType: 'laser',
  speed: 1,
  combo: { count: 0, multiplier: 1 },
  abilities: {},
  activeEvents: [],
  ranking: []
}
```

---

## 21. Sprints de Implementação

## Fase 1 — MVP Jogável

### Sprint 1 — Fundação

**Objetivo:** criar base do jogo.

- Criar `index.html`.
- Criar Canvas 1280x720.
- Criar game loop.
- Criar tela de menu.
- Criar mapa 1 visual.
- Criar HUD básico.

**Critério de pronto:** tela roda sem erro e renderiza o mapa.

---

### Sprint 2 — Inimigos

**Objetivo:** fazer inimigos andarem pelo caminho.

- Criar dados dos inimigos.
- Criar sistema de caminho.
- Criar spawn manual.
- Criar perda de vida na base.
- Criar barras de vida.

**Critério de pronto:** inimigos percorrem a rota e causam dano na base.

---

### Sprint 3 — Torres e Tiro

**Objetivo:** jogador consegue defender a base.

- Criar seleção de torre.
- Criar posicionamento.
- Criar validação de posição.
- Criar mira automática.
- Criar projéteis.
- Criar dano e morte.
- Criar ganho de créditos.

**Critério de pronto:** torres matam inimigos automaticamente.

---

### Sprint 4 — Upgrade e Venda

**Objetivo:** dar progressão às torres.

- Selecionar torre posicionada.
- Mostrar nível.
- Fazer upgrade até nível 3.
- Fazer venda com reembolso.
- Criar confirmação de venda.
- Criar tela de derrota.

**Critério de pronto:** torre pode evoluir e ser vendida.

---

### Sprint 5 — Sinergias e Preview

**Objetivo:** aumentar estratégia.

- Criar Freezer.
- Criar Plasma.
- Criar sinergias.
- Criar linhas de conexão.
- Criar preview da próxima onda.
- Criar timer entre ondas.

**Critério de pronto:** combinações de torres geram bônus visíveis.

---

### Sprint 6 — Conteúdo e Feedback

**Objetivo:** deixar o MVP mais completo.

- Criar Míssil e EMP.
- Criar Cruzador, Divisor e Curador.
- Criar ondas especiais.
- Criar ranking local.
- Criar partículas.
- Criar dano flutuante.
- Criar combo.
- Criar SFX procedural.

**Critério de pronto:** mapa 1 parece um jogo completo.

---

## Fase 2 — Expansão

### Sprint 7 — Mapa 2

**Objetivo:** adicionar a Nebulosa Vermelha.

- Criar caminho sinuoso.
- Criar visual vermelho/roxo.
- Criar 20 ondas.
- Escalonar vida dos inimigos.
- Adicionar bosses nas ondas 5, 10, 15 e 20.
- Criar ranking separado.

**Critério de pronto:** Mapa 2 é jogável do início ao fim.

---

### Sprint 8 — Habilidades Ativas

**Objetivo:** dar ferramentas especiais ao jogador.

- Criar Q: Bombardeio Orbital.
- Criar W: Pulso EMP.
- Criar E: Escudo.
- Criar cooldowns.
- Criar custos.
- Criar efeitos visuais no HUD.

**Critério de pronto:** habilidades mudam o resultado de uma onda.

---

### Sprint 9 — Eventos Aleatórios

**Objetivo:** aumentar variedade.

- Criar sistema de eventos.
- Criar quatro eventos iniciais.
- Criar banners.
- Integrar efeitos com combate e economia.

**Critério de pronto:** partidas ficam diferentes entre si.

---

## Fase 3 — Endgame

### Sprint 10 — Mapa 3

**Objetivo:** adicionar batalha final.

- Criar caminho em espiral.
- Criar visual preto profundo.
- Criar 25 ondas.
- Aplicar vida +100% e velocidade +25%.
- Criar bosses em múltiplos de 5.

**Critério de pronto:** Mapa 3 é difícil, mas vencível.

---

### Sprint 11 — Bosses Únicos

**Objetivo:** tornar bosses memoráveis.

- Implementar O Devorador.
- Implementar O Multiplicador.
- Implementar A Fênix.
- Implementar A Sombra.
- Implementar O Imperador.
- Criar falas de entrada e derrota.

**Critério de pronto:** cada boss exige estratégia diferente.

---

### Sprint 12 — Last Stand e Pós-Partida

**Objetivo:** melhorar emoção final.

- Criar Last Stand quando base chega a 1 vida.
- Aumentar dano temporariamente.
- Criar análise pós-partida.
- Mostrar estatísticas finais.
- Mostrar bônus recebidos.

**Critério de pronto:** final da partida tem impacto e leitura clara.

---

### Sprint 13 — Conquistas

**Objetivo:** adicionar progressão paralela.

- Criar conquistas.
- Salvar conquistas no localStorage.
- Mostrar conquistas desbloqueadas.
- Exibir progresso no final.

**Critério de pronto:** jogador tem objetivos extras.

---

## Fase 4 — Rejogabilidade

### Sprint 14 — Endless Mode

**Objetivo:** criar modo infinito.

- Gerar ondas dinamicamente.
- Aumentar dificuldade progressivamente.
- Criar ranking separado.
- Criar bônus por sobrevivência.

**Critério de pronto:** jogador pode continuar jogando após os mapas.

---

### Sprint 15 — Daily Challenge

**Objetivo:** criar desafio diário.

- Criar seed diária.
- Gerar ondas fixas por data.
- Criar ranking separado.
- Mostrar data do desafio.

**Critério de pronto:** cada dia gera uma partida específica.

---

### Sprint 16 — Polish Final

**Objetivo:** melhorar apresentação final.

- Melhorar UI.
- Melhorar motion.
- Ajustar balanceamento.
- Corrigir bugs.
- Otimizar performance.
- Criar README final.
- Criar vídeo ou imagens de apresentação.

**Critério de pronto:** projeto pronto para GitHub/apresentação.

---

## 22. Funcionalidades Implementadas no Código Atual

Com base nas últimas versões do projeto, o jogo já possui:

- `index.html` autocontido.
- Canvas 2D.
- Menu principal.
- Mapa 1.
- Mapa 2.
- Mapa 3.
- Endless Mode.
- Desafio Diário.
- Inimigos básicos e avançados.
- Bosses.
- Torres Laser, Plasma, Freezer, Míssil e EMP.
- Upgrade de torres.
- Venda de torres.
- Posicionamento livre.
- Bloqueio de estrada.
- Bloqueio de sobreposição.
- Sinergias.
- Projéteis.
- Partículas.
- Dano flutuante.
- Combo counter.
- Habilidades Q/W/E.
- Eventos aleatórios.
- Ranking local.
- Conquistas.
- Last Stand.
- Botão de próxima fase.
- UI com motion.
- HUD glass/neon.
- Tooltips.
- Suporte básico a reduced motion.

---

## 23. Melhorias Futuras Recomendadas

### Código

- Separar o arquivo único em módulos quando o projeto crescer.
- Criar `balance.js` real.
- Criar `systems/`.
- Criar `entities/`.
- Criar `ui/`.
- Criar `save/`.
- Adicionar comentários JSDoc nas funções principais.
- Padronizar nomes de funções e objetos.
- Criar constantes para números mágicos.

### Gameplay

- Melhorar balanceamento das ondas.
- Criar tutorial interativo.
- Criar opções de dificuldade.
- Criar modo sandbox.
- Criar habilidades desbloqueáveis.
- Criar skins de torre.
- Criar achievements expandidos.

### UI/UX

- Melhorar tela de ranking.
- Criar painel de configurações.
- Adicionar controle de volume.
- Adicionar botão de reset de progresso.
- Melhorar feedback de posição inválida.
- Criar tooltip detalhado de inimigos.
- Criar preview visual da próxima onda.

### Performance

- Implementar object pooling completo.
- Otimizar desenho de range das torres.
- Evitar muitas linhas de sinergia simultâneas.
- Reduzir efeitos em modo reduced motion.
- Criar modo performance.

---

## 24. Critérios Globais de Pronto

Uma feature só deve ser considerada pronta quando:

1. Funciona sem erro no console.
2. Não quebra features anteriores.
3. Mantém FPS aceitável.
4. Tem feedback visual claro.
5. Possui custo/recompensa balanceados.
6. É entendível para o jogador.
7. Está coerente com a identidade visual.
8. Está integrada ao restante do jogo.

---

## 25. Estratégia de Testes

### Testes manuais por sprint

- Abrir o `index.html` no navegador.
- Iniciar uma partida.
- Comprar cada tipo de torre.
- Testar posicionamento válido e inválido.
- Verificar bloqueio da estrada.
- Iniciar ondas.
- Deixar inimigos chegarem na base.
- Matar inimigos.
- Testar upgrade.
- Testar venda.
- Testar sinergias.
- Testar habilidades.
- Testar pausa.
- Testar vitória.
- Testar derrota.
- Verificar ranking.
- Verificar próxima fase.

### Stress test

- Spawnar muitos inimigos.
- Colocar muitas torres.
- Ativar partículas.
- Testar velocidade 2x.
- Verificar FPS.

---

## 26. Estrutura Recomendada do Repositório

Mesmo que a versão atual seja arquivo único, a estrutura ideal futura seria:

```txt
omega-7/
├── index.html
├── README.md
├── GAME_PLAN.md
├── docs/
│   ├── brainstorm.md
│   ├── changelog.md
│   └── tests.md
├── css/
│   └── styles.css
├── js/
│   ├── main.js
│   ├── balance.js
│   ├── state.js
│   ├── core/
│   │   ├── GameLoop.js
│   │   ├── StateMachine.js
│   │   ├── EventBus.js
│   │   └── Pool.js
│   ├── entities/
│   │   ├── Tower.js
│   │   ├── Enemy.js
│   │   ├── Projectile.js
│   │   └── Particle.js
│   ├── systems/
│   │   ├── WaveManager.js
│   │   ├── SpawnSystem.js
│   │   ├── CombatSystem.js
│   │   ├── EconomySystem.js
│   │   ├── SynergyDetector.js
│   │   ├── AbilitySystem.js
│   │   ├── EventSystem.js
│   │   ├── AudioSystem.js
│   │   └── SaveSystem.js
│   ├── ui/
│   │   ├── HUD.js
│   │   ├── Menu.js
│   │   ├── PauseMenu.js
│   │   ├── GameOverScreen.js
│   │   ├── Tutorial.js
│   │   └── Tooltip.js
│   └── utils/
│       ├── math.js
│       ├── input.js
│       └── render.js
├── assets/
└── .cursor/
    └── rules/
        └── omega7-canvas-game.mdc
```

---

## 27. Convenção de Commits

```txt
[game-developer] sistema de ondas implementado
[frontend-specialist] HUD e identidade visual aplicados
[performance-optimizer] object pooling de partículas
[ui-ux-pro-max] motion UI aplicada ao menu
[debugger] correção de posicionamento de torres
[clean-code] organização dos helpers de renderização
[documentation-writer] plano técnico atualizado
```

---

## 28. Checklist Final do Projeto

### Gameplay

- [x] Torres
- [x] Inimigos
- [x] Ondas
- [x] Bosses
- [x] Upgrades
- [x] Venda
- [x] Habilidades
- [x] Eventos
- [x] Ranking
- [x] Conquistas
- [x] Endless
- [x] Daily Challenge

### UI

- [x] Menu
- [x] HUD
- [x] Botões
- [x] Tooltips
- [x] Motion UI
- [x] Tela de vitória
- [x] Tela de derrota
- [x] Botão próxima fase

### Regras

- [x] Não colocar torre em cima de outra
- [x] Pode colocar torre bem próxima
- [x] Não colocar torre na estrada
- [x] Mapas desbloqueáveis
- [x] Ranking separado

### Futuro

- [ ] Tutorial interativo
- [ ] Configurações completas
- [ ] Separação modular do código
- [ ] README final com imagens
- [ ] Vídeo de apresentação
- [ ] Testes documentados

---

## 29. Resumo Executivo

O **Omega-7** evoluiu de um protótipo simples para um Tower Defense espacial completo, com progressão, mapas, bosses, torres variadas, sinergias, habilidades, ranking e UI moderna com motion.

O projeto é forte para apresentação acadêmica porque demonstra:

- lógica de programação;
- organização de sistemas;
- renderização com Canvas;
- controle de estados;
- design de interface;
- balanceamento de jogo;
- persistência local;
- uso de IA no processo criativo e técnico;
- evolução por sprints.

A próxima etapa ideal é fazer uma rodada de polimento:

1. jogar do início ao fim;
2. ajustar balanceamento;
3. corrigir bugs;
4. criar README;
5. gravar vídeo ou capturas;
6. preparar apresentação final.

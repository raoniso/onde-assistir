# Calculadora de Treinos — PWA

App de bolso: cola o treino do treinador e recebe pace alvo, tempo por tiro e FC,
calibrados pela ergoespirometria (26/11/2026). As ancoras sao editaveis no proprio app
(secao "Ancoras do exame") e ficam salvas no aparelho.

## Como publicar (igual ao Onde.Assistir)

### Opcao A - pasta no repo que ja existe (mais facil, zero config)
1. No GitHub, abre o repositorio do Onde.Assistir
2. Add file > Upload files > arrasta TODOS os arquivos desta pasta para uma pasta nova chamada `treinos/`
   (na tela de upload, digita `treinos/` antes do nome pra criar a pasta)
3. Commit. Pronto: o app abre em  https://SEU-USUARIO.github.io/NOME-DO-REPO/treinos/

### Opcao B - repo novo
1. GitHub > New repository > nome: `calc-treinos` > Public > Create
2. Upload de todos os arquivos desta pasta na raiz
3. Settings > Pages > Branch: main / root > Save
4. Em ~1 min: https://SEU-USUARIO.github.io/calc-treinos/

## Instalar no celular
- iPhone (Safari): abre o link > botao Compartilhar > "Adicionar a Tela de Inicio"
- Android (Chrome): abre o link > menu (3 pontos) > "Instalar app"

Funciona offline depois da primeira abertura (service worker com cache).

## Arquivos
- index.html - o app inteiro (HTML+CSS+JS)
- manifest.webmanifest - nome/icone/cores do app instalado
- sw.js - cache offline
- icon-192/512/180.png - icones

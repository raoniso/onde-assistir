# Calculadora de Treinos — PWA

App de bolso: cola o treino do treinador e recebe pace alvo, tempo por tiro e FC,
calibrados pela ergoespirometria (26/11/2026). As ancoras sao editaveis no proprio app
(secao "Ancoras do exame") e ficam salvas no aparelho.

## Instalar no celular
- iPhone (Safari): abre o link > botao Compartilhar > "Adicionar a Tela de Inicio"
- Android (Chrome): abre o link > menu (3 pontos) > "Instalar app"

Funciona offline depois da primeira abertura (service worker com cache).

## Arquivos
- index.html - o app inteiro (HTML+CSS+JS)
- manifest.webmanifest - nome/icone/cores do app instalado
- sw.js - cache offline
- icon-192/512/180.png - icones

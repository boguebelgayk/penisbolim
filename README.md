# Penisbolim

Jogo de pebolim para computador e celular, com manivelas, joysticks e modo online usando o Supabase Realtime.

## Configurar o Supabase

1. Crie um projeto em supabase.com.
2. Abra Project Settings > API (ou o botão Connect) e copie a Project URL e a chave pública (anon ou publishable).
3. Abra o index.html e troque as duas linhas no começo da parte do Supabase:

       const SUPABASE_URL='COLE_AQUI_A_URL_DO_PROJETO';
       const SUPABASE_KEY='COLE_AQUI_A_CHAVE_PUBLICA';

Não é preciso criar tabelas nem rodar SQL: o jogo usa só o Realtime. Se a conexão falhar, confira em Realtime > Settings se o acesso público a canais está permitido.

A chave pública pode ficar no código. Nunca coloque a chave secreta (service_role).

## Jogar

Publique o index.html em qualquer hospedagem estática (GitHub Pages, Netlify) e abra o link. Online: uma pessoa toca em Online e Criar sala e passa o código. A outra toca em Online, digita o código e Entrar.

## Controles

Celular: o joystick move a barra (a barra mais perto da bola é escolhida sozinha). O botão Chutar bate para frente e o botãozinho Trás bate para trás. No modo 2 jogadores, cada lado tem os seus controles e o joystick também troca de barra, empurrando para o lado.

Computador: o mouse move a barra, clique esquerdo bate para frente e o direito para trás. Teclado: W/S move, A/D troca de barra, espaço bate para frente e E para trás. No modo 2 jogadores, o segundo usa as setas, Enter (frente) e Shift (trás).

<h1 align="center">INSERT SOUL 🎮💀</h1>

<p align="center">
  Este é um projeto de jogo 2D desenvolvido em <strong>C</strong>, utilizando a biblioteca <strong>Raylib</strong>.
  O jogo possui uma arquitetura modular, com sua própria engine, sistema de entrada,
  áudio, renderização, física e sistema de scripts para cutscenes.
</p>

<p align="center">
  O projeto segue boas práticas de engenharia de software, com clara separação de responsabilidades,
  documentação e uma estrutura de pastas organizada.
</p>

<hr>

<h2>👥 Equipe</h2>

<p align="center">
<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/gustavocharamba">
        <img src="https://avatars.githubusercontent.com/gustavocharamba" width="100px;" alt="Gustavo Charamba"/><br />
        <sub><b>Gustavo Charamba</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/rafael-smoura">
        <img src="https://avatars.githubusercontent.com/rafael-smoura" width="100px;" alt="Rafael"/><br />
        <sub><b>Rafael</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/luizmiguelbarbosa">
        <img src="https://avatars.githubusercontent.com/luizmiguelbarbosa" width="100px;" alt="Luiz Miguel Barbosa"/><br />
        <sub><b>Luiz Miguel Barbosa</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/miqueias-santos">
        <img src="https://avatars.githubusercontent.com/miqueias-santos" width="100px;" alt="Miqueias Santos"/><br />
        <sub><b>Miqueias Santos</b></sub>
      </a>
    </td>
  </tr>
</table>
</p>

<hr>

<h2>⚙️🛠️ Instalação do Jogo</h2>

<p><strong>Clone o repositório:</strong></p>

<pre>
git clone https://github.com/luizmiguelbarbosa/insert_soul.git
</pre>

<p><strong>Crie um diretório de compilação e compile utilizando o CMake:</strong></p>

<pre>
mkdir build
cd build
cmake ..
cmake --build .
</pre>

<p>Após a compilação, execute o arquivo executável gerado dentro da pasta <code>build</code>.</p>

<hr>

<h2>📂 Estrutura de Pastas</h2>

<h3>Arquitetura das Pastas do Projeto</h3>

<pre>
CMakeLists.txt
README.md
assets/
    arcades/
    shared/
    ui/
build/
    compiled.txt
docs/
    design/
include/
    engine.h
source/
    main.c
    arcade/
        arcade.c
        arcade.h
    audio/
        audio.c
        audio.h
    core/
        engine.c
        engine.h
        logger.c
        memory.c
        memory.h
    game/
        item.c
        npc.c
        physics.c
        physics.h
        player.c
        player.h
    input/
        input.c
        input.h
    render/
        render.c
        render.h
        shaders/
            shader.c
    script/
        bindings/
        lua/
            cutscene/
                dialogues/
                    triggers/
</pre>

<hr>

<h2>📚 Bibliotecas Utilizadas</h2>

<pre>
Raylib
stdio.h
stdlib.h
stdbool.h
math.h
</pre>

<hr>

<div align="center">
  <h1>🌌 Arquitetura do Projeto e Equipe</h1>
  <p><i>Uma exploração do desenvolvimento de uma engine de baixo nível utilizando C.</i></p>
</div>

<hr>

<h2>👥 Distribuição das Tarefas do Projeto</h2>

<table align="center" width="100%">
  <thead>
    <tr>
      <th width="30%">Desenvolvedor</th>
      <th width="70%">Principais Responsabilidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/gustavocharamba"><b>Gustavo Charamba</b></a></td>
      <td>Arquitetura da engine, integração de bibliotecas e revisão do código.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/rafael-smoura"><b>Rafael</b></a></td>
      <td>Sistemas de gameplay: jogador, NPCs, física, itens e design de níveis.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/luizmiguelbarbosa"><b>Luiz Miguel Barbosa</b></a></td>
      <td>Tratamento de entradas, sistema de áudio, integração e loop principal do jogo.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/miqueias-santos"><b>Miqueias Santos</b></a></td>
      <td>Arte, animações, interface e efeitos sonoros.</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>📖 Conceitos Aplicados</h2>

<p>
O projeto aplica conceitos fundamentais e avançados de engenharia de software utilizando a linguagem <strong>C</strong>:
</p>

<ul>
  <li><strong>Desenvolvimento de Engine:</strong> Arquitetura modular e implementação do <i>Loop Principal do Jogo</i>.</li>
  <li><strong>Modelagem de Dados:</strong> Modelagem de entidades utilizando <code>structs</code>.</li>
  <li><strong>Gerenciamento de Baixo Nível:</strong> Gerenciamento manual de memória e separação rigorosa entre arquivos de cabeçalho e código-fonte.</li>
  <li><strong>Pipeline Gráfico:</strong> Controle do pipeline de renderização e implementação de shaders.</li>
  <li><strong>Integração de Sistemas:</strong>
    <ul>
      <li>Tratamento de entradas por teclado, mouse e joystick.</li>
      <li>Física e detecção de colisões.</li>
      <li>Integração com scripts em Lua para automatizar diálogos e cutscenes.</li>
    </ul>
  </li>
</ul>

<hr>

<h2>⚠️ Desafios e Aprendizados</h2>

<p>
O desenvolvimento de uma engine modular em C trouxe diversos desafios técnicos que exigiram soluções robustas:
</p>

<ol>
  <li>
    <strong>Gerenciamento de Memória:</strong>
    Monitoramento contínuo para evitar <i>memory leaks</i> e acessos inválidos,
    utilizando ferramentas de depuração e revisões de código.
  </li>
  <li>
    <strong>Arquitetura Multimódulo:</strong>
    Necessidade de manter dependências claras entre os módulos para evitar inclusões cíclicas.
  </li>
  <li>
    <strong>Interoperabilidade entre C e Lua:</strong>
    Desafio de gerenciar a pilha do Lua para garantir a passagem correta de dados entre a engine e os scripts.
  </li>
  <li>
    <strong>Compilação Multiplataforma:</strong>
    Configuração do <strong>CMake</strong> para garantir que a compilação e o link das bibliotecas externas funcionem corretamente em diferentes ambientes.
  </li>
</ol>

<hr>

<div align="center">
  <p>
    Este projeto fortaleceu conhecimentos em programação de baixo nível,
    desenvolvimento de engines modulares e práticas profissionais de engenharia de software
    em um ambiente de desenvolvimento colaborativo.
  </p>
</div>

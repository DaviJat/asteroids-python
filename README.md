# Asteroids em Python

**Português** | [English](README.en.md)

Versão do clássico jogo Asteroids para o terminal, escrita em Python. Foi meu primeiro projeto PBL na Universidade Estadual de Feira de Santana (UEFS), desenvolvido na disciplina de Algoritmos I.

![Asteroids em execução no terminal](https://user-images.githubusercontent.com/91758001/222742980-643e5b5c-5c63-4e07-8840-1727dabdc011.png)

## Como jogar

| Tecla | Ação |
| --- | --- |
| `←` `→` | Move a nave |
| `Espaço` | Atira |
| `Esc` | Encerra o jogo |

- Cada asteroide destruído vale 10 pontos.
- Só pode haver um projétil na tela por vez.
- O jogo termina quando 10 asteroides passam pela nave ou quando um deles a atinge.
- As cinco melhores pontuações ficam salvas até o jogo ser fechado.

## Como executar

O jogo foi feito para **Windows** e requer Python 3.

1. Instale a biblioteca `keyboard`:

   ```bash
   pip install keyboard
   ```

2. Inicie o jogo:

   ```bash
   python asteroids.py
   ```

3. Aumente a janela do terminal, para que a tela inteira apareça.

No VS Code, você também pode abrir `asteroids.py` com a extensão do Python instalada e usar o botão de execução.

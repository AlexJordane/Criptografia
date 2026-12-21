# Criptografia e Funções Inversas: Da Cifra de César à Aritmética Modular

Conjunto de materiais didáticos, apresentação de aula e aplicações interativas (Web e Python) para o estudo de **Criptografia**, **Funções Inversas**, **Funções Afins** e **Aritmética Modular**, desenvolvido no âmbito do **Instituto Federal do Espírito Santo (Ifes)** — **Licenciatura em Matemática • Educimat**.

A proposta nasceu na sala de aula durante o estudo das funções inversas: codificar uma mensagem equivale a aplicar uma função bijetiva, e decifrá-la significa percorrer o caminho de volta por meio da sua inversa.

## Links de Acesso

- **Página do Projeto (GitHub Pages):** https://alexjordane.github.io/Criptografia/
- **Material de Apoio (PDF):** [Criptografia.pdf](./Criptografia.pdf)
- **Código-fonte LaTeX:** [Criptografia.tex](./Criptografia.tex)
- **Apresentação de Aula (PowerPoint):** [02_Criptografia.pptx](./02_Criptografia.pptx)
- **Aplicações Web Interativas:**
  - **Modo Exploratório (Chave Manual):** https://alexjordane.github.io/Criptografia/cripto.html
  - **Modo Automático (Chave Oculta):** https://alexjordane.github.io/Criptografia/cripto2.html
- **Repositório no GitHub:** https://github.com/AlexJordane/Criptografia/

---

## Material de Apoio e Apresentação de Aula

### 1. Texto de Apoio (`Criptografia.pdf` e `Criptografia.tex`)
Material teórico e metodológico em LaTeX (classe `report`), com referências históricas em notas de rodapé e exemplos passo a passo de criptografia e decriptografia, organizado em quatro capítulos:
1. **Um Passeio pela História da Criptografia:** das cartas de Júlio César e da análise de frequência de Al-Kindi, passando pela Cifra de Vigenère e pela máquina Enigma, até o RSA, AES, curvas elípticas e a criptografia pós-quântica (algoritmo de Shor e reticulados).
2. **Cifra de César (Modelo Letra–Letra):** deslocamento circular no alfabeto de 26 letras, bijeção e exemplos práticos (`ROMA` $\leftrightarrow$ `OLJX` e `CURSO` $\leftrightarrow$ `FXUVR`).
3. **O Modelo Letra–Número do Livro *Força Bruta*:** correspondência de dois algarismos (`A = 11` até `Z = 36`), organização em blocos sem zero inicial e uso de funções afins e suas inversas em $\mathbb{R}$ (`CRIPTO` com $f(x) = 2x + 1$ e `IFES` com $C(x) = 3x - 1$).
4. **O Modelo Letra–Número–Letra ($\bmod\, 26$ e Inverso Multiplicativo):** tabela `A = 0` até `Z = 25`, operação módulo $26$, condição $\operatorname{mdc}(a, 26) = 1$, tabela completa dos $12$ inversos multiplicativos em módulo $26$, tratamento de restos negativos e exemplos resolvidos (`ROMA` $\to$ `FWQG`, `GNSX` $\to$ `ALEX` e `VIDA` $\leftrightarrow$ `ZMNY`).

### 2. Apresentação de Aula (`02_Criptografia.pptx`)
Slides utilizados em sala de aula (60 slides) cobrindo o contexto histórico da comunicação na Roma Antiga, a construção visual da Cifra de César, o modelo letra–número do livro *Força Bruta*, a introdução ao operador módulo ($\bmod\, 26$), o cálculo do inverso multiplicativo e desafios de decodificação.

---

## Fundamento Matemático da Cifra Afim

Cada letra do alfabeto ($A, B, C, \dots, Z$) é associada a um número inteiro de $0$ a $25$.

- **Codificação:** Aplica-se a função afim modular:
  $$C(x) = (ax + b) \bmod 26$$
  em que $a$ e $b$ são números inteiros que compõem a chave da cifra, sendo necessário que $a$ e $26$ sejam primos entre si ($\operatorname{mdc}(a, 26) = 1$).

- **Decodificação:** Aplica-se a função inversa utilizando o inverso multiplicativo $a^{-1} \pmod{26}$ (o inteiro tal que $(a \cdot a^{-1}) \bmod 26 = 1$):
  $$D(y) = a^{-1}(y - b) \bmod 26$$

---

## Aplicações Interativas e Códigos

### 1. Página Inicial (`index.html`)
Portal do projeto que reúne o material de apoio em PDF/LaTeX, os slides de aula e o acesso direto às duas ferramentas web e ao script em Python.

### 2. Cifra Afim com Parâmetros Manuais (`cripto.html`)
Ferramenta voltada para a experimentação pedagógica dos coeficientes:
- Permite escolher manualmente os valores inteiros de $a$ (coprimo com $26$) e $b$.
- Calcula e exibe automaticamente, em tempo real, o inverso multiplicativo $a^{-1} \pmod{26}$.
- Padroniza o texto (remove acentos, espaços e pontuações) e realiza a codificação ou decodificação.

### 3. Codificador com Chave Oculta / Automática (`cripto2.html`)
Ferramenta pensada para dinâmicas em sala de aula de troca rápida de mensagens cifradas sem necessidade de combinar previamente os valores de $a$ e $b$:
- **Ao codificar:** Sorteia aleatoriamente um coeficiente $a$ coprimo com $26$ (positivo ou negativo) e um deslocamento $b$, cifra a mensagem e embute os parâmetros codificados nos **2 primeiros** e nos **2 últimos** caracteres do criptograma.
- **Ao decodificar:** Extrai automaticamente os valores de $a$ e $b$ das extremidades da mensagem cifrada, calcula $a^{-1} \pmod{26}$ e restaura o texto original.

### 4. Script em Python (`cripto.py`)
Implementação em linha de comando (CLI) em Python puro das funções `inverso_multiplicativo`, `codificar` e `decodificar`, voltada para o estudo do algoritmo em atividades integradas de matemática e programação.

**Como executar o script Python:**
```bash
python3 cripto.py
```

**Como compilar o material em LaTeX:**
```bash
pdflatex Criptografia.tex
pdflatex Criptografia.tex
```

---

## Autoria e Licença

- **Autor:** Professor Alex Jordane (Instituto Federal do Espírito Santo — Licenciatura em Matemática • Educimat), em colaboração com Inteligência Artificial (Gemini).
- **Licença:** Esta obra está licenciada sob uma Licença **Creative Commons Atribuição-NãoComercial-SemDerivações 4.0 Internacional (CC BY-NC-ND 4.0)**. O compartilhamento e a reprodução deste material são permitidos para fins didáticos, desde que citadas a fonte e a autoria.

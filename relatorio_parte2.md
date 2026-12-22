# Relatório Síntese: partes a acrescentar

As secções seguintes ficam entre "Cenários de Posicionamento e Movimento" e "Integração com o Modelo Acústico".

## Codificação em Ambisonics de 1.ª Ordem

Usa-se o Formato B na convenção FuMa, com os canais pela ordem $W$, $X$, $Y$, $Z$. O referencial é o da secção anterior: o ouvinte está na origem, o eixo $x$ aponta para a frente e o eixo $y$ para a esquerda. Uma componente com sinal $y[n]$, azimute $\theta[n]$ e elevação $\phi$ codifica-se como

$$\begin{bmatrix} W \\ X \\ Y \\ Z \end{bmatrix} = y[n]\begin{bmatrix} 1/\sqrt{2} \\ \cos\theta\cos\phi \\ \sin\theta\cos\phi \\ \sin\phi \end{bmatrix}.$$

Todas as fontes e imagens estão no plano horizontal, por isso $\phi = 0$ e $Z = 0$, e fica $W = y/\sqrt{2}$, $X = y\cos\theta$ e $Y = y\sin\theta$.

A distância $r$ de cada fonte ou imagem entra na codificação através do ganho $1/d$ e do atraso $d\,F_s/c$, aplicados ao sinal antes de ser codificado, como no modelo acústico. O azimute é o da direção de chegada ao ouvinte: o da fonte, para a onda direta, e o da fonte-imagem, para cada reflexão válida.

A codificação é linear, por isso o Formato B da mistura é a soma dos Formatos B de todas as componentes. O movimento das fontes é tratado nesta fase. O azimute $\theta[n]$ muda a cada amostra e a codificação só precisa de multiplicações por $\cos\theta[n]$ e $\sin\theta[n]$. Como o ângulo só entra por estas funções, o salto de $\pm 180°$ do azimute não tem efeito.

### Campo reverberante

O campo reverberante não tem direção. Se fosse codificado só em $W$, todos os altifalantes receberiam o mesmo sinal em fase e, nos auscultadores, os dois ouvidos ficariam correlacionados, e o som pareceria vir de dentro da cabeça. Por isso, o sinal do reverberador passa por $K = 4$ cadeias de três filtros *All-Pass*,

$$H_{ap}(z) = \frac{-a + z^{-N}}{1 - a\,z^{-N}}, \qquad a = 0{,}6,$$

com atrasos $N$ diferentes em cada cadeia: $2{,}3$, $5{,}9$ e $11{,}3$ ms na primeira, $3{,}1$, $7{,}1$ e $13{,}7$ ms na segunda, $3{,}7$, $8{,}3$ e $15{,}1$ ms na terceira e $4{,}1$, $9{,}7$ e $17{,}3$ ms na quarta. O filtro não altera o espetro de amplitude e as quatro cadeias produzem sinais descorrelacionados. Medida com ruído branco, a correlação máxima entre dois deles é $0{,}05$. Cada sinal é multiplicado por $1/\sqrt{K}$, para a energia total ficar igual à do reverberador, e é codificado num azimute fixo: $0°$, $90°$, $180°$ e $270°$.

## Matriz de Descodificação para os 8 Altifalantes

Os 8 altifalantes estão num anel horizontal, espaçados de $45°$. O altifalante $i$ está no ângulo $\varphi_i = 45°\,(i - 1)$, com $i = 1, \dots, 8$. O altifalante $1$ está à frente e os outros seguem o sentido anti-horário, como o azimute. Os ângulos são um parâmetro do código, por isso outra numeração ou disposição da sala obriga só a mudar essa lista.

O descodificador é de projeção (*sampling*). O sinal do altifalante $i$ é

$$L_i = c\left(\sqrt{2}\,W + 2g_1\left[X\cos\varphi_i + Y\sin\varphi_i\right]\right).$$

O canal $Z$ não é usado, porque os altifalantes estão no plano horizontal. Em forma matricial, $\mathbf{L} = \mathbf{D}\,[W\;X\;Y\;Z]^T$, com

$$\mathbf{D}_i = c\,\bigl[\sqrt{2},\; 2g_1\cos\varphi_i,\; 2g_1\sin\varphi_i,\; 0\bigr].$$

O fator $\sqrt{2}$ compensa o ganho de $1/\sqrt{2}$ do canal $W$ na convenção FuMa. Para uma onda plana de azimute $\theta$ e sinal $y$, $L_i = c\,y\,\bigl(1 + 2g_1\cos(\theta - \varphi_i)\bigr)$: cada altifalante tem um padrão direcional centrado no seu ângulo $\varphi_i$.

O parâmetro $g_1$ pondera a parte direcional e define o critério de descodificação:

- $g_1 = 1$ (*basic*): maximiza a localização nas baixas frequências, mas o altifalante oposto à fonte recebe um sinal ligeiramente fora de fase.
- $g_1 = \frac{\sqrt{2}}{2}$ (*max-rE*): é o usado por omissão. É o mais recomendado para salas e altas frequências e reduz o lóbulo negativo do lado oposto.
- $g_1 = 0{,}5$ (*in-phase*): padrão cardioide, sem sinais em fase invertida.

O guia usa $c = 1/8$, que mantém a soma dos 8 sinais igual ao sinal da fonte. Aqui usa-se $c = 1/\sqrt{8\,(1 + 2g_1^2)}$, que dá $\sum_i L_i^2 = y^2$: a energia total é constante e não depende de $\theta$ nem de $g_1$, por isso mudar de descodificador não muda a intensidade. As duas escolhas diferem só por um fator global ($2$ no *max-rE*), que a normalização final elimina. Com $c = 1/8$ e $g_1 = 1$ obtém-se a matriz do guia.

Para o *max-rE*, $c = 1/4$ e $\sqrt{2}\,c = 2g_1 c = \sqrt{2}/4$, pelo que

$$\mathbf{D} = \frac{\sqrt{2}}{4}\begin{bmatrix} 1 & 1 & 0 & 0 \\ 1 & \frac{\sqrt{2}}{2} & \frac{\sqrt{2}}{2} & 0 \\ 1 & 0 & 1 & 0 \\ 1 & -\frac{\sqrt{2}}{2} & \frac{\sqrt{2}}{2} & 0 \\ 1 & -1 & 0 & 0 \\ 1 & -\frac{\sqrt{2}}{2} & -\frac{\sqrt{2}}{2} & 0 \\ 1 & 0 & -1 & 0 \\ 1 & \frac{\sqrt{2}}{2} & -\frac{\sqrt{2}}{2} & 0 \end{bmatrix},$$

com as linhas ordenadas de $L_1$ ($0°$) a $L_8$ ($315°$). Para um sinal $y = 1$, cada altifalante tem o ganho máximo $c\,(1 + 2g_1) = 0{,}60$ quando a fonte está no seu ângulo e o mínimo $c\,(1 - 2g_1) = -0{,}10$ no lado oposto. A soma $\sum_i L_i^2$, medida para $\theta$ de $0°$ a $360°$, é constante e igual a $1{,}0000$.

## Descodificação Binaural

Para os auscultadores usam-se altifalantes virtuais. Os 8 sinais $L_i$ da secção anterior são convoluídos com o par de respostas impulsionais do ângulo $\varphi_i$ e somados:

$$\text{Left}[n] = \sum_{i=1}^{8} L_i[n] * \text{HRIR}_L(\varphi_i), \qquad \text{Right}[n] = \sum_{i=1}^{8} L_i[n] * \text{HRIR}_R(\varphi_i).$$

A base de HRTF tem os azimutes de $5°$ em $5°$ no plano horizontal, só para a direita ($0°$ a $180°$), e cada resposta é convertida para a frequência de amostragem de $48$ kHz. Para um altifalante à esquerda ($\varphi_i > 0$) usa-se a resposta do ângulo simétrico com os ouvidos trocados. Os ângulos $\varphi_i$ são múltiplos de $5°$, pelo que não há aproximação.

Como $\mathbf{L} = \mathbf{D}\,\mathbf{B}$ é linear, o resultado é igual a aplicar as respostas impulsionais aos canais do Formato B,

$$\text{Left}[n] = \sum_{c} B_c[n] * H_c^{L}, \qquad H_c^{L} = \sum_{i=1}^{8} D_{ic}\,\text{HRIR}_L(\varphi_i),$$

e de forma análoga para o ouvido direito. Assim bastam 3 convoluções por ouvido (os canais $W$, $X$ e $Y$) em vez de 16. As duas formas dão o mesmo resultado, com um erro máximo de $10^{-16}$.

Todo o movimento das fontes é tratado no domínio *Ambisonics*, com multiplicações por $\cos\theta[n]$ e $\sin\theta[n]$, e as respostas impulsionais são fixas. Não há HRTF variáveis no tempo, por isso não surgem *clicks* nem descontinuidades de fase.

---

Na secção "Integração com o Modelo Acústico", o último parágrafo passa a ser:

O campo reverberante é comum a todas as fontes. O reverberador de Schroeder do modelo acústico recebe a soma das ondas diretas atrasadas, sem a atenuação $1/d$, porque a energia do campo reverberante não depende da distância da fonte. A sua saída segue para a codificação como quatro sinais descorrelacionados em azimutes fixos, como descrito atrás. Num espaço aberto, só existe a onda direta.

O processamento de cada cenário segue estes passos:

1. Cada pista sem *mute* gera a onda direta e as reflexões válidas, com o atraso e o ganho de cada uma.
2. As ondas diretas atrasadas somam-se e passam pelo reverberador.
3. Cada onda direta e cada reflexão é codificada em Formato B com o seu azimute, e o campo reverberante com os quatro sinais descorrelacionados. O Formato B da mistura é a soma de todos.
4. A matriz $\mathbf{D}$ descodifica para os 8 altifalantes, e as respostas impulsionais dos altifalantes virtuais descodificam para os auscultadores.
5. Cada saída é normalizada pelo pico ($0{,}99$), com um fator comum a todos os canais para manter o balanço espacial, e gravada em *WAV* de $16$ bit a $48$ kHz. No ficheiro de $8$ canais, os altifalantes $1$ a $8$ ficam nos canais $1$ a $8$.

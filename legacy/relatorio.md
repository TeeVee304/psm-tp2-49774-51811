# Relatório Síntese
`49774`: Francisco Valentim | `51811`: Bruno Pereira

## Formulação Geométrica dos Biombos

O ouvinte está na origem, com o eixo $x$ para a frente e o eixo $y$ para a esquerda. O azimute $\theta$ mede-se a partir do eixo $x$, no sentido anti-horário. As fontes e o ouvinte estão à mesma altura, dentro da altura dos biombos, pelo que o modelo usa só o plano horizontal.

Cada biombo é um segmento de largura $W = 4$ m, definido pelo centro $\mathbf{c}$ e pela orientação $\alpha$ face ao eixo $x$. O vetor $\mathbf{u} = (\cos\alpha, \sin\alpha)$ é paralelo ao biombo. O vetor $\mathbf{v} = (-\sin\alpha, \cos\alpha)$ é normal ao biombo. Os biombos estão a $90°$, $0°$ e $30°$ do eixo $x$. O terceiro é oblíquo face aos eixos.

As primeiras reflexões calculam-se pelo Método das Imagens. A fonte $\mathbf{s}$ está à distância $a = (\mathbf{s} - \mathbf{c})\cdot\mathbf{v}$ do plano do biombo. O ouvinte está à distância $b = -\mathbf{c}\cdot\mathbf{v}$ desse plano. A fonte-imagem é simétrica da fonte em relação ao plano:

$$\mathbf{s}' = \mathbf{s} - 2a\,\mathbf{v}.$$

O ponto de reflexão é a interseção do segmento entre o ouvinte e $\mathbf{s}'$ com o plano do biombo:

$$\mathbf{p} = \left(1 - \frac{a}{a + b}\right)\mathbf{s}'.$$

A reflexão é válida se a fonte e o ouvinte estiverem do mesmo lado do biombo, $ab > 0$, e se o ponto de reflexão ficar dentro da largura do biombo, $|(\mathbf{p} - \mathbf{c})\cdot\mathbf{u}| \le W/2$. Cada reflexão válida calcula-se como uma onda direta vinda de $\mathbf{s}'$, à distância $d = \|\mathbf{s}'\|$. Considera-se que os biombos não absorvem energia.

Com fontes em movimento, estas grandezas calculam-se amostra a amostra. Quando uma reflexão aparece ou desaparece, o seu ganho varia gradualmente durante $50$ ms, para não haver *clicks*.

## Matriz de Descodificação para os 8 Altifalantes

Cada componente $y[n]$, com azimute $\theta[n]$, codifica-se no Formato B, na convenção FuMa: $W = y/\sqrt{2}$, $X = y\cos\theta$, $Y = y\sin\theta$ e $Z = 0$. O canal $Z$ é nulo, porque o modelo usa só o plano horizontal.

Os $8$ altifalantes estão nos azimutes $\varphi_i = 45°\,(i - 1)$, com $i = 1, \dots, 8$. O altifalante $1$ fica à frente, e a numeração segue o sentido anti-horário. A descodificação é por projeção:

$$L_i = \frac{1}{8}\left(\sqrt{2}\,W + 2g_1\left[X\cos\varphi_i + Y\sin\varphi_i\right]\right).$$

O fator $\sqrt{2}$ compensa o ganho $1/\sqrt{2}$ do canal $W$. O ganho $g_1$ define o tipo de descodificação: $1$ na básica, $\sqrt{2}/2$ na *max-rE* e $0{,}5$ na *in-phase*. Usa-se a *max-rE*, recomendada para salas. Com $2g_1 = \sqrt{2}$, a matriz de descodificação fica

$$\begin{bmatrix} L_1 \\ L_2 \\ L_3 \\ L_4 \\ L_5 \\ L_6 \\ L_7 \\ L_8 \end{bmatrix} = \frac{\sqrt{2}}{8}\begin{bmatrix} 1 & 1 & 0 & 0 \\ 1 & \frac{\sqrt{2}}{2} & \frac{\sqrt{2}}{2} & 0 \\ 1 & 0 & 1 & 0 \\ 1 & -\frac{\sqrt{2}}{2} & \frac{\sqrt{2}}{2} & 0 \\ 1 & -1 & 0 & 0 \\ 1 & -\frac{\sqrt{2}}{2} & -\frac{\sqrt{2}}{2} & 0 \\ 1 & 0 & -1 & 0 \\ 1 & \frac{\sqrt{2}}{2} & -\frac{\sqrt{2}}{2} & 0 \end{bmatrix}\begin{bmatrix} W \\ X \\ Y \\ Z \end{bmatrix}.$$

Para uma fonte à frente, com $y = 1$, o altifalante $1$ recebe o ganho $0{,}30$ e o altifalante $5$, oposto, recebe $-0{,}05$. Os azimutes dos altifalantes são um parâmetro do código. Outra disposição da sala só obriga a mudar esse parâmetro.

Nos auscultadores, os $8$ altifalantes são virtuais. Cada $L_i$ passa pelo par de HRTF do azimute $\varphi_i$, e os resultados somam-se em cada ouvido. As HRTF são fixas, por isso o movimento das fontes não cria descontinuidades.

## Integração com o Modelo Acústico

Cada pista da orquestra é uma fonte. As pistas com *mute* não entram na simulação. Uma pista também pode ficar em silêncio só em certos intervalos de tempo, com transições graduais de $50$ ms. Cada uma das restantes gera a onda direta e as reflexões válidas, com o atraso $d\,F_s/c$ e o ganho $1/d$. Cada componente segue para a codificação *Ambisonics* com o seu azimute $\theta[n]$.

Numa fonte em movimento, o atraso $d[n]\,F_s/c$ varia de amostra para amostra e deixa de ser inteiro. O sinal atrasado obtém-se por interpolação linear entre as amostras vizinhas. Este atraso variável produz o efeito Doppler.

No centro, o ganho $1/d$ seria infinito e o azimute ficaria indefinido. Por isso, as trajetórias passam a $9$ cm do centro, metade dos $18$ cm entre ouvidos. A distância nunca desce abaixo de $0{,}09$ m.

O campo reverberante é comum a todas as fontes. O reverberador de Schroeder recebe a soma das ondas diretas atrasadas, sem a atenuação $1/d$, porque a energia do campo reverberante não depende da distância da fonte. Para ser difuso, chega de $8$ direções espaçadas de $45°$, cada uma com $1/8$ da energia. Em cada direção, os atrasos dos *Comb* têm mais $25$ amostras do que na anterior, o que descorrela as direções. Num espaço aberto, só existe a onda direta.

As componentes codificam-se no Formato B, e a mistura é a soma de todas. A matriz de descodificação gera os $8$ sinais dos altifalantes, que os altifalantes virtuais convertem nos $2$ sinais dos auscultadores. Cada saída é normalizada pelo pico, com um fator comum a todos os canais, e gravada em *WAV* de $16$ bits a $48$ kHz.

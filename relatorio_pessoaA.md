## Formulação Geométrica dos Biombos

O ouvinte está na origem, com o eixo $x$ para a frente e o eixo $y$ para a esquerda. O azimute $\theta$ mede-se a partir do eixo $x$, no sentido anti-horário. As fontes e o ouvinte estão à mesma altura, dentro da altura dos biombos, pelo que o modelo usa só o plano horizontal.

Cada biombo é um segmento de largura $W = 4$ m, definido pelo centro $\mathbf{c}$ e pela orientação $\varphi$ face ao eixo $x$. O vetor $\mathbf{u} = (\cos\varphi, \sin\varphi)$ é paralelo ao biombo. O vetor $\mathbf{v} = (-\sin\varphi, \cos\varphi)$ é normal ao biombo. Os biombos estão a $90°$, $0°$ e $30°$ do eixo $x$. O terceiro é oblíquo face aos eixos.

As primeiras reflexões calculam-se pelo Método das Imagens. A fonte $\mathbf{s}$ está à distância $a = (\mathbf{s} - \mathbf{c})\cdot\mathbf{v}$ do plano do biombo. O ouvinte está à distância $b = -\mathbf{c}\cdot\mathbf{v}$ desse plano. A fonte-imagem é simétrica da fonte em relação ao plano:

$$\mathbf{s}' = \mathbf{s} - 2a\,\mathbf{v}.$$

O ponto de reflexão é a interseção do segmento entre o ouvinte e $\mathbf{s}'$ com o plano do biombo:

$$\mathbf{p} = \left(1 - \frac{a}{a + b}\right)\mathbf{s}'.$$

A reflexão é válida se a fonte e o ouvinte estiverem do mesmo lado do biombo, $ab > 0$, e se o ponto de reflexão ficar dentro da largura do biombo, $|(\mathbf{p} - \mathbf{c})\cdot\mathbf{u}| \le W/2$. Cada reflexão válida calcula-se como uma onda direta vinda de $\mathbf{s}'$, à distância $d = \|\mathbf{s}'\|$. Considera-se que os biombos não absorvem energia.

Com fontes em movimento, estas grandezas calculam-se amostra a amostra. Quando uma reflexão aparece ou desaparece, o seu ganho varia gradualmente durante $50$ ms, para não haver *clicks*.

## Integração com o Modelo Acústico

Cada pista da orquestra é uma fonte. As pistas com *mute* não entram na simulação. Cada uma das restantes gera a onda direta e as reflexões válidas, com o atraso $d\,F_s/c$ e o ganho $1/d$. Cada componente segue para a codificação *Ambisonics* com o seu azimute $\theta[n]$.

Numa fonte em movimento, o atraso $d[n]\,F_s/c$ varia de amostra para amostra e deixa de ser inteiro. O sinal atrasado obtém-se por interpolação linear entre as amostras vizinhas. Este atraso variável produz o efeito Doppler.

No centro, o ganho $1/d$ seria infinito e o azimute ficaria indefinido. Por isso, as trajetórias passam a $9$ cm do centro, metade dos $18$ cm entre ouvidos. A distância nunca desce abaixo de $0{,}09$ m.

O campo reverberante é comum a todas as fontes. O reverberador de Schroeder recebe a soma das ondas diretas atrasadas, sem a atenuação $1/d$, porque a energia do campo reverberante não depende da distância da fonte. Para ser difuso, chega de $8$ direções espaçadas de $45°$, cada uma com $1/8$ da energia. Em cada direção, os atrasos dos *Comb* têm mais $25$ amostras do que na anterior, o que descorrela as direções. Num espaço aberto, só existe a onda direta.

# Relatório Síntese: Biombos, Cenários e Integração

## Formulação Geométrica dos Biombos

O ouvinte está na origem, com o eixo $x$ para a frente e o eixo $y$ para a esquerda. O azimute $\theta$ mede-se a partir do eixo $x$, no sentido anti-horário. As fontes e o ouvinte estão à mesma altura, dentro da altura dos biombos, pelo que o modelo usa só o plano horizontal.

Cada biombo é um segmento de largura $W = 4$ m, definido pelo centro $\mathbf{c}$ e pela orientação $\varphi$ face ao eixo $x$. O vetor $\mathbf{u} = (\cos\varphi, \sin\varphi)$ é paralelo ao biombo. O vetor $\mathbf{v} = (-\sin\varphi, \cos\varphi)$ é normal ao biombo. Os biombos estão a $90°$, $0°$ e $30°$ do eixo $x$. O terceiro é oblíquo face aos eixos.

As primeiras reflexões calculam-se pelo Método das Imagens. A fonte $\mathbf{s}$ está à distância $a = (\mathbf{s} - \mathbf{c})\cdot\mathbf{v}$ do plano do biombo. O ouvinte está à distância $b = -\mathbf{c}\cdot\mathbf{v}$ desse plano. A fonte-imagem é simétrica da fonte em relação ao plano:

$$\mathbf{s}' = \mathbf{s} - 2a\,\mathbf{v}.$$

O ponto de reflexão é a interseção do segmento entre o ouvinte e $\mathbf{s}'$ com o plano do biombo:

$$\mathbf{p} = \left(1 - \frac{a}{a + b}\right)\mathbf{s}'.$$

A reflexão é válida se a fonte e o ouvinte estiverem do mesmo lado do biombo, $ab > 0$, e se o ponto de reflexão ficar dentro da largura do biombo, $|(\mathbf{p} - \mathbf{c})\cdot\mathbf{u}| \le W/2$. Cada reflexão válida calcula-se como uma onda direta vinda de $\mathbf{s}'$, à distância $d = \|\mathbf{s}'\|$. O atraso é de $d\,F_s/c$ amostras. O ganho é $1/d$. O azimute é o da direção de $\mathbf{s}'$. Considera-se que os biombos não absorvem energia.

Com fontes em movimento, estas grandezas calculam-se amostra a amostra. Quando uma reflexão aparece ou desaparece, o seu ganho varia numa rampa de $50$ ms, para não haver *clicks*.

## Cenários de Posicionamento e Movimento

No cenário A, as dez pistas ficam à frente do ouvinte. Estão todas à distância crítica $D_c = 5$ m, onde a onda direta e o campo reverberante têm a mesma intensidade. Espaçam-se de $10°$ numa abertura de $90°$. Esta abertura abrange os três altifalantes frontais, a $-45°$, $0°$ e $45°$.

No cenário B, as pistas espaçam-se de $36°$ em $360°$. Cada pista tem a sua distância ao ouvinte.

O cenário C põe algumas fontes do cenário A em movimento. Cada trajetória tem velocidade radial $v$ e velocidade angular $\omega$ constantes:

$$r(t) = r_0 + v\,t, \qquad \theta(t) = \theta_0 + \omega\,t.$$

Com $v = 0$, o movimento é circular. Com $\omega = 0$, a fonte aproxima-se ou afasta-se em linha reta. Quando $r$ passa por zero, a fonte passa pelo centro para o lado oposto. O primeiro violino dá uma volta ao ouvinte a cada $10$ s. A flauta atravessa o espaço da esquerda para a direita a $1$ m/s. Passa pelo centro aos $10$ s.

No centro, o ganho $1/d$ seria infinito, porque $d = 0$. O azimute também ficaria indefinido. Por isso, cada trajetória desloca-se $9$ cm para o lado, metade dos $18$ cm entre ouvidos. A distância nunca desce abaixo de $0{,}09$ m. O azimute roda de forma contínua. Uma fonte parada a menos de $9$ cm do centro fica à distância de $9$ cm.

O atraso variável produz o efeito Doppler sem cálculo adicional.

## Integração com o Modelo Acústico

As pistas com *mute* não entram na simulação. Cada uma das restantes gera a onda direta e as reflexões válidas. Cada componente segue para a codificação *Ambisonics* com o sinal já atrasado e atenuado e com o seu azimute $\theta[n]$.

Como a posição pode variar no tempo, o atraso $d[n]\,F_s/c$ não é inteiro. O sinal atrasado obtém-se por interpolação linear entre as amostras vizinhas, o que evita descontinuidades nas fontes em movimento.

O campo reverberante é comum a todas as fontes. Como não tem direção, segue para a codificação sem azimute. O reverberador de Schroeder do modelo acústico recebe a soma das ondas diretas atrasadas, sem a atenuação $1/d$, porque a energia do campo reverberante não depende da distância da fonte. Num espaço aberto, só existe a onda direta.

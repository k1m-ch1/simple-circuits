![generic NE555 astable circuit](./schematic/schematic.svg)

In this typical NE555 astable timer configuration, the on period and off period can be determined as such.

Remember that as a black box, we can think of the behavior of the 555 timer as such:

- when the voltage of the *trigger* pin falls below $\frac{V_{cc}}{3}$, it will cause the output $Q$ to be HIGH, and because we're feeding $\bar{Q}$ into the transistor which pulls the *discharge* pin to ground, it would mean that the *discarge* pin would be in a high impedance state (thus, allowing our capacitor to charge up through the path *VCC* -> $R_1$ -> $R_2$ -> $C$ -> *GND*). Note: we assume that the *threshold* pin isn't greater than $\frac{2V_{cc}}{3}$, otherwise, undefined behavior will happen
- when the voltage of the *threshold* pin is greater than $\frac{2V_{cc}}{3}$, it would cause the output $Q$ to be LOW, which then causes $\bar{Q}$ to be HIGH, thus, pulling the *discharge* pin to ground (assume that the *trigger* pin isn't less than $\frac{1V_{cc}}{3}$, otherwise, undefined behavior will happen)

Let's first derive the first order $RC$ circuit to analyze the timing

Suppose that we have a first order circuit where we have:

$$
v_i(t) = v_c(t) + v_r(t)
$$

We know $v_r(t) = i(t)R = \dot{q}(t) R = CR \dot{v_c}(t)$

Thus:

$$
v_i(t) =  v_c(t) + CR \dot{v_c}(t)
$$

Let's solve it for the specific case that $v_i(t) = v_i u(t)$ where $u(t)$ is the unit step function.

Applying the Laplace transform for both sides:

$$
\frac{v_i}{s} = V_c(s) + CR (sV_c(s) - v_c(0))
$$

Solving for $V_c(s)$:

$$
\frac{v_i}{s} + CR v_c(0) = V_c(s) (1 + CR s)
$$

$$
v_i + sCR v_c(0) = s V_c(s) (1 + CR s)
$$

$$
v_i(1 + \frac{sCR}{v_i} v_c(0)) = s V_c(s) (1 + CR s)
$$

$$
v_i(1 + CRs - CRs + \frac{sCR}{v_i} v_c(0)) = s V_c(s) (1 + CRs)
$$

$$
v_i(1 + CRs) + v_i (\frac{sCR}{v_i} v_c(0) - CRs) = s V_c(s) (1 + CRs)
$$

$$
V_c(s) = \frac{v_i}{s} + v_i CR \frac{(\frac{v_c(0)}{v_i} - 1)}{1 + CRs}
$$

$$
V_c(s) = \frac{v_i}{s} + v_i\frac{(\frac{v_c(0)}{v_i} - 1)}{s - \frac{1}{RC}}
$$

Now applying the inverse Laplace transform:

$$
v_c(t) = v_i u(t) + v_i (\frac{v_c(0)}{v_i} - 1) e^{- \frac{1}{RC} t}
$$

Restricting the domain $t \geq 0$, will give us:

$$
v_c(t) = v_i + v_i (\frac{v_c(0)}{v_i} - 1) e^{- \frac{1}{RC}t}
$$

Because when charging, we charge the capacitor through $R_1$, $R_2$ and $C$, we're going to have a time constant:

$$
\tau = (R_1 + R_2)C
$$

Thus, in order to charge the capacitor from $\frac{V_{cc}}{3}$ to $\frac{2V_{cc}}{3}$ (this is the time it takes to say on) it would then take:

$$
v_c(T_{on}) = \frac{2V_{cc}}{3} = V_{cc}(1 + (\frac{1}{3} - 1)e^{- \frac{1}{RC} T_{on}})
$$

Which means that:

$$
\frac{2}{3} = 1 - \frac{2}{3} e^{- \frac{T_{on}}{RC}}
$$

$$
\frac{1}{2} = e^{- \frac{T_on}{RC}}
$$

$$
T_{on} = RC\ln (2)
$$

In our case $R = (R_1 + R_2)$ (although, we can modify it later to make the timing a little bit more desirable)

Meaning, in this case:

$$
T_{on} = (R_1 + R_2)C\ln(2)
$$

For the discharge period, we simply take the same equation, but state that $v_i = 0$, while stating that the initial conditions starts with $v_c(0) = \frac{2}{3}V_{cc}$.

$$
v_c(t) = v_i + (v_c(0) - v_i) e^{- \frac{1}{RC} t}
$$

By setting $v_i = 0$:

$$
v_c(t) = v_c(0) e^{- \frac{1}{RC}}
$$

$$
v_c(T_{off}) = \frac{1 V_{cc}}{3} = \frac{2 V_{cc}}{3} e^{- \frac{1}{RC} T_{off}}
$$

$$
\frac{1}{2} = e^{-\frac{1}{RC} T_{off}}
$$

$$
T_{off} = RC \ln(2)
$$

But in this case, we actually discharge it through only $R_2$, meaning:

$$
T_{off} = R_2 C \ln(2)
$$

Which is kinda asymmetric

But using this configuration, let's say that we want a constant frequency. That is to say, we want:

$$
T = T_{on} + T_{off}
$$

Where $T$ is some constant.

This means that we want:

$$
T = \ln 2 ((R_1 + R_2) C + R_2 C)
$$

$$
T = \ln 2 C (R_1 + 2 R_2)
$$

To remain constant.

I'm not completely sure how you could preserve this relationship. A simple potentiometer makes $R_1 + R_2$ constant, but for this, the only way I can think of is to have a potentiometer whose knob is attached to the control potentiometer, to get another $R_2$ path.

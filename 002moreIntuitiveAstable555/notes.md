![more flexible Astable 555 timer](./schematic/schematic.svg)

So remember that during the charging phase, we output $Q = 1$, and during the discharging phase, we output $Q = 0$, and the period at which we maintain each state is determined by the resistance. 

$$
T_{on} = \ln (2) (R_1 + R_2) C
$$

and

$$
T_{off} = \ln (2) R_2 C
$$

Now this is a little strange to work with, because it's kinda asymmetrical. Moreover, notice that for all values of $R_1$ and $R_2$ (greater than 0 obviously), $T_{on} > T_{off}$.

If we were to put a voltage divider, where one side is $R_1$ and the other side is $R_2$, notice that sure, $R_1 + R_2$ remains constant, thus, $T_{on}$ remains constant, however, $T_{off}$ would be the one that varies such that not only is the frequency changing, the duty cycle changes with it also (the duty cycle and frequency is coupled and hard to work with).

Thus, the idea is that we use diodes as a valve to separate what it means to charge, what it means to discharge, thus adding an extra degree of freedom to give us more control.

With an ideal diode:

$$
T_{on} = \ln(2) (R_1 + R_2) C
$$

While $T_{off}$:

$$
T_{off} = \ln (2) R_3 C
$$

But things also gets a little weird if you assume a constant voltage drop. Let's see how we can deal with that.

For simplicity, it just makes sense to use the same diode. Thus, let's say that the voltage drop across the diode is going to be a constant $v_d$ (assuming that $V_{cc}$ is high enough to saturate the diode, or whatever the right jargon is)

So what you'd do is say, instead of charging your capacitor with $V_{cc}$, you charge it with $V_{cc} - v_d$, because, I think the voltage drop placement doesn't matter too much?

Using:

$$
v_c(t) = v_i + (v_c(0) - v_i) e^{- \frac{1}{RC}t}
$$

Let's say that we're charging the diode, but actually, we'll still charge it to $\frac{2}{3} V_{cc}$, from $\frac{1}{3} V_{cc}$.

$$
v_c(T_{on}) = \frac{2}{3} V_{cc} = V_{cc} - v_d + (\frac{1}{3}V_{cc} - (V_{cc} - v_d)) e^{- \frac{1}{RC} T_{on}}
$$

$$
\frac{2}{3} V_{cc} = V_{cc} - v_d + (v_d - \frac{2}{3}V_{cc})) e^{- \frac{1}{RC} T_{on}}
$$

$$
\frac{1V_{cc}}{3} - v_d = (\frac{2}{3} V_{cc} - v_d) e^{-\frac{1}{RC} T_{on}}
$$

$$
\frac{V_{cc} - 3 v_d}{2 V_{cc} - 3v_d} = e^{-\frac{1}{RC} T_{on}}
$$

$$
T_{on} = - RC \ln (\frac{V_{cc} - 3 v_d}{2 V_{cc} - 3v_d})
$$

$$
T_{on} = RC \ln (\frac{2 V_{cc} - 3v_d}{V_{cc} - 3 v_d})
$$

Because we're charging through $R = R_1 + R_2$:

$$
T_{on} = (R_1 + R_2) C \ln (\frac{2 V_{cc} - 3v_d}{V_{cc} - 3 v_d})
$$

The strange thing now is that the timing is dependent on the $V_{cc}$ and $v_d$ also (which perhaps isn't an issue if we specify the voltage exactly). Also, I think we need to specify that $v_d < \frac{1}{3} V_{cc}$, otherwise, we wouldn't even be able to reach that threshold voltage.

Similarly, for the capacitor discharging equation, we'll have to discharge it until the capacitor voltage is below $\frac{1}{3}V_{cc}$, however, we discharge while making it seem as if we're still applying a constant voltage source of $v_d$ (because of the diode)

$$
v_c(t) = v_i + (v_c(0) - v_i) e^{- \frac{1}{RC}t}
$$

$$
v_c(T_{off}) = \frac{1}{3}V_{cc} = v_d + (\frac{2}{3}V_{cc} - v_d) e^{- \frac{1}{RC} T_{off}}
$$

$$
\frac{1}{3} V_{cc} - v_d = (\frac{2}{3} V_{cc} - v_d) e^{-\frac{1}{RC} T_{off}}
$$

$$
\frac{V_{cc} - 3v_d}{2V_{cc} - 3v_d} = e^{-\frac{1}{RC} T_{off}}
$$

$$
T_{off} = RC \ln (\frac{2V_{cc} - 3v_d}{V_{cc} - 3v_d})
$$

Because we're charging through $R = R_3$:

$$
T_{off} = R_3 C \ln (\frac{2 V_{cc} - 3v_d}{V_{cc} - 3 v_d})
$$

It looks a bit more complicated but if we just say that:

$$
K = \ln (\frac{2 V_{cc} - 3v_d}{V_{cc} - 3 v_d})
$$

To be some constant, then we see that:

$$
T_{on} = (R_1 + R_2) C K
$$

And:

$$
T_{off} = R_3 C K
$$

Meaning that if we want to hold the duty cycle $T$ constant:

$$
T = T_{off} + T_{on} = (R_1 + R_2 + R_3) CK
$$

Notice now that if we make any pair of $R_1$, $R_2$ and $R_3$ using a potentiometer, we would actually still have a constant duty cycle (which is nice).

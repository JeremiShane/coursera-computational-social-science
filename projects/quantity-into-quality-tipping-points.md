# Quantity into quality: can we see the tipping point coming?

**From:** [Marx, Engels and the transformation of quantity into quality](../notes/topics/marx-quantity-into-quality.md)

## Research question

Can a "transformation of quantity into quality" be predicted *before* it happens? Popper's charge was that dialectical laws only fit changes after the fact. This project turns the law into a falsifiable claim: in threshold-based social systems, the point where gradual change becomes a qualitative jump can be located in advance, and the system shows measurable warning signs as it approaches.

## Why it matters

- It tests a 150-year-old philosophical claim with modern tools, and puts Popper's objection to a concrete test.
- Tipping points matter in practice: norm change, protest cascades, adoption of technologies, market crashes, democratic breakdown.
- It links the other projects: commons collapse, Durkheim's anomie after shocks and the loss of voter independence may all be threshold effects.

## Model sketch

- **Agents** on a network, each with an adoption threshold drawn from a distribution (Granovetter 1978): an agent adopts once the share of adopting neighbours reaches its threshold.
- **Slow driver:** a parameter that changes gradually, such as the mean threshold, the share of committed agents (Centola et al. 2018) or network density.
- **Outcome:** the final adoption share. A qualitative change is a discontinuous jump, from local adoption to a system-wide cascade.

## Experiments

1. **Locate the node:** sweep the slow driver and map where cascades start. Is the transition sharp (a true phase transition) or gradual? How does network structure (random, small-world, clustered) move it?
2. **Early-warning signals:** as the driver approaches the threshold, measure critical slowing down (recovery time after small shocks), rising variance and rising autocorrelation (Scheffer et al. 2009). Do these signals appear reliably *before* the jump, and how many false alarms are there?
3. **Popper test:** state predictions in advance (where the node is, which signals precede it), then run held-out simulations. Count hits and misses.
4. **Marx's own case:** a toy economy where producers accumulate savings and can hire workers once they cross a minimum capital. Does a distinct class of employers emerge abruptly, and does the minimum-capital threshold shape the firm-size distribution?
5. **Reverse direction ("and vice versa"):** does qualitative change feed back into quantity? For example, once a norm flips, does the adoption rate itself change speed?

## Validation and data

- Known analytic results for threshold and percolation models.
- Centola et al. (2018) experimental data on committed minorities and convention change.
- Real cascades with time series, such as technology adoption curves or protest-event data (e.g., the Mass Mobilization Project, ACLED), to test whether early-warning signals appear before observed jumps.

## Tools

Python with Mesa and NetworkX; NetLogo for quick prototypes (its models library includes threshold and diffusion models).

## Key challenges

- **Avoid circularity:** a model built with a hard-coded jump proves nothing. Thresholds should be heterogeneous and the transition should emerge.
- **Define "qualitative change" in advance** (e.g., a discontinuity in the final adoption share, or a change in which state is stable) so it can't be redefined to fit the result afterwards.
- **Early-warning signals can fail:** they are known to give false positives and to miss noise-induced transitions. Report failures, not just successes.
- **Real data are short and noisy:** most social time series are too short for reliable variance and autocorrelation estimates.

## Starting readings

- Hegel, *Science of Logic*, Doctrine of Being, "Measure" (the nodal line).
- Engels, *Dialectics of Nature*, ch. 2; Marx, *Capital*, Vol. 1, ch. 11.
- Popper, "What Is Dialectic?" (1940), in *Conjectures and Refutations*.
- Granovetter, "Threshold Models of Collective Behavior" (*American Journal of Sociology*, 1978).
- Schelling, *Micromotives and Macrobehavior* (1978).
- Centola, Becker, Brackbill & Baronchelli, "Experimental evidence for tipping points in social convention" (*Science*, 2018).
- Scheffer et al., "Early-warning signals for critical transitions" (*Nature*, 2009).
- Watts, "A simple model of global cascades on random networks" (*PNAS*, 2002).

# What would a zero off the critical line force?

**James Ward** · [orcid.org/0009-0005-2476-7489](https://orcid.org/0009-0005-2476-7489) · [github.com/fractaloctopus](https://github.com/fractaloctopus)  
[linkedin.com/in/james-ward-3869252b0](https://www.linkedin.com/in/james-ward-3869252b0/) · [X @1fractaloctopus](https://x.com/1fractaloctopus)

## A calculation to try · 24 December 2026

[Edition 03](https://doi.org/10.5281/zenodo.25586264) · [Reader’s guide 1.2](https://doi.org/10.5281/zenodo.25586265) · [Moving References 1.1](https://doi.org/10.5281/zenodo.25587172) · [Version 1.0](https://doi.org/10.5281/zenodo.25586277) · [Comparison 017](https://doi.org/10.5281/zenodo.25582426)

For the two histories, compare the rows on page 13. Page 21 distinguishes the numerical checks from the Lean arguments.

[Moving References 1.1 and the evidence for Study 022](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Moving-References-1.1)

At 17 subtract 0.00696815 from 0.00703016. The original prime-only margin is positive, about 0.00006201. The score measured from the peak is about −0.00529897. Both the peak and the primes were the same. The definition of the score changed.

[Study 044](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Edition-03/Companion/Studies/Peaks/044) splits the second score into the history and the later sum. [Study 045](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Edition-03/Companion/Studies/Peaks/045) extends the sample. [The calculation files](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Edition-03/Companion/Review) let you repeat the comparison. The eventual bound on the original test remains a separate hypothesis.

## Earlier references

*Reading note · 22 December 2026 · Factor ForWard architecture and WardXI*

[Reading the seven Millennium notes · Note 01](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Guide/Guide.md#note-01) · [Zenodo · Guide 1.1 · 10.5281/zenodo.25516724](https://doi.org/10.5281/zenodo.25516724)

The most direct comparison with the theta-lift and tensor arguments is the prime-counting question in my [Millennium Note 01](https://github.com/fractaloctopus/millennium-problem-notes/blob/0b91899c6e8b289b01f33aad356500493308a4e3/Companion/Source/01-riemann.md). The three-point test for Riemann’s xi function asks a related question in a different variable. It moves horizontally at one height in the complex plane. The prime-peak test compares counts at different scales on the number line.

## 1. What the midpoint retains

Put $F(t,x)=|\xi(1/2+x+it)|^2$. Write the two complex values of $\xi$ at offsets $x-h$ and $x+h$ as $m-d$ and $m+d$. Then

$$
\frac{|m-d|^2+|m+d|^2}{2}=|m|^2+|d|^2.
$$

The sample values $-1$ and $1$ illustrate the distinction. Their mean is zero, while their mean squared magnitude is one. The term $|d|^2$ records exactly what squaring the mean loses. We still have to compare the right side with **the value at the center**, $F(t,x)$.

An off-line zero would give two reflected zeros at offsets $-a$ and $a$ at the same height. If the midpoint inequality held everywhere, the central value would also be zero. Bisecting again would force zeros at $a/2,a/4,\ldots$. For nonzero $a$ this contradicts isolation of the zeros of an entire function that is not identically zero.

The [three-point paper, version 3](https://doi.org/10.5281/zenodo.25216906) and [Note 01, section 9](https://github.com/fractaloctopus/millennium-problem-notes/blob/0b91899c6e8b289b01f33aad356500493308a4e3/Companion/Source/01-riemann.md) explain this implication. The classical [convexity criterion, p. 190](https://doi.org/10.4064/aa166-2-4) requires the sign at all heights, centers and positive steps. The product argument that assumes the Riemann hypothesis (RH) cannot independently supply that sign. The [fixed-grid example](README.md) shows why one spacing can mislead.

## 2. What the selected prime peaks would have to satisfy

In [Note 01, sections 1–8](https://github.com/fractaloctopus/millennium-problem-notes/blob/0b91899c6e8b289b01f33aad356500493308a4e3/Companion/Source/01-riemann.md), the smoothed prime-only error selects a local maximum at index $p$. Keep that same index when including prime powers. Take two readings farther ahead, at $\lceil5p/4\rceil$ and $\lceil3p/2\rceil$, with weights $2/3$ and $1/3$. Subtract the reading at $p$. Call the result $M_\theta$ for primes alone and $M_\psi$ for primes and prime powers.

$$
L=\sqrt{p}\,M_\psi,\qquad E=\sqrt{p}\,(M_\psi-M_\theta),\qquad L-E=\sqrt{p}\,M_\theta.
$$

The proposed argument takes an off-line zero to arbitrarily late peaks with a negative prime-only margin. The correction $E$ tends to a value strictly below $-1/16$. A bound $L\geq -1/16$ at every sufficiently large selected peak would therefore force a positive prime-only margin, contradicting that consequence.

The threshold was chosen after examining data. The [published study](https://doi.org/10.5281/zenodo.25296853) reports seven exceptions to the two-sided separation below 100 and 14,869 passes from 100 through 100 million. The exceptions concern the correction side. The study leaves the eventual lower bound unproved. Its transform argument also calls for independent review.

## Two scores at the same peak

*Update of 23 December 2026*

[Addendum 01A](https://doi.org/10.5281/zenodo.25552379) checks the lower bound on $L$ at 38,001 peaks through 600 million. [Comparison 016](https://doi.org/10.5281/zenodo.25552641) shows why opposite signs in the prime-power weights matter.

In [Comparison 017, pages 3–4](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Comparison-017/Ward-Comparison-017.pdf), I keep the same peak and follow changes in $U(i)=\theta(2i)-2\theta(i)$. Calling the new score $F_{\mathrm{peak}}$ here distinguishes it from the squared xi magnitude in section 1. At selected peaks the calculation gives

$$
|L-F_{\mathrm{peak}}-E|\leq 2\log(3p)/\sqrt{p},\qquad E\to -c,\quad c\approx 0.07706002.
$$

An eventual floor of 0.0233 for the new score would suffice for the old lower bound. At 17 the old test passes and the new one fails. The [104,192-row search](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Comparison-017) through four billion measures the new score. The old interval calculation still ends at 600 million.

## 3. Where theta lifts and tensors enter

| Account | What the construction is designed to do |
| --- | --- |
| [Levent Alpöge on the collaboration with Claude, p. 1](https://alpo.ge/remark.pdf) | A chain of theta lifts plays a role analogous to multiplicity in Stepanov’s method. [Rubinstein’s outline](https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf) describes the reduction to a one-sided estimate for a weighted sum over primes. |
| [OpenAI, introduction and sketch](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/build/main.tex#L128-L158) | In the rational-field case of the Dedekind zeta manuscript, the authors use a tensor to increase the multiplicity of prime divisibility contributions while controlling size. They explain how [an off-line zero would produce an excess](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/build/main.tex#L320-L344) in a sum weighted by $\log(p)/p$ over selected intervals. |

The later accounts share a direction of reasoning. They ask which arithmetic discrepancy a hypothetical zero would force and what estimate would exclude it. The Greek letter in $M_\theta$ denotes Chebyshev’s prime-counting function. It has a different meaning from the word *theta* in *theta lift*.

To connect either estimate to Note 01 directly, one would have to derive the required sign for its particular smoothed weights, two later scales and peak selection, with the error controlled after multiplication by $\sqrt p$. No such derivation is given here. This comparison establishes no new proof of RH, equivalence of the constructions or claim of priority.

## 4. What the formal statements add

The [Alpöge–Anonymous–Claude statement](https://github.com/AndrewVSutherland/alpoge-anon-claude/blob/d4095ece07abc1a29b3b774a14932f72dc158b13/statements/ExtendedRiemannHypothesis.lean) removes the pole by including the factor $s-1$. [OpenAI’s family 384](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/384.md) quantifies over continuations away from 1. Inside the open critical strip the extra factor never vanishes. Both address zero location. Neither statement contains the peak bound. [See the evidence and limits](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Comparison-017/Scope.md).

For the logarithmic rank description in Comparison 016, page 9 and ledger entry O3, use [lines 889–897](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/build/main.tex#L889-L897) of the cited source.

[Seven Millennium notes and related publications](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/READING-LIST.md) · [Definition and symmetry of xi](https://dlmf.nist.gov/25.4)

James Ward posed the comparison. OpenAI Codex assisted with source review, drafting and editorial checks. This note compares the cited texts. It does not independently verify the external manuscripts.

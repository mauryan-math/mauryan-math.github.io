---
title: "Welcome, and how math works on this blog"
tags: [meta]
summary: A test post showing inline and display math, theorem environments, and commutative diagrams.
---

This is a template post. Copy it, change the filename date and title, and
write. Files live in `_posts/` and are named `YYYY-MM-DD-slug.md`.

## Inline and display math

Inline math uses double dollars inside a sentence: the fundamental group of the
circle is $$\pi_1(S^1) \cong \Z$$. A display equation sits in its own paragraph:

$$
K_n(R) \;=\; \pi_n\bigl(BQ\,\mathbf{P}(R)\bigr), \qquad n \ge 0,
$$

where $$\mathbf{P}(R)$$ is the exact category of finitely generated projective
$$R$$-modules.

Aligned and numbered equations work too:

$$
\begin{align}
  H^n(X;\Z) &\cong [X, K(\Z,n)] \label{eq:rep} \\
  \Omega S^{n+1} &\simeq J(S^n) \quad\text{(James)}
\end{align}
$$

and you can refer back to them: see \eqref{eq:rep}.

## Theorem environments

Wrap the text in a `div` with `markdown="1"` so Markdown and math still render:

<div class="theorem" markdown="1">
(Quillen, "$$+=Q$$".) For a ring $$R$$, the plus construction $$BGL(R)^+$$ is
homotopy equivalent to the base-point component of $$\Omega BQ\,\mathbf{P}(R)$$.
</div>

<div class="proof" markdown="1">
Omitted here; this is just a formatting demo.
</div>

<div class="definition" markdown="1">
A **group-like $$H$$-space** is a space $$X$$ with a multiplication
$$\mu: X \times X \to X$$ that is associative up to homotopy and has a homotopy
inverse.
</div>

## Commutative diagrams

Simple diagrams use the AMS `CD` environment:

$$
\begin{CD}
A @>f>> B \\
@VgVV @VVhV \\
C @>>k> D
\end{CD}
$$

For anything fancier (tikz-cd), draw the diagram separately, export it to SVG or
PNG, and drop it in `assets/img/`.

## Code and footnotes

```python
def euler_characteristic(betti):
    return sum((-1) ** i * b for i, b in enumerate(betti))
```

Footnotes work like this.[^1]

[^1]: Rendered at the bottom of the post by kramdown.

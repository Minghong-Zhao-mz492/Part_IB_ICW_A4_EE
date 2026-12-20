# Tuned mass dampers for building vibration

**Cambridge Part IB Integrated Coursework · Group 11 · MATLAB and Python**

A tuned mass damper couples a secondary mass to a vibrating structure. This project explores how absorber count, mass and stiffness affect the frequency response under harmonic forcing.

## Reading the models

| Model | Entry point | What varies |
| --- | --- | --- |
| One structural degree of freedom | [simple_TMD.py](simple_TMD.py) | The `include_TMD` switch selects the bare structure or one absorber. |
| One structure with a bank of absorbers | [multiple_TMD.py](multiple_TMD.py) | The script distributes a fixed total absorber mass over 100 devices and varies their stiffness. |
| Three-floor MATLAB model | [no_TMD.m](no_TMD.m) and [single_TMD.m](single_TMD.m) | Compare the baseline model and the added absorber coordinate. |
| Multiple absorbers in MATLAB | [Original1.m](Original1.m) and [newK1.m](newK1.m) | The archived configurations set 100 and 20 absorbers respectively, with different mass budgets. |

## What the plotted displacement means

The Python scripts solve the undamped harmonic balance equation

$$
(K-\omega^2 M)\,q=F.
$$

Both plot frequency in hertz by dividing angular frequency by $2\pi$. The response coordinate deserves a check before comparing the curves.

- In [the single-absorber case](simple_TMD.py), the mass matrix orders the absorber first and the structure second. The force acts on the structure, while the plotted response uses the first coordinate, the absorber.
- In [the multiple-absorber case](multiple_TMD.py), the structure comes first. The plotted response uses that structural coordinate.
- Peak height depends on the frequency grid and the vertical plot limit. The undamped dynamic stiffness matrix becomes singular at a natural frequency.

A comparison of structural motion needs the same response coordinate, applied force and mass budget in both models.

## Dependencies and attribution

The Python scripts import NumPy and Matplotlib. The MATLAB files contain their own parameters and plotting options. These are archived configurations. This guide describes the source and does not certify a fresh execution.

Group 11 completed the Part IB extended exercise. The MATLAB headers credit the original IA building-response code to Penny Cox, maintenance to Aidan Reilly and the October 2012 revision to Jim Woodhouse. [single_TMD.m](single_TMD.m) also credits Yongqing Jiang and Minghong Zhao for the February 2025 modifications. Preserve these credits and check the original terms before reuse.

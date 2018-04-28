_Alice_ is a freshman who is a huge fan of science, especially physics.
In university she has learnt that an atomic nucleus is a microscopic charged particle, which is constituted of protons and neutrons.
She also knows a point charge will circulate in a homogeneous magnetic field at a constant speed——a common knowledge she acquired back in high school.
Today she attended a lecture by _Prof. Einstein_, and found it is really fascinating to picture a fictional world where objects are moving at a relativistic speed.
Soon she realized that such a world is just what nuclei live in!
Continuing her imagination, she starts to wonder how fast a nucleus must fly so as to move along a given circle confined by a given magnetic field.

Alice is smart, good at maths.
This question is not hard for her.
Within a few steps of calculation, she has already got a number.
Although Alice is quite certain about her answer, she still wants to verify it.
Luckily she recalled a repository [`ring-exp-toolkit`](https://github.com/SchottkySpectroscopyIMP/ring-exp-toolkit) on _GitHub_ which she came across days ago.
"That seems totally relevant", she murmured, "why not give it a try".

Following the instructions in `README.md`, she quickly sets up the computing environment.
As per suggestion, she launches an `IPython` session, and loads the script first:
```python
import utility as _util
```
then instantiates the class `Utility` by providing two arguments:
```python
util = _util.Utility(242.9, 500)
```

Although to her purpose these arguments are irrelevant, she is happy to know that the first one defines the **center frequency in [MHz]** of the Schottky spectrum and the second specifies the **span in [kHz]**.
Next, she needs to set the **ion species** as well as the **circumference in [m]** of the closed trajectory:
```python
util.set_ion("58Ni19")
util.set_L_CSRe(200)
```
Still missing is the information about the magnetic field.
After several trials, she finds that this code only accepts the **magnetic rigidity in [Tm]**.
"No big deal", she thinks, "I can easily calculate it based on the circumference and the field strength".
```python
util.set_Brho(5)
```

With that entered, she has fully defined her question.
Meanwhile the code prints out the results, just as she has expected.
```
target ion              58Ni19+
γ                       1.13076
β                       0.466799
Bρ                      5 Tm
kinetic energy          121.799 MeV/u
ring circumference      200 m
revolution frequency    0.699714 MHz
center frequency        242.9 MHz
span                    500 kHz
peak location(s)        -99 kHz
harmonic number(s)      347
```
Apart from the **relativistic factor**, the code also calculates the **kinetic energy** of the input ion and **spectroscopic parameters**, of which Alice thinks very nice to have.

To her intuition, she wants to further test the code by telling it
```python
util.set_gamma(1.2)
```
and see what she can get.
Not surprisingly, the code again generates the full results:
```
target ion              58Ni19+
γ                       1.2
β                       0.552771
Bρ                      6.28344 Tm
kinetic energy          186.299 MeV/u
ring circumference      200 m
revolution frequency    0.828583 MHz
center frequency        242.9 MHz
span                    500 kHz
peak location(s)        -125 kHz
harmonic number(s)      293
```
Every quantity has been re-calculated based on the new input value of γ.
Up to now Alice understands that **this code is actually a converter between a few inter-linked beam parameters**.
It produces a list of results as long as any one of them is specified.
                                                                                  